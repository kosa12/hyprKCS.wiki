## The Doctor Utility (`--doctor`)
The "Doctor" is a built-in diagnostic suite designed to verify the application's runtime environment. When a user reports an issue, this is the primary tool for isolation.

### Audit Checklist
1.  **Wayland Session**: Verifies `XDG_SESSION_TYPE`. Since `gtk4-layer-shell` only functions under Wayland, the app will fail or lose its overlay capabilities on X11.
2.  **Instance Signature**: Checks for `HYPRLAND_INSTANCE_SIGNATURE`. This environment variable is set by the Hyprland compositor and is required for `hyprctl` IPC communication.
3.  **GTK/Libadwaita Runtime**: Confirms the version of the linked libraries. `hyprKCS` utilizes features like `AdwEntryRow` or specific CSS providers that require modern versions (GTK 4.10+).
4.  **IPC Availability**: Tests connectivity to the Hyprland socket by executing a non-destructive `hyprctl version` command.

## Common Environment Issues

### 1. Scaling & HiDPI
On high-density displays, the GTK4 interface might appear too small or blurry if the compositor scaling isn't communicated correctly.
*   **Symptom**: The window is tiny or misplaced on the screen.
*   **Fix**: Ensure your Hyprland monitor rule includes the correct scaling factor (e.g., `monitor=DP-1,highres,auto,2`). Alternatively, set `GDK_SCALE=2` before launching `hyprkcs`.

### 2. Permissions & Dotfile Managers
Many users manage their configurations using tools like **GNU Stow**, **Chezmoi**, or **Home Manager (Nix)**.
*   **Symlinks**: `hyprKCS` follows symlinks to the source file. If the target of the symlink is read-only (common with Nix or system-protected files), the app will display a "Read-Only" warning and saving will fail.
*   **NixOS Users**: Because `/nix/store` is immutable, the "Save" feature cannot modify your Nix-managed configuration. It is recommended to use the app as a **Visual Viewer** or use the **Markdown Export** feature to capture changes and manually port them to your `.nix` files.

### 3. Layer Shell Conflicts
`hyprKCS` competes with other "Layer Shell" applications (like `swww`, `waybar`, or `hyprpaper`) for screen real estate and input focus.
*   **Z-Index Issues**: If the HUD or main window is hidden, another background/overlay app might be "stealing" the layer. The `hyprkcs.conf` (Settings) allows you to toggle between `Overlay` and `Top` layers to resolve these conflicts.

### 4. GPU Drivers (NVIDIA)
Like many GTK4/Wayland applications, NVIDIA users might experience flickering or crashes if their drivers are outdated or `gbm` is misconfigured.
*   **Recommendation**: Use the latest proprietary drivers and ensure `WLR_NO_HARDWARE_CURSORS=1` is set if you experience cursor invisibility when the overlay is active.

---
[**< Development & Testing**](Development-Testing.md) | [**Next: Configuration & Env Specs >**](Configuration-Spec.md)
