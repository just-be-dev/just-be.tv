# Dependency patches

Bun applies these patches on install through `patchedDependencies` in `package.json`. Each patch is tied to an exact version. When you upgrade a patched package, check whether upstream fixed the problem. Then either drop the patch or recreate it with `mise run patch <pkg>` and `mise run patch:commit <pkg>`, and update this file.

Every patch needs an entry here. Inside the patched code, mark the change with a `PATCH:` comment.

No dependencies are patched right now.

## Removed

- **Foldkit DevTools MCP reconnect loop under `alchemy dev`** (`@foldkit/vite-plugin@0.27.1`, `@foldkit/devtools-mcp@0.24.1`). Dropped on the upgrade to Foldkit `0.170.0`: `@foldkit/vite-plugin@0.29.0` always hosts the relay on its own token-protected loopback listener, and `@foldkit/devtools-mcp@0.26.0` connects to relays on demand when a tool runs instead of reconnecting in a loop. Not yet rechecked with a browser-connected DevTools session under `mise run dev`; if the loop comes back, see this file's history for the old patches.
- **Foldkit relay UUID generation with Effect 4.0.4** (same `@foldkit/vite-plugin` patch). `0.29.0` generates the relay ID through Effect 4.1's `SecureRandom`.
