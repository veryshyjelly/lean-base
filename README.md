# ARM64 Lean dependency images

`ghcr.io/veryshyjelly/lean-base` publishes two variants for each main build:

- `mathlib-arm64-<commit>` — Lean, full Mathlib and its dependencies for Lean4Game.
- `cslib-arm64-<commit>` — the Mathlib image plus Cslib for LeanCoder.

Only the toolchain, Lake manifests and dependency definitions enter the Docker
build. Both targets smoke-test their root imports offline. CI compares the
published layer digests; every Mathlib layer must be reused in the same order
in the Cslib image. Only promote digests from a successful complete run.

Update Lean archive checksums and toolchain together. Keep the shared package
records identical across both Lake manifests. Build with Docker only. Pushes
changing inputs on main publish with the temporary Actions token. Pin each
consumer to its own `@sha256:` reference from the run summary, never to a tag.
Review the project locks and Cantor workflow approvals before rollout.

Grant consumer repositories **Read** under package settings → Manage Actions
access. Consumers use `packages: read` and their own `GITHUB_TOKEN`. No
personal token, application source or access to Cantor is required.

## Public Docker Hub game dependencies (Linux ARM64)

`docker.io/veryshyjelly/lean-base` target `games` adds the pinned lean-i18n
library and the Apache-2.0 Lean 4.36 port of Verbose Lean to the Cslib image.
`games/verbose/PORTING.md` records its provenance. Game levels, GameServer and
user workspaces are application inputs, not part of this public dependency.
Build from a clean commit with `bash publish-hub`. Docker must be logged in as
an authorized publisher. Pin the verified digest in downstream builds. The
existing GHCR targets and consumers do not change.

### Publishing from GitHub Actions

Create `veryshyjelly/lean-base` as **Public** on Docker Hub. Set one GitHub
Actions repository secret, `DOCKERHUB_TOKEN`, to a Docker Hub personal access
token for `veryshyjelly` with **Read & Write** (no Delete). Do not commit it.

PRs only validate the game image. Merging relevant changes into `main` runs
**Verify and publish lean-base to Docker Hub**. To publish manually, select
that workflow in Actions → Run workflow → `main`. It pulls the pinned GHCR
Cslib baseline, checks its toolchain and lock, and compiles only the game
libraries. Update the pinned baseline after changing the Cslib base. After the
offline check, Actions pushes `games-arm64-<commit>`, verifies public access,
then promotes `v4.36.0-arm64` (or the selected Lean version) and `latest`.
Use the exact public digest printed in the Actions job summary.
