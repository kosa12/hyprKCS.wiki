## Overview
`hyprKCS` employs a modern, reactive UI built on **GTK4** and **Libadwaita**. The architecture is designed to remain responsive even with large configuration files, utilizing asynchronous loading, fuzzy-matching filters, and a modular view system.

## The Layer-Shell Foundation
To achieve its "always-available" overlay behavior, `hyprKCS` integrates with `gtk4-layer-shell`.
*   **Layering**: The application runs on the `Overlay` layer, ensuring it appears above standard windows.
*   **Keyboard Interactivity**: Uses `KeyboardMode::OnDemand` to allow standard keybinds to work while the app is open, only capturing focus when the user interacts with search or input fields.
*   **Non-Blocking Integration**: The UI is designed to be transient and high-speed, typically triggered by a user-defined Hyprland keybind.

## Modular View System (Root Stack)
The application utilizes a `GtkStack` as the primary navigation controller, managing several distinct "pages" without requiring separate windows:
1.  **Home**: The main searchable list of keybinds.
2.  **Add/Edit Views**: Dynamic forms for modifying or creating keybinds, with real-time validation for dispatchers and keys.
3.  **Wizards**: Guided multi-step interfaces for complex tasks like "Bulk Replace" or "Conflict Resolution."
4.  **Visual Keyboard**: A custom-drawn interactive layout for discovering available shortcuts.

## Interactive Filtering Engine
The "Home" view features a high-performance filtering pipeline:
*   **Fuzzy Matching**: Integrated with `skim` (SkimMatcherV2) for fast, approximate string matching across modifiers, keys, and descriptions.
*   **Category Tags**: Specialized filters (Workspace, Window, Media, etc.) allow users to isolate subsets of binds based on their dispatcher type.
*   **Custom Search Syntax**: A custom parser for the search entry allows advanced queries like `mod:super action:exec`, which filters the internal `KeybindObject` list based on specific fields.

## Reactive State & Live Reloading
UI state is synchronized with the filesystem and internal logic:
*   **GIO File Monitors**: Watches `hyprland.conf` and its sources. A `glib::timeout` checks for IPC signals from the file watcher to trigger a `reload_keybinds` call, updating the UI model in real-time.
*   **Toast System**: Uses `AdwToastOverlay` to provide non-intrusive feedback for actions like successful backups or saved changes.
*   **Hot Reloading Styles**: The `style.rs` module manages a `GtkCssProvider` that generates CSS on-the-fly based on user settings (opacity, border-radius, font-size).

## Theme Integration: Libadwaita & Omarchy
`hyprKCS` supports deep system integration:
*   **Libadwaita**: Provides the standard "GNOME" look and feel, respecting system-wide light/dark mode preferences.
*   **Omarchy Integration**: A specialized theme engine that parses `colors.toml` files (from Omarchy Linux or manual Hyprland setups) and injects those hex codes directly into the GTK CSS variables, allowing the UI to perfectly match the user's wallpaper-generated color scheme.

---
[**< The Parsing Engine**](Parser-Engine.md) | [**Next: Advanced Features & HUD >**](Advanced-Features.md)
