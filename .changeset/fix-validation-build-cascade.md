---
---

CI-only change: run the validate job's "Build package before Node 24 validation" step on `!cancelled()` in `.github/workflows/build-and-test.yml`, so a failed earlier step (commitlint or the changeset check) no longer skips the build while the validation graph still runs and fails its integration tests with misleading `packages/node/dist/index.mjs` module-not-found errors. No runtime packages change, so this is an empty (no-release) changeset.
