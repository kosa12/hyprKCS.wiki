## Overview
While `hyprKCS` is primarily a graphical tool, it includes a robust command-line interface (CLI) for quick lookups, system diagnostics, and integration with terminal-based workflows. The CLI shares the same high-performance parsing engine as the GUI, ensuring consistency across all environments.

## Command-Line Operations
The `hyprkcs` binary supports several flags for non-interactive use:
*   **Searching & Printing**:
    *   `--print` (or `-p`): Outputs the entire parsed configuration to stdout in a clean, human-readable format.
    *   `--search [TERM]` (or `-s`): Filters the output by a search term. This supports the same advanced syntax as the GUI (e.g., `mod:super action:exec`).
*   **Configuration Overrides**:
    *   `--config [PATH]` (or `-c`): Directs the parser to a specific file or directory, bypassing the default `~/.config/hypr/hyprland.conf` location. This is essential for managing multiple setups or testing new configurations.
*   **Launching Sub-processes**:
    *   `--hud`: Directly launches the Wallpaper HUD without opening the main management interface.

## System Diagnostics: The Doctor Utility
The `--doctor` command is a comprehensive diagnostic tool designed to troubleshoot installation and runtime issues. It performs an automated audit across four key categories:
1.  **System Information**:
    *   Verifies the OS distribution and detects if the session is running under Wayland (required for Layer Shell features).
    *   Checks for the `HYPRLAND_INSTANCE_SIGNATURE` to ensure a Hyprland session is active.
2.  **Dependencies & Runtime**:
    *   Reports GTK4 and Libadwaita versions.
    *   Tests the availability and responsiveness of the `hyprctl` binary.
3.  **Configuration Integrity**:
    *   Validates the existence and write permissions of the configuration files.
    *   Runs a test pass of the recursive parser to identify syntax errors or circular references.
4.  **Environment Audit**:
    *   Detects active keyboard layouts and guesses the physical keyboard shape (ANSI, ISO, JIS, etc.) based on the active language code.
    *   Verifies the status of the backup directory and identifies potential permission bottlenecks.

## Integration Use-Cases
*   **Terminal Quick-Look**: Map a terminal alias to `hyprkcs -p` for an instant searchable cheat sheet.
*   **Startup Verification**: Run `hyprkcs --doctor` in a wrapper script to ensure the environment is sane before launching the GUI.
*   **Dynamic HUD Control**: Use shell scripts to toggle the HUD by managing the process via its PID file (stored in `/tmp/hyprkcs-hud.pid`).

---
[**< Advanced Features**](Advanced-Features.md) | [**Next: Development & Testing >**](Development-Testing.md)
