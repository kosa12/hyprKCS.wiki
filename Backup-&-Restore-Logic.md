## Overview
Safety is a core pillar of `hyprKCS`. Every structural change to the filesystem is preceded by an automated snapshot, ensuring that even complex recursive configuration trees can be recovered instantly.

## The Snapshot Engine
When a backup is triggered (manually or automatically via `autoBackup`), the system performs the following:
1.  **Discovery**: Scans the configuration root (default: `~/.config/hypr`) for all `.conf` files and executable scripts.
2.  **Recursive Capture**: Creates a timestamped directory in `~/.config/hypr/backups/`.
3.  **Preservation**: Copies the entire configuration tree, maintaining directory structures. This ensures that sourced files in subdirectories are backed up alongside the main `hyprland.conf`.

## Visual Diffing Logic
Before restoring a backup, `hyprKCS` provides a "Git-style" comparison view:
*   **The `similar` Crate**: Utilizes the Myers diff algorithm to generate character-accurate differences between the backup and the current file.
*   **Color Coding**: Additions are highlighted in green, while removals are shown in red, allowing users to verify changes before committing to a restore.
*   **Conflict Context**: The diff view shows surrounding lines to provide context for the changes, making it easy to see exactly which keybind or variable is being reverted.

## Automated Retention Policy
To prevent backup bloat, the system implements an optional cleanup logic:
*   **Max Count**: If `maxBackupsEnabled` is active, the app counts existing snapshots.
*   **Rotation**: When the `maxBackupsCount` is exceeded, the system automatically deletes the oldest timestamped directories to make room for new ones.

## Restoration Mechanics
Restoring a backup is an atomic operation:
1.  The current "live" configuration is moved to a temporary `.old` path.
2.  The selected backup is copied into the live directory.
3.  The parser cache is invalidated, triggering an immediate UI refresh.

---