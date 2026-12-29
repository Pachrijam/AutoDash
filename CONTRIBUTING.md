# Contributing to AutoDash

Thank you for helping improve AutoDash.

## Ways to contribute

- Report reproducible bugs
- Improve documentation
- Add tests or diagnostic tooling
- Implement gameplay or reinforcement-learning features
- Fix build compatibility for supported platforms

## Before starting

For large changes, open an issue first so maintainers and contributors can agree
on the scope. Search existing issues and pull requests to avoid duplicate work.

## Development setup

### Pinned Windows toolchain

- Windows 10/11 x64.
- Visual Studio 2022 17.14 or newer (the IDE is optional; Build Tools is
  sufficient), with the MSVC v143 toolset 14.44 / compiler 19.44 or newer and
  the Windows SDK installed.
- CMake 3.25 or newer and a C++23-capable compiler.
- Geode SDK 6.2.0. Set `GEODE_SDK` to that SDK's source directory; CMake checks
  its `VERSION` against `mod.json`.
- Geode bindings for Geometry Dash 2.2091, pinned in CI to
  `geode-sdk/bindings` commit
  [`761093ae54525edd1ffb291e393fd7e91cacea79`](https://github.com/geode-sdk/bindings/commit/761093ae54525edd1ffb291e393fd7e91cacea79).
- fmt 12.2.1, pinned to the Geode SDK's required version to prevent older
  transitive dependency requests from selecting fmt 12.2.0.
- Geometry Dash 2.2091 with Geode Loader 6.2.0 or newer for runtime testing.

The CI build uses the SDK version from `mod.json` and the bindings commit above.
For a local build, install the pinned SDK and bindings:

```powershell
git clone --branch v6.2.0 --depth 1 https://github.com/geode-sdk/geode.git "$env:USERPROFILE\GeodeSDK-6.2.0"
geode sdk set-path "$env:USERPROFILE\GeodeSDK-6.2.0"
geode sdk install-binaries --version 6.2.0 --platform windows
$env:GEODE_SDK = "$env:USERPROFILE\GeodeSDK-6.2.0"
git clone https://github.com/geode-sdk/bindings.git "$env:USERPROFILE\GeodeBindings-2.2091"
git -C "$env:USERPROFILE\GeodeBindings-2.2091" checkout --detach 761093ae54525edd1ffb291e393fd7e91cacea79
$env:GEODE_BINDINGS_REPO_PATH = "$env:USERPROFILE\GeodeBindings-2.2091"
geode build -p windows
```

For the manual CMake workflow, configure and build once, repeat the build for
an incremental check, then configure into a fresh directory for a clean check:

```powershell
cmake -S . -B build
cmake --build build --config Release
cmake --build build --config Release
cmake -S . -B build-clean
cmake --build build-clean --config Release
```

Test the generated `pachrijam.gdrl.geode` in Geometry Dash 2.2091 with Geode
Loader 6.2.0 or newer.

## Code expectations

- Keep changes focused and avoid unrelated reformatting.
- Follow existing C++ and CMake conventions.
- Use descriptive names and keep public behavior documented.
- Do not commit generated build artifacts or secrets.
- Include tests or a reproducible manual test when possible.
- Update `mod.json`, `changelog.md`, and relevant documentation for release
  behavior changes.

## Pull requests

Before submitting:

- Build successfully for the platforms you changed.
- Reproduce the reported problem and verify the fix.
- Include a concise summary and testing steps.
- Link related issues.
- Keep commits logically grouped and easy to review.

Pull requests are licensed under the repository's GPL-3.0 license.

## Reporting issues

Include your operating system, Geometry Dash version, Geode version, AutoDash
version, exact reproduction steps, expected behavior, actual behavior, and
relevant logs.
