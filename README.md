# Padrino Store — PR #22 QA build

This repository is a build harness for the Padrino Store Debrid changes from:
- Upstream PR: https://github.com/B4ckd0orl/Padrino-Store/pull/22
- Source fork/branch: https://github.com/ridwansameer/Padrino-Store/tree/debrid-providers
- Pinned source commit: `c1783f25f5f55064a06ac16c34f059e712d1f7f1`

The workflow in `.github/workflows/build-pr22.yml` checks out the pinned source commit, runs the upstream app tests and PS5 LLVM 18 build, packages `PadrinoStore.exfat`, and uploads the result as a GitHub Actions artifact.

This is an independent QA build. It does not modify or publish a release to the upstream Padrino Store project.
