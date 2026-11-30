# Changelog

Notable changes to `@design-edito/cli`, newest first. What never reaches a published
install — this repo's own build tooling, dev-only scripts, `README.md`, this file — is
left out; a template under `make-template` is published, so what it scaffolds counts.
Sections from `0.1.0` on were reconstructed from the commits between two version bumps;
the churn before `0.1.0` predates real versioning and is left alone.

## [latest]

- added - **status** - `-a, --all`. Without it, a directory that is not a git repository
  is passed over silently; with it, each one is reported, and running outside any repository
  reports git's own error instead of nothing.
- changed - **status** - running outside a git repository, or recursing into a directory
  that is not one, no longer prints anything by default — see `-a, --all` above.
- fixed - **status, pull** - a gitignored directory that is not itself a repository but
  holds one within the recursion's remaining depth is explored rather than skipped — an
  organisation folder gitignored along with the repositories cloned inside it is the case
  this closes, on top of the single-level fix in `0.1.17`.

## [0.1.17] — 2026-09-02

- fixed - **status, pull** - a directory ignored by its parent's `.gitignore` is still
  explored during recursion when it is itself a git repository, where before it was
  skipped outright. A workspace commonly gitignores the very repositories it clones.

## [0.1.15] — 2026-09-01

- added - **pull** - `-d, --depth` and `-m, --max-children`, the same recursion into sub
  directories `status` already had.
- changed - **status** - the recursion engine moves to a shared module, now driving
  `pull` too. No behaviour change for `status` itself.

## [0.1.13] — 2026-08-31

- added - **status** - `-d, --depth` recurses into sub directories, running `status` in
  every git repository found below the current one; `-m, --max-children` skips a
  directory holding more sub directories than the given count (default `50`, `0`
  disables the limit).

## [0.1.12] — 2026-08-25

- added - **diff-since** - new command (briefly called `diff`, renamed within the same
  release). Writes a JSON diff of every file changed since a given commit, each entry
  carrying the file's content then and now; `-f, --fullHistory` walks every intermediate
  commit instead of comparing the two endpoints directly.

## [0.1.11] — 2026-03-24

- fixed - **add, branch** - several arguments are forwarded intact to git, where
  `args.join(' ')` followed by a spread sent one character at a time — `lm add a.txt
  b.txt` reached git as a run of single-character arguments.
- changed - **branch** - no longer defaults to `.` when called with no arguments; bare
  `git branch` already lists the branches.

## [0.1.10] — 2026-03-24

- added - **branch** - new command, shorthand for `git branch` with arguments forwarded.
- fixed - **push** - the commit message is quoted before being passed to `git commit
  -m`, where an unquoted multi-word message broke the command.

## [0.1.8] — 2026-02-07

- changed - **push** - takes `<remote> <branch> [message] [files] [rest...]` instead of
  forwarding raw arguments to `git push`. `files` stages them, `message` commits with
  it, and `-p, --pull` pulls first — each step confirmed with a prompt before pushing.
  **The old `lm push [args...]` usage no longer works.**

## [0.1.7] — 2026-01-28

- added - **make-template** - `node-ts` subcommand, scaffolding a Node + TypeScript
  project.
- added - **record** - new command, records audio through a wrapped shell script, taking
  one argument.

## [0.1.4] — 2025-11-13

- fixed - **make-template** - the react template's `watch:public` script runs a build
  before watching, where it previously waited for the first file change to produce
  anything.

## [0.1.3] — 2025-10-10

- changed - **make-template** - the react template's entry point uses react-dom's
  `createRoot` instead of the removed `render`.
- changed - **make-template** - the express-api template's dependencies bumped —
  `express` to `5`, `zod` to `4`, `dotenv` to `17`, `bcrypt` to `6`, `@types/node` to
  `24`.
