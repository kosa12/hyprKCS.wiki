## General Questions

### Why does hyprKCS run as an overlay (Layer-Shell)?
`hyprKCS` is designed as a "cheat sheet" and quick-editor. By running as a Layer-Shell surface, it can appear instantly over your current workspace without being treated as a standard window. This allows you to reference your keybinds without losing your window focus or shifting your layout.

### Does hyprKCS support multiple configuration files?
Yes. The parsing engine recursively follows `source = [PATH]` directives. It supports absolute paths, tilde expansion (`~/`), and even glob patterns (e.g., `source = ~/.config/hypr/conf.d/*.conf`).

### How safe is it to edit my config through the UI?
Very safe. `hyprKCS` implements an "Atomic Write" strategy preceded by an automated backup of your entire `~/.config/hypr` directory. If a write operation fails or creates an invalid configuration, you can use the **Restore** menu to revert the entire tree to a previous timestamped snapshot.

## Features & Usage

### What is the "Visual Keyboard" for?
It's a discovery tool. By toggling modifiers like `SUPER` or `SHIFT`, the keyboard highlights keys that are already bound. This makes it easy to find "free" keys for new shortcuts without trial-and-error.

### What are "Macros" in hyprKCS?
Macros allow you to chain multiple Hyprland dispatchers into a single keybind. For example, you can create a bind that moves a window to a workspace AND switches to that workspace simultaneously. `hyprKCS` handles the complex shell-formatting (`bash -c "hyprctl dispatch ..."`) for you.

### Why is there a separate HUD process?
The Wallpaper HUD (`hyprkcs --hud`) is designed to be ultra-minimal and persistent. By running it as a separate process, it stays on your wallpaper even when you close the main management UI, consuming negligible system resources.

## Troubleshooting

### Why can't I save my changes on NixOS?
If your configuration is managed via Nix (e.g., Home Manager) and resides in the `/nix/store`, the filesystem is read-only. `hyprKCS` cannot modify these files. 
*   **Workaround**: Use the **Export** feature to generate a Markdown file of your changes, then manually update your `.nix` configuration.

### Why isn't the HUD visible on my screen?
The HUD sits on the `Background` layer. Some wallpaper managers (like `swww` or `hyprpaper`) or other bars might be configured to use a higher z-index on the same layer. Try toggling the "Layer" or "Position" settings in **Settings > Wallpaper HUD**.

### I added a keybind but it doesn't work. Why?
1.  **Conflict**: Check if the keybind is already used. The UI will show a yellow warning icon if a conflict is detected.
2.  **Submap**: Ensure you aren't currently inside a specific `submap` (mode) that ignores global binds.
3.  **Broken Path**: If your bind uses `exec`, the UI will show a red exclamation mark if the binary or script cannot be found in your system `$PATH`.

---
