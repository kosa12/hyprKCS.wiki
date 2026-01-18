# Troubleshooting

## GPG Key Import Issues (AUR)

If you see `gpg: keyserver receive failed` when installing from AUR:

**Fix:** Import the developer PGP key manually.

```bash
gpg --keyserver keyserver.ubuntu.com --recv-keys D2059131FDE2EECC7C90A549F2CB939C8AA67892
```

## Config Not Found

If hyprKCS cannot find your config:
1.  Ensure it is at `~/.config/hypr/hyprland.conf`.
2.  Or use the CLI override: `hyprkcs --config <path>`.

## "Unknown Dispatcher" in Logs

This usually means you have a custom dispatcher or plugin. hyprKCS still parses it, but autocomplete might not suggest it.
