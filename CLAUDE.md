# lm-cli — conventions

This file adds to the [workspace's `CLAUDE.md`](../../CLAUDE.md), which applies here in full. The project itself is described in the [`README.md`](./README.md).

Before committing anything, a dependency bump included, run `npm run build` and confirm it is green: it is the only check there is.

## Where new code goes

**A command only reads arguments, asks questions, prints results and sets exit codes.** The logic belongs in lm-tools: when the function it needs does not exist, write it there and call it. Several existing commands still carry their own logic. They are not a model.

## Generated assets

**A file that must follow the code is generated, never maintained by hand**: a list of commands, a version number. The generator is a folder inside the command's `assets/`:

- **`.build/`** runs at every build;
- **`.publish/`** runs only before publishing, on top of what `.build/` wrote.

`src/cli/assets/` has both, and is the example to follow. Each folder is found by itself and must contain:

- **`index.ts`**, which receives the path of the `assets/` folder as `process.argv[2]` and writes its files there. It imports only `node:*`, since it runs apart from `src/`.
- **`tsconfig.json`**, which compiles it to `./dist/index.js`. Use `"moduleResolution": "bundler"` and no `baseUrl`, as in `src/tsconfig.json`.

**A broken generator does not stop the build**: it is skipped with a message, so read the output. Both folders are deleted from what is published.

## Changelog

One flat line per change that reaches the published package, without `### Added` headings:

```
- added - **command** - very short description, from the user's side
```

- **The order** is `added`, `changed`, `removed`, `fixed`.
- **The command** is its folder's name in `src/`. A change to shared code, such as `_git-recursion.ts`, is listed under the commands it affects.
- **The templates of `make-template` count**: they are published.
