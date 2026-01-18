The search bar supports powerful filtering tags. You can combine multiple tags to narrow down results.

## Supported Tags

*   `mod:` or `mods:` -> Filter by modifier keys.
*   `key:` -> Filter by specific key.
*   `action:`, `act:`, `disp:` -> Filter by dispatcher (e.g., `exec`, `workspace`).
*   `arg:` or `args:` -> Filter by arguments.
*   `desc:` -> Filter by description (comments).

## Examples

*   **Find all binds using the Super key:**
    `mod:super`
*   **Find execution commands:**
    `action:exec`
*   **Find "Q" key binds:**
    `key:q`
*   **Complex Query:**
    `mod:super action:workspace key:1` (Finds Super+1 workspace switch)
