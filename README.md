<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/autodash-logo-dark.svg" />
    <img src="assets/brand/autodash-logo-light.svg" width="435" alt="AutoDash logo" />
  </picture>
</p>

<h1 align="center">
  <strong><em>What is AutoDash?</strong></em><br>
</h1>

AutoDash is a Geode mod that allows an AI agent to complete levels through reinforcement learning. This mod is soley for educational purposes only and not to enable users to complete levels illegitimately.

## Project Current Status

This project is under active development. APIs and behavior may change.

## Requirements

- Geode SDK 6.2.0
- Geometry Dash 2.2091
- CMake 3.25 or newer
- A C++23-compatible compiler
- Geode CLI

For the pinned Windows compiler, bindings, and loader requirements, see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Development setup

1. Install the [Geode SDK](https://docs.geode-sdk.org/getting-started/).
2. Set the `GEODE_SDK` environment variable to the SDK directory.
3. Build the project:

```sh
geode build
```

For a manual CMake build:

```sh
cmake -S . -B build
cmake --build build
```

## Running

Build the mod, then install or load the generated `.geode` package through Geode.
Run the mod in Practice Mode first while it is still experimental.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md),
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md) before
opening an issue or pull request.

## License

AutoDash is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
Logo files and their details are in [assets/brand](assets/brand/README.md).

## Resources

- [Geode SDK Documentation](https://docs.geode-sdk.org/)
- [Geode SDK Source Code](https://github.com/geode-sdk/geode/)
- [Geode CLI](https://github.com/geode-sdk/cli)
- [Bindings](https://github.com/geode-sdk/bindings/)
