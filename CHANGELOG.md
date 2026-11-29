# Changelog

Notable changes to `@design-edito/cli`, newest first. What never reaches a published
install — build tooling, template scaffolding, repo docs — is left out.

## [latest]

- added - **status** - `-a, --all`. Without it, a directory that is not a git repository
  is passed over silently; with it, each one is reported, and running outside any repository
  reports git's own error instead of nothing.
- changed - **status** - running outside a git repository, or recursing into a directory
  that is not one, no longer prints anything by default — see `-a, --all` above.
