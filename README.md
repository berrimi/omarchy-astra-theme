# Astra

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/astra)

Astra is an OLED-first Omarchy theme built around true black, silver-gray neutrals, and soft celestial accents. Inspired by cosmic diagrams and mythical artifacts, it keeps the desktop minimal while adding subtle color and mystery.

## Preview

![Astra theme preview](preview.png)

## Palette

- **Base:** true black and charcoal
- **Foreground:** silver and off-white
- **Accents:** muted blue, cyan, violet, rose, green, and pale gold

## Intro and live wallpapers

Astra uses Omarchy's built-in motion support. Videos are paired with a still in `backgrounds/` by file name, play silently, and never appear in the background picker. Each one has its own spell:

| File | Plays | What it does |
| --- | --- | --- |
| `backgrounds/intros/01-lunar-reliquary.mp4` | Once, when the theme or this wallpaper is selected | A hexagram spell is drawn stroke by stroke, the circle ignites, the artwork spreads outward like ink, then the lines crumble upward into dust |
| `backgrounds/loops/01-lunar-reliquary.mp4` | Continuously, after the intro | A tall mandorla with moon phases flowing around it, light rising through the artwork, beads climbing dotted columns |
| `backgrounds/loops/07-lunar-astrolabe.mp4` | Continuously, while this wallpaper is selected | An armillary sphere: meridian rings spin around the planet while stars travel along tilted orbits |

Everything is drawn on pure black (`#000000`), so unlit pixels stay off on OLED panels. The intro ends exactly on its still, and each loop starts and ends on it, so the handoffs are seamless.

## Installation

```bash
omarchy theme install https://github.com/berrimi/omarchy-astra-theme
```

## Credits

- **Wallpapers upscaled by:** [@OldJobobo](https://github.com/OldJobobo)

---

Licensed under the [MIT License](LICENSE).
