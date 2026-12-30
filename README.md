# Sailing Naturali — Claude Code skills

A small [Claude Code](https://claude.com/claude-code) plugin marketplace of skills we've
found generally useful while building the [Sailing Naturali](https://github.com/sailingnaturali)
marine-AI stack.

## Install

```
/plugin marketplace add sailingnaturali/claude-skills
/plugin install signalk-plugin@sailingnaturali     # or signalk-apis@…, signalk-container-helper@…, signalk-e2e@…, git-worktrees@…, clipboard-fallback@…, repo-scaffold@…, coderabbit-cli@…, signalk-registry@…, npm-oidc-publish@…, oss-branch-protection@…, debug-mcp-agent@…, record-web-gif@…, signalk-wasm@…
```

## Plugins

### `signalk-plugin`
Authoring and publishing a [SignalK](https://signalk.org) server plugin to npm — what to check
before writing one (an existing plugin to improve, plugin or server, v2 APIs for operations, an
RFC for a new shared path, a README that says what the plugin does and does not do), the
`@signalk/server-api` patterns that actually work (serve data via a resource provider, not an
admin-gated router; deltas; vessel position), the **ESM** scaffold (supported since server
2.14; default-export the plugin factory), defining the config schema once in **TypeBox**
(one definition is both the admin-UI form and the TS type — and use the unscoped `typebox` 1.x
for new ESM plugins: the scoped `@sinclair/typebox` 0.34 is a CJS constraint on the server, not
a recommendation, and both emit the same JSON Schema),
webapp view state in a **Zustand** store so it survives navigation, **typechecking the Vite
build** (Vite transpiles without typechecking, so a strict `tsconfig` catches nothing at build
time — `vite-plugin-checker` closes the gap; the server's own admin UI had 40 errors hidden
this way), the **app icon that
404s** (`signalk.appIcon` and the webapp both read it from the served build output, and a Vite
`root` moves the default `publicDir` to a directory that does not exist), the **no-install-scripts rule** (app-store installs pass `--ignore-scripts`, npm 12 gates
dependency scripts, and a plugin can't whitelist itself — containerize heavy parts via the
signalk-container manager instead), **where to store what** (server-owned config vs
`getDataDirPath()` vs the applicationData API — and never inside `node_modules`, where
updates erase it — plus a `CACHEDIR.TAG` on cache directories so backups skip them),
**plugin-to-plugin coordination** through the server's PropertyValues (emit on changes only:
the history is never trimmed and the cap is server-wide), **metadata for the paths a plugin
publishes** (units, display category, and whether silence means lost or unchanged, set with
`setDefaultMetadata` so data-timeout enforcement doesn't blank them), **heavy or synchronous
work in a worker thread** so it doesn't stall the event loop every plugin shares, **bounded
memory** so one plugin can't get the whole server OOM-killed (limits on caches, queues and
requests, each worker's memory watched, shared buffers an idle worker keeps alive), **routes for readonly and readwrite
users**, not just admins, with a webapp that greys out what the user can't do, **plugins that work on
install** (enabled-by-default, schema defaults merged in `start()`) with **touch-first** webapps
and config forms, npm
**OIDC trusted publishing** (including the new-package first-publish chicken-and-egg), and the Docker `node_modules` / `EBUSY` install gotcha.

### `signalk-container-helper`
Building a SignalK plugin that reaches a service in a Docker/Podman container through the
[signalk-container](https://github.com/dirkwa/signalk-container) manager, using the
[`signalk-container-helper`](https://github.com/hoeken/signalk-container-helper) library. Packages the
container lifecycle (wait for the manager, validate the tag, self-heal a drifted image, `ensureRunning`,
wait for HTTP readiness, cancellable serialized operations, wire update routes, stop cleanly), the three
shapes — `ManagedContainer`, `AdoptedContainer`, and the managed-vs-self-hosted `resolveEndpoint` switch
— host path/device resolution, and the shared React config-panel components. With the gotchas that cost
the most time: the ESM Module-Federation remote, never throwing out of `start()`, `signalkDataMount`
being the *manager's* data dir rather than yours, `managed: undefined` meaning managed, and "offline is
a state not an error".

### `signalk-registry`
Check a SignalK plugin's expected [registry](https://signalk.org/signalk-plugin-registry/) score
before publishing — evaluates screenshots, changelog, audit, and version-collision risk (the
locally-checkable criteria) and outputs a score card with what each gap costs. After shipping a
fix, **trigger an on-demand re-score** with the registry's `[rescore]` issue template (bot
scans, comments the new score, closes the issue in minutes — `/rescore <npm-name>` re-runs it)
instead of waiting for the nightly.

### `npm-oidc-publish`
Publishing **any** npm package from GitHub Actions via **OIDC trusted publishing** — no
`NPM_TOKEN`, no OTP in CI. The release-triggered workflow, the new-package first-publish
chicken-and-egg (CLI+OTP once, then configure the trusted publisher), and the
registry-propagation 404 gotcha.

### `oss-branch-protection`
Applying one **branch-protection template** across every public repo in a GitHub org — one
idempotent script. **Admin-exempt** so a solo maintainer keeps direct-commit / force-push,
while contributors get CI-gated merges, blocked force-push/deletion, and required conversation
resolution. Derives each repo's required CI check from real check-runs (preferring a stable
aggregate gate) so a wrong context name can't silently wedge PRs.

### `debug-mcp-agent`
Debugging an MCP / tool-backed AI agent by **probing ground truth before trusting its
self-report**: 404-vs-error, which-model-is-driving, server-down vs missing-data,
auth-vs-absence.

### `record-web-gif`
Recording a running web app — a local dev server or a live URL — to a clean GIF for a README,
PR, or demo. Drives **system Chrome via `puppeteer-core`** (no chromium download), captures
frames over CDP, and assembles with **ffmpeg** (2-pass palette). Handles the headless
**WebGL/canvas blank-frame** gotcha (MapLibre, three.js, charts) and the headful-for-smoothness
tradeoff.

### `signalk-e2e`
Browser-level end-to-end testing **before opening the PR** — two co-installed skills that share
one core rule: gate the change on a green Playwright run and attach it as PR evidence.
- **`webapp-e2e`** — the general case. Any web app change: a dev server, a live URL, or an
  isolated component like a plugin config panel. Playwright with the repo's bundled chromium (not
  a system/MCP browser), role/label locators + auto-waiting assertions, mounting a
  Module-Federation remote for test, and the headless blank-canvas gotcha. (Distinct from
  `record-web-gif`, which *records* a demo rather than *verifies*.)
- **`signalk-server-e2e`** — the SignalK-specific harness layered on top: spin up a local server
  on a scratch config, feed live data over the WebSocket delta stream, and the verified
  Freeboard-SK chart recipe. Defers the shared browser mechanics to `webapp-e2e`.

### `coderabbit-cli`
Driving the **[CodeRabbit](https://coderabbit.ai) CLI** (`cr`) as the review gate before opening
a PR — the **three mechanics that decide whether a rate-limited run counts**, which the official
docs don't carry: **commit first** and scope with `--committed` (a dirty-tree review judges the
wrong diff and can "pass" without seeing your work), **pin the base** with
`--base-commit $(git merge-base origin/main HEAD)` (`--base` resolves against the *local*
branch — a stale local main floods you with false positives), and **save the output before it's
lost** (`tee` to a slash-sanitized path outside the tree; stderr kept out of `--agent`'s
structured stream; `cr review findings` re-reads the last run for free). Plus the `--plain`
removal trap, verified: 0.7.x errors on it while older docs still show it. Requires a CodeRabbit
account; the diff is **uploaded to CodeRabbit's cloud**. The full flag reference is deliberately
deferred to CodeRabbit's own CLI docs.

### `signalk-apis`
Working with the [SignalK](https://signalk.org) server APIs as **consumer** (webapp, external
app) or **provider** (server plugin) — starting from the misconception the docs never quite
kill: **v2 is not the successor of v1**. v1 is the data-model API (full tree REST, WebSocket
delta stream, PUT actuation); v2 is purpose-built domain APIs (course, resources,
notifications, history, autopilot) that the server mounts and provider plugins implement.
Carries the verified specifics: the discovery document advertises v1 only, a v2 404 can mean
"no provider" rather than "no API" (the resources 404→200 flip), the history 501, the v1 PUT
request envelope, `_default`/`_providers`/`_config` conventions, and why consumer data must
never live behind admin-gated `/plugins/<id>/*` routes. Verified against signalk-server 2.30.0.

### `git-worktrees`
Running **parallel sessions on one repo** — several agent/dev sessions, a background review or
build that must not be disturbed, a quick PR checkout — with `git worktree`: one directory per
branch (own `node_modules`, own build output) over a shared object store, and git itself
refuses to check the same branch out twice, turning session collisions into loud errors. Carries
the verified mechanics: nothing gitignored comes along (install per worktree — that's the
point), `rm -rf` leaves a stale `prunable` registration (`git worktree remove`/`prune`), and
worktrees never go in `/tmp` — it's tmpfs, so a `node_modules` there eats RAM and dies on
reboot.

### `clipboard-fallback`
Copy-to-clipboard that survives **plain-HTTP origins**. `navigator.clipboard` exists only in
secure contexts — so it works on `localhost` in dev and is **`undefined`** on
`http://<lan-ip>`, which is how boat servers and embedded UIs are actually reached (verified:
same server, same browser, one origin secure, the other not). The recipe: gate on
`window.isSecureContext && navigator.clipboard`, fall back to the offscreen-textarea
`document.execCommand('copy')` path — deprecated, but the only copy that works without TLS,
so don't let a linter delete it. Plus: test via the LAN IP (localhost proves nothing), and
paste has no insecure-context fallback at all.

### `repo-scaffold`
The repo scaffolding that has **already paid for itself** across maintained repos: agent
conventions in `AGENTS.md` imported by `CLAUDE.md` via the **`@`-syntax** (a plain "See
AGENTS.md" link does *not* load — observed live), `.gitattributes` `* text=auto eol=lf`
(kills the Windows-CI ``Delete `␍` `` wall), a `format`/`ci-lint` script pair with the
**read-only check in CI**, a weekly **Trivy** scan for container repos that scans the
**published image**, not a fresh build (`ignore-unfixed`, SARIF → Security tab, and no
severity filter, which the action ignores for SARIF anyway), with an `apt-get upgrade` at
build kept out of the layer cache so a release fixes what the scan finds, **tag-triggered
publishing** (npm via OIDC trusted publishing; GHCR with a narrowed tag glob treated as a
coarse filter plus the mandatory in-job semver check it cannot replace, prerelease-safe
`:latest`, and a `needs:`-gated Release), the **verified release-please adoption path** (the
standing Release PR; the GITHUB_TOKEN token-cascade fix via a dispatched publish at the tag
ref; the default-off Actions-may-create-PRs setting; concurrency), **`changelog-type: github`
for `by @author` contributor credit** (and why `include-commit-authors` is a no-op), dropping
`CHANGELOG.md` with `skip-changelog`, the **releasable-commit gate** that stops a docs or ci
merge proposing a release (and the Dependabot prefixes it relies on), **betas** from the same
release PR and why not on 0.x, and **generated release notes** categorized by PR label — no
hand-written changelog — and a **code-explains-itself** rule in `AGENTS.md`, with CodeRabbit's
docstring coverage check and docstring generation turned off.

### `signalk-wasm`
WebAssembly in [SignalK](https://signalk.org) — two co-installed skills, starting from the
decision the docs don't spell out: a **sandboxed WASM plugin** and a **WASM library inside a
Node plugin** are different tools.
- **`signalk-wasm-plugin`** — writing a `wasmManifest` plugin in Rust (`wasm32-wasip1`) or
  AssemblyScript: the buffer ABI and required exports (`allocate`/`deallocate`, 8 KB metadata
  buffers), config save = stop+start on the same instance, which `wasmCapabilities` are
  actually enforced (missing ones fail silently with 0/-1), deltas, providers, UDP/TCP
  sockets, and the "can it serve a web app?" answer: endpoints are **admin-only** under
  security, capped at **64 KB** for Rust and synchronous, so a display UI ships as a `signalk-webapp`
  static mount at `/<packageName>/` instead. Carries the bugs reproduced on a live server —
  scoped package names lose status and config, WASI file writes fail for plugins enabled at
  boot, `sk_get_self_path` always empty — plus a live-tested Rust starter and the full
  host-import reference.
- **`signalk-wasm-library`** — shipping a `wasm-pack` module inside an ordinary TypeScript
  plugin (the `@canboat/wasm` pattern): prebuilt in the tarball, so it survives
  `--ignore-scripts` where native addons don't. The traps: wasm-pack's `pkg/.gitignore`
  silently drops the `.wasm` from `npm pack`, newer rustc output that wasm-pack's `wasm-opt`
  rejects, bundling the glue, and freeing wasm-bindgen objects.

## Skill format policy

Skills in this marketplace follow the cross-vendor
[Agent Skills](https://code.claude.com/docs/en/skills) `SKILL.md` standard: frontmatter is
**`name` and `description` only** — no vendor-specific fields in skill bodies, no
runtime-specific tool ids in prose (write "dispatch a subagent", not a tool name). The
`.claude-plugin/` marketplace/plugin wrappers are Claude Code packaging, not the source of
truth; the same `SKILL.md` files load in Codex, Copilot CLI, and Gemini CLI unchanged.

## License

MIT
