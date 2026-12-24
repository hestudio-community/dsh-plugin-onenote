# Testing

This document describes how the suite is organized, why it can run without an
installed harness, and how to add a case.

## 1. Running

```bash
npm test
npm run test:watch    # watch mode
```

`npm test` expands to:

```bash
node --import ./test/support/stub-tools.mjs --test "test/*.test.js"
```

Use a Node release supported by `engines.node` in `package.json`. The suite
stubs the Host peer and needs no network, installed DSH or `npm install`.

Keep the explicit `test/*.test.js` glob. Default discovery can run support
modules as standalone tests and inflate the reported total.

## 2. Why a peer stub is necessary

`src/tools.js` imports `defineTool` from `@deepseek-ai/dsh-tools`. That package is
supplied by the running harness, not by this package, so a bare checkout cannot
resolve it.

`test/support/stub-tools.mjs` installs a Node module-resolution hook that
redirects exactly that one specifier to `test/support/define-tool-stub.mjs`.
Every other import resolves normally. The stub mirrors the observable contract:
it compiles the author-facing parameter map into JSON Schema and validates
required arguments before calling the body.

The stub is a test fixture. It must never be imported by shipped code, and it is
excluded from the published package by `files`.

## 3. Layout

| File | Covers |
| --- | --- |
| `test/parser.test.js` | HTML → Markdown: headings, lists, tables, code, links, entities, truncation, malformed input, and void elements inside `<head>`. |
| `test/permissions.test.js` | Allow-list storage, id normalization, denial messages, state files and their mode. |
| `test/config.test.js` | Defaults, validation, warnings, clamping, non-object input. |
| `test/service.test.js` | Every operation against a mocked Graph: sign-in, polling, token lapse, consent, browse, search, read, refusals, the `$expand` shape, and the OData rejection path. |
| `test/routes.test.js` | The HTTP routes against a fake request/response pair. |
| `test/tools.test.js` | The tool definitions, their argument mapping, and their renderers. |
| `test/schema.test.js` | Every output schema and every real result against the host's JSON Schema subset. |
| `test/client.test.js` | The browser bundle: loader contract, slot registration, dictionaries, theme tokens. |
| `test/package.test.js` | Manifest integrity: exports, `files`, `engines`, locale metadata, icon, repository URLs. |

Support files:

| File | Purpose |
| --- | --- |
| `test/support/stub-tools.mjs` | The resolution hook. |
| `test/support/define-tool-stub.mjs` | The `defineTool` stand-in. |
| `test/support/schema.js` | A checker for the host's enforced JSON Schema subset. |

## 4. Isolation rules

Tests never touch the real harness home. Every suite that persists anything sets
`DSH_HOME` to a fresh temporary directory and removes it afterwards:

```js
function withHome(run) {
  const home = mkdtempSync(join(tmpdir(), 'onenote-test-'))
  const previous = process.env.DSH_HOME
  process.env.DSH_HOME = home
  return Promise.resolve().then(run).finally(() => {
    if (previous === undefined) delete process.env.DSH_HOME
    else process.env.DSH_HOME = previous
    rmSync(home, { recursive: true, force: true })
  })
}
```

`src/state.js` resolves `dataDir()` on every call rather than at import time,
which is what makes this work.

Tests never call the network. Graph is replaced by assigning `globalThis.fetch`;
the replacement routes on `new URL(url).pathname` and `searchParams` so query
strings are exercised for real rather than matched as substrings.

## 5. The schema subset

DSH enforces a strict subset for tool output schemas. A schema outside it fails
at registration, not at first call. `test/support/schema.js` reimplements the
subset so a mistake fails under `npm test`:

- allowed keywords: `type`, `oneOf`, `properties`, `required`,
  `additionalProperties`, `items`, `enum`, `const`;
- annotations: `description`, `title`, `default`, `examples`;
- `type` must be a single string from
  `object/array/string/number/integer/boolean/null`;
- an `object` must state `additionalProperties` explicitly;
- `required` must name properties that exist;
- `type` and `oneOf` are mutually exclusive.

`test/schema.test.js` runs two checks: every declared schema is inside the
subset, and every result produced by a live service call validates against its
own schema. The second check is the important one: the host snapshots a result as
lossless JSON, so a single `undefined` property would fail at runtime. All
results are built through a `compact()` helper that drops undefined fields.

## 6. Adding a test

1. Name the file `<module>.test.js` in `test/`.
2. Import the module directly with a relative path.
3. If the case persists state, wrap it in `withHome`.
4. If the case reaches Graph, assign `globalThis.fetch` first and route on the
   parsed URL.
5. Assert on observable behavior and on the message a user would read, not on
   internal call order.
6. Run `npm test`. Use the runner output for the current test count and
   update the coverage table when the suite layout changes.

## 7. What the suite does not cover

| Gap | Why | How to check manually |
| --- | --- | --- |
| The card's visual result | The suite runs in Node, with no browser. | Open *Settings → Plugins → OneNote*. |
| A real Graph round trip | The suite holds no credentials. | Sign in once in the running app. |
| Token refresh against the live endpoint | Same. | Let a token expire, then read a page. |
| Graph query syntax | The mock rejects nested `select` in `$expand` but does not validate the full OData grammar. | Read an allowed page and check the returned content. |
| Installation into a profile | Requires a harness. | `dsh plugin install <path>` and confirm the row activates. |

The last row matters: `application: applied` from the plugin manager is the
authoritative signal that a change is live, and it is not reproducible in a unit
test.

## Graph and parser verification

When changing either OneNote expansion queries or HTML rendering, test with
a complete HTML document containing a head, a void element in the head and
visible body text. Verify that the rendered Markdown retains the text.

In `test/service.test.js`, check page queries and section ownership separately.
Keep the mock HTTP 400 response for nested projections and the assertion in
`page queries expand the parent without a nested select`.

For either change, also verify the affected path once against a live account
using an allowed notebook. Restart DeepSeek Harness after Host edits so the
process loads the updated modules. A profile linked to the edited checkout
does not need a reinstall.
