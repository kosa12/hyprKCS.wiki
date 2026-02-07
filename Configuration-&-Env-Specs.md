## Overview
`hyprKCS` follows the XDG Base Directory Specification for its configuration storage. All user-specific settings are stored in `~/.config/hyprkcs/`, while the primary compositor configuration is read from `~/.config/hypr/`.

## Environment Variables
Environment variables can be used to override default behaviors, which is particularly useful for debugging or unique setup environments:
*   **`HYPRKCS_CONFIG`**: Overrides the path to the `hyprland.conf` file or its parent directory.
*   **`HYPRLAND_INSTANCE_SIGNATURE`**: (Required/Automatic) Used to locate the Hyprland IPC socket.
*   **`GDK_BACKEND=wayland`**: Forces GTK to use the Wayland backend (essential for Layer-Shell).
*   **`GDK_SCALE`**: Can be used to manually set the HiDPI scaling factor if compositor auto-detection fails.

## Configuration File: `hyprkcs.conf`
The application's UI and behavior are controlled by an INI-style configuration file at `~/.config/hyprkcs/hyprkcs.conf`.

### 1. Window & Appearance
*   **`width` / `height`**: Initial dimensions of the management window (e.g., `800px`).
*   **`opacity`**: Controls the transparency of the window background (`0.0` to `1.0`).
*   **`borderRadius`**: The corner radius of the UI elements and main window.
*   **`fontSize`**: Global font size for the application (supports `rem` or `px`).
*   **`theme`**: Set to `Adwaita` (default) or `Omarchy` (for automatic color synchronization).

### 2. UI Behavior
*   **`showSubmaps`**: Boolean to toggle the visibility of the "Submap" column in the main list.
*   **`showArgs`**: Toggles visibility of the "Arguments" column.
*   **`defaultSort`**: Determines the initial sorting column (`mods`, `key`, `dispatcher`, etc.).
*   **`keyboardLayout`**: Set to `AUTO` (detect from system) or a specific code (`ANSI`, `ISO`, `JIS`, `ABNT2`, `HU`) to force a visual keyboard shape.

### 3. Data Management
*   **`autoBackup`**: If `true`, a full configuration snapshot is taken before every write operation.
*   **`maxBackupsEnabled`**: Enables automatic rotation/cleanup of old backups.
*   **`maxBackupsCount`**: The number of historical snapshots to retain before deleting the oldest.
*   **`alternativeConfigPath`**: A permanent UI-level override for the Hyprland config location.
*   **`alternativeBackupPath`**: Allows storing backups on a separate drive or directory (e.g., a cloud-synced folder).

## File System Map
*   **`~/.config/hyprkcs/hyprkcs.conf`**: Main UI and behavior settings.
*   **`~/.config/hyprkcs/favorites.json`**: Pinned keybind identifiers.
*   **`~/.config/hyprkcs/hud.conf`**: Specific configuration for the Wallpaper HUD (position, selected binds).
*   **`/tmp/hyprkcs-hud.pid`**: Stores the process ID of the active HUD instance to prevent duplicates.

---