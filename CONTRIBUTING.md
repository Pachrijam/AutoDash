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

1. Install Geode and set `GEODE_SDK`.
2. Use CMake 3.21 or newer and a C++23 compiler.
3. Build with `geode build`.
4. Test the mod in a development copy of Geometry Dash.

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
