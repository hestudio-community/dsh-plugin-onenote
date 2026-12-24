# Microsoft Graph integration

This document records every Microsoft endpoint the plugin calls, the
authentication flow that obtains the token, and the Graph limits that shaped the
implementation.

## 1. Authentication: OAuth 2.0 device code

OneNote does not support app-only authentication. A signed-in user is mandatory,
and the delegated `Notes.Read` scope is the least privilege that works.

The plugin uses the **device-code** flow because it needs no listening socket, no
client secret, or browser automation.

| Step | Request |
| --- | --- |
| 1. Start | `POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/devicecode` with `client_id` and `scope` |
| 2. Poll | `POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token` with `grant_type=urn:ietf:params:oauth:grant-type:device_code`, `device_code`, `client_id` |
| 3. Refresh | `POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token` with `grant_type=refresh_token`, `refresh_token`, `client_id`, `scope` |

Scopes: `offline_access Notes.Read User.Read`.

- `offline_access` allows the plugin to request a refresh token so the user
  need not sign in again whenever the access token expires.
- `User.Read` is used only to name the account in the card and the prompt.
- `Notes.Read` is read-only. The plugin never requests a write scope, so it
  cannot modify or delete a note even if it tried.

`{tenant}` defaults to `common`, which accepts both organizational and personal
Microsoft accounts. A single-tenant deployment sets `tenant` to the tenant id or
domain.

### 1.1 Polling rules

The token endpoint answers with one of:

| `error` | Meaning | Plugin behavior |
| --- | --- | --- |
| `authorization_pending` | The user has not finished in the browser. | Report `pending`; the card continues polling. |
| `slow_down` | Polling too fast. | Add 5 s to the stored interval and persist it. |
| `authorization_declined` | The user refused. | Clear the pending attempt; report the refusal. |
| `expired_token` | The code expired. | Clear the pending attempt; ask for a new start. |
| `bad_verification_code` | The stored attempt is stale. | Clear it; ask for a new start. |
| `invalid_client` | The app registration is wrong. | Surface Graph's message with a hint about the client id. |
| `unauthorized_client` | Public client flows are disabled. | Surface the message with the hint to enable them. |

### 1.1.1 Browser-side error: `missing 'redirect_uri' input parameter`

If Microsoft reports a missing `redirect_uri` during device verification,
enter the account email before choosing an authentication method. If the
error persists, retry in a private browser window.

The card uses `pollDeviceCodeOnce` for a single token request per poll.
`pollDeviceCode` repeats the request for callers that wait for completion.

### 1.2 Token lifetime

`EXPIRY_SKEW_MS` in `src/auth.js` defines how early the plugin treats a token
as expired to reduce the risk of expiry during a request. `requireAccessToken`
uses the refresh token and saves the new pair before returning.
A refresh failure clears the tokens and reports that the user must sign in again.

`signInSummary().signedIn` therefore answers *"can this session still read?"*, not
*"is the cached access token still unexpired?"*. A session with a stored refresh
token stays `signedIn: true` after the access token lapses, because the next
request renews it silently. Reporting `false` there made `onenote_status` say the
plugin was not connected and made the settings card hide the notebook list, even
though reads worked. `signedIn` is `false` only when there is no token at all or
when a lapsed token has no refresh token to renew it.

## 2. Endpoints in use

Base URL: `https://graph.microsoft.com/v1.0`.

| Purpose | Request | Notes |
| --- | --- | --- |
| Account | `GET /me?$select=id,displayName,userPrincipalName,mail` | Called once after sign-in. |
| Notebooks | `GET /me/onenote/notebooks?$select=id,displayName,isDefault,isShared,lastModifiedDateTime,createdDateTime&$top=100` | Includes shared notebooks. |
| Sections | `GET /me/onenote/notebooks/{id}/sections?$select=id,displayName,lastModifiedDateTime&$top=100` | Direct children only; section groups are not traversed. |
| Section owner | `GET /me/onenote/sections/{id}?$select=id,displayName&$expand=parentNotebook` | Used to authorize a `section_id` before listing. |
| Pages in a notebook | `GET /me/onenote/pages?$filter=parentNotebook/id eq '{id}'&$select=...&$expand=parentSection,parentNotebook&$top=100` | The only server-side notebook filter OneNote offers. |
| Pages in a section | `GET /me/onenote/sections/{id}/pages?$select=...&$expand=parentSection,parentNotebook&$top=100` | |
| Page metadata | `GET /me/onenote/pages/{id}?$select=...&$expand=parentSection,parentNotebook` | Supplies the owning notebook for the consent check. |
| Page content | `GET /me/onenote/pages/{id}/content` with `Accept: text/html` | Returns OneNote's HTML dialect. |

