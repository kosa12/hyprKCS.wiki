# Installation

hyprKCS supports multiple installation methods. Choose the one that fits your system best.

## Arch Linux (AUR)

You can install `hyprkcs-git` from the AUR using your favorite AUR helper (e.g., `yay` or `paru`).

```bash
yay -S hyprkcs-git
```

## Nix

Run directly from the flake:

```bash
nix run github:kosa12/hyprKCS
```

## Building from Source

### Prerequisites
Ensure you have the following installed:
*   Rust (stable)
*   Cargo
*   GTK4 development headers (e.g., `gtk4` package)
*   `libadwaita` (optional but recommended for themes)

### Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/kosa12/hyprKCS.git
    cd hyprKCS
    ```

2.  **Build and Install (Using Make):**
    ```bash
    make
    sudo make install
    ```

3.  **Build (Using Cargo):**
    ```bash
    cargo build --release
    # Binary located at ./target/release/hyprKCS
    ```
