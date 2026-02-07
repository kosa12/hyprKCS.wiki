## Overview
`hyprKCS` features a hybrid theming engine that combines the standard **Libadwaita** stylesheet with a custom **CSS Injection** system. This allows the application to remain visually consistent with the GNOME ecosystem while offering deep customization for Hyprland users.

## Omarchy Synchronization
For users of the **Omarchy** ecosystem (or those with a compatible `colors.toml`), `hyprKCS` can automatically mirror the system's color palette:
*   **Parser**: The app searches for `colors.toml` in `~/.config/omarchy/` or `~/.config/hypr/`.
*   **Variable Injection**: Hex codes for `bg`, `fg`, and `accent` are extracted and injected into the GTK CSS provider as `@define-color` variables.
*   **Reactive Updates**: The system watches the `colors.toml` file for changes. When a user changes their wallpaper (triggering a color regeneration), `hyprKCS` reloads its styles instantly without a restart.

## CSS Provider Architecture
The styling logic is managed via two distinct `GtkCssProvider` instances:
1.  **System Provider**: Loads the standard `gtk-4.0/gtk.css` from the user's config directory to respect global GTK themes.
2.  **Application Provider**: Dynamically generates a stylesheet based on the `hyprkcs.conf` settings. This provider handles:
    *   **Opacity**: Applying alpha channels to the main window content.
    *   **Border Radius**: Setting the curvature of keycaps and containers.
    *   **Font Scaling**: Calculating the monospace sizes for the keybind list.

## Custom CSS Overrides
Advanced users can further customize the UI by adding styles to their system `gtk.css`. `hyprKCS` uses specific CSS classes that can be targeted:
*   `.key-label` / `.mod-label`: Style the "keycap" look of the shortcuts.
*   `.dispatcher-label`: Style the Hyprland action names.
*   `.keyboard-key`: Target the buttons in the Visual Keyboard.
*   `.hud-container`: Customize the appearance of the Wallpaper HUD.

---