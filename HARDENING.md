<!-- markdownlint-disable -->

# Hardening Report: cbrgm--telegram-github-action/v1.4.8

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--telegram-github-action/v1.4.8** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag rather than a SHA digest: `image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1'`. Pin to ghcr.io/cbrgm/telegram-github-action@sha256:<digest> # v1.

Locations:

- `action.yml:47`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/cbrgm/telegram-github-action:v1@sha256:038bc0db333b84ad4e5bf9b58d7c16737e2b34865998b8bf91e6b392d725343c (same digest as the v1.4.8 tag). Kept the docker:// scheme and the inline tag; left args unchanged.

