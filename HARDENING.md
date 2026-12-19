<!-- markdownlint-disable -->

# Hardening Report: cpp-linter--cpp-linter-action/v3.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpp-linter--cpp-linter-action/v3.0.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Install cpp-linter' step sets CLANG_VERSION from inputs.version and its scripts write it to $GITHUB_OUTPUT as part of the cache-key output without removing newlines. install.sh line 63 writes `echo "cache-key=..._clang-${clang_version//,/;}"` into `>> "$GITHUB_OUTPUT"`, and only commas are replaced. install.ps1 line 52 writes `"cache-key=$key" | Out-File -FilePath $env:GITHUB_OUTPUT`, where $key contains $env:CLANG_VERSION with only commas replaced. A version input with an embedded newline can add extra outputs such as `bin=`, which is later run as CPP_LINTER_BIN. Fix: strip CR/LF first, e.g. `clang_version=$(printf '%s' "${CLANG_VERSION:-}" | tr -d '\n\r')`, and in PowerShell apply `-replace '[\r\n]', ''`.

Locations:

- `scripts/install.sh:63`
- `scripts/install.sh:65`
- `scripts/install.ps1:52`
- `action.yml:368`

### script-injection (severity: high)

Rule (a): the 'Install cpp-linter' run: block puts a ${{ }} expression directly in the script: `${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/install.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/install.sh"' }}`. Today it only resolves to fixed strings, but the check flags any ${{ }} inside run:, whatever context it reads.

Locations:

- `action.yml:368`

### script-injection (severity: high)

Rule (a): the 'Check out the pull request head for auto-fix' run: block puts a ${{ }} expression directly in the script: `${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/checkout-pr-head.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/checkout-pr-head.sh"' }}`.

Locations:

- `action.yml:392`

### script-injection (severity: high)

Rule (a): the 'Run cpp-linter' run: block is a ${{ }} expression: `run: ${{ runner.os == 'Windows' && '& $env:CPP_LINTER_BIN' || '"$CPP_LINTER_BIN"' }}`.

Locations:

- `action.yml:431`

### script-injection (severity: high)

Rule (a): the 'Auto-commit clang fixes' run: block puts a ${{ }} expression directly in the script: `${{ runner.os == 'Windows' && '& "$env:GITHUB_ACTION_PATH/scripts/auto-fix-commit.ps1"' || 'bash "$GITHUB_ACTION_PATH/scripts/auto-fix-commit.sh"' }}`.

Locations:

- `action.yml:470`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

I changed the scripts and action.yml. Nothing was run or tested.

github-env-injection: install.sh now strips CR and LF from CLANG_VERSION before it builds the cache-key output (`printf '%s' | tr -d '\n\r'`). install.ps1 does the same with `-replace '[\r\n]', ''`. Commas are still replaced with ';' after that, as before. A version input can no longer add extra outputs such as bin=.

script-injection: the Install, Checkout PR head, Run cpp-linter and Auto-commit steps each chose their shell and their run: command with a ${{ runner.os == 'Windows' ... }} expression. I split each one into two steps with fixed text: a `shell: bash` step for Linux and macOS and a `shell: pwsh` step for Windows. Each pair is gated by `if: runner.os != 'Windows'` or `if: runner.os == 'Windows'`, and the commands are upstream's own strings.
- The Windows steps have the ids `install-win` and `cpp-linter-win`. Everything that read their outputs now takes whichever step ran: the cache key, the action outputs, the auto-commit conditions, FIX_PATCH_PATH and the fork-warning condition.
- The Run cpp-linter step's env block is now written out twice, once per OS. Any later change to it has to be made in both places.
- No ${{ }} expressions are left in any run: line. The fork-warning step still picks its shell by expression, but its run: is plain text.

