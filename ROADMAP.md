# Roadmap

What is ahead, and nothing else: a finished step is deleted. The longer notes this file held until 2026-12-24 are in git: `git show cce09e4:ROADMAP.md`.

## The main steps

In order, once lm-link is published.

| # | subject | what to do |
| --- | --- | --- |
| 1 | Move the logic to lm-tools | A command should only read its arguments, call lm-tools and print the result. Go through them one by one: `make-template`, `diff-since`, `tree` and the search for repositories (`_git-recursion.ts`) hold the most. What moves, and from where, is decided when the work starts. |
| 2 | Repair the templates of `make-template` | They are out of date, and each new project inherits their defects. Known: five `tsconfig.json` use `"moduleResolution": "Node"`, two of them with `baseUrl`, which TypeScript 7 will refuse. Choose `nodenext` or `bundler` for each, and check that no import relies on `baseUrl`. Then review the rest. |
| 3 | Publish through the in-house CMS | Tools to publish our work without going through its interface. The biggest subject, for a good part of the year. Design first: its scope is not defined yet. |

## At any time

| subject | what to do |
| --- | --- |
| Publish a new version | The fixes to `status` and `pull` under `[latest]` in the changelog. Until then, the workspace's own `status` and `pull` scripts do not see the repositories in `lm-design-edito/`. |
| Options of `npx @design-edito/cli <command>` | They are not passed on to the command. Until then, use `npx -p @design-edito/cli <command>`. |
| Security | A critical vulnerability in the dependencies, measured on 2026-10-28, with little exposure for a tool run by hand. Measure again before fixing. |
