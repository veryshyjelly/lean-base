# Lean base

Private linux/arm64 BuildKit input for Lean projects. No application sources,
registry login or application runtime. Build on GitHub or with Docker only.
Update the pinned release checksums, toolchain, Lake lock and sorted module
list in one review. Each dependency build publishes `arm64-<full commit>`.
The release contains a split OCI layout and checksums. Pin the SHA256SUMS
hash independently before extracting and use the manifest digest as the
BuildKit OCI context selector. Never use a floating tag.

After a successful main run, run `./promote <64-character-base-commit>`
from an authenticated operator checkout. This verifies the tag, the three
source pins and every asset checksum, then creates a private release in
Lean4Game without granting CI cross-repository access. Compare its printed
SHA256SUMS hash with the original build summary and pin both the base commit
and checksum in the app workflow. Keep old releases for reproducibility.
