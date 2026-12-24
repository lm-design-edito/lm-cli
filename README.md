# @design-edito/cli

The command-line tools of *Le Monde*'s editorial design team: git shortcuts, a local server, project templates. One package, one command per folder of `src/`.

Conventions are in [`CLAUDE.md`](./CLAUDE.md), what is left to do in [`ROADMAP.md`](./ROADMAP.md), what changed between versions in [`CHANGELOG.md`](./CHANGELOG.md).

## Use it

```sh
npx -p @design-edito/cli <command>
```

Keep the `-p`: `npx @design-edito/cli <command>` also exists, but does not pass options on yet.

| command | |
| --- | --- |
| `cli list`, `cli version` | list the commands, print the version |
| `status`, `pull` | the git command, here or in every repository below |
| `add`, `branch`, `reset` | the git command, with its arguments |
| `commit <message>` | `git commit -m` |
| `push <remote> <branch> [message] [files]` | add, commit and push in one go; `--pull` pulls first |
| `diff-since <commit>` | what changed in a folder since a commit |
| `serve [port]` | serve the current folder over HTTP, on port 3000 by default |
| `tree [depth]` | list the files below the current folder |
| `make-template <name>` | start a project from `express`, `express-api`, `node-ts`, `html` or `react`; the templates are out of date |
| `record` | an empty shell for now |

## Develop

```sh
npm install
npm run build
node build/tree/index.js 2
```

`npm run build` typechecks, then puts each command in `build/<command>/index.js`, ready to run.

To add a command, create `src/<command>/index.ts`. It is found by itself. A command should only read its arguments, ask its questions and print its results: the logic goes in [`@design-edito/tools`](https://github.com/lm-design-edito/lm-tools). Older commands do not all follow this yet.

## Publish

```sh
npm login
npm publish
```

The git tree must be clean. The script builds, asks for the kind of version (patch, minor or major), creates the version commit and its tag, asks for the npm one-time code, and publishes `build/`. **It then ends with an error on purpose**, to stop npm from publishing the root folder as well.

## Concepts

**Assets.** A command can have an `assets/` folder, copied as it is beside the built command. The project templates live in one.

**Generated assets.** Some of these files are made by a script rather than by hand, such as the list of commands. The script sits in `assets/.build/`, run at each build, or in `assets/.publish/`, run only before publishing. Neither folder is shipped. [`CLAUDE.md`](./CLAUDE.md) says what they must contain.
