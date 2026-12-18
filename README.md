# Lean base

Private ARM64 Lean and Mathlib input for Docker BuildKit. Only the dependency
Dockerfile, toolchain, Lake lock and sorted modules enter the build context.
Review these files and toolchain checksums together. Build with Docker only.

Pushes to main changing inputs publish `ghcr.io/veryshyjelly/lean-base:arm64-<commit>`
using the job's temporary token. Use the verified `@sha256:` reference in the
job summary, not the tag, when updating consumers. Check each consumer's lock,
module coverage and workflow approval before rollout. No application runtime
is published here.

For a private package, grant each consumer repository **Read** under package
settings → Manage Actions access. Consumers use `packages: read` and their own
`GITHUB_TOKEN`; no PAT, release mirror or access to Cantor is required.
