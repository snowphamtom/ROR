# ROR

A requirements-and-solutions register. Each entry states a requirement, its origin, its status (OPEN until a solution is added) and its acceptance criteria.

## Contents

- `RORZ` — the register. Entry 001, "Yeti Bridge": a bridge that lists a user's repos and builds a Starting Line index (`bridge-manifest.json` and `ROR.md`). It was imported from the earlier `Yeti-Bridge` repo.
- `.github/workflows/ror.yml` — a manually triggered workflow (`workflow_dispatch`) that runs `bridge.py` and uploads `bridge-manifest.json` and `ROR.md` as an artifact.

## Status

- `bridge.py` is not in this repo yet, so the workflow had nothing to run and failed. The workflow is disabled until `bridge.py` is added. Re-enable it with `gh workflow enable ror`.
- The bridge is written to use a `BRIDGE_PAT` secret when one is present (public and private repos) and to fall back to public repos only.
