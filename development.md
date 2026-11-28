# Development

Install the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) for
your platform and GNU Make. Use the tool versions in `.node-version`,
`package.json`, and `rust-toolchain.toml`.

```sh
make setup
make dev
```

The frontend lives in `src/` and the Rust app in `src-tauri/`. Run `make check`
before opening a pull request. Use `make test` for the frontend and Rust test
suites and `make test-e2e` from a desktop session for native UI changes.

Run `make build` for a production desktop build and packages for the host
platform. Use `make build TAURI_BUILD_ARGS=--no-bundle` to build the executable
alone. `make dev-web` starts Vite on `127.0.0.1:1420`, and `make build-web`
writes the frontend to `dist/`.

Run `make clean` to remove Cargo build outputs, the frontend build and Vite
cache, generated licenses, and Tauri metadata. It keeps installed dependencies,
test fixtures, and test and benchmark reports. Run `make` to list the targets.

[Desktop CI](.github/workflows/check.yml) lists the prerequisites and runs the
macOS and Linux packaging checks.
