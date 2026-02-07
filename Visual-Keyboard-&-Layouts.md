## Overview
The Visual Keyboard Map is an interactive feature designed to help users discover available shortcuts and visualize their current configuration across different modifier combinations and submaps.

## Layout Detection & Support
`hyprKCS` intelligently adapts to the user's physical hardware:
*   **Automatic Detection**: The app reads the `kb_layout` from the Hyprland `input { ... }` block and maps it to a corresponding physical shape.
*   **Supported Layouts**:
    *   **ANSI**: Standard US layout.
    *   **ISO**: UK, European, and International layouts (detects `gb`, `de`, `fr`, etc.).
    *   **JIS**: Japanese layout (detects `jp`).
    *   **ABNT2**: Brazilian layout (detects `br`).
    *   **HU**: Hungarian layout (detects `hu`), specifically handling the swapped Y/Z and unique vowel placements.

## Interactive Discovery Engine
The keyboard view is more than a static image; it's a reactive explorer:
*   **Modifier Matrix**: Users can toggle `SUPER`, `SHIFT`, `CTRL`, and `ALT` independently. The engine instantly resolves the configuration to highlight keys that are bound to that specific combination.
*   **Submap Isolation**: Use the dropdown to see how your keyboard changes when entering specific modes like "Resize" or "Passthrough."
*   **Action Tooltips**: Hovering over a highlighted (accent-colored) key reveals the dispatcher and arguments currently assigned to it.
*   **Free Key Detection**: Unhighlighted keys represent available "real estate" for new keybindings, significantly reducing the trial-and-error of configuration.

## Technical Implementation
*   **Normalization**: The engine uses a standard `normalize()` function to ensure that `Super_L` and `Super_R` are treated consistently, and that key codes (like `mouse:272`) are resolved to their logical equivalents where possible.
*   **Homogeneous Grid**: The UI is built using a `GtkGrid` with homogeneous spacing, using fractional width cells to accurately represent different keycap sizes (e.g., a 2.25u Shift key).

