# AGENTS.md

Handoff notes for coding agents. User-facing docs are in README.md.

## What this is
- The Daemona pacman repo, served by GitHub Pages from the `gh-pages` branch (the default and only branch; a pure hosting branch, so there is no `dev`/prod flow here). Ruleset "Protect gh-pages": no deletion, no force push.
- No source code lives here. Packages are built from the private `my-agent-os` repo by its
  `.github/workflows/packages.yml` (runs on `pkg-v*` tags), signed, added to the repo database with `repo-add`,
  and pushed here with a deploy key. See that repo's AGENTS.md, "Package repo".

## Files
- `daemona-*.pkg.tar.zst` + `.sig`: the signed packages (`daemona`, `daemona-keyring`). Only the latest version is kept.
- `daemona.db`, `daemona.files` (+ `.tar.gz` and `.sig`): the signed repo database. Real files, not symlinks:
  Pages can't serve the symlinks `repo-add` makes. File names must not contain `:` (no epochs).
- `daemona.gpg`: the public signing key (fingerprint in README.md).
- `.nojekyll`: tells Pages to serve the files as they are.
- `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `LICENSE`: docs, edited by hand. The publisher commits with `git add -A` on top of this
  branch, so these hand-written files survive each publish.

## Rules
- Never edit, add or delete packages or database files by hand. A change goes into `my-agent-os`, then a new
  `pkg-v*` tag publishes it. A hand-made change breaks the signatures or gets overwritten.
- Doc changes: a PR into `gh-pages`. Merging it redeploys the Pages site (same files, so nothing breaks).
- Never commit the private signing key or the deploy key; both live only in `my-agent-os` Actions secrets.
