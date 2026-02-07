## Overview
The heart of `hyprKCS` is its recursive configuration parser, designed to transform a flat text file into a multi-dimensional, searchable, and editable data structure. The engine is built for accuracy, supporting Hyprland's specific syntax, variables, and cross-file inclusion.

## Recursive Tree Resolution
Hyprland allows splitting configurations across multiple files using the `source = [PATH]` directive. `hyprKCS` handles this through a recursive walking algorithm:
*   **Glob Support**: Recognizes and expands path globs (e.g., `source = ~/.config/hypr/conf.d/*.conf`).
*   **Variable Expansion in Paths**: Paths containing variables (e.g., `source = $hypr/my-binds.conf`) are resolved before expansion.
*   **Circular Reference Protection**: Implements a `HashSet` of visited paths to prevent infinite recursion in complex configurations.

## The Variable Engine
`hyprKCS` implements a two-pass variable resolution system:
1.  **Collection**: On the first pass, all `$[name] = [value]` declarations are extracted and stored in a `HashMap`.
2.  **Resolution**: When parsing keybinds, the engine performs longest-match replacement to ensure `$mainModAlt` is correctly resolved even if `$mainMod` is also defined.
3.  **Context-Aware Inlining**: When a variable is deleted, the engine can "inline" its value into every keybind that referenced it, ensuring the configuration remains functional.

## Keybind Object Model
Every keybind is parsed into a `Keybind` struct (represented as a `KeybindObject` in the GTK layer):
*   **Flags**: Supports standard `bind`, `binde` (repeat), `bindl` (locked), `bindm` (mouse), `bindr` (release), and the specialized `bindd` (with description).
*   **Scoping**: Automatically assigns a `submap` context to keybinds based on the `submap = [NAME]` blocks they reside in.
*   **Metadata**: Tracks the exact `file_path` and `line_number` to enable precise, non-destructive editing.

## Performance Optimization: Caching & Invalidation
To maintain UI responsiveness, `hyprKCS` employs a sophisticated caching layer:
*   **The Global Cache**: Stores the parsed `Keybind` objects and variable maps in an `Arc<Mutex<Option<CacheState>>>`.
*   **Smart Invalidation**: Before every UI update, the system performs a "cheap" check of the `mtime` (modified time) and `size` of all loaded files. The cache is only invalidated and the parser re-run if a change is detected on disk.
*   **Live Reloading**: Utilizes the `notify` crate to watch the configuration directory, triggering an invalidation and UI refresh the moment a user manually edits a file.

## Input & Gesture Configuration
Beyond keybinds, the engine specifically targets the `input { ... }` block:
*   **Block Parsing**: Uses a stateful depth-tracking parser to extract and modify values within the nested `input` scope without disturbing other configuration blocks.
*   **Migration Logic**: Handles the transition to Hyprland v0.51+ by migrating legacy `gestures { ... }` blocks to the new top-level `gesture = ...` syntax automatically.

---
[**< Home**](Home.md) | [**Next: UI Architecture & Interactive Components >**](UI-Architecture.md)

*hyprKCS is licensed under the [GPL-3.0 License](https://github.com/kosa12/hyprKCS/blob/master/LICENSE).*
