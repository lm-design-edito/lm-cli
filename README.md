# @design-edito/cli

Command-line tool for the *le-monde* projects. Each subdirectory of `src/` whose
`index.ts` is discovered becomes a standalone command: it is bundled with esbuild,
given a `#!/usr/bin/env node` shebang and made executable under `build/`.

A command may ship a sibling `assets/` folder, copied verbatim at build time. See
[CLAUDE.md](./CLAUDE.md) for the `.build` / `.publish` generator hooks and the
coding conventions, and the root [`../CLAUDE.md`](../CLAUDE.md) for the shared ones.

## Roadmap

It lives in [`ROADMAP.md`](./ROADMAP.md).
