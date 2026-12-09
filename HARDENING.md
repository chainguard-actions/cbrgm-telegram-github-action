<!-- markdownlint-disable -->

# Hardening Report: cbrgm--telegram-github-action/v1.4.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--telegram-github-action/v1.4.6** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image references a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1'`. Pin to an @sha256:<digest> reference.

Locations:

- `action.yml:48`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 20b6d04..533aeb9 100644
--- a/action.yml
+++ b/action.yml
@@ -44,7 +44,7 @@ inputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1'
+  image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1@sha256:6631d765e4581acb9c1658e6f9dcb7ccd779e09be1dfa56239f7238d7a13a7f5'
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

Pinned runs.image in action.yml to docker://ghcr.io/cbrgm/telegram-github-action:v1.4.6@sha256:6631d765e4581acb9c1658e6f9dcb7ccd779e09be1dfa56239f7238d7a13a7f5. I kept the docker:// scheme. The floating v1 tag now points to a newer image (sha256:ee199b1c...). The v1.4.6 tag still has the digest the previous harden used, so I used that digest because it is the one built for this upstream version. I also changed the tag next to the digest to v1.4.6 to match. I left the Docker args as upstream wrote them, because the runner passes them to the container directly with no shell, so they can't be used for injection.

