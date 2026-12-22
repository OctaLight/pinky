# Pinky

Start with [CLAUDE.md](CLAUDE.md): it is the full guide for coding, README
translations, releases and commits in this repository. This file is the
`AGENTS.md` entry point for agents that look for it by that name.

Short version:

- Read [docs/WORKING.md](docs/WORKING.md) before changing code: code owners,
  how to use real phones safely, and the rules for code and commits.
- Build and test with `make check` (build, vet, test). The app is a Go desktop
  app (MyGo native UI) plus an Android companion; see [README.md](README.md).
- The README is maintained in English and Simplified Chinese together;
  Japanese, Turkish and Vietnamese are community translations that may lag.
- Releases are cut only through `scripts/release.sh tag`; see the Releases
  section of [CLAUDE.md](CLAUDE.md) and [docs/RELEASING.md](docs/RELEASING.md).
- This repository is a fork of `DIYgod/pinky`. For what was changed for the
  fork, see [FORK.md](FORK.md). Module import paths intentionally keep the
  upstream name; do not "fix" them.
