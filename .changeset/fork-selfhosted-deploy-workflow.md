---
---

CI-only change for self-hosters: adds a manual `workflow_dispatch` deploy workflow (`.github/workflows/deploy-selfhosted.yml`) that deploys `packages/worker` with Cloudflare's `cf` CLI. No runtime packages change, so this is an empty (no-release) changeset.
