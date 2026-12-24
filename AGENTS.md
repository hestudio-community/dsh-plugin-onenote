# AGENTS.md

Instructions for AI agents working in this repository. Read this file before
changing anything. The AI rules live in the AI Notes Policy section; the deeper
engineering detail lives in `docs/developer/`.

---

## Overview

`dsh-plugin-onenote` is a DeepSeek Harness bundle. The Node Host registers
read-only tools, HTTP routes and a prompt section. The browser settings card
at *Settings → Plugins → OneNote* is the only place to sign in or change the
notebook allow-list.

Tools cannot expand their own access. Resolve ownership and check consent
before fetching notebook content. See `package.json` for the package version,
license, supported runtimes and dependencies.

## Project Structure

- `index.js` and `cordis.patch.yml` register and configure the Host.
- `src/` contains Host modules. `src/auth.js` handles sign-in and token refresh.
- `client.js` implements the settings card. `locale/`, `icon.svg` and `assets/`
  supply plugin listing metadata and artwork.
- `test/` contains suites and `test/support/` contains test-only helpers.
- `docs/developer/` contains engineering guidance. `README.md` and
  `README.zh.md` provide user instructions.

## Module Placement Rules

Place new code by responsibility, not by convenience.

1. **A new Microsoft Graph endpoint** goes in `src/graph-client.js` only. It
   returns plain data; it never checks consent and never throws a bare error —
   it maps failures to `GraphError` or `OneNoteAuthError`.
2. **A new operation** goes in `src/service.js` as one method on the object
   returned by `createOneNoteService`. Both the tools and the routes must call
   that method. Never implement an operation twice.
3. **A new consent check** goes in `src/permissions.js`. Callers use
   `assertNotebookAllowed`; they must not compare ids themselves.
4. **A new agent tool** goes in `src/tools.js`. It must be read-only, must call
   the service, and must not accept an argument that widens consent.
5. **A new browser route** goes in `src/routes.js` and is registered through
   `ctx.effect`. It answers JSON and never throws. Routes are mounted from
   `ctx.inject(['webServer'], ...)` in `index.js`, never from a one-shot
   `ctx.get('webServer')` in `apply`. See the lifecycle in `architecture.md`.
6. **A new piece of persisted state** goes in `src/state.js`. It lives under
   `$DSH_HOME/onenote/`, is written atomically, and is created mode `0600`.
7. **A new user-visible string in the card** goes in the `en` and `zh`
   dictionaries inside `client.js`. Both must declare the same keys.
8. **A new tunable** becomes a field of the plugin `Config` resolved in
   `src/config.js`, with a documented default and a clamp.
9. **A new dependency** requires justification in the pull request. The default
   answer is no: this package has zero runtime dependencies by design.
10. **A new test** goes in `test/` and must be named `*.test.js` so
    `node --test` discovers it.

