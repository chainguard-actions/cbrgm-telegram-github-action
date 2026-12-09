<!-- markdownlint-disable -->

# Hardening Report: cbrgm--telegram-github-action/v1.4.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--telegram-github-action/v1.4.7** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs.image references a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1'`. Pin to an image digest (e.g. ghcr.io/cbrgm/telegram-github-action@sha256:<digest> # v1).

Locations:

- `action.yml:48`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 20b6d04..7758d79 100644
--- a/action.yml
+++ b/action.yml
@@ -44,7 +44,7 @@ inputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1'
+  image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1@sha256:ee199b1c163013e0da46b5929e2596e68f4089154f2dba48e1baa235f9007f98'
   args:
     - --token
     - ${{ inputs.token }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/cbrgm/telegram-github-action:v1@sha256:ee199b1c... (digest is the same as the v1.4.7 tag), keeping the docker:// scheme and the tag inline. This re-applies the previous harden's patch. Docker args were left as upstream wrote them.

