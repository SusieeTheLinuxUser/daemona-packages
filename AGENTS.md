# daemona-packages

Pacman repo for Daemona, served by GitHub Pages from the `gh-pages` branch (the only branch; a pure hosting
branch, so there is no `dev`/prod flow here). Ruleset "Protect gh-pages": no deletion, no force push.

- Don't edit or add package files by hand. The `packages.yml` workflow in SusieeTheLinuxUser/my-agent-os
  (private) builds them on a `pkg-v*` tag, signs each package and the db with the key
  `6BA58F8258E63EA989584771E7AB43CF15EC0979`, and pushes here with a deploy key. See that repo's AGENTS.md,
  "Package repo".
- `daemona.db`, `daemona.files` and their `.sig` are real files, not symlinks: Pages can't serve symlinks.
  File names must not contain `:` (no epochs).
- `daemona.gpg` is the public key, for the manual setup in README.md. `.nojekyll` makes Pages serve files as-is.
- README, AGENTS.md, CONTRIBUTING.md and LICENSE may be edited by hand.
