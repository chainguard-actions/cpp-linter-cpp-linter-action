<!-- markdownlint-disable -->

# Hardening Report: cpp-linter--cpp-linter-action/v3.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpp-linter--cpp-linter-action/v3.1.0** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Install cpp-linter' step (action.yml line 368) runs scripts/install.sh. That script takes CLANG_VERSION, which comes from inputs.version through env:, and writes it to $GITHUB_OUTPUT on line 63 as `echo "cache-key=...clang-${clang_version//,/;}"`. Only commas are replaced. Newlines are never removed with printf '%s' | tr -d '\n\r' before the write. A version value with a newline can add new output lines, for example `bin=/path/to/attacker/binary`. That line comes after the real bin= line, so it overrides it, and the next step executes steps.install.outputs.bin as CPP_LINTER_BIN. The cache-key output can be tampered with the same way.

Locations:

- `scripts/install.sh:59`
- `scripts/install.sh:63`
- `action.yml:367`

### github-env-injection (severity: high)

On Windows the same step runs scripts/install.ps1. It builds $clangVersion from $env:CLANG_VERSION (inputs.version) with only `-replace ',', ';'`, then writes "cache-key=$key" to $env:GITHUB_OUTPUT with Out-File on line 52. CR/LF characters are never removed, so a version value containing newlines can add or override outputs, including the `bin` output that the next step executes.

Locations:

- `scripts/install.ps1:50`
- `scripts/install.ps1:52`

### script-injection (severity: high)

Sub-rule (a): the 'Install cpp-linter' step puts a ${{ }} expression directly in its run: script: `run: >- ${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/install.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/install.sh"' }}`. Both possible results are fixed strings, but the rule bans any expression inside a run: block. Fix: use two steps gated by `if: runner.os == 'Windows'` / `if: runner.os != 'Windows'`.

Locations:

- `action.yml:368`

### script-injection (severity: high)

Sub-rule (a): the 'Check out the pull request head for auto-fix' step puts a ${{ runner.os == 'Windows' && ... || ... }} expression directly in its run: script to pick checkout-pr-head.ps1 or checkout-pr-head.sh.

Locations:

- `action.yml:392`

### script-injection (severity: high)

Sub-rule (a): the 'Run cpp-linter' step puts an expression directly in its run: script: `run: ${{ runner.os == 'Windows' && '& $env:CPP_LINTER_BIN' || '"$CPP_LINTER_BIN"' }}`.

Locations:

- `action.yml:434`

### script-injection (severity: high)

Sub-rule (a): the auto-fix commit step puts a ${{ runner.os == 'Windows' && ... || ... }} expression directly in its run: script to pick auto-fix-commit.ps1 or auto-fix-commit.sh.

Locations:

- `action.yml:473`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

scripts/install.sh: clang_version now has CR/LF stripped (printf '%s' | tr -d '\n\r') before the cache-key is written to $GITHUB_OUTPUT. scripts/install.ps1: $clangVersion strips [\r\n] before the comma replace. action.yml: each step that picked its script with a runner.os ${{ }} expression in run: (Install, PR-head checkout, Run cpp-linter, Auto-commit) is now two steps, one with if: runner.os != 'Windows' (shell: bash) and one with if: runner.os == 'Windows' (shell: pwsh). Each has a fixed run: string and no expression. The Windows steps have their own ids (install-windows, cpp-linter-windows). Everything that reads their outputs (cache key, CPP_LINTER_BIN, the action outputs, fix-patch-path conditions and env) now uses `steps.X.outputs.Y || steps.X-windows.outputs.Y`. pwsh invocations stay quoted as & "$env:GITHUB_ACTION_PATH/...".

