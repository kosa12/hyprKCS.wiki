## Overview
**hyprKCS** (Hyprland Keybind Configuration System) is a high-performance, safety-oriented graphical manager for Hyprland keybindings. Unlike simple text-based viewers, hyprKCS implements a sophisticated AST-like parsing engine to handle complex configuration trees, variables, and sourced files, providing a robust interface for both viewing and modifying the desktop environment's behavior.

Built with **Rust** and **GTK4/Libadwaita**, it adheres to modern Linux desktop standards while leveraging the performance and memory safety of the Rust ecosystem.

## Core Philosophy
1.  **Non-Destructive Management**: Every modification is preceded by automated backup logic. The system preserves user comments, indentation, and file structures where possible, or provides clear diffs when structural changes are necessary.
2.  **Context Awareness**: The application understands Hyprland's internal logic, including variable resolution, submap scoping, and dispatcher validation.
3.  **Performance at Scale**: Optimized for configurations with hundreds of keybinds across dozens of sourced files. Searching and filtering are handled via fuzzy-matching algorithms in memory.
4.  **Accessibility & UX**: Utilizes the `gtk4-layer-shell` to run as an overlay, ensuring it is always available via a hotkey without cluttering the window stack.

## Technical Stack
*   **Language**: Rust (Edition 2021)
*   **UI Framework**: GTK4 & Libadwaita (utilizing modern widgets like `AdwViewStack`, `AdwEntryRow`, and custom drawing for the Visual Keyboard).
*   **Compositor Integration**: `gtk4-layer-shell` for overlay positioning and `hyprctl` for real-time interaction (macros/diagnostics).
*   **Config Handling**: Custom recursive parser with `glob` support for `source` directives.
*   **State Management**: In-memory representation of the configuration tree, synchronized with the filesystem via `notify` for live-reloading.

## System Architecture (High Level)
hyprKCS operates in three primary layers:
1.  **The Parser Core**: Recursively walks the `hyprland.conf` tree, resolving variables and identifying `bind`, `bindd`, `binde`, etc., into a unified `Keybind` object model.
2.  **The UI Engine**: A reactive interface built on Libadwaita that maps the internal object model to searchable, filterable lists and interactive components (like the Macro Builder).
3.  **The CLI Utility**: A lightweight entry point that shares the parser logic to provide terminal-based searching and diagnostic tools (`--doctor`).

## References & Documentation
- **Hyprland Documentation**: [Wiki - Keybinds](https://wiki.hyprland.org/Configuring/Binds/) & [Configuring Hyprland](https://wiki.hyprland.org/Configuring/Configuring-Hyprland/)
- **GTK4 Development**: [GTK4 API Reference](https://docs.gtk.org/gtk4/)
- **Libadwaita**: [Libadwaita Documentation](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/)
- **Rust Language**: [The Rust Programming Language](https://www.rust-lang.org/)
- **Layer Shell**: [gtk4-layer-shell Repository](https://github.com/wmww/gtk4-layer-shell)

[**Next: The Parsing Engine & Configuration Tree >**](Parser-Engine.md)
