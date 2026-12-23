<!-- markdownlint-disable -->

# Hardening Report: cpp-linter--cpp-linter-action/v3.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpp-linter--cpp-linter-action/v3.0.2** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Install cpp-linter' step (action.yml) sets env CLANG_VERSION: ${{ inputs.version }} and runs scripts/install.sh (or scripts/install.ps1 on Windows). Both scripts write that value to $GITHUB_OUTPUT with no newline strip: install.sh writes `echo "cache-key=..._clang-${clang_version//,/;}"` inside a `{ ... } >> "$GITHUB_OUTPUT"` group, and install.ps1 writes `"cache-key=$key" | Out-File -FilePath $env:GITHUB_OUTPUT -Append`, where $key contains $env:CLANG_VERSION. The only change made to the value is replacing commas, so newlines get through. A 'version' input containing a newline can add extra outputs. One example is `bin=/path/to/attacker/binary`: the line comes after the real bin= line, so it replaces it, and the 'Run cpp-linter' step then runs it through CPP_LINTER_BIN. Fix: strip CR/LF first, e.g. clang_version=$(printf '%s' "${CLANG_VERSION:-}" | tr -d '\n\r'). In PowerShell, use -replace '[\r\n]', ''.

Locations:

- `scripts/install.sh:65`
- `scripts/install.ps1:52`
- `action.yml:389`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

I fixed the finding in both install scripts. Each one now removes newline (LF) and carriage return (CR) characters from the 'version' input (CLANG_VERSION) before using it in the cache-key line it writes to $GITHUB_OUTPUT. A newline in the input can no longer add an extra output line, such as a second bin= that would replace the real one. I haven't run either script. In scripts/install.sh I used bash parameter expansion (${var//$'\n'/} and ${var//$'\r'/}) instead of the suggested printf | tr pipe. The result is the same and the script needs no extra subshell. In scripts/install.ps1 I applied -replace '[\r\n]', '' before the existing comma replacement. action.yml needed no change: it only passes the input in through env, and the writes the finding flagged happen in the two scripts.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

In action.yml, I split each of the four steps that built its run: command from a runner.os expression into two steps. One runs when `runner.os != 'Windows'` with shell: bash, the other when `runner.os == 'Windows'` with shell: pwsh. Each now has a fixed run: command: `bash "$GITHUB_ACTION_PATH/scripts/X.sh"` or `'& "$env:GITHUB_ACTION_PATH/scripts/X.ps1"'`. The four steps are Install, Check out PR head, Run cpp-linter and Auto-commit.

The Linux/macOS steps keep the original ids (install, cpp-linter). The Windows steps are new: install-windows and cpp-linter-windows. Everything that reads their outputs now reads both ids joined with `||`: the action outputs, the cache key, and the auto-fix and fork-warning conditions. A skipped step's outputs are empty, so the step that actually ran supplies the value. The Run step's env block is copied whole into the Windows version, with CPP_LINTER_BIN taken from steps.install-windows.

The edits are not tested. I did not change the scripts or the fork-warning step, which keeps its shell expression because its run: string has no ${{ }}.

