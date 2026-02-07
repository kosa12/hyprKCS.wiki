## Prerequisites
Before installing `hyprKCS`, ensure your system meets the following requirements:
*   **Operating System**: Linux (specifically designed for Hyprland).
*   **Display Protocol**: Wayland (required for Layer-Shell surfaces).
*   **GTK Libraries**: GTK 4.10+ and Libadwaita 1.4+ are highly recommended for the best experience.

## Package Managers

### Arch Linux (AUR)
`hyprKCS` is available in the Arch User Repository as `hyprkcs-git`.
```bash
# Using yay
yay -S hyprkcs-git

# Using paru
paru -S hyprkcs-git
```

### Nix / NixOS
The project includes a `flake.nix` for easy integration with Nix-based systems.

**Run temporarily:**
```bash
nix run github:kosa12/hyprKCS
```

**Add to your system configuration:**
If using Flakes, add the following to your `inputs`:
```nix
inputs.hyprkcs.url = "github:kosa12/hyprKCS";
```
Then add `inputs.hyprkcs.packages.${system}.default` to your `environment.systemPackages`.

### Rust (Crates.io)
If you have the Rust toolchain installed, you can install directly from Crates.io:
```bash
cargo install hyprKCS
```
*Note: Ensure you have the GTK4 and Libadwaita development headers installed on your system first.*

## Building from Source

### Dependencies
To build `hyprKCS` from source, you will need the following development packages:
*   **Fedora**: `gtk4-devel`, `libadwaita-devel`, `gtk4-layer-shell-devel`, `rust`, `cargo`, `pkgconf-pkg-config`
*   **Ubuntu/Debian**: `libgtk-4-dev`, `libadwaita-1-dev`, `libgtk4-layer-shell-dev`, `rustc`, `cargo`, `pkg-config`
*   **Arch**: `gtk4`, `libadwaita`, `gtk4-layer-shell`, `rust`, `cargo`, `pkgconf`

### Using Make (Recommended)
The provided Makefile automates the build and installation process, including icons and desktop entries.
```bash
git clone --depth=1 https://github.com/kosa12/hyprKCS.git
cd hyprKCS
make
sudo make install
```

### Manual Cargo Build
```bash
cargo build --release
# Binary will be at target/release/hyprkcs
```

## Post-Installation

### Desktop Integration
The `make install` command automatically handles the following:
*   **Binary**: Installs to `/usr/local/bin/hyprkcs`.
*   **Desktop Entry**: Installs to `/usr/local/share/applications/hyprkcs.desktop`.
*   **Icon**: Installs a scalable SVG to `/usr/local/share/icons/hicolor/scalable/apps/hyprkcs.svg`.

### Verifying Installation
After installation, you can verify your environment using the built-in diagnostic tool:
```bash
hyprkcs --doctor
```

---