Explicitly request `parentNotebook` when resolving ownership. Without it,
the service cannot authorize the read.

### 2.1 `$expand` takes no nested `select`

OneNote implements only a subset of OData. A navigation property expanded with a
nested projection is rejected outright:

```text
$expand=parentNotebook(select=id,displayName)
→ 400 BadRequest: Parsing OData Select and Expand failed:
  Term '(select=id,displayName)' is not valid in a $select or $expand expression.
```

Use the bare expansion for page queries. It returns the parent ID and display name:

```text
$expand=parentSection,parentNotebook        # correct
```

`PAGE_EXPAND` in `src/graph-client.js` is the single place that spells this, and
`test/service.test.js` asserts that no `$expand` value contains `select=`. Do not
reintroduce the nested projection, even though the OData specification allows it
and other Graph endpoints accept it.

`getSectionMeta` spells its own `$expand` rather than reusing `PAGE_EXPAND`, so
fixing one site does not fix the other. `the section-owner lookup expands
parentNotebook without a nested select` in `test/service.test.js` pins it.

A rejected OData expression is a plugin defect, never a permission or network
failure. `src/graph-client.js` maps a 400 whose message matches *Parsing OData
Select and Expand* to a recovery message: update the plugin and restart
DeepSeek Harness. Signing in again cannot repair the query. Follow the
[verification requirements](testing.md#graph-and-parser-verification).

### 2.2 Pagination

`requestCollection` follows `@odata.nextLink` up to `MAX_PAGES` in
`src/graph-client.js`. Reaching the cap returns a partial collection rather
than an error.

## 3. Why search is client-side

Microsoft [retired OneNote page search](https://devblogs.microsoft.com/microsoft365dev/onenote-get-pagessearch-api-deprecation)
for consumer notebooks. `service.search` uses the limits in `src/service.js`:

1. Collect metadata for up to `SEARCH_PAGE_SCAN` pages per allowed notebook.
2. Sort candidates by `lastModifiedDateTime`, newest first.
3. Match titles locally and return title matches first.
4. Scan at most `SEARCH_BODY_SCAN` recent candidate bodies for matching text.
   `SEARCH_SNIPPET_CHARS` controls the excerpt around the first match.

Pages outside the metadata scan cannot match. Pages outside the body scan
can still match by title if their metadata was collected.

Every request in this path is scoped to an allowed notebook, so search cannot
widen visibility.

## 4. Error mapping

`src/graph-client.js` converts HTTP failures into two typed errors:

| Status | Error | Message strategy |
| --- | --- | --- |
| 401 | `OneNoteAuthError` with code `SIGN_IN_REQUIRED` | Name the settings card as the recovery step. |
| 403 | `GraphError` | Include Graph's reason; suggest a permission problem. |
| 404 | `GraphError` | Tell the caller to re-list, because ids changed. |
| 429 | `GraphError` | Include `Retry-After` when present. |
| 5xx | `GraphError` | Say the service failed and to retry shortly. |
| Network | `GraphError` with code `NETWORK` | Say the network failed. |

`service.describeFailure` renders all of these, plus consent denials, into one
sentence for a tool result or a card message.

## 5. Local development against Graph

A full round trip needs a real account. To exercise the code without one, the
test suites replace `globalThis.fetch` with a router keyed on the parsed URL; see
[Testing](testing.md). For a manual check, set `DSH_ORIGIN` to the running
harness origin, including the scheme and port:

```bash
curl -s "$DSH_ORIGIN/api/onenote/state"
curl -s -X POST -H 'content-type: application/json' -d '{}' \
  "$DSH_ORIGIN/api/onenote/device-code/start"
```

A successful start request returns a user code. It does not complete sign-in.
