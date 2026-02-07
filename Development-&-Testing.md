## Overview
`hyprKCS` is built with a strong focus on stability and correctness. As a tool that modifies system configuration files, it maintains a rigorous testing suite and a clear build process to prevent regressions and ensure data integrity.

## Build Process
The project utilizes standard Rust tooling combined with a `Makefile` for streamlined installation:
*   **Compilation**: `cargo build --release` produces a highly optimized binary (using `opt-level = "z"` and `LTO` for minimum size and maximum speed).
*   **Installation**: The `Makefile` handles the placement of the binary, the `.desktop` entry, and the application icon in standard Linux directories (`/usr/local/bin`, etc.).
*   **Profiles**: The `Cargo.toml` is configured with a specialized release profile that strips debug symbols and uses `panic = "abort"` to minimize the binary footprint.

## Testing Infrastructure
`hyprKCS` features a comprehensive suite of integration and unit tests located in the `tests/` directory. These tests use a "Temporary Environment" strategy:
*   **Sandboxed Filesystem**: Tests create timestamped temporary configuration files to simulate complex `hyprland.conf` trees without touching the user's actual configuration.
*   **Environment Locking**: Uses a global `LazyLock<Mutex<()>>` to ensure that tests modifying environment variables (like `HYPRKCS_CONFIG`) do not interfere with each other when run in parallel.
*   **Parser Validation**: Individual test files target specific engine features:
    *   `parser_tests.rs`: Validates basic bind and variable resolution.
    *   `complex_parser_tests.rs`: Tests deep recursion and complex glob expansion.
    *   `conflict_logic_tests.rs`: Ensures the conflict detection heuristics accurately identify overlapping keybinds.
    *   `variable_tests.rs`: Validates the refactoring and inlining logic.

## Quality Standards
To maintain code health, the following commands are integrated into the development workflow:
*   **Linting**: `cargo clippy` is used to enforce idiomatic Rust patterns and catch potential logic errors.
*   **Formatting**: `cargo fmt` ensures a consistent coding style across the entire codebase.
*   **Doctor Check**: The internal `--doctor` logic is often used during development to verify that new features don't break existing system compatibility checks.

## Contribution Workflow
1.  **Fork & Clone**: Standard GitHub flow.
2.  **Feature Branch**: Create a descriptive branch for your changes.
3.  **Verify Stability**: Run `cargo test` to ensure all 22+ test modules pass.
4.  **Formatting**: Run `make fmt` before committing.
5.  **Submit PR**: Ensure your pull request includes a description of *why* the change is needed and how it was tested.

---
[**< CLI & Terminal Integration**](CLI-Integration.md) | [**Home**](Home.md)
