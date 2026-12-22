# Artiql

Ink-black, quiet and warm. A dark theme for [Omarchy](https://omarchy.org).

![Artiql](preview.png)

## Install

```bash
omarchy theme install https://github.com/dainichiro/omarchy-artiql-theme
```

A light counterpart is available as
[Artiql Light](https://github.com/dainichiro/omarchy-artiql-light-theme).

### Optional: rounded window corners

Omarchy themes only ship colours and media (`omarchy theme install` ignores Lua
for safety). You can turn on rounded corners globally with:

```bash
omarchy hyprland corners rounded
```

Or, for restrained squircle corners matching the Artiql wordmark and loop,
keep corners on the default (`omarchy hyprland corners theme`) and add this to
`~/.config/hypr/looknfeel.lua`:

```lua
hl.config({
  decoration = {
    rounding = 8,
    rounding_power = 3,
  },
})
```

## Backgrounds

The dot-matrix mark (`04-dots`) sits inside the central safe area so the bar
can live on any edge, while `01-loop` bleeds softly across the full frame.

| | |
|---|---|
| `01-loop` | The loop drawn in warm stone on softly lit ink |
| `02-amber` | Airy champagne light, warm gold and brushed stone with fine grain — no logo |
| `03-field` | Soft atmospheric fields of teal, orange and lime — no logo |
| `04-dots` | The logo as a dot matrix, echoing Omarchy's own |

## Palette

| Role | Colour |
|---|---|
| `background` | `#0E0E0C` |
| `lighter_background` | `#1C1B18` |
| `dark_background` | `#080807` |
| `darker_background` | `#000000` |
| `foreground` | `#F0EEEA` |
| `dark_foreground` | `#918D85` |
| `muted` | `#73706A` |
| `accent` | `#9A8E7A` |
| `selection` | `#2E2B25` |
| `red` | `#E8694A` |
| `orange` | `#FF7D06` |
| `yellow` | `#E1E55A` |
| `green` | `#B4CF86` |
| `cyan` | `#8ECEC1` |
| `blue` | `#93A9BF` |
| `magenta` | `#C6A3B7` |

## About the name

*artiql* is woven from four words — **question**, **circle**, **art** and
**article**: asking questions, holding many perspectives, making things
together, and sharing what we learn. This theme is a small piece of that
practice, made by people at [Artiql](https://artiql.jp).

## License

Theme configuration and non-logo wallpapers (`02-amber.jpg`, `03-field.jpg`)
are MIT licensed. The Artiql name, logo and the images derived from them are
covered by [BRAND-ASSETS.md](BRAND-ASSETS.md).
