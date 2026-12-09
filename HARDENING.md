<!-- markdownlint-disable -->

# Hardening Report: cbrgm--telegram-github-action/v1.4.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cbrgm--telegram-github-action/v1.4.5** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1'`. Pin to `ghcr.io/cbrgm/telegram-github-action@sha256:<digest> # v1`.

Locations:

- `action.yml:48`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 20b6d04..3bdc3cc 100644
--- a/action.yml
+++ b/action.yml
@@ -44,7 +44,7 @@ inputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1'
+  image: 'docker://ghcr.io/cbrgm/telegram-github-action:v1@sha256:d410dfccca788758f89f4fe9fa52eb5ca49a5622c63c1248184c16c33846e016'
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

Pinned runs.image to docker://ghcr.io/cbrgm/telegram-github-action:v1@sha256:d410dfcc... (the digest of upstream's v1.4.5 image tag, the same one the previous harden used). The docker:// scheme and v1 tag stay inline. The floating v1 tag now resolves to a newer digest, so I pinned the release-matched one instead. runs.args left unchanged since it is a Docker action.

