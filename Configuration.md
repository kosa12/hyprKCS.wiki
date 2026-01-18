You can customize hyprKCS by modifying `~/.config/hyprkcs/hyprkcs.conf`.

## Options Reference

| Option | Description | Default |
| --- | --- | --- |
| `width` | Window width (px) | `700` |
| `height` | Window height (px) | `500` |
| `opacity` | Background opacity (0.0 - 1.0) | `1.0` |
| `fontSize` | Application font size | `0.9rem` |
| `borderSize` | Window border thickness | `1px` |
| `borderRadius` | Corner radius | `12px` |
| `showSubmaps` | Show "Submap" column | `false` |
| `showArgs` | Show "Arguments" column | `true` |
| `showFavorites` | Show "Favorites" column | `true` |
| `showDescription` | Show parsed comments as descriptions | `false` |
| `alternatingRowColors` | Striped rows in list | `true` |
| `defaultSort` | Initial sorting column | `key` |
| `autoBackup` | Backup config on save | `true` |
| `maxBackupsEnabled` | Limit number of backups | `false` |
| `maxBackupsCount` | Max backups to keep | `10` |

## Example Config

```ini
# Window dimensions
width = 1000px
height = 800px

# Appearance
opacity = 0.95
fontSize = 10pt
borderSize = 2px
borderRadius = 10px
alternatingRowColors = true
shadowSize = 0 4px 24px rgba(0,0,0,0.4)

# UI Elements
showSubmaps = false
showArgs = true
showFavorites = true
defaultSort = mods
showDescription = true

# Behavior
autoBackup = true
maxBackupsEnabled = true
maxBackupsCount = 20

# Spacing
monitorMargin = 20px
rowPadding = 5px
```