For Graph queries and HTML rendering, follow the [query rules](docs/developer/microsoft-graph.md#21-expand-takes-no-nested-select),
[parser rules](docs/developer/architecture.md#53-html-rendering) and
[verification requirements](docs/developer/testing.md#graph-and-parser-verification).

## Reference Documents

| Document | Contents |
| --- | --- |
| [docs/developer/architecture.md](docs/developer/architecture.md) | Runtime composition, the Host/Client split, request and data flow, lifecycle. |
| [docs/developer/security-model.md](docs/developer/security-model.md) | The consent boundary, the threat model, and why authorization is user-only. |
| [docs/developer/microsoft-graph.md](docs/developer/microsoft-graph.md) | Endpoints used, the device-code flow, scopes, and Graph's known limits. |
| [docs/developer/settings-card.md](docs/developer/settings-card.md) | The client bundle contract, slot registration, locale, theme tokens, route contract. |
| [docs/developer/testing.md](docs/developer/testing.md) | The test harness, the peer stub, the schema subset, and how to add a suite. |
| [docs/developer/publishing.md](docs/developer/publishing.md) | Versioning, the manual release process, npm publishing, and the packaged file list. |
| [README.md](README.md) / [README.zh.md](README.zh.md) | End-user documentation: install, Azure app registration, configuration. |

## AI Notes Policy

These rules bind every AI agent in this repository. They override convenience.
The five categories below are the complete current rule set.

### Framework Management

1. This project is governed by `AGENTS.md`.
2. `AGENTS.md` contains only the important matters and the AI rules. Further
   development detail is moved to `docs/developer/*.md`.
3. `AGENTS.md` and every document under `docs/developer/` are written in
   English.
4. Every document statement is fully descriptive, professional, and unambiguous.
5. `AGENTS.md` carries these sections: Overview, Project Structure, Module
   Placement Rules, Reference Documents, AI Notes Policy, Dev Conventions, Build
   Scripts.
6. Long-term rules explicitly adopted by the developer are recorded in
   `AGENTS.md` or the matching development document. A development change that
   affects the accuracy of an existing document is synced before the task is
   delivered. Temporary solutions, discussion suggestions, and one-time
   authorizations do not become long-term rules on their own.
7. An explicit developer request to add, modify, or remove a rule, or an
   explicit adoption of a proposed long-term rule, authorizes syncing the rule
   files for that scope. Syncing never changes the meaning or scope of other
   rules. No rule wording is changed without the developer's consent.

### Development Management

1. When a question arises, ask the developer with the question tool when that is
   possible, instead of ending the conversation on my own initiative.
2. Make the minimal sufficient change that fulfills the requirement and
   guarantees correctness; avoid unrelated refactoring.
3. In every situation, keep the repository normalized: code files, directory
   structure, git commit behavior, version naming, and so on. A developer
   exception to this rule is allowed only when the developer requests it, and
   the exception is then recorded in `AGENTS.md`.
4. The AI never produces temporary files in the repository on its own
   initiative: scratch tests, vendored reference code, or per-task Markdown
   files such as `task1-1.md`. Build caches and temporary files the developer
   approves or requests are exempt. This restriction covers temporary files
   only; files intended for long-term use are not governed by it.
5. When completing a developer task requires breaking a restriction, the AI
   asks the developer first and performs the restricted operation only after
   consent. A one-time exception is valid only for the named task and operation.
6. Do not add features the developer has not approved, including overly
   conservative security settings or features built on an over-reading of a
   request. When one seems necessary, ask the developer with the question tool
   first.

### Code Management

1. When the developer says "commit it", format and audit the code, write a
   Conventional Commits message, and commit. Saying "commit it" is the
   developer's authorization to commit.
2. If the audit under "commit it" finds a problem, stop the commit flow and
   inform the developer.
3. The AI never commits on its own initiative unless the developer says
   "commit it".
4. The AI never stages or commits code the developer has not personally
   reviewed. Staging and committing require the developer's explicit "commit it".
5. Rewriting commit history, resetting the staging area, or discarding
   working-tree changes requires separate explicit authorization, except for the
   currently authorized commit and the formatting exception in rule 7.
6. The developer stages code after reviewing it. Staged code is therefore fully
   reviewed by the developer and passing tests. This confirmation covers the
   current staged snapshot only; later changes do not inherit it.
7. If code is unstaged when "commit it" is given, ask the developer to review
   it first. If all code is staged and formatting introduces changes outside the
   staged set, stage those changes directly and complete the commit without
   further consent. This exception covers necessary formatting only; auto-fixes,
   import reorganization, code rewrites, and business changes always require the
   developer's consent.
8. The scope of "commit it" covers every uncommitted change in the working tree.
   There are no exceptions.

### Dependency Management

1. The AI never runs an environment install or build on its own initiative
   unless the developer hits an install or build failure or explicitly authorizes
   it. When a build is complex, the AI simplifies it into a few commands and
   records them in a build script.
2. When a mature, widely used implementation fully satisfies a requirement,
   introduce that dependency instead of building from scratch, unless the
   developer asks otherwise.
3. Reuse existing capabilities first. Choose dependencies by compatibility,
   maintenance cost, and stability; never upgrade merely because a newer version
   exists.
4. When introducing a dependency, check its version online and use the newest
   stable version that matches and is mature. Verify that a dependency exists
   and is actively and stably maintained before using it. Never invent a
   dependency.
5. Approving a dependency authorizes the AI to edit the package manifest; it
   does not authorize installing or building. The AI guides the developer
   through the manual install.
6. When the user authorizes the AI to perform any dependency installation, that
   authorizes the installation and its chain of consequences.
7. When an indirect effect of another operation violates a dependency rule, the
   rules in this category are waived for that trigger only.

### Documentation and User View Management

1. Never generalize universal behavior from a single environment's result. Never
   use one case as an example when generalizing. Documents contain no examples
   of what happened on the developer's device.
2. Avoid explanatory parentheses in documents.
3. Unless necessary, avoid fixed values for numbers that may change, such as
   version numbers. This limits documents only; `package.json` and similar files
   are not restricted.
4. Do not add explanatory copy for a feature that is easy to understand.
5. When explanatory copy is necessary, keep it minimal. The rules for
   explanatory copy match the rules for documents. A complex feature point may
   use an example, but never an example from the developer's device.
6. When a UI design needs media resources such as icons, images, or fonts,
   collect them into a list for the user to supply. The list states each
   resource's location, purpose, and intent, so the user can find a suitable
   resource. Never fabricate a resource or use one arbitrarily.
7. Keep the UI design consistent across the whole project; no fragmented
   styles. Use a mature, modern, minimal design. When a finished open-source
   project permits it, prefer its design.
8. In public-facing copy, such as external documentation and UI text, use
   neutral wording an ordinary user understands; avoid internal or specialized
   jargon.
9. Do not over-promise in product-effect descriptions. Keep "must" and
   "forbidden" unambiguous in rules.

## Dev Conventions

### Code

- Use ES modules only. No CommonJS, no transpiler, no bundler.
- Node built-ins are imported with the `node:` prefix.
- Two-space indentation, single quotes, semicolons, trailing commas in
  multi-line literals.
- Every exported function has a JSDoc block that states its parameters, its
  return value, and its failure mode.
- Comments explain *why* a decision was made. Never restate what the code says.
- User-facing failure messages name the next action, for example
  *"Open Settings → Plugins → OneNote and sign in."*
- A new behavior needs a test. A changed behavior needs its test updated.

### Naming

| Kind | Convention | Example |
| --- | --- | --- |
| Host module | lowercase, single word where possible | `parser.js` |
| Agent tool | `onenote_` prefix, snake_case | `onenote_read_page` |
| HTTP route | `/api/onenote/<resource>` | `/api/onenote/state` |
| Host row id | short, lowercase | `onenote` |
| CSS class | `dsh-onenote-` prefix, kebab-case | `dsh-onenote-item` |
| Test file | `<module>.test.js` | `service.test.js` |
| Doc file | kebab-case `.md` | `security-model.md` |

### Commits

Conventional Commits, one logical change per commit:

```text
<type>(<scope>): <imperative summary, lowercase, no trailing period>

<body: why the change was needed, wrapped at 72 columns>

<footer: BREAKING CHANGE: ..., refs>
```

Allowed types: `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`,
`chore`, `perf`. Scope is the module or area, for example `settings-card`,
`parser`, `release`. A breaking change to the tool surface, the route contract,
or the config schema requires `!` and a `BREAKING CHANGE:` footer.

### Versioning

Semantic Versioning. The public surface is: the package name, the tool
names and their parameters, the `/api/onenote/*` route paths and JSON shapes, the
plugin `Config` fields, and the on-disk state files. A change to any of those is
at least a minor bump; a removal or an incompatible rename is a major bump.

### Git hygiene

- `main` is the only long-lived branch.
- Commit messages and code comments are English.
- `.gitignore` covers `node_modules/`, `.DS_Store`, `*.tgz`, `*.log`,
  `coverage/`, and `.plugin-manager/`.

## Build Scripts

There is no build step. `client.js` is loaded verbatim by the browser module
loader, and every Host module is loaded as-is by the DSH Loader.

| Command | Effect |
| --- | --- |
| `npm test` | Runs all suites with `node --test`, using `test/support/stub-tools.mjs` to stub the host-provided peer. Requires no network and no installed harness. |
| `npm run test:watch` | Same, in watch mode. |
| `npm run pack:check` | `npm pack --dry-run`: verifies the publishable file list. |

There is no CI configuration and no `.github/` directory: nothing runs on a push,
a pull request, or a tag. Every command above is run by hand on the machine that
cuts the release; section 2 of
[docs/developer/publishing.md](docs/developer/publishing.md) is the pre-release
checklist.

Local installation into a DSH profile:

```bash
dsh plugin install /absolute/path/to/dsh-plugin-onenote
```

See [docs/developer/publishing.md](docs/developer/publishing.md) for the release
process.
