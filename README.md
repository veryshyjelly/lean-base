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
