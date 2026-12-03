<!-- markdownlint-disable -->

# Hardening Report: snok--container-retention-policy/v3.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snok--container-retention-policy/v3.0.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/snok/container-retention-policy:v3.0.1'`. Pin it to a digest, e.g. `docker://ghcr.io/snok/container-retention-policy@sha256:<digest> # v3.0.1`.

Locations:

- `action.yaml:58`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index e7b2214..7d21fee 100644
--- a/action.yaml
+++ b/action.yaml
@@ -54,7 +54,7 @@ outputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/snok/container-retention-policy:v3.0.1'
+  image: 'docker://ghcr.io/snok/container-retention-policy:v3.0.1@sha256:a74575acbe15acfcc9013ff80f9ce60815c050d267d73cef1d7aae13e8c15e78'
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

Pinned runs.image to docker://ghcr.io/snok/container-retention-policy:v3.0.1@sha256:a74575acbe15acfcc9013ff80f9ce60815c050d267d73cef1d7aae13e8c15e78 (digest resolved via registry; matches prior harden). Kept docker:// scheme and inline tag; args left unchanged.

