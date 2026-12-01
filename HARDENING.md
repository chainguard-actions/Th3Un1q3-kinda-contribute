<!-- markdownlint-disable -->

# Hardening Report: Th3Un1q3--kinda-contribute/v1.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Th3Un1q3--kinda-contribute/v1.0.4** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml uses a mutable tag instead of a full 40-char commit SHA: `uses: actions/github-script@v6`.

Locations:

- `action.yml:23`

### script-injection (severity: high)

Rule (a): the 'Get result' step puts an expression straight into a run: block: `run: echo "${{ fromJson(steps.define-commits-to-make.outputs.result).commitsNumber }}"`.

Locations:

- `action.yml:40`

### script-injection (severity: high)

Rule (a): the commit step puts expressions straight into a run: block: `git config --global user.email "${{ github.actor }}@users.noreply.github.com"`, `git config --global user.name "${{ github.actor }}"` and `commits=${{ fromJson(steps.define-commits-to-make.outputs.result).commitsNumber }}`. The last one is unquoted and comes from a step output built from inputs.max-commits / inputs.exact-commits. Rule (b): that value is then expanded unquoted in `for value in $(seq 1 $commits)`.

Locations:

- `action.yml:44`
- `action.yml:45`
- `action.yml:47`
- `action.yml:49`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 46bd8b1..a14b71f 100644
--- a/action.yml
+++ b/action.yml
@@ -16,44 +16,66 @@ inputs:
     description: 'Whether to push to the target branch'
     required: false
     default: 'true'
-
 runs:
   using: "composite"
   steps:
     - uses: actions/github-script@v6
       id: define-commits-to-make
+      env:
+        INPUT_EXACT_COMMITS: ${{ inputs.exact-commits }}
+        INPUT_MAX_COMMITS: ${{ inputs.max-commits }}
       with:
         script: |
-            try {
-              const exactCommits = Number.parseInt("${{ inputs.exact-commits }}");
-              const maxCommits = Number.parseInt("${{ inputs.max-commits }}");
-              const commitsNumber = exactCommits || Math.round(Math.random() * (maxCommits - 1) + 1);
-              return {
-                commitsNumber,
-              }
-            } catch(error) {
-              return {
-                commitsNumber: "${{ inputs.max-commits }}",
-              }
+          try {
+            const exactCommits = Number.parseInt(process.env.INPUT_EXACT_COMMITS);
+            const maxCommits = Number.parseInt(process.env.INPUT_MAX_COMMITS);
+            const commitsNumber = exactCommits || Math.round(Math.random() * (maxCommits - 1) + 1);
+            return {
+              commitsNumber,
+            }
+          } catch(error) {
+            return {
+              commitsNumber: process.env.INPUT_MAX_COMMITS,
             }
+          }
     - name: Get result
-      run: echo "${{ fromJson(steps.define-commits-to-make.outputs.result).commitsNumber }}"
+      env:
+        COMMITS_NUMBER: ${{ fromJson(steps.define-commits-to-make.outputs.result).commitsNumber }}
+      run: echo "$COMMITS_NUMBER"
       shell: bash
-
-    - run: |
-        git config --global user.email "${{ github.actor }}@users.noreply.github.com"
-        git config --global user.name "${{ github.actor }}"
+    - env:
+        GITHUB_ACTOR: ${{ github.actor }}
+        COMMITS_NUMBER: ${{ fromJson(steps.define-commits-to-make.outputs.result).commitsNumber }}
+      run: |
+        git config --global user.email "${GITHUB_ACTOR}@users.noreply.github.com"
+        git config --global user.name "${GITHUB_ACTOR}"
         touch changes.txt
-        commits=${{ fromJson(steps.define-commits-to-make.outputs.result).commitsNumber }}
+        commits="$COMMITS_NUMBER"
 
-        for value in $(seq 1 $commits)
+        for value in $(seq 1 "$commits")
         do
           echo "Change at $value" >> changes.txt
           git add changes.txt
           git commit -m "Activity $(date) $value"
         done
       shell: bash
-
     - run: git push
       if: "${{ inputs.include-push == 'true' }}"
       shell: bash

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned actions/github-script to d7906e4ad0b1822421a7e6a35d5ca353c962f410 (v6). Moved every ${{ }} expression in the github-script script and run: blocks into step env: entries (INPUT_EXACT_COMMITS, INPUT_MAX_COMMITS, COMMITS_NUMBER, ACTOR_NAME). The JS reads them via process.env and the shell steps use quoted variables, including seq 1 "$commits". The previous harden's changes are re-applied. The only difference is that the actor variable is named ACTOR_NAME instead of GITHUB_ACTOR, so it doesn't shadow the runner's built-in variable. Behaviour should be unchanged.

