# Release design

The distribution repository never requires credentials for another repository.
An authorized maintainer exports the approved image with Skopeo's
`copy --all --preserve-digests` to an OCI archive outside the checkout, then
uploads it as `appliance.oci.tar` on the release named in `release.json`.
Upload `SHA256SUMS` with the archive checksum for direct-download consumers.
The archive includes extractable implementation source; approve public
distribution of its complete contents before uploading it.

`release.json` pins the archive SHA-256, image index digest and source revision.
The skill's `image.txt` must match that digest in this repository's GHCR
namespace. A manual workflow on `main` validates both pins before publishing.
Promotion preserves the complete amd64/arm64 index, including attestations,
without rebuilding the image. The release tag in GHCR is unique to the workflow
run and attempt; consumers use the immutable digest, not a moving tag.

The publisher uses only its own `GITHUB_TOKEN` with package write permission.
Consumer jobs have read-only permissions and run the installed skill in empty
directories. They exercise the actual promoted digest, not a local rebuild.
Anonymous mode uses fresh registry credential files and never logs into GHCR.
All four combinations, amd64/arm64 and Docker/rootful Podman, must pass before
the final acceptance summary appears.

The current personal package is public; verify anonymous pulls rather than
inferring package access from repository visibility. The workflow defaults to
`anonymous_checks=true`. If package settings restrict a future publication, the
owner must make only the personal distribution package public and rerun the
anonymous checks. There is no supported Packages REST API operation to change
visibility. Public GitHub release assets provide direct image archive downloads
independently of GHCR visibility.

Publishing can expose the image before subsequent consumer tests finish. Do not
advertise a release as accepted if any probe fails or skips. Retain the failed
run and its logs. Changing visibility later cannot retract bytes downloaded
while public. Do not upload personal credentials, real customer fixtures or an
implementation repository checkout as release assets.

This is a distribution-only change: no request, query, mutation, schema, storage,
index or upgrade behavior changes. Promotion adds registry transfer and CI costs
but no product hot-path work. Product benchmarks, production-service source
provenance and old-volume testing are not applicable. The REST and Python SDK
matrix is not a claim of Java/.NET or Gateway V1/V2 compatibility.
