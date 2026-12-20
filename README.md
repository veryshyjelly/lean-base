# Lean base for Linux ARM64

`docker.io/veryshyjelly/lean-base` contains Lean, Mathlib, Cslib, lean-i18n
and the Apache-2.0 port of Verbose Lean (`games/verbose/PORTING.md`). No game
levels, GameServer source or player workspaces are included.

Use `veryshyjelly/lean-base:latest` for local development. For releases, review
and pin the public `@sha256:` digest from the Actions summary, and check the
consumer's toolchain and package locks. The image has Lean under `/opt/lean`
and Lake packages under `/judge/.lake/packages`. Existing pinned GHCR images
are not removed or updated by this workflow. Migrate consumers separately;
the full image has more packages than the old Mathlib and Cslib variants.

## Build and publish

Use Docker Buildx with a registry-cache-capable builder (CI uses the
`docker-container` driver). Run `bash publish-hub --check` from a clean commit
on ARM64 to build and check the actual image offline as an unprivileged user
with a read-only filesystem. The default is check-only. Building can require
substantial disk space and network access even with a warm cache.

Create `veryshyjelly/lean-base` as a public Docker Hub repository. Set the
GitHub Actions secret `DOCKERHUB_TOKEN` to a Read & Write token for
`veryshyjelly`; Delete is unnecessary. Keep all build inputs public-safe.
Only a committed archive of the Dockerfile, toolchain, locks, library sources
and their licenses is passed to BuildKit. Credentials stay outside the build.

- Same-repository PRs import the cache and run the checks without credentials
  or pushes. README-only changes do not trigger builds.
- Changes to build inputs on `main`, or Actions → **Verify and publish lean-base
  to Docker Hub** → **Run workflow** on `main`, verify the image before writing
  the cache and `games-arm64-<commit>` tag. The job checks anonymous access and
  the uploaded image identity before promoting `v4.36.0-arm64` (or the selected
  Lean version) and `latest`. Main publications are serialized.
- The old GHCR bootstrap and separate publisher are not needed for new builds.

## Registry cache

`veryshyjelly/lean-base:cache-arm64` stores BuildKit records, **not a runnable
image**. A missing cache (including the first run) means one cold build; a
missing-manifest message during import is expected. After verification, a
second solve on the same builder exports `mode=max` records for all stages
without reloading the image. An export failure fails the release. Subsequent
runners import matching records. The Mathlib download directory mounted with
`type=cache` is local to the builder; the completed library layer is reusable
across runners. An image pushed without cache metadata is not a cache seed.

Look for `importing cache manifest` and `CACHED` next to the relevant `RUN`
steps in the next build. A change to Verbose Lean sources should only rebuild
Verbose and the final import probe. Verbose package metadata is needed by Lake
earlier; changes to it or the game lock also invalidate i18n. Changing Cslib,
Mathlib or the toolchain invalidates those layers and all later ones. Keep the
shared package records aligned and update Lean archive checksums alongside
`lean-toolchain`.
