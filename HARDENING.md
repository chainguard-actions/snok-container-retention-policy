<!-- markdownlint-disable -->

# Hardening Report: snok--container-retention-policy/v3.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **snok--container-retention-policy/v3.1.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/snok/container-retention-policy:v3.1.0'`. Whoever controls that tag can change which image runs. Pin it to a digest instead, e.g. `docker://ghcr.io/snok/container-retention-policy@sha256:<digest> # v3.1.0`.

Locations:

- `action.yaml:56`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 28c54c5..ea5ee90 100644
--- a/action.yaml
+++ b/action.yaml
@@ -54,7 +54,7 @@ outputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/snok/container-retention-policy:v3.1.0'
+  image: 'docker://ghcr.io/snok/container-retention-policy:v3.1.0@sha256:884037f146d6ef574b61fbcc59bef490f887322e6b9dc2eefcf364cb4e9b4112'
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

Pinned runs.image in action.yaml to docker://ghcr.io/snok/container-retention-policy:v3.1.0@sha256:884037f146d6ef574b61fbcc59bef490f887322e6b9dc2eefcf364cb4e9b4112 (digest looked up from the registry; matches the previous harden). Kept the docker:// scheme and the tag inline. Did not touch the args, since Docker args are passed as an argv array with no shell and are not injectable.

