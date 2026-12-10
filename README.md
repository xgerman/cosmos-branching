# Cosmos DB branching appliance

Experimental personal distribution of the Linux vNext Azure Cosmos DB emulator
branching appliance. Give cooperating tasks isolated writable copies of the same
test database, and let a follow-up inherit its parent's modified data.
This is for the local emulator, not a live Azure Cosmos DB account.

The image contains extractable Python implementation source. This repository
contains distribution instructions and automation, not the implementation
repository's Git history. Use only a trusted local machine or disposable CI
runner: the appliance requires privileged Linux containers.

## Install

Install the skill into your project:

```sh
npx skills add xgerman/cosmos-branching --skill native-cosmos-branching --agent github-copilot -y
```

If the skills installer fails with `allowUnsafeFsMonitor`, use plain Git
without changing your Git safety settings. From your project, with a new sibling
directory named `cosmos-branching-skill`:

```sh
git clone --depth 1 https://github.com/xgerman/cosmos-branching.git ../cosmos-branching-skill
mkdir -p .github/skills
test ! -e .github/skills/native-cosmos-branching
cp -R ../cosmos-branching-skill/.github/skills/native-cosmos-branching .github/skills/
```

For this installation, `SKILL_DIR` is your project's
`.github/skills/native-cosmos-branching` directory.

Ask your agent: **"Use native-cosmos-branching to pull the pinned image and run
the REST and SDK sibling/follow-up checks. Do not build an image."**

Python 3.10+, `venv`, and a running Linux Docker engine or rootful Podman engine
are required. macOS and Windows require a running Linux VM.
The [skill](.github/skills/native-cosmos-branching/SKILL.md) contains a runnable
quickstart and an immutable [image reference](.github/skills/native-cosmos-branching/image.txt).
The first run also downloads the nested emulator and pinned Python SDK.
Closing a session deletes its data.

## Downloads

```sh
docker pull ghcr.io/xgerman/cosmos-branching/appliance@sha256:2f0a174cb6d54fbc3d7372844e571cd9fa6241b4a8a2b89ae6fc8155e069a3df
```

**No GitHub account or registry login is required:** this distribution package
is public. Its immutable multiarchitecture index has been verified using empty
registry credentials. The publishing workflow defaults to anonymous consumer
checks. The [anonymous acceptance run](https://github.com/xgerman/cosmos-branching/actions/runs/48598450433)
passed REST and Python SDK probes on native amd64/arm64 with both Docker and
rootful Podman. This does not claim Java/.NET SDK or Gateway V2 parity.
If future package settings restrict downloads, inspect the
[package visibility](https://github.com/users/xgerman/packages/container/cosmos-branching%2Fappliance/settings);
repository visibility alone is not evidence that anonymous image pulls work.

The same multiarchitecture image is also available without registry access as
an OCI archive in the [release downloads](https://github.com/xgerman/cosmos-branching/releases/tag/appliance-1022e5b40dab).
Download `appliance.oci.tar` and `SHA256SUMS`, verify the checksum, and use Skopeo
to import the native platform into your local engine:

```sh
sha256sum --check SHA256SUMS
skopeo copy oci-archive:appliance.oci.tar docker-daemon:cosmos-branch-appliance:preview
```

On macOS use `shasum -a 256 -c SHA256SUMS`. The archive contains Linux amd64 and
arm64 images. Importing is an alternative to the GHCR quickstart: when using
the extracted Python client, explicitly set
`COSMOS_BRANCH_APPLIANCE_IMAGE=cosmos-branch-appliance:preview`.
The archive is not a source checkout and needs no access to another repository.

## Publishing

The manual [Publish and verify appliance](.github/workflows/publish.yml) workflow
checks the release archive's SHA-256, preserves all image manifest digests, and
publishes to this repository's GHCR namespace using its own `GITHUB_TOKEN`.
It then runs real REST and Python SDK probes on native amd64/arm64 runners using
Docker and rootful Podman. Logs and receipts are retained as Actions artifacts.
No personal-token secret or cross-repository package permission is required.

Publication alone is not acceptance. Require the final workflow result to pass;
only an `anonymous_checks=true` pass proves anonymous GHCR downloads.
This packaging validation does not establish Java/.NET SDK or Gateway V2 parity.
See [release design](docs/releasing.md) for the staging procedure and limitations.
