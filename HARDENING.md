<!-- markdownlint-disable -->

# Hardening Report: cbrgm--telegram-github-action/v1.4.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--telegram-github-action/v1.4.7** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1'`. Pin it to an immutable digest, e.g. ghcr.io/cbrgm/telegram-github-action@sha256:<digest> # v1.

Locations:

- `action.yml:48`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/cbrgm/telegram-github-action:v1@sha256:ee199b1c163013e0da46b5929e2596e68f4089154f2dba48e1baa235f9007f98. This is the same digest as the v1.4.7 tag. The docker:// scheme and the v1 tag are kept inline. The args stay as upstream had them.

