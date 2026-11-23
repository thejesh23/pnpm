---
"pnpm": patch
---

`pnpm run`, `exec`, `test`, and `add` now leave out the workspace root when the first `--filter` selector is an exclusion and a later selector is an inclusion, as in `pnpm --filter '!foo' --filter bar run build`. The root is selected only when a selector names it. Before, such a filter ran the root's script, and `pnpm add` wrote the dependency into the root `package.json`.
