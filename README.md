# cpp-linter/cpp-linter-action

Linting C/C++ code with clang-tidy or clang-format to give feedback as comments, PR reviews, and more.

Hardened by [Chainguard](https://www.chainguard.dev) from the upstream action at [https://github.com/cpp-linter/cpp-linter-action](https://github.com/cpp-linter/cpp-linter-action).

## Versions

| Version | Tag | Upstream commit | Hardening report |
|---------|-----|-----------------|------------------|
| v2.17.0 | [`v2.17.0`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.17.0) | [`2446798`](https://github.com/cpp-linter/cpp-linter-action/commit/24467985494bed9bfc398489b6ec12469beaf4da) | — |
| v2.17.1 | [`v2.17.1`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.17.1) | [`89288ef`](https://github.com/cpp-linter/cpp-linter-action/commit/89288efe7a9b377406dcea651d756aa1ade3e4a3) | — |
| v2.18.0 | [`v2.18.0`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.18.0) | [`77c390c`](https://github.com/cpp-linter/cpp-linter-action/commit/77c390c5ba9c947ebc185a3e49cc754f1558abb5) | — |
| v2.20.0 | [`v2.20.0`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.20.0) | [`8e85cd0`](https://github.com/cpp-linter/cpp-linter-action/commit/8e85cd02c8c3fe3ae527c94b5683fe2366b144ed) | — |
| v2.21.0 | [`v2.21.0`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.21.0) | [`cab1143`](https://github.com/cpp-linter/cpp-linter-action/commit/cab1143a2c149bc41e85b070a9de81716974c18f) | — |
| v2.22.0 | [`v2.22.0`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.22.0) | [`dacf512`](https://github.com/cpp-linter/cpp-linter-action/commit/dacf512996b9cfe9d9bcc7b326d1f3a64ab7b91f) | — |
| v2.23.0 | [`v2.23.0`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.23.0) | [`03467cd`](https://github.com/cpp-linter/cpp-linter-action/commit/03467cd2a9855102d6b99a7853c1f836ace2a0a8) | — |
| v2.23.1 | [`v2.23.1`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.23.1) | [`8120e05`](https://github.com/cpp-linter/cpp-linter-action/commit/8120e05c7fbd25fa09fa93424ec49f55f7b304ab) | [`HARDENING.md`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.23.1/HARDENING.md), [`docs`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.23.1/docs/HARDENING.md) |
| v2.24.0 | [`v2.24.0`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.24.0) | [`774040a`](https://github.com/cpp-linter/cpp-linter-action/commit/774040af57f011a5fc47911f08ff0c3059d1835a) | [`HARDENING.md`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.24.0/HARDENING.md), [`docs`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.24.0/docs/HARDENING.md) |
| v2.24.1 | [`v2.24.1`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.24.1) | [`71cf8e8`](https://github.com/cpp-linter/cpp-linter-action/commit/71cf8e84d4876ee304e3330f314df15b9da49c67) | [`HARDENING.md`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.24.1/HARDENING.md), [`docs`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.24.1/docs/HARDENING.md) |
| v2.24.2 | [`v2.24.2`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.24.2) | [`f001294`](https://github.com/cpp-linter/cpp-linter-action/commit/f00129419240baeb5d34e89d087f5f013514b309) | [`HARDENING.md`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.24.2/HARDENING.md), [`docs`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.24.2/docs/HARDENING.md) |
| v2.24.3 | [`v2.24.3`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v2.24.3) | [`c32c6e4`](https://github.com/cpp-linter/cpp-linter-action/commit/c32c6e4d985df825782c47932a09537e8b3dce34) | [`HARDENING.md`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.24.3/HARDENING.md), [`docs`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v2.24.3/docs/HARDENING.md) |
| v3.0.0 | [`v3.0.0`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v3.0.0) | [`97a1ed5`](https://github.com/cpp-linter/cpp-linter-action/commit/97a1ed58571970511a97a4de9201a5c62cdc63ce) | [`HARDENING.md`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v3.0.0/HARDENING.md), [`docs`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v3.0.0/docs/HARDENING.md) |
| v3.0.1 | [`v3.0.1`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/tree/v3.0.1) | [`4976681`](https://github.com/cpp-linter/cpp-linter-action/commit/49766817bf1f35e26ebfd7b720b9b3abbc45ece6) | [`HARDENING.md`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v3.0.1/HARDENING.md), [`docs`](https://github.com/chainguard-actions/cpp-linter-cpp-linter-action/blob/v3.0.1/docs/HARDENING.md) |

## Privacy

This Action contacts Chainguard's licensing server to verify authorization. Connection metadata (IP address, GitHub repository identifier, timestamp, and any metadata encoded in the auth token) is transmitted to Chainguard, Inc. even if authorization is denied in accordance with our [Privacy Notice](https://www.chainguard.dev/legal/privacy-notice)
