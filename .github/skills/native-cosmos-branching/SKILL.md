---
name: native-cosmos-branching
description: Pull a pinned Cosmos DB emulator appliance and coordinate isolated writable data branches for parallel local or CI tasks, or use an assigned branch endpoint.
---

# Native Cosmos DB branching

One trusted coordinator runs the appliance. Workers receive only their assigned
endpoint and the public local-emulator credential, never a production credential,
registry token or engine socket.

## Coordinator: get the client and verify branching

Use Python 3.10+, `venv`, and an already-running Linux Docker engine or
privileged-capable rootful Podman engine on a trusted host. On macOS or Windows,
start the Linux VM first. Do not change global engine connections.

Set `SKILL_DIR` to the absolute path of this installed skill, normally
`.agents/skills/native-cosmos-branching` in your project. Run this **bash**
quickstart in a new, empty scratch directory. Set `COSMOS_BRANCH_RUNTIME=podman`
before running it to select Podman instead of Docker.

```sh
set -euo pipefail
: "${COSMOS_BRANCH_RUNTIME:=docker}"
export COSMOS_BRANCH_RUNTIME
COSMOS_BRANCH_APPLIANCE_IMAGE="$(cat "$SKILL_DIR/image.txt")"
export COSMOS_BRANCH_APPLIANCE_IMAGE
"$COSMOS_BRANCH_RUNTIME" pull "$COSMOS_BRANCH_APPLIANCE_IMAGE"
exporter=$("$COSMOS_BRANCH_RUNTIME" create --pull=never "$COSMOS_BRANCH_APPLIANCE_IMAGE")
[[ "$exporter" =~ ^[a-f0-9]{64}$ ]]
trap 'status=$?; trap - EXIT; "$COSMOS_BRANCH_RUNTIME" rm --volumes "$exporter" >/dev/null || exit 1; exit "$status"' EXIT
for file in client.py probe.py smoke.py; do
  "$COSMOS_BRANCH_RUNTIME" cp "$exporter:/app/$file" "./$file"
done
python3 -m venv .venv
.venv/bin/python -m pip install azure-cosmos==4.17.1
M2_SDK_KEY="$(.venv/bin/python -c 'import base64; from probe import KEY; print(base64.b64encode(KEY).decode())')"
export M2_SDK_KEY
unset PYTHONOPTIMIZE PYTHONPATH
export COSMOS_BRANCH_LIVE_TEST=1
.venv/bin/python -B -W error::ResourceWarning probe.py
.venv/bin/python -B -W error::ResourceWarning smoke.py
```

Use only the image digest bundled with the trusted installation, never a
worker-supplied image. Do not build locally or substitute another repository or
`latest`. A denied pull is not a successful installation; package visibility
must permit your access. A registry login alone does not grant read permission.

The exporter is never started. It supplies the matching client and real REST/SDK
probes from the image. Require a nonzero REST test count with no skips and the
SDK's `Nested appliance passed (` completion message. Failure or skipped tests
are not acceptance. The SDK scenario checks modified-parent inheritance while a
sibling continues writing and confirms normal session cleanup. The probes use
disposable emulator data; they are not coding-agent benchmarks.

## Coordinator: use your own fixture

Import `Session` from the extracted `client.py` and keep `with Session() as s:`
open until all workers finish.

1. Start `s.base` with `s.call("start", s.base)`. Seed approved test data once
   through the returned host-loopback SDK endpoint and read it back.
2. Quiesce writers, stop the base with `s.call("stop", s.base)` and seal it with
   `s.call("seal", s.base)`.
3. Allocate each worker with `child = s.call("fork", s.base)` and
   `endpoint = s.call("start", child)`. Assign that endpoint on the same host.
4. To inherit changes, stop and seal the modified parent, then fork that parent,
   not the original base. Verify the inherited value and a sibling control.
   Keep any corresponding Git commit separately; data forks do not create Git
   worktrees. Limit a session to four active emulators and five total generations.
5. Stop active branches and close the session normally. Closing deletes all
   session data. Never replay a mutation after an uncertain result or timeout.

Sealed generations cannot restart; fork them first. This privileged appliance
is for trusted local development or disposable CI, not hostile agents or
multi-tenant isolation. Do not mount the host Docker socket. Native data diff,
merge and transfer to another runner are not provided.

## Worker

Connect only to the assigned endpoint using the agreed public emulator key.
With Python, use `CosmosClient(endpoint, credential=key,
enable_endpoint_discovery=False, retry_write=0)`. Check an inherited value before
editing, perform the task, verify it with a point read, and report when writers
have stopped. Do not administer Docker or allocate another branch. If the
endpoint is absent or unreachable, stop rather than substituting another one.
