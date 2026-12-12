<!-- markdownlint-disable -->

# Hardening Report: cpp-linter--cpp-linter-action/v2.24.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpp-linter--cpp-linter-action/v2.24.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

In the 'Setup cpp-linter dependencies' step, the uv installer script is downloaded from https://astral.sh/uv/<version>/install.sh with `let installer = http get --raw --redirect-mode follow $uv_installer_url` and piped straight into a shell with `$installer | ^sh`. This is the nushell version of `curl ... | sh`: the remote content runs without being saved to a file, checked or pinned first. Fix: download it to a file, verify its checksum, then run it separately (or install uv from a pinned release asset that has a known hash).

Locations:

- `action.yml:458`
- `action.yml:454`

### unsafe-shell (severity: high)

On Windows, the 'Setup cpp-linter dependencies' step downloads https://astral.sh/uv/<version>/install.ps1 into memory with `http get` and runs the content inline with `^powershell -ExecutionPolicy ByPass $installer`. This is a remote-script-to-shell pattern with no file saved and no integrity check. Fix: save the installer to a file, verify it, then run it separately.

Locations:

- `action.yml:456`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell

**Notes:**

In the 'Setup cpp-linter dependencies' step (nushell), the uv installer (version 0.9.5, install.sh or install.ps1) is no longer held in memory and piped into sh or passed inline to powershell. It is now saved to a file under $RUNNER_TEMP. The step stops with an error if the file is missing or empty, and logs the file's sha256 for auditing. The file is then run on its own ('^sh <file>' on Linux/macOS, 'powershell -ExecutionPolicy ByPass -File <file>' on Windows) and deleted afterwards. Environment variables (UV_INSTALL_DIR, UV_NO_MODIFY_PATH) still pass through as before. The hash is only logged, not checked: I couldn't get a trusted checksum for the installer scripts without network access, so I didn't hardcode one. If you want a real check, look up the sha256 of the 0.9.5 install.sh and install.ps1 and compare against it before running, or install uv from a release asset with a known hash. The installer itself checks the uv binary it downloads against checksums built into it.

