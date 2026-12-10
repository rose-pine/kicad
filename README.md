<p align="center">
    <img src="https://github.com/rose-pine/rose-pine-theme/raw/main/assets/icon.png" width="80" />
    <h2 align="center">Rosé Pine for KiCad</h2>
</p>

<p align="center">All natural pine, faux fur and a bit of soho vibes for the classy minimalist</p>

## Usage

1. Download your preferred variant from [`dist`](dist)
2. In KiCad, open Preferences and select Colors under Schematic Editor
3. Click `Open Theme Folder` (`Reveal Themes in Finder` on macOS) and copy the downloaded file there
4. Restart KiCad
5. Return to Colors and select `Rosé Pine`, `Rosé Pine Moon` or `Rosé Pine Dawn` from the Theme dropdown

Each KiCad editor has its own theme setting, so repeat the last step for PCB Editor and any others you use.

Tested with KiCad 10. These themes colour the editor canvas; KiCad's menus and toolbars follow your system appearance.

## Gallery

### Rosé Pine

<img alt="Rosé Pine with KiCad" src="assets/rose-pine.png" />

### Rosé Pine Moon

<img alt="Rosé Pine Moon with KiCad" src="assets/rose-pine-moon.png" />

### Rosé Pine Dawn

<img alt="Rosé Pine Dawn with KiCad" src="assets/rose-pine-dawn.png" />

## Thanks to

- [quentinlintz](https://github.com/quentinlintz)

## Contributing

<!-- BLOOM_BUILD_START -->
This theme was built using [bloom](https://github.com/rose-pine/rose-pine-bloom):

```sh
bloom build template.json --output dist --prefix $ --format rgb
```
<!-- BLOOM_BUILD_END -->
