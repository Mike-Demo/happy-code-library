# Environment variables

The browser site is static and needs no secrets. Patchstack Connect now runs
dependency reporting and structural map uploads during install/build; these
operations use a private credential, not a browser environment variable.

Copy [`.env.example`](../.env.example) to `.env` only if you want to set the one
optional variable below.

## Variables

| Variable | Required | Scope | What it controls |
| --- | --- | --- | --- |
| `VITE_HCAPTCHA_SITE_KEY` | No | Browser (`VITE_` prefix — bundled into client code) | The hCaptcha **site key** used by the hCaptcha demo in the component showcase. Omit it and the demo falls back to hCaptcha's public test key `10000000-ffff-ffff-ffff-000000000001`, which always validates. A site key is public by design and safe to commit. |
| `TSS_PRERENDERING` | No — set by the build | Build process | Set to `"true"` by TanStack Start while prerendering. `src/router.tsx` reads it to install unref'd query timers so the build can exit. Never set this by hand. |
| `NODE_ENV` | No — set by tooling | Server / build | Read by `src/webawesome/theme-editor-write.server.ts`, which refuses to write `brand.css` when it is `production`. |
| `PATCHSTACK_API_KEY` | Yes for authenticated Patchstack reporting on another machine or build host | Install/build process only | Configure through the host's secret settings. Local setup uses the ignored `.patchstackrc.local.json`; never copy its contents into source or browser variables. |
| `PATCHSTACK_ENVIRONMENT` | Optional | Patchstack CLI process only | Use `sandbox` for hosted preview commands, `local` for a local clone, and `production` for the static deployment build. Do not commit a fixed preview environment in the site configuration. |

## Secrets

Patchstack's local credential file and `.patchstack/` cache are ignored by Git.
Only `.patchstackrc.json` (public site ID and connection state) is committed.
See [Patchstack setup](patchstack.md) for the deployment requirements and static-site limitation.

If you add server-side hCaptcha verification in a project built from this design
system, the **hCaptcha secret key** goes in a server-side secret store and is
sent only to `https://api.hcaptcha.com/siteverify`. Never put it in a `VITE_`
variable — anything with that prefix is inlined into browser bundles.
