# end4-border-sync

## This is not going to be updated, since I use end4- pC now, and I've switched to quicksync.

Daemon that watches for wallpaper changes on `illogical-impulse` and syncs
window borders + fastfetch colors to match.

## how it works

1. Reads the current wallpaper path from quickshell state
2. Extracts the dominant color using Material You's color scoring
   (source color, not the harmonized primary — so it actually matches
   the wallpaper)
3. Applies it as `active_border` / `inactive_border` via `hyprctl eval`
   (Hyprland 0.55 Lua parser compatible)
4. Pings the border (brief 4px → 1px pulse)
5. Writes a fastfetch config with the accent color, lightened if too dark
   for the terminal background
6. Loops, re-applying on every wallpaper switch

## files

| file | purpose |
|------|---------|
| `~/.local/bin/end4-border-sync` | the script |
| `~/.cache/end4-border-sync/` | cache dir (source color, last wallpaper) |
| `~/.config/hypr/hyprland/execs.lua` | autostart (if added) |

## usage

```sh
end4-border-sync            # run as daemon (loop + wallpaper watch)
end4-border-sync --once     # one-shot, no loop
end4-border-sync --dry-run  # print what would be done
end4-border-sync -h         # help
```

## daemon

Launched from `execs.lua`:

```lua
exec("end4-border-sync")
```

On startup it applies the current wallpaper immediately, then polls
`path.txt` every second for changes.

## color logic

- **Border** — raw source color from the image (via M3 scoring)
- **Fastfetch** — same color, lightened toward white if perceived
  luma < 155, so the logo is readable on dark terminals
- **Fallback** — ImageMagick histogram if the M3 venv isn't available

## requirements

- `hyprctl` (part of Hyprland)
- Python 3 with Material You color utilities (in the quickshell venv)
- ImageMagick (`convert`) for fallback path
