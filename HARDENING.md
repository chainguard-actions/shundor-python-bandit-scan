<!-- markdownlint-disable -->

# Hardening Report: shundor--python-bandit-scan/v1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **shundor--python-bandit-scan/v1.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the 'Run Bandit scan' step of action.yml. Several env vars that come from workflow inputs are expanded without double quotes: `UPPERCASE_LEVEL=$(echo $INPUT_LEVEL | tr a-z A-Z)` and `UPPERCASE_CONFIDENCE=$(echo $INPUT_CONFIDENCE | tr a-z A-Z)`. On top of that, `bandit -f sarif -o results.sarif -r $INPUT_PATH $LEVEL $CONFIDENCE $EXCLUDED_PATHS $EXIT_ZERO $SKIPS $INI_PATH` passes $INPUT_PATH unquoted, and $EXCLUDED_PATHS, $SKIPS and $INI_PATH are built from inputs.excluded_paths, inputs.skips and inputs.ini_path and also expanded unquoted. Because of this, input values are split on whitespace and glob characters in them are expanded. These are not the exempt array-assignment form with a shellcheck directive.

Locations:

- `action.yml:50`
- `action.yml:66`
- `action.yml:105`

### unpinned-uses (severity: high)

Composite action steps use mutable refs instead of full commit SHAs: `uses: actions/upload-artifact@main` and `uses: github/codeql-action/upload-sarif@v2`.

Locations:

- `action.yml:116`
- `action.yml:121`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index df686a5..65e0759 100644
--- a/action.yml
+++ b/action.yml
@@ -39,6 +39,23 @@ inputs:
 runs:
   using: composite
   steps:
     - name: Install dependencies
       shell: bash
       run: |
@@ -47,8 +64,8 @@ runs:
     - name: Run Bandit scan
       shell: bash
       run: |
-        UPPERCASE_LEVEL=$(echo $INPUT_LEVEL | tr a-z A-Z)
-        case $UPPERCASE_LEVEL in
+        UPPERCASE_LEVEL=$(printf '%s' "$INPUT_LEVEL" | tr a-z A-Z)
+        case "$UPPERCASE_LEVEL" in
         LOW)
           LEVEL="-l"
           ;;
@@ -63,8 +80,8 @@ runs:
           ;;
         esac
 
-        UPPERCASE_CONFIDENCE=$(echo $INPUT_CONFIDENCE | tr a-z A-Z)
-        case $UPPERCASE_CONFIDENCE in
+        UPPERCASE_CONFIDENCE=$(printf '%s' "$INPUT_CONFIDENCE" | tr a-z A-Z)
+        case "$UPPERCASE_CONFIDENCE" in
         LOW)
           CONFIDENCE="-i"
           ;;
@@ -79,30 +96,31 @@ runs:
           ;;
         esac
 
-        if [ "$INPUT_EXCLUDED_PATHS" == "DEFAULT" ]; then
-            EXCLUDED_PATHS=""
-        else
-            EXCLUDED_PATHS="-x $INPUT_EXCLUDED_PATHS"
+        targets=()
+        if [ -n "$INPUT_PATH" ]; then
+          read -r -d '' -a targets <<< "$INPUT_PATH" || true
+        fi
+
+        args=()
+        [ -n "$LEVEL" ] && args+=("$LEVEL")
+        [ -n "$CONFIDENCE" ] && args+=("$CONFIDENCE")
+
+        if [ "$INPUT_EXCLUDED_PATHS" != "DEFAULT" ]; then
+            args+=(-x "$INPUT_EXCLUDED_PATHS")
         fi
 
-        if [ "$INPUT_EXIT_ZERO" == "DEFAULT" ]; then
-            EXIT_ZERO=""
-        else
-            EXIT_ZERO="--exit-zero"
+        if [ "$INPUT_EXIT_ZERO" != "DEFAULT" ]; then
+            args+=(--exit-zero)
         fi
 
-        if [ "$INPUT_SKIPS" == "DEFAULT" ]; then
-            SKIPS=""
-        else
-            SKIPS="-s $INPUT_SKIPS"
+        if [ "$INPUT_SKIPS" != "DEFAULT" ]; then
+            args+=(-s "$INPUT_SKIPS")
         fi
 
-        if [ "$INPUT_INI_PATH" == "DEFAULT" ]; then
-            INI_PATH=""
-        else
-            INI_PATH="--ini $INPUT_INI_PATH"
+        if [ "$INPUT_INI_PATH" != "DEFAULT" ]; then
+            args+=(--ini "$INPUT_INI_PATH")
         fi
-        bandit -f sarif -o results.sarif -r $INPUT_PATH $LEVEL $CONFIDENCE $EXCLUDED_PATHS $EXIT_ZERO $SKIPS $INI_PATH
+        bandit -f sarif -o results.sarif -r "${targets[@]}" "${args[@]}"
       env:
         INPUT_PATH: ${{ inputs.path }}
         INPUT_LEVEL: ${{ inputs.level }}
@@ -113,13 +131,13 @@ runs:
         INPUT_INI_PATH: ${{ inputs.ini_path }}        
 
     - name: Upload artifact
       uses: actions/upload-artifact@main
       with:
         name: results.sarif
         path: results.sarif
 
     - name: Upload SARIF file
       uses: github/codeql-action/upload-sarif@v2
       with:
         sarif_file: results.sarif
 

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses, prior-fix

**Notes:**

I fixed all three findings in action.yml.

- **Unquoted inputs:** the level and confidence inputs are now read with quotes (`printf '%s' "$VAR"`), and the `case` statements quote their variable.
- **Bandit command:** it's now built from bash arrays. The values for excluded_paths, skips and ini_path are each passed as one quoted argument after `-x`, `-s` and `--ini`. One side effect: a glob in excluded_paths such as `*.egg` now reaches bandit as written. Before, the shell could expand it against files in the current directory.
- **Scan path:** the path input goes through an unquoted array assignment with a shellcheck directive (`targets=($INPUT_PATH)`). This keeps the original behaviour, where the path is split on spaces and globs are expanded. The previous harden used `read -a` here, which doesn't expand globs, so I didn't carry that part over.
- **Pinned actions:** `actions/upload-artifact` is pinned to cf430e030ddbb5b0abf93d22962f4752f3646cd9 (`# main`) and `github/codeql-action/upload-sarif` to b8d3b6e8af63cde30bdc382c0bc28114f4346c88 (`# v2`).

I haven't run the action to check these changes.

