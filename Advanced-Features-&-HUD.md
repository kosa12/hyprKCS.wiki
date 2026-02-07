## Overview
`hyprKCS` extends beyond basic CRUD operations for keybinds, offering advanced tools designed to improve the power-user experience and ensure a reliable, conflict-free configuration.

## hyprKCS HUD (The Wallpaper Overlay)
The HUD is a dedicated, ultra-lightweight overlay designed for persistent reference of keybinds.
*   **Architecture**: Runs as a completely separate process (`hyprkcs --hud`) with its own GTK4 application instance to ensure stability and low resource usage.
*   **Compositor Integration**: Utilizes the `Background` layer via `gtk4-layer-shell`, placing it directly on the wallpaper and ensuring it never intercepts clicks or obscures windows.
*   **Dynamic Synchronization**: Watches `hud.json` for selection changes and `hyprkcs.conf` for style changes, updating its appearance and list instantly without a restart.
*   **Customization**: Supports 4-corner positioning and inherits the global system theme and custom opacity settings.

## Variable Management & Refactoring
`hyprKCS` treats Hyprland variables as first-class citizens, providing a dedicated interface to manage `$mainMod` and other custom definitions.
*   **Smart Refactoring**: When creating a new variable (e.g., `$myTerm = kitty`), the engine can scan all existing keybinds and automatically replace hardcoded instances of `kitty` with `$myTerm`.
*   **Reference Tracking**: Before deleting a variable, the system calculates its "usage count." If the variable is in use, the user is prompted to "inline" the value, replacing references with the literal text to prevent configuration breakage.
*   **Global Renaming**: Renaming a variable automatically updates every file in the configuration tree that references that variable.

## Submap (Mode) Management
The application provides full visibility into Hyprland's submap system, which is often used for modal workflows (e.g., a "Resize" mode).
*   **Submap Wizard**: A multi-step tool that creates the `submap = name` block, defines entry/exit keybinds (including `reset`), and ensures the new mode is correctly integrated into the root configuration.
*   **Usage Analysis**: The settings page displays a list of all defined submaps along with the number of keybinds assigned to each, providing a bird's-eye view of your mode complexity.
*   **Navigation & Scoping**: Setting a "Default Submap" in settings enables smart placement for new keybinds and ensures the main viewer defaults to the mode you spend the most time in.

## Macro Builder (Visual Scripting)
The Macro Builder allows users to create complex, multi-action keybinds without manual shell scripting.
*   **Dispatcher Chaining**: Visually stack multiple Hyprland dispatchers (e.g., `exec` + `movetoworkspace`).
*   **Auto-Formatting**: Automatically generates the correct shell command: `bind = ..., exec, bash -c "hyprctl dispatch ...; hyprctl dispatch ...;"`.
*   **Reversible Parsing**: A sophisticated regex-free parser can decompose existing "bash-c" keybinds back into visual steps, allowing users to edit complex legacy macros within the GUI.

## Conflict Resolution Engine
`hyprKCS` proactively prevents keybind collisions which often lead to silent failures in Hyprland.
*   **Recursive Resolution**: Before comparing two binds, the engine resolves all variables (e.g., `$mainMod`) to their literal values to detect "hidden" conflicts.
*   **Normalization**: Standardizes keys (e.g., `return` vs `enter`) and modifier order to ensure consistent comparison regardless of how they were typed.
*   **The Conflict Wizard**: When a collision is detected during adding/editing, the UI presents a guided panel that:
    *   Identifies exactly which file and line the conflicting bind resides on.
    *   Offers **AI-powered suggestions** (heuristics) for alternative modifier combinations (e.g., suggesting `SUPER + SHIFT` if `SUPER` is taken).

## Integrity & Health Checks
*   **Broken Bind Detection**: Validates the arguments of `exec` and `execr` dispatchers. If a keybind points to a binary or script that doesn't exist in the system `$PATH`, it is flagged with a visual error icon.
*   **Doctor Utility**: The `hyprkcs --doctor` command performs a system-wide audit, checking for:
    *   Hyprland version compatibility.
    *   Write permissions on configuration files.
    *   Presence of required dependencies.
    *   IPC socket availability.

---
[**< UI Architecture**](UI-Architecture.md) | [**Next: CLI & Terminal Integration >**](CLI-Integration.md)
