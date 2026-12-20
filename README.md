# rattle-bootstrap

Self-bootstrap of the [anthropics/rattle](https://github.com/anthropics/rattle)
toolchain on GitHub Actions, then a build attempt of
[Bndrwe/bob](https://github.com/Bndrwe/bob) with that toolchain.
No prebuilt third-party binaries are used.

## bootstrap-rattle (`.github/workflows/bootstrap.yml`)

`workflow_dispatch`. Checks out anthropics/rattle at commit
`3237c1496bb7566637d2bacf51c67d8c984d4e56` inside the runner and follows the
upstream README exactly: `rustup target add x86_64-unknown-linux-musl` in
`antt/`, then `./bootstrap.sh` in `rattle/`.

Acceptance check for the result: `rattle/build/rattle` must have SHA-256
`f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0`
(independently reported for this commit; size 111,869,920 bytes).
The workflow prints the hash prominently; the binary is uploaded as the
`rattle-binary` artifact (90-day retention), and the log is uploaded even
on failure.

## build-bob (`.github/workflows/bob-build.yml`)

`workflow_dispatch` with input `bootstrap_run_id`. Downloads the
`rattle-binary` artifact from that run with the gh CLI, verifies the hash
(refuses to run a mismatching binary), places it into a full rattle
checkout at `rattle/build/rattle`, symlinks it as bob's
`third_party/rattle`, installs Bazelisk (bob pins Bazel 9.3.1), and runs
`bazel build //:bob`. The built binary is uploaded as `bob-binary`;
the log is uploaded even on failure. If this OOMs or fails, the log is
the deliverable.

## For other AIs

See [AI_GUIDE.md](AI_GUIDE.md) — where to look, how to build and run,
verification hashes, and the current state of the motion-engine work.
