<!-- markdownlint-disable -->

# Hardening Report: cbrgm--telegram-github-action/v1.4.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--telegram-github-action/v1.4.6** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1'`. Pin it to an image digest, e.g. ghcr.io/cbrgm/telegram-github-action@sha256:<digest> # v1.

Locations:

- `action.yml:48`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/cbrgm/telegram-github-action:v1@sha256:6631d765e4581acb9c1658e6f9dcb7ccd779e09be1dfa56239f7238d7a13a7f5. The tags v1 and v1.4.6 both point to this digest. The Docker args are unchanged, since the runner passes them straight to the container without a shell.

