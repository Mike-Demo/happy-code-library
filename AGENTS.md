# Architecture rules

- Keep Patchstack Connect in the preview site's install/build tooling and root shell, not the exported design-system barrel; this prevents consumer libraries from inheriting this site's identity or Node-only tooling.
- Preserve static prerendering and `dist/client` output when updating security integrations; Spacefast has no deployed server request boundary, so inventory reporting must not be presented as runtime attack protection.
- Keep Patchstack credentials out of Git and client bundles; commit only the public site configuration and supply private build credentials through host settings.
- Use Bun for this integration and `bun run patchstack:status`, `patchstack:scan`, and `patchstack:check` for inspection; setup is `bun run patchstack-connect setup --widget` and its generated changes need review to preserve the unchanged Vite development command and explicit static output stamping.