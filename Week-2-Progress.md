# Week 2 - Docker and Bash

Milestone: **Week 2 - Docker** (issues #4 to #7), pull requests #14, #15, #16.

Done:
- Bash scripts: `start.sh`, `stop.sh`, `reset.sh`, `status.sh`, `push.sh`, `test.sh`, shared `common.sh`.
- All scripts use `set -euo pipefail`, a `trap` for cleanup, wait for the database with `pg_isready`, and read settings from `.env`.
- Multi-stage `Dockerfile` (build-base, build, test, runtime). The runtime image runs as a non-root user (uid 10001).
- `./sis` wrapper that runs the CLI inside the application container with `docker exec`.

Problem found and fixed: `start.sh` replaced the container on every run because BuildKit attestation changed the image id. Fix: `BUILDX_NO_DEFAULT_ATTESTATIONS=1` in `build_image()`. The second `start.sh` now reports that the container already runs the current image.
