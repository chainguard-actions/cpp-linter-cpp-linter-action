<!-- markdownlint-disable -->

# Hardening Report: cpp-linter--cpp-linter-action/v3.0.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpp-linter--cpp-linter-action/v3.0.3** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Install cpp-linter' step's run: block is built from a GitHub expression interpolated directly into the script: `${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/install.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/install.sh"' }}`. The expression only picks between two fixed strings, but the rule counts any ${{ }} inside run:. Fix: give each OS its own step with an `if: runner.os == 'Windows'` condition (or check $RUNNER_OS inside the script).

Locations:

- `action.yml:369`

### script-injection (severity: high)

Rule (a): the 'Check out the pull request head for auto-fix' step's run: block interpolates an expression directly: `${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/checkout-pr-head.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/checkout-pr-head.sh"' }}`. Fix: split it into one step per OS using if: conditions.

Locations:

- `action.yml:393`

### script-injection (severity: high)

Rule (a): the 'Run cpp-linter' step's run: block is an expression: `run: ${{ runner.os == 'Windows' && '& $env:CPP_LINTER_BIN' || '"$CPP_LINTER_BIN"' }}`. Fix: split it into one step per OS using if: conditions.

Locations:

- `action.yml:434`

### script-injection (severity: high)

Rule (a): the 'Auto-commit clang fixes' step's run: block interpolates an expression directly: `${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/auto-fix-commit.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/auto-fix-commit.sh"' }}`. Fix: split it into one step per OS using if: conditions.

Locations:

- `action.yml:474`

### github-env-injection (severity: high)

The 'Install cpp-linter' step (action.yml line 369) passes inputs.version as the env var CLANG_VERSION. scripts/install.sh writes it to $GITHUB_OUTPUT as `echo "cache-key=..._clang-${clang_version//,/;}"` without first removing newlines with `printf '%s' ... | tr -d '\n\r'`. The only change made is commas becoming semicolons. scripts/install.ps1 does the same at line 52: `$clangVersion = "$env:CLANG_VERSION" -replace ',', ';'` goes into "cache-key=$key" piped to Out-File $env:GITHUB_OUTPUT, with CR/LF left in. A version input containing a newline can add extra step outputs, such as a forged `bin=` output that the 'Run cpp-linter' step then runs as CPP_LINTER_BIN. Fix: remove CR/LF from CLANG_VERSION before the write (bash: `clang_version=$(printf '%s' "${CLANG_VERSION:-}" | tr -d '\n\r')`; PowerShell: `-replace '[\r\n]', ''`).

Locations:

- `scripts/install.sh:65`
- `scripts/install.ps1:52`
- `action.yml:369`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

Split each OS-selecting step (Install, Check out PR head, Run cpp-linter, Auto-commit) into a bash step (if: runner.os != 'Windows') and a pwsh step (if: runner.os == 'Windows') with fixed run: strings and fixed shell:, so no ${{ }} remains in any run:. The Windows steps got new ids (install-windows, cpp-linter-windows). Every place that reads their outputs (cache key, CPP_LINTER_BIN, action outputs, the auto-fix conditions and FIX_PATCH_PATH) now takes whichever of the two steps ran, joined with ||. scripts/install.sh now removes CR/LF from CLANG_VERSION before writing the cache-key to GITHUB_OUTPUT (printf | tr -d '\n\r'). scripts/install.ps1 does the same with -replace '[\r\n]', '' before turning commas into semicolons.

