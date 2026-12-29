---
name: signalk-plugin
description: Use when authoring and publishing a SignalK server plugin to npm — what to check before writing one (an existing plugin to improve, plugin vs server, v2 APIs for operations, an RFC for a new shared path, a README that says what it does and does not do), the @signalk/server-api patterns that actually work (resource provider vs router, deltas, vessel position), the ESM package scaffold, TypeBox config schemas (which package, and why), webapp state that survives navigation, typechecking a Vite build (Vite only transpiles, so type errors accumulate invisibly), the app icon that 404s because a Vite root disables the default publicDir, the no-install-scripts rule (app-store installs pass --ignore-scripts and npm 12 gates dependency scripts — containerize heavy parts instead), plugin-to-plugin coordination through PropertyValues, metadata for the paths a plugin publishes (units, description, display category, event vs periodic and timeout, so data-timeout enforcement doesn't blank them), moving heavy or synchronous work to a worker thread so it doesn't stall the server's event loop, bounded memory so one plugin can't get the whole server OOM-killed, opening routes to readonly and readwrite users instead of admins only (router.access, a webapp that greys out what the user can't do), plugins that run on install with working defaults (enabled-by-default, merging schema defaults the server doesn't apply), touch-first webapps and config forms, and npm OIDC trusted publishing (including the new-package first-publish chicken-and-egg).
---

# Author & publish a SignalK plugin

Hard-won notes for building a [SignalK](https://signalk.org) Node-server plugin and shipping
it to npm. Mirror a clean reference: [`openwatersio/signalk-tides`](https://github.com/openwatersio/signalk-tides)
(TypeScript) is the best one to read for the `@signalk/server-api` calls.

## Before you write code: find the right place

Writing a plugin is cheap now; reviewing, maintaining and choosing between near-duplicates is
not. Answer these before scaffolding, and stop to ask the person you work for when an answer is
not clear from the docs. The longer version, with Signal K's strategy, the settled
specification decisions and the open RFCs, is the community draft
[htool/signalk-ai-approach](https://github.com/htool/signalk-ai-approach) (verified December
2026); read it before a change to the server or to a shared path.

- **Does it exist already?** Search the App Store, the
  [plugin registry](https://signalk.org/signalk-plugin-registry/) and GitHub. If a plugin does
  most of the job, improve it (an issue or PR there) instead of publishing a second one. A new
  plugin needs a reason the existing one cannot be extended.
- **Plugin or server?** New functionality starts as a plugin. The server core is connections,
  the data model (sources, priorities, metadata, staleness), the APIs, plugin and webapp
  management, and security. A change there starts as an issue on
  [signalk-server](https://github.com/SignalK/signalk-server), not as a surprise PR.
- **Use the shared vocabulary.** Write the specification's paths in SI units, with metadata
  (section 12). For an operation a v2 API covers (course, resources, autopilot, notifications,
  weather, history, radar), call the API or register as its provider; do not write its paths
  yourself, or two plugins end up disagreeing about the course.
- **A new shared path or API is an RFC.** If other plugins or apps will read it, propose it as
  an issue on the [specification](https://github.com/SignalK/specification) (data model) or on
  signalk-server (server API) before shipping it. A path only your plugin reads can stay
  private.
- **Missing data is `null`.** Publish `null` when a value is lost, never a last known value as
  if it were fresh.
- **The README says what it does and what it does not.** Both, in plain words a boater
  understands, kept in step with the code. Widening the scope later is a decision to make out
  loud, after checking which other plugins already cover that ground.
- **Ask for the access you need and no more.** Nothing leaves the boat unless the boater turns
  it on.
- **Say whether you will maintain it.** If not, make it easy to take over, and deprecate it
  rather than leave it to rot.

## 1. Scaffold

Public repo, npm package, MIT, **zero runtime deps where possible**. Files: `index.js` (or
TS `src/` built with `tsc`), `package.json`, `LICENSE`, `README.md`, `.gitignore`
(`node_modules`, `*.tgz`), tests (`index.test.js` via `node:test`, or `test/` via `vitest`),
`.github/workflows/{test.yml,publish.yml}`. A workflow on `pull_request_target` (a labeler, a
stale bot) may only read PR metadata and edit labels or comments, never check out or run the
PR's code. In a public repo GitHub runs it only where a policy allows it, so in the SignalK org
ask the maintainers before adding one (see the `repo-scaffold` skill, section 6).

`package.json` essentials — a missing `files` ships *nothing* because `.gitignore` excludes the build:
```json
{
  "name": "signalk-<name>",
  "type": "module",
  "files": ["index.js"],
  "keywords": ["signalk-node-server-plugin", "signalk-category-utility"],
  "engines": { "node": ">=24" },
  "license": "MIT"
}
```
`engines` states the Node versions you test on: test on Node 24 and 26 and declare `>=24` (the
plugin-CI setup is in the `signalk-registry` skill, Check 4).
For a scoped package add `"publishConfig": { "access": "public" }`. For TypeScript use
`"files": ["dist"]`, point `"main": "dist/index.js"` (and `"types": "dist/index.d.ts"`) at the
build output — without `main` the server resolves a nonexistent root `index.js` — and add
`"prepare": "npm run build"` so `npm publish` builds first. The
`signalk-node-server-plugin` keyword is what surfaces it in the SignalK app store.

## 2. Write new plugins as ESM

Prefer `"type": "module"` over CJS for anything new. The server has loaded ESM plugins since
**v2.14.0** (June 2025): it `require()`s the plugin directory first — Node ≥ 20.19 / ≥ 22.12
loads ESM through `require` by default — and falls back to dynamic `import()` resolved via
`esm-resolve` (plain `import()` can't take a directory path), so ESM plugins load even on Nodes
where `require(esm)` isn't available. (Server 2.30.0 itself requires Node ≥ 22; v2.14.0
required ≥ 20.) The `require` path unwraps `mod.default ?? mod`; the `import()` fallback
returns `module.default` *directly* — anything without one loads as `undefined` there. So the
entry point must **`export default function (app) { ... }`** returning the plugin object. The practical reason
to switch: new majors of common dependencies ship ESM-only, and a CJS plugin can only reach
those through awkward dynamic `import()` — an ESM plugin just imports them. For TypeScript,
`"module": "nodenext"` with a default export compiles to the same shape — remember nodenext
makes relative imports require explicit `.js` extensions (`./helpers.js`, even in `.ts` files).

## 3. The @signalk/server-api patterns that actually work

- **Serve plugin data via `app.registerResourceProvider({ type, methods: { listResources, getResource, setResource, deleteResource } })`** — it's served at `/signalk/v2/api/resources/<type>` and is **anonymously readable** under the server's `allow_readonly`. Use it for data other apps consume. `registerWithRouter` routes under `/plugins/<id>/*` are **admin-only unless you open them** with `router.access()` (server 2.31.0+, section 14), and a plugin that registers them all directly locks every non-admin out of its own webapp. This is the single biggest gotcha.
- Publish a value: `app.handleMessage(plugin.id, { updates: [{ values: [{ path: '<path>' as Path, value }] }] })`. For a path outside the spec, also set its metadata (section 12).
- Read the vessel position: `app.getSelfPath('navigation.position.value') as Position | undefined` (note the `.value` suffix).
- Do periodic work in `setInterval`, and wrap each cycle — and each independent step inside it — in `try/catch` → `app.error(...)`, so one failing fetch can't blank everything else or kill the loop.
- **Avoid an `express` runtime dependency**: register routes on the `IRouter` the server hands you via `registerWithRouter`, or use the resource API; keep `@types/express` dev-only via `import type` (erased at build).

### Define the config schema once, in TypeBox

`@signalk/server-api` exports SignalK domain schemas at `@signalk/server-api/typebox` (course,
notifications, resources, weather, …). TypeBox types *are* JSON Schema objects at runtime, so
one definition is both the admin-UI config form and the TypeScript type — pick your TypeBox
package first (see below; for a new ESM plugin it's the unscoped `typebox`):

```ts
import { Type, type Static } from 'typebox'

const ConfigSchema = Type.Object({
  stationName: Type.String({ title: 'Station name', default: 'my-station' }),
  intervalSeconds: Type.Number({ title: 'Poll interval (s)', default: 60, minimum: 5 }),
  alerts: Type.Optional(Type.Boolean({ title: 'Enable alerts' }))
})
type Config = Static<typeof ConfigSchema> // the type of start(config)

// in the plugin object:  schema: () => ConfigSchema
```

**Which TypeBox: use unscoped `typebox` 1.x for a new ESM plugin.** There are two packages,
and the difference is a module-format constraint on the *server*, not a recommendation for you:

- **`typebox` (unscoped, 1.x)** — the current line and the future. It is **exports-only ESM**
  with no `main`, which is what keeps the still-CJS server and its `node10`-style TypeScript
  resolution off it.
- **`@sinclair/typebox` (scoped, 0.34.x)** — what `@signalk/server-api` depends on, because the
  server is still CJS. It will migrate to 1.x once the legacy JS is refactored to strict TS.

**They emit the same JSON Schema**, so the admin UI cannot tell them apart — verified by
building the same `Type.Object` under both and comparing: identical keys and values, differing
only in key insertion order, which no JSON Schema consumer cares about. Since the schema
crosses the plugin/server boundary as plain JSON, not as a TypeBox object, the server's own
version does not constrain yours. Write new ESM plugins against 1.x and you are already on the
line the server is heading for.

What you must not do is import `Type`/`Static` from **both** packages in one file: the two
APIs are separate, and a `Static<>` taken from one line over a schema built by the other is
where it breaks. Nesting server-api's exported domain schemas as plain **values** inside a
1.x `Type.Object` is fine and emits the same JSON Schema — verified by building the same
object with a 0.34 schema nested under both lines.

Declare your TypeBox package in the plugin's **own `dependencies`** — don't rely on the
server's copy being hoisted into reach. (If you still ship a CJS plugin, stay on scoped
0.34.x — not because 1.x fails at runtime, since Node ≥ 22.12 will `require()` an ESM package,
but because 1.x is exports-only with no `main`, so a TypeScript project on
`moduleResolution: node10`/`node` cannot resolve it.) The admin UI renders `title`/`description`/`default` as-is.
One further gotcha: every property not wrapped in `Type.Optional(...)` lands in the schema's
`required` list, so wrap truly optional fields.

## 4. Plugin webapp state: a store, not `useState`

If the plugin ships a webapp or an embedded config panel, keep view state that must survive
navigation — active tab, filter, sort order, selection — in a small store rather than component
`useState`. Components unmount on route round-trips (open a detail view, navigate back) and
`useState` silently resets to defaults, which users read as "my selection got lost"; store
state survives the remount. Use **Zustand** — it's what the server's own admin UI uses (v5),
so you add no new concept to the stack — and this exact bug class has shipped in the admin UI
itself, so treat it as the default trap, not an edge case.

## 5. Vite transpiles — it does not typecheck

A Vite build strips types and emits; it never runs the typechecker. So a webapp or config
panel written in TypeScript can build green for months while type errors pile up invisibly,
and `strict` in `tsconfig.json` buys you nothing at build time — only your editor sees those
errors, and only for files you happen to open.

This is not theoretical: the SignalK server's own admin UI had accumulated **40 type errors**
under an otherwise strict config before anyone ran `tsc --noEmit` against it. Three were real
user-visible defects, not annotation noise — a `<Col xs="0">` emitting a nonexistent `col-0`
class, a `size={5}` on a react-bootstrap `Form.Control` that silently did nothing (`htmlSize`
is the prop that sets input width), and a test asserting a payload shape the store never
produced, because the store redeclared the type inline instead of importing the shared one.

Add [`vite-plugin-checker`](https://github.com/fi3ework/vite-plugin-checker) so the build
typechecks and fails on any new error:

```ts
// vite.config.ts
import { fileURLToPath } from 'node:url'
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import checker from 'vite-plugin-checker'

// `__dirname` does not exist in an ESM config, and the whole point here is
// an absolute path that does not depend on the cwd the build runs from.
const here = fileURLToPath(new URL('.', import.meta.url))

export default defineConfig({
  plugins: [
    react(),
    // Pin the project explicitly -- `typescript: true` is a silently
    // vacuous gate on most scaffolds. See below.
    checker({ typescript: { root: here, buildMode: true } })
  ]
})
```

```json
"devDependencies": { "vite-plugin-checker": "^0.14.5", "typescript": "^5.9.3" }
```

Notes that matter in practice:

- **`typescript: true` is not enough — pin the project.** The bare form is what makes this a
  placebo instead of a gate, in two ways.

  *Dev and build resolve different tsconfigs.* Dev mode resolves from the **Vite root**, but
  build mode spawns a bare `tsc --noEmit` from **`process.cwd()`** (`buildBin` returns
  `['tsc', ['--noEmit']]` with no `-p`, and the spawn uses `cwd: process.cwd()`). For the
  plugin shape this skill teaches — server TS in `src/`, webapp in a subdirectory — `npm run
  build` at the package root runs the webapp's check against the **plugin's** tsconfig. The
  webapp's errors are never looked at. signalk-server escapes this only because its
  `vite build` is invoked from `packages/server-admin-ui/`, where cwd and the Vite root
  coincide.

  *A solution-style tsconfig checks nothing.* `npm create vite@latest -- --template react-ts`
  generates a root `tsconfig.json` of `{ "files": [], "references": [...] }`. Bare
  `tsc --noEmit` against that typechecks **zero files and exits 0** — TypeScript suppresses
  TS18003 for solution configs. Verified with typescript 5.9.3 and a real error in `src/`:
  `tsc --noEmit` exits 0, `tsc -b` reports TS2322 and exits 1.

  Passing an object fixes both: `root` pins the project for build mode
  (`buildBin` then emits `-p <root>/<tsconfigPath>`), and `buildMode: true` runs `tsc -b`,
  which follows project references. An explicit `tsconfigPath` works in place of
  `buildMode` when the config is flat.
- **Dev and build both report, once pinned.** `enableBuild`, `overlay` and `terminal` all
  default to `true`, so `vite build` fails on a type error and `vite dev` shows it as an
  overlay plus terminal output.
- **Budget the build time.** Typechecking is not free: the admin UI build went from about
  30s to about 38s. That is the whole cost, and it is worth it.
- **Fix the backlog before you add the gate**, not after — otherwise the first build after
  wiring it up fails on errors that predate you. Clear it with the same project-aware command
  the gate will run — `tsc -b <tsconfig>` where there are project references, `tsc --noEmit -p
  <tsconfig>` for a flat one — get to zero, then add the plugin in the same change so it can
  never regress. A bare `tsc --noEmit` here would under-report for the reasons above and leave
  you thinking the backlog was already clear.
- **Verify the gate actually bites.** Introduce a deliberate type error and confirm the build
  exits non-zero. A checker that is silently misconfigured looks exactly like a clean codebase
  — and per the two traps above, the misconfigured spelling is the one most readers reach for
  first, so this step is the whole difference between a gate and a placebo.

`vitest` does not close this gap by default either — it runs tests through the same
transpile-only pipeline, so a test file can reference a type that does not exist and still
pass. It has a `--typecheck` mode (`typecheck.enabled`), off by default, but that checks test
files on a test run; it is not a substitute for the build-time gate.

*The two `typescript: true` traps were verified against vite-plugin-checker 0.14.5's
`buildBin` and spawn (`cwd: process.cwd()`), and the solution-config exit-0 reproduced with
typescript 5.9.3. Verified against vite 8 / vite-plugin-checker 0.14.5, September 2026 — SignalK/signalk-server
[#3068](https://github.com/SignalK/signalk-server/pull/3068).*

## 6. The app icon: one file, two consumers

`signalk.appIcon` in `package.json` is resolved against the plugin's **served root**, and the
server picks that root by looking for a `public/` directory: `getInstalledServedRoot` in
`src/appstore/local-assets.ts` returns `<pkg>/public` when that directory exists and falls
back to `<pkg>` when it does not. So the moment a plugin ships a webapp, `appIcon:
"./icon.svg"` means `public/icon.svg` — the same place the webapp's own
`<link rel="icon">` fetches from. One file, one location, two consumers.

An icon at the package root is **not** what the server reads once `public/` exists, and it is
not what the webapp asks for. Something has to put it in the build output.

The trap is that **a Vite `root` kills the default `publicDir`**. Vite resolves `publicDir`
relative to `root`, so the moment the config says `root: 'web'` the default becomes
`web/public` — a directory that usually does not exist. Static assets are then silently copied
from nowhere, and `<link rel="icon" href="/<plugin-id>/icon.svg">` **404s on every page load**
in a real server. Everything functional still works, which is why this survives: the app's JS
and CSS serve 200 and only the icon is missing.

Point `publicDir` at a directory that holds the icon, and keep **one** file there:

```ts
// vite.config.ts
export default defineConfig({
  root: 'web',
  base: '/<plugin-id>/',
  // Copies the icon next to index.html, where both the server's appIcon
  // lookup and the webapp's <link rel="icon"> read it.
  publicDir: '../static',
  build: { outDir: '../public', emptyOutDir: false }
})
```

`outDir` matters as much as `publicDir` here: both are resolved against `root`, so without it
the build lands in `web/dist` and `public/` — the directory `files` ships and the server
mounts — is never written. `emptyOutDir: false` is what lets `public/` also hold things the
build does not generate; the cost is that a renamed or deleted asset lingers there until you
remove it, so set it to `true` if the directory is purely build output.

**Make `static/icon.svg` the real file, not a symlink to a root `icon.svg`.** A symlink
looks like the tidy way to keep one copy, and it builds fine on Linux and macOS, but git on
Windows (where `core.symlinks` is false by default) checks a symlink out as a plain text file
holding its target. Vite then copies that 11-byte file into `public/`, and a release packed from
that checkout ships an "icon" whose content is `../icon.svg`: the App Store card and the
favicon both come up empty, with every other asset serving 200. That is exactly how
signalk-universal-installer-rpi-mgmt 0.1.0 shipped, from a manual first publish on a Windows
machine. With the only copy in `static/`, there is nothing a checkout can turn into a link,
and `files` needs no root `icon.svg`, but it must list `public` (for example `["dist", "public", …]`), because `public/icon.svg` is the one the server and the browser read. A unit test that `lstat`s `static/icon.svg`, asserts it is a regular file, and checks that its content contains `<svg` (an XML declaration may come first) keeps it that way.

Check what you ship with `tar -tvzf <tgz> | grep icon`: `public/icon.svg` must be a regular
file (`-`) with the SVG's real size, not a few bytes.

Then install the tarball into a running server and fetch the icon path itself. A plugin that
has never been installed from its tarball has never had this path exercised: everything
functional serves 200, so nothing else tells you.

## 7. Publish to npm

Ship via **OIDC trusted publishing** so each GitHub release auto-publishes with no token/OTP.
The full flow — the release-triggered `publish.yml`, the new-package first-publish
chicken-and-egg (CLI+OTP once, then configure the trusted publisher), and the
registry-propagation 404 gotcha — is in the **`npm-oidc-publish`** skill in this marketplace.
SignalK-specific bits: the `signalk-node-server-plugin` keyword is what surfaces the package
in the app store, and ship `index.js`/`dist` via `"files"`.

## 8. Install on a SignalK server

Install from the admin UI **Appstore** (search your plugin), or `npm install signalk-<name>`
in the server's data dir (`~/.signalk`), then restart. Config persists under
`~/.signalk/plugin-config-data/`. If the server runs in Docker and you develop locally,
**never bind-mount a plugin inside `node_modules`** — the app store reifies that tree with npm
and can't rename a mount point (`EBUSY`), which breaks *every* plugin install/update. Mount
outside `node_modules` and link it with a `file:` dep, or just `npm install` it as a tracked
dependency (anything extraneous gets pruned on the next reify).

## 9. Install scripts never run — design for it

- **The app store installs plugins with `npm --save --ignore-scripts install`** (read from the
  released server's install path). Your plugin's `install`/`postinstall` — and those of every
  dependency — are skipped on every app-store install. (`"prepare": "npm run build"` from the
  scaffold is unaffected: it runs on *your* machine at publish, not on the user's at install.)
- **npm 12 extends the same to manual installs**: `latest` since July 2026, it skips dependency
  lifecycle scripts by default with only a `npm warn install-scripts` hint — and a plugin
  *cannot whitelist itself*, because `allowScripts` is honored only in the install **root**'s
  package.json, never in a dependency's own.
- **The failure mode is silent.** The install "succeeds"; the missing build artifact surfaces
  only at runtime ("Failed to load native canSocket module" — the `node-gyp rebuild`-in-postinstall
  class of breakage that hit every server image when npm moved 11→12).
- So: **no load-bearing install scripts anywhere in your dependency tree.** Prefer pure JS;
  where native is unavoidable, use N-API prebuilds resolved at `require` time (the serialport
  pattern — it kept working throughout). CI check that costs nothing: install your plugin with
  `npm install --ignore-scripts` and run the tests against that tree.
- **Need more than a script-free npm package can deliver** — a native toolchain, real compute,
  an external service? Don't fight the constraint: ship that part as a **container** your
  plugin manages through the [signalk-container](https://github.com/dirkwa/signalk-container)
  manager (the [`signalk-container-helper`](https://github.com/hoeken/signalk-container-helper)
  library packages the container lifecycle), and keep the npm plugin itself thin.

## 10. Where to store what

Four distinct places, and picking the wrong one is a delayed-loss bug:

- **Never inside the plugin's install directory** (`__dirname`, anywhere under
  `node_modules`). The app store reinstalls/reifies that tree on every update — files written
  there silently vanish. This is the classic "worked for months, gone after an update" report.
- **Plugin configuration → let the server own it.** What the user sets in the config form
  arrives as `start(config)`; the server persists it at
  `<configdir>/plugin-config-data/<pluginid>.json`. Update it programmatically via
  `app.savePluginOptions(...)` — never write that file yourself.
- **Plugin runtime data → `app.getDataDirPath()`**, which is the per-plugin directory
  `<configdir>/plugin-config-data/<pluginid>/`. It survives plugin updates and travels with
  the server's config dir (and its backups). This is where caches, downloaded files, and
  databases belong — the bundled resources-provider keeps its waypoints/routes there.
- **Caches → their own subdirectory of the data dir, tagged with a `CACHEDIR.TAG`.** Backups
  copy `getDataDirPath()` along with everything else. A cache the plugin rewrites every few hours
  adds a new copy to every scheduled snapshot. On one boat, a weather router's 4.8 GB of
  caches, almost all rewritten daily, grew the backup repository to 43 GB and filled the cloud
  quota. Put regenerable data (downloads, decoded runs, tiles) in its own subdirectory, and write
  a [cache directory tag](https://bford.info/cachedir/) into it: a file named `CACHEDIR.TAG`
  whose content starts with exactly `Signature: 8a477f597d28d172789f06886806bc55`. Kopia
  (which signalk-backup uses) skips a tagged directory's contents by default. restic, Borg and
  GNU tar skip them with `--exclude-caches`. Getting it right:
  - Write the tag in `start()`, before the first download, so a backup taken meanwhile is
    already clean.
  - Check the file starts with the signature, not just that it exists: tools ignore a tag
    without it.
  - Make your pruners delete only entries named like your own runs, never everything in the
    directory, or the tag goes too.
  - Leave settings, user data and anything that can't be downloaded again offshore (a
    coastline, downloaded charts) untagged, so a restore brings them back.

  *Verified against kopia 0.23.1, October 2026: a tagged directory is stored empty.*
- **Webapp and per-user settings → the applicationData REST API**:
  `/signalk/v1/applicationData/{user|global}/<appid>/<version>`, persisted by the server under
  `<configdir>/applicationData/{users/<name>|global}/<appid>/<version>.json`. `user` scope is
  per logged-in user; the `<version>` segment gives settings-per-app-version for free.
  Gotcha: **with security disabled the whole interface answers 405 "security is not
  enabled"** — a webapp using it must handle that response on open-security servers.
- **Boat data isn't a file at all** — publish it into the data model (`handleMessage`) or
  behind a provider registration, so every consumer sees it through the normal APIs.

## 11. Plugins that coordinate: PropertyValues

When one plugin has to tell another something — "I evaluate collision alarms for radar
targets, stand your own down", or "here is a parser for my custom sentence" — use the
server's **PropertyValues**: `app.emitPropertyValue(name, value)` and
`app.onPropertyValues(name, cb)`. They are on every plugin's `app`, typed in
`@signalk/server-api`.

- **Not a property on `app`.** Each plugin gets its own shallow copy of `app`, so a field one
  plugin sets there is invisible to every other. A `globalThis` field is visible but gives the
  other side nothing to react to, and the server can't see it.
- **Not for data.** Measurements and state that change belong in deltas (`handleMessage`).
  PropertyValues are for configuration-type announcements.
- **The whole history is kept, and the cap is server-wide.** Every emit is appended and never
  trimmed. The server allows 1000 values across *all* names together (each name's initial
  `undefined` counts, added on the first emit *or subscribe* to that name, so subscribing uses
  the budget too; the check runs before the emit, so a first emit under a new name at 999
  still lands, at 1001), and then `emitPropertyValue` throws. So emit on changes only — never on
  a timer, per delta, or per request — or one chatty plugin breaks every other plugin's emits.
- **The callback gets the history, not a value.** `onPropertyValues` calls back at once with
  the full array, which always starts with `undefined` (so the first call may be just
  `[undefined]`), and again on every later emit. For a state one plugin owns (like the
  example below) the last element is the current value. For a name several plugins contribute
  to, like `nmea0183sentenceParser`, every element counts: walk the whole history, skipping
  the `undefined`. There is no plugin start order, so a value may already be there or arrive
  later — react on every call, don't read once in `start()`.
- **Nothing is withdrawn on stop.** A plugin that announces a state it alone owns in `start()`
  emits the opposite in `stop()`, and the listener calls the returned unsubscribe in its
  `stop()`. That withdrawal is best effort: at the cap the emit throws and listeners keep the
  old state, so they must cope with a stale announcement. A contribution to a name several
  plugins share — a parser under `nmea0183sentenceParser` — can't be taken back by a later
  value at all; it stays until the server restarts, unless the name defines its own retraction.
- **Any plugin can emit under any name.** Pick a name that names your plugin or feature, and
  check the shape of what you receive instead of casting. (`value` may also be a function — that
  is how `nmea0183sentenceParser` lets a plugin add parsers for custom sentences.)

```ts
// announcing plugin
const PROPERTY = 'collisionAlerts'
let announced = false
function announce(running: boolean): void {
  if (running === announced) return // history is never trimmed: emit changes only
  try {
    app.emitPropertyValue(PROPERTY, { evaluatesTargets: running })
    announced = running
  } catch (error) {
    // the server-wide cap is reached; a throw must not break start() or stop()
    app.error(`Could not announce ${PROPERTY}: ${String(error)}`)
  }
}
// start: announce(true)   stop: announce(false)

// listening plugin
let unsubscribe: (() => void) | undefined
let collisionAlertsRunning = false
// in start():
unsubscribe = app.onPropertyValues(PROPERTY, (history) => {
  const v = history[history.length - 1]?.value
  collisionAlertsRunning =
    typeof v === 'object' && v !== null &&
    (v as { evaluatesTargets?: unknown }).evaluatesTargets === true
})
// in stop():
unsubscribe?.()
unsubscribe = undefined
```

*History, the `[undefined]` first call, unsubscribe and the server-wide 1000-value cap
verified against `@signalk/server-api` 2.35.0, October 2026; the per-plugin `app` copy against
signalk-server 2.35.1 `src/interfaces/plugins.ts`.*

## 12. Metadata for the paths you publish

A path that is not in the Signal K specification arrives with no metadata: no unit, no
description, no idea whether silence means "lost" or "unchanged". Other apps can't build on
it, and once the server enforces data timeouts it may blank the value. Give every path you
publish outside the spec — and a spec path whose defaults are wrong for your data — its
metadata with `app.setDefaultMetadata(path, meta)` in `start()`:

- **`units`** (SI: `m`, `s`, `K`, `rad`, `m/s`, `ratio`, …) and **`description`**, so clients
  can convert and label the value and other plugin authors know what it is.
- **`displayUnits: { category }`** when the unit alone picks the wrong display category.
  Without a category the server picks one from the unit, and for `m` that is distance: tide
  heights then show in nautical miles in the nautical presets (a 0.5 m tide reads
  "0.0 nmi"). A water level belongs in `depth`.
- **How staleness should treat it.** From signalk-server 2.38.0 this covers ordinary periodic values, strings and booleans included (identity paths remain exempt), so an
  on/off state or a timestamp you send only on change is blanked to `null` once the timeout
  passes, unless you mark it:
  - `updateContract: 'event'` for a value you send only when it changes (a state, an on/off
    flag, a "last seen" timestamp, a setting, a computed result that stays put). Silence then
    means "unchanged", never stale.
  - `updateContract: 'periodic'` for a value you send on a schedule. That is the default, so
    you can usually leave it out — but the server treats some prefixes as event data
    (`navigation.anchor`, `navigation.course`, `navigation.home`, `design`,
    `communication`, …): a periodic value there is never timed out, even with a
    `timeout`, unless you say so.
  - a periodic path's **`timeout`**, in seconds: a few times your publish interval, or `0`
    to exempt it. Without one the spec's timeout applies, else the server's default (60 s up to
    2.38.0, 75 s on current master): a value published about that often can time out just
    before each update.
  - `timeout: 'auto'` lets the server learn the rate, but during its warm-up (up to 30 s,
    and at least two updates) it uses the server's default, and it never learns more than 300 s.
    For a value sent less often than once a minute, give a number instead.

```ts
import type { MetaValue } from '@signalk/server-api'

const PATH_META: Record<string, MetaValue> = {
  'environment.tide.timeToNextExtreme': {
    units: 's',
    description: 'Seconds until the next tide extreme (high or low water)',
    timeout: 180 // published every 60 s
  },
  // a spec path: unit and description come from the spec, the category does not
  'environment.tide.heightNow': {
    displayUnits: { category: 'depth' } as MetaValue['displayUnits']
  }
}

// in start(), not awaited: it writes a file, and nothing else depends on it
void (async () => {
  if (typeof app.setDefaultMetadata !== 'function') return // server < 2.30
  for (const [path, meta] of Object.entries(PATH_META)) {
    try {
      await app.setDefaultMetadata(path, meta)
    } catch (error) {
      app.error(`Could not set metadata for ${path}: ${String(error)}`)
    }
  }
})()
```

- **Not a `meta` entry in your deltas.** `handleMessage` with `updates: [{ meta: [...] }]`
  reaches clients, but the timeout enforcer never reads it: it looks only at stored metadata
  (what the user set in the Data Browser, and `setDefaultMetadata`) and at the spec's own
  timeouts. A meta delta is also gone after a restart until you send it again.
- **The user wins, per field.** `setDefaultMetadata` stores only fields the path does not
  have yet and never overwrites them, so a user's own `timeout` or display unit survives
  your plugin. The flip side: a value you change in a later release does not reach a server
  that already stored the old one.
- **A rejected category drops the whole call.** `displayUnits.category` is checked against
  the path's SI unit (from your `units`, the stored meta or the spec). On a mismatch nothing
  is stored — not the `description` or `timeout` in the same call either — and the reason
  goes only to the server's debug log. The method returns `false`, as it also does when every
  field already exists.
- **`MetaValue` types `displayUnits` as the server resolves it** (target unit, formulas,
  symbol). A suggestion needs only the category, hence the cast in the example.

*`setDefaultMetadata` (server 2.30.0+) and the timeout enforcer (2.31.0+, off unless the user
enables Enforce Data Timeouts, applied to `vessels.self` only) verified against
signalk-server 2.35.1 `src/interfaces/plugins.ts`, `src/staleness.ts` and
`src/unitpreferences/resolver.ts`, October 2026. Strings and booleans timed out from 2.38.0 and
the 75 s default checked against `src/staleness.ts` at 2.37.0, 2.38.0 and master, December
2026. The tide-height category from
[openwatersio/signalk-tides#179](https://github.com/openwatersio/signalk-tides/pull/179).*

## 13. Heavy work goes to a worker thread

The server runs every plugin in **one Node process on one event loop**. That same loop moves
every delta to every WebSocket client, answers REST calls and runs the other plugins. A
plugin that computes for 300 ms without yielding stalls all of that for 300 ms, and on a
Raspberry Pi the same job takes several times longer than on your laptop. Async I/O
(`fs.promises`, `fetch`, sockets) is not the problem, because it already runs off the loop.
**Synchronous work is the problem**, so move it to a
[`node:worker_threads`](https://nodejs.org/api/worker_threads.html) worker when:

- one call can take more than a few tens of milliseconds on a Pi, or it grows with the data:
  parsing or converting large files (GPX, charts, tiles), compression, image work, geometry
  over thousands of features, a batch backfill;
- you use a **synchronous database driver** such as `node:sqlite`. A query over a big table
  blocks for as long as it runs;
- the job builds large JavaScript objects while it runs. The worker has its own V8 heap, which
  you can cap.

A small per-delta calculation (a CPA for a few dozen targets, a unit conversion) stays on the
main thread. A worker costs its own V8 heap (about 15 MB of RSS idle, Node 22 on x64) and a
message round trip per job, so it only pays off for real work.

```ts
// src/index.ts (main thread)
import { Worker } from 'node:worker_threads'

let worker: Worker | undefined

start(config) {
  const w = new Worker(new URL('./worker.js', import.meta.url), {
    workerData: { dataDir: app.getDataDirPath(), config },   // plain data only
    resourceLimits: { maxOldGenerationSizeMb: 256 },         // caps the worker's JS heap only
  })
  worker = w
  w.on('message', (msg) => { /* results: publish them here with app.handleMessage */ })
  w.on('error', (err) => app.setPluginError(err.message))
  // terminate() exits with code 1 too, so only an exit that stop() didn't ask for is an error
  w.on('exit', (code) => { if (worker === w) app.setPluginError(`worker exited (${code})`) })
},
async stop() {
  const w = worker
  worker = undefined
  await w?.terminate()
},
```

```ts
// src/worker.ts
import { parentPort, workerData } from 'node:worker_threads'
parentPort!.on('message', (job) => {
  const result = heavyComputation(job, workerData.config)
  parentPort!.postMessage(result)
})
```

- **The worker has no `app`.** Functions, sockets and the server's objects do not cross the
  thread boundary, only data that structured clone can copy. Do all `app.*` calls on the main
  thread, including `handleMessage`, `setPluginStatus` and logging. Send log lines back as
  messages and pass them to `app.debug`.
- **Build the worker as its own file and publish it.** Add it as a second entry next to
  `index` (Vite `build.lib.entry: { index: …, worker: … }` with `formats: ['es']` and
  ``fileName: (_, name) => `${name}.js` ``, or emit both files with `tsc`). Vite builds a
  multi-entry library as both ES and CJS unless you set `formats`, and with that `fileName`
  both outputs get the same name. Resolve it with `new URL('./worker.js',
  import.meta.url)` relative to the built `index.js`, never relative to `process.cwd()`, which
  is the server's directory. Make sure `files` in `package.json` covers it. A worker that's
  missing from the tarball fails only at `start()`.
- **Transfer big results, don't copy them.** `postMessage` copies with structured clone,
  which for a large array of objects costs main-thread time again. Pack the result into typed
  arrays and pass their buffers in the transfer list (`postMessage(msg, [a.buffer, b.buffer])`),
  so it arrives without a copy. In [SignalK/tracks](https://github.com/SignalK/tracks), packing
  a 250 000-point read into `Float64Array` columns cut it from ~700 to ~380 ms and the main
  heap peak from +56 to +33 MB.
- **`resourceLimits` is not a memory sandbox.** `maxOldGenerationSizeMb` caps the worker's
  V8 old-generation heap, which ends the worker when a job builds too many objects.
  `ArrayBuffer`s, `Buffer`s and native memory (the SQLite page cache, image libraries) sit
  outside that heap and count against the whole server process. Bound how big a job and its
  result may get too (file size, row count, `LIMIT` on queries). Section 16 covers memory
  across the whole server.
- **Bound the queue.** If jobs arrive faster than the worker finishes them, messages pile up
  on the main heap. Cap the pending jobs (or their bytes), and drop or merge jobs past the cap
  instead of letting memory grow.
- **Tie the worker to the plugin lifecycle.** Create it in `start()`, `await terminate()` it in
  `stop()`. The server calls `stop()` and `start()` again on every config save, so a worker
  left running keeps a second copy (and a second open database) alive. Report `error` and an
  unexpected `exit` with `app.setPluginError`, or the plugin looks healthy while it does nothing.
- **Too heavy even for a worker** (a native toolchain, a GPU, a long-running service)? Use a
  container instead, see section 9.

## 14. Not just for admins: readonly and readwrite users

A boat's server usually has one admin and several other users: crew on `readwrite`, a guest
tablet or the anonymous read access the server offers (`allow_readonly`). Routes registered
directly on the plugin router are **admin-only**, so a plugin that does only that shows
everyone else an empty or broken webapp. Since server **2.31.0** `router.access(level)` opens
a single route to more users. Decide the level for each route:

| Level | Routes | Examples |
|---|---|---|
| `readonly` | everything that only reads, and is harmless to show | lists, status, job progress, data the webapp displays |
| `readwrite` | writes that add or change something and can't destroy anything | add an item, start a conversion, cancel a job, set a value |
| admin (no `access()`) | destructive or server-wide actions | delete, rename, move, enable/disable, restart |
| admin, even for a read | anything that reaches outside or leaks the host | a URL fetcher or proxy (otherwise anyone can make the boat fetch any URL), file-system paths, logs with secrets, credentials |

`readonly` includes anonymous visitors when the server allows read-only access (the server
gives them the `readonly` principal), so a `readonly` route is public on those servers. A
`readwrite` user also passes `readonly` routes. `GET /plugins/<id>` and `/plugins/<id>/config`
stay admin-only whatever you register.

```ts
import type { AccessScopedRouter, PluginRouter, RouteAccessLevel } from '@signalk/server-api'

// Servers before 2.31.0 have no access(); there every route stays admin-only.
function accessRouter(router: PluginRouter, level: RouteAccessLevel): AccessScopedRouter {
  if (typeof (router as Partial<PluginRouter>).access === 'function') return router.access(level)
  const r: AccessScopedRouter = {
    get: (p, ...h) => (router.get(p, ...h), r),
    post: (p, ...h) => (router.post(p, ...h), r),
    put: (p, ...h) => (router.put(p, ...h), r),
    patch: (p, ...h) => (router.patch(p, ...h), r),
    delete: (p, ...h) => (router.delete(p, ...h), r),
  }
  return r
}

registerWithRouter(router: PluginRouter) {
  const readonly = accessRouter(router, 'readonly')
  const readwrite = accessRouter(router, 'readwrite')
  readonly.get('/items', listItems)
  readwrite.post('/items', addItem)
  router.delete('/items/:id', deleteItem) // admin only
}
```

**The webapp shows everything and greys out what the user can't do.** Don't hide controls,
because then a crew member never learns a feature exists or why it's missing. The server
enforces the levels anyway; the webapp only avoids a click that ends in a 401/403:

- Ask `GET /skServer/loginStatus` once at load, and read it only from a 2xx answer: the
  endpoint is rate limited, and a 429 body has no `authenticationRequired`, which would read as
  security off. Fields that don't apply are left out, so a missing flag means `false`.
  Without security, `authenticationRequired` is `false`, so treat the user as admin. Signed in (`status: 'loggedIn'`), use `userLevel`
  (`admin`, `readwrite` or `readonly`). Not signed in, the user is `readonly` if
  `readOnlyAccess` is `true`, otherwise nothing.
- Mark each control that changes something with the level it needs (`data-needs="readwrite"`
  or `"admin"`), render it disabled and greyed out below that level, and stop clicks, drops and
  Enter/Space on it in a capturing listener, so a handler can't run by accident.
- Show a banner for anything below admin: what this user can do and what needs a higher level,
  with a sign-in link (`/admin/#/login?redirect=<path>`, see below).
- Still handle a 401/403 from a route. A session can expire while the page is open, so ask
  `loginStatus` again: `notLoggedIn` with security on means sign in again; `loggedIn` means the
  level is too low, so say so instead of sending the user into a sign-in that changes nothing.
  Without security a 401 has no sign-in to offer either (the server still refuses some admin
  operations).

**Use the server's session; don't build a sign-in.** The login sets an HttpOnly session cookie
that every webapp on the server shares, the Admin UI included. A webapp under `/<package-name>/`
is on the server's origin, so `fetch` and WebSocket connections send it without any token
handling. Don't keep a token in `localStorage` or send it as a header or `?token=`: a webapp that
logs in with its own token also sets the shared cookie and confuses the other webapps'
sessions. To sign in, send the browser to `/admin/#/login?redirect=` plus the
`encodeURIComponent` of the current path, search and hash; after a form or OIDC login the server
sends it back. The `redirect` must be a same-origin path starting with a single `/`, anything
else is silently ignored. With OIDC only, `/signalk/v1/auth/oidc/login?redirect=…` skips the
Admin UI.

During development, have the dev server proxy everything it doesn't serve itself to the
SignalK server, WebSockets included, so the webapp stays on one origin and the cookie,
`loginStatus` and the redirect work as in production. Calling the server from another origin
instead needs `credentials: 'include'` and that origin in the server's `allowedCorsOrigins`, the
redirect can't come back to it, and the cookie is `SameSite=Strict`, so from another host or
scheme every request arrives signed out.

**Serve the webapp from `public/`, not from the plugin router.** With the `signalk-webapp`
keyword the server serves the package's `public/` at **`/<package-name>/`** to every user, and
the admin UI's Webapps list links there. Under `/plugins/<id>/` everything you didn't open
with `access()` is admin-only, and `/plugins/<id>/` itself and `/config` can never be opened,
so a page served from the router (`router.use(express.static(…))`) or a link into
`/plugins/<id>/` locks out every non-admin. Point every link to the UI at `/<package-name>/`
and keep only the API under `/plugins/<id>/…`. The server doesn't read any `package.json`
setting that moves the webapp (`signalk.webapp.location`, for example).

Test the level of every route: register the routes against a fake router that records
`access()` calls and check each path and method against the table, plus one run with a router
without `access()` that keeps everything admin-only. A route that slides from admin to
`readonly` in a refactor is a security bug no other test catches.

*`PluginRouter.access()` checked in `@signalk/server-api` 2.31.0 through 2.37.0; the route
permission check, `loginStatus` fields and session cookie in signalk-server master
`src/tokensecurity.ts`, the login redirect and `loginStatus` in `docs/develop/webapps.md`,
November 2026. Pattern from dirkwa/signalk-charts-provider-simple#285.*

## 15. Works on install, operable by touch

Most users install from the App Store and never read a README. Many of them run the
server's apps on a touchscreen at the helm: wet fingers, a moving boat, no keyboard. A plugin
that needs a config session before it does anything, or a form that needs typing, is one
most of them never get working.

**Start without configuration where you can.**

- Add **`"signalk-plugin-enabled-by-default": true`** to `package.json` when the plugin can run
  usefully with its defaults. The server reads it only for a plugin that has never been
  configured (no options file). It then saves `{ enabled: true, configuration: {} }` and starts
  the plugin at the next server start. Leave it out when the plugin can't run without an
  answer from the user (credentials, which device to talk to). Starting into an error is worse
  than staying off.
- **Your schema's `default`s are not applied at runtime.** They only seed the admin-UI form, so
  a plugin enabled by default gets `start({})`. Merge them yourself:

  ```ts
  import { Value } from 'typebox/value'

  start(raw) {
    const config: Config = Value.Default(ConfigSchema, structuredClone(raw)) as Config
  ```

  `Value.Default` fills missing properties, including nested objects that carry a `default: {}`,
  and keeps the values the user set.
- **Pick defaults that work on a typical boat**: the standard Signal K paths, `vessels.self`,
  intervals a Pi can sustain. Find what you can find yourself (sources on the bus, paths that
  carry data, devices on the network) instead of asking for it.
- When you do need input, **say so in the plugin status** (`app.setPluginStatus('Choose a
  radar in the plugin config')`), so the user isn't left to guess why nothing happens.

**Build for a finger, not a mouse and keyboard.** This applies to the webapp and to the
plugin config.

- Touch targets at least **44 × 44 CSS px** with space between them. Nothing that works only on
  hover. `touch-action: manipulation` on controls, so a quick second tap isn't taken as a
  zoom.
- **Choose, don't type.** Use chips or segmented buttons for a choice among a few options,
  `−`/`+` steppers for numbers with a sensible step, and toggles for on/off. Pick a path from
  the paths the server actually has (`/signalk/v1/api/vessels/self`) instead of typing one. An
  on-screen keyboard covers half the screen and hides the field being edited.
- In the **plugin config form** (the admin UI renders your schema with react-jsonschema-form),
  steer the widgets with `uiSchema`. `'ui:widget': 'radio'` shows an `enum` as tap targets
  instead of a dropdown. `'range'` with the schema's `minimum`/`maximum`/`multipleOf` gives
  a slider for a number. Avoid `'updown'`: it is a native number input, whose spinner arrows
  touch browsers often don't show, so the user is back to the keyboard. Booleans already
  render as checkboxes:

  ```ts
  uiSchema: () => ({
    sensitivity: { 'ui:widget': 'radio' },
    intervalSeconds: { 'ui:widget': 'range' },
  }),
  ```

  For a config that needs more (`−`/`+` steppers, pick from live data, a map, a bigger layout), ship your own
  panel: a Module Federation module exposing `./PluginConfigurationPanel`, with the
  `signalk-plugin-configurator` keyword. See the server's
  [webapp docs](https://github.com/SignalK/signalk-server/blob/master/docs/develop/webapps.md).
- **Test it with touch emulation.** In Playwright, use a context with `hasTouch: true` and
  `isMobile: true`, and drive it with `tap()`. In Chrome DevTools, use device mode. Check that every
  setting can be changed without the keyboard.

*Enabled-by-default handling and `start({})` checked against signalk-server master
`src/interfaces/plugins.ts`, November 2026. `Value.Default` checked with `typebox` 1.x.*

## 16. Memory: when it runs out, the boat loses the whole server

Every plugin runs inside the server's one Node process, and on a boat computer that process
is usually the one using the most memory. So when memory runs out, the kernel's OOM killer
(or earlyoom, where it is installed, which acts earlier) kills **the server**. Every plugin
goes with it, along with the feed to the chartplotters, the anchor alarm and the NMEA 2000
output an autopilot may be steering by. The user sees "Signal K restarted" and never learns
which plugin did it. These were all found on one boat's Raspberry Pi:

- A history request with no time window read the vessel's whole retained track (2.02 million
  positions after a history import) in one piece. The server grew from 1.27 to 1.9 GB and
  earlyoom killed it ([SignalK/tracks#237](https://github.com/SignalK/tracks/pull/237)).
- A compressed GPX export waited for `drain` with a fresh listener each time and took it off
  with `res.off`. The server's `compression()` middleware sends `drain` listeners to its own
  stream but leaves `res.off` alone, so none came off, and each held the day it waited to
  send: 442 MB of heap ([SignalK/tracks#253](https://github.com/SignalK/tracks/pull/253)).
- A weather plugin's idle worker thread kept every shared buffer it had replaced, about 79 MiB
  every three hours
  ([signalk-weather-router-plus#113](https://github.com/motamman/signalk-weather-router-plus/issues/113)).

The rules that would have caught them:

- **Bound everything that grows with time or data.** That means maps keyed by vessel context
  (a busy harbour has hundreds of AIS targets, and over a week thousands come and go), caches,
  job and retry queues, and per-client state. Give a cache a byte budget and evict, and drop
  entries for contexts not seen for a while.
- **Bound every request.** A route or query that can be asked for "everything" will be, by a
  client you didn't write. Default to a window (time, area, a row `LIMIT`) and cap the
  maximum. Stream large responses instead of building them in memory.
- **Stream with one listener per response.** Every route goes through the server's
  `compression()` middleware, so `res.off('drain', …)` does not remove what `res.on` added.
  Register one `drain` and one `close` listener per response and wake the waiting write from
  them, or use `stream.pipeline`. Node warns with `MaxListenersExceededWarning` the first time
  one emitter gets more than 10 listeners (the default limit) for one event, for any reason,
  and says "11" however many pile up after that. When the warning names
  `drain` listeners on a `Gzip` or `BrotliCompress` stream, as in tracks#253, check whether
  the code adds a listener for each write it waits on.
- **Keep big data on disk and read the slice a request needs.** A forecast, chart or track
  store held whole in memory costs that much RAM for as long as the plugin runs. Reading the
  cells or rows one answer needs costs a read.
- **Clean up in `stop()`.** The server runs `stop()` and then `start()` on every config save
  (section 13). Timers, subscriptions, listeners on `app` or on streams, workers and open
  files that `stop()` leaves behind are kept once more with every save.
- **Watch each thread on its own.** In a worker, `process.memoryUsage()` gives that thread's
  `heapUsed` and `external`; `rss` is the whole process. The main thread's numbers don't
  include a worker's, so have each worker send its numbers to the main thread's debug log or
  status. A buffer counts in the `arrayBuffers` of the thread whose allocator made it, for as
  long as any thread holds it, shared or transferred. In the weather plugin above, the worker
  that allocated the buffers read 282 MiB while the idle worker keeping them alive read 64.
- **Mind what a `SharedArrayBuffer` costs when you replace it.** Its memory is freed only after
  every thread that held it has collected its object, the main thread that relayed it
  included. V8 does not count a `SharedArrayBuffer` that arrived from another thread toward
  the receiving thread's memory, so replacing one there never makes that thread collect, and
  a worker idle between jobs allocates almost nothing and keeps every replaced buffer.
  Measured: a worker replaced a 40 MiB buffer 20 times and handed each through the main
  thread to an idle worker. As a `SharedArrayBuffer` that left 800 MiB alive. Moved with
  `postMessage(msg, [buf])` as a plain `ArrayBuffer`, it stayed at 80–120 MiB over 40 rounds,
  because the receiver counts a transferred buffer and collects it. So:
  - allocate a shared buffer once and reuse it, if no thread can be reading it while you
    write;
  - or transfer plain buffers. A transfer detaches the buffer in the sender, which reads it
    as empty from then on, so hand over only what the sender is done with;
  - or, when both threads must keep the data, run a full GC in the receiving thread after it
    replaces one. That frees the old buffer once the main thread that relayed it has
    collected its own object too. The server's busy main thread does that on its own, though
    not at a set time (within two hours in weather-router-plus#113); an idle relaying thread
    would need the same GC. If memory must stay bounded at every moment, reuse or transfer
    instead. Node only exposes `gc()` with `--expose-gc`, which a plugin can't pass;
    weather-router-plus sets the flag at run time and takes `gc` from a fresh `vm` context
    ([#114](https://github.com/motamman/signalk-weather-router-plus/pull/114)).
- **Run it for a day before you ship, and use it while it runs.** Run the plugin for 24 hours
  on a Pi with real data (AIS in a harbour, the sources it reads), and call its routes and
  exports during that time: neither tracks incident shows in a run where nothing asks for
  anything. Every 10 minutes, log `heapUsed`, `external` and `arrayBuffers` of the main
  thread and of each worker, and `rss` once for the process. Native memory such as the SQLite
  page cache shows only in `rss`. A rise in `rss` that levels off can be pages V8 and the C
  allocator keep after freeing; growth that goes on through the whole run points to a leak.
  Garbage that an idle thread hasn't collected yet looks like a leak too, so at several
  points in the run force a full GC and note the numbers right after: with the inspector
  open, run `HeapProfiler.collectGarbage` in the main thread and in each worker. What is
  left after a GC is live data, much of it kept on purpose, so one reading can't tell a leak
  from data the plugin needs. Compare these readings under the same load (between exports,
  say): a baseline that keeps rising points to a leak, or to state kept on purpose that has
  no bound.

*SharedArrayBuffer and transfer behaviour measured with Node 24.14.1 and 26.13.1 (the server
image's), November 2026.*

## Testing

Keep pure helpers (parsing, mapping, math) separate and test them directly; inject/mock the
I/O boundary (HTTP fetches, the SignalK `app.*` calls), or exercise it against a throwaway
local `http` server in the test. `node:test` for JS, `vitest` for TS — but note that `vitest` transpiles without typechecking too, so it is no substitute for the build-time gate in section 5.

---

*ESM loading (via the `require` path on Node 24) and the TypeBox config form — render, save,
`start(config)`, delta emission — verified end-to-end against signalk-server 2.30.0 /
`@signalk/server-api` 2.30.0, August 2026, **with the scoped `@sinclair/typebox` 0.34
sample**. For unscoped `typebox` 1.x only the schema equivalence was checked (same JSON
Schema modulo key order, including a 0.34 schema nested as a value); that admin-UI run has
not been repeated against a 1.x sample. The ESM loader mechanics are from the server's
`importOrRequire` in `src/modules.ts`. The `typebox` 1.x / `@sinclair/typebox` 0.34 schema
equivalence was re-checked against typebox 1.3.34 and @sinclair/typebox 0.34.52, September 2026.*
