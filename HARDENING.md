<!-- markdownlint-disable -->

# Hardening Report: snok--container-retention-policy/v3.0.1-rc1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snok--container-retention-policy/v3.0.1-rc1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not an immutable SHA256 digest: `image: 'docker://ghcr.io/snok/container-retention-policy:v3.0.0'`. Anyone who can push to that tag can change the image that runs. Pin it to a digest instead, e.g. `docker://ghcr.io/snok/container-retention-policy@sha256:<digest> # v3.0.0`.

Locations:

- `action.yaml:57`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 51c26c9..6a0d8c3 100644
--- a/action.yaml
+++ b/action.yaml
@@ -54,7 +54,7 @@ outputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/snok/container-retention-policy:v3.0.0'
+  image: 'docker://ghcr.io/snok/container-retention-policy:v3.0.0@sha256:c940df4fb666af399f02983dfa6119e6873a9fc21fa0a1e381712d2b14692aaa'
   args:
     - --account=${{ inputs.account }}
     - --token=${{ inputs.token }}

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yaml to docker://ghcr.io/snok/container-retention-policy:v3.0.0@sha256:c940df4fb666af399f02983dfa6119e6873a9fc21fa0a1e381712d2b14692aaa. The docker:// scheme and the tag are kept. The digest came from a registry lookup and is the same one the previous harden used. This is the same change as the previous harden's patch. Nothing was tested or run, and args were left as upstream had them.

