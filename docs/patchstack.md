# Patchstack Connect

`@patchstack/connect@0.5.93` is installed from npm using Bun as a regular
dependency. This is a showcase security integration, not an upstream component
source: the design system remains `source_type: local`.

## What is configured

- `.patchstackrc.json` keeps the public site identity across clones.
- `postinstall` reports the dependency inventory.
- `bun run build` reports dependencies, uploads a structural attack-surface map,
  runs the existing Vite/prerender/copy steps, then stamps `dist/client`.
- The root document loads the Patchstack Connector widget. The content security
  policy allows only its script host and API host in the relevant directives.
- `bun run dev` remains `vite dev`; no additional background mapper is started.

Reporting sends package names/versions and structural route/input metadata to
Patchstack. Structural mapping includes relative file locations, not source text
or environment values. Treat reporting as a network-dependent build step.

## Account connection

The site is already connected to a Patchstack account; `.patchstackrc.json`
records this as `"claimed": true`. Run `bun run patchstack:status` to display
the site identity and connection state. Account connection and deployment
remain manual.

## Commands

```bash
bun run patchstack:status
bun run patchstack:scan
bun run patchstack:check
```

To rerun the package's setup in the hosted preview:

```bash
PATCHSTACK_ENVIRONMENT=sandbox bun run patchstack-connect setup --widget
```

Setup can rewrite scripts; preserve the static output directory and review its
changes. The installed package's README documents additional commands.

## Deployment credentials

Set `PATCHSTACK_API_KEY` in the build host's private environment settings.
The local `.patchstackrc.local.json` credential is ignored by Git and does not
travel with a clone. Never prefix the key with `VITE_`, expose it to the browser,
or commit it. For Spacefast builds explicitly set
`PATCHSTACK_ENVIRONMENT=production` in the host settings; do not persist the
preview's `sandbox` override in source. Build and serve `dist/client` as before.

## Protection limitation

Spacefast serves prerendered HTML and browser assets, not a Node server or
Worker. The installed CLI recognizes TanStack Start but cannot establish a
deployed server request boundary in this configuration. Consequently
`patchstack:check` reports that the runtime guard is not wired. No server guard,
Worker configuration, or backend was added to work around that result.

Dependency reporting and the widget do **not** block attacks or fix the theme
editor's authorization. Runtime virtual patching requires a separately hosted
server integration; do not describe this static site as runtime-protected.

## Removal / rollback

Before removing the integration, review the package's `uninstall` command and
its effect on the Patchstack site record. Remove only Patchstack script hooks,
widget/marker markup, its CSP host entries, configuration and dependency;
retain `vite build && node scripts/copy-static-output.mjs` and all application
code. No deployment or account changes are performed automatically here.