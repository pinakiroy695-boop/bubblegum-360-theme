# Bubblegum 360

A glossy digital-pop theme for LastWave Desktop. Pink, cherry and cream materials sit over a gradient backdrop sampled from the current artwork, with floating bubbles that move with the beat.

- Type: theme (CSS + script)
- Version: 1.3.3
- API version: 1
- Minimum app version: LastWave 3.0.0
- Variants: Cherry Pop (dark plum, default), Sugar Blush (light cream), Midnight Fizz (near-black berry), Lavender Haze (deep violet), Blue Raspberry (ocean blue), Mint Fizz (deep emerald)
- Custom page: 360° Studio at `/app/bubblegum-360`

## Screenshots

![Home with the 360° rotating song card](previews/home.png)

![Home with the rotating vinyl record and tonearm](previews/vinyl.png)

![360° Studio with the live spectrum and song palette](previews/studio.png)

![Statistics page with activity bars, listening clock and past-year calendar](previews/stats.png)

## Files

| File | Purpose |
| --- | --- |
| `manifest.json` | Theme identity, tags, swatches, variants and preview list |
| `theme.css` | Tokens for all variants, glossy card and console styling, statistics styling, motion guards |
| `theme.js` | Home playback modes, rotating vinyl record, icon controls, live spectrum and preferences |
| `previews/` | 1280 x 720 screenshots of the theme |

## What you get

- Three home playback modes: Reactive Card (default), 360° Rotating Card and Rotating Vinyl. The card flips in 3D and follows the cursor with a soft tilt and glint.
- Vinyl mode shows a spinning record with album art on the label, a sheen, a moving tonearm needle, transport controls, a seek bar, Pause/Resume Vinyl and 0.5×, 1× and 2× speed buttons.
- Artwork-sampled colors flow into the backdrop, cards and glass materials. A 48-band live spectrum from `LastWave.player.onSpectrum` drives bubble motion, glow and player-bar bars.
- A custom glossy playback console, icon-only quick links and an icon pack across the app.
- Statistics page with padded stat tiles, pink gradient activity bars, a filled listening clock, a past-year calendar and full clearance above the player bar.
- Shelf cover artwork tilts in 3D toward the pointer on hover, with a glossy light sweep across the cover. It is off in Performance Mode and with reduced motion.
- The fixed sidebar rail sits flush to the left edge with a rounded right side.
- Six variants: Cherry Pop, Sugar Blush, Midnight Fizz, Lavender Haze, Blue Raspberry and Mint Fizz.
- Motion is reduced or paused when the user prefers reduced motion or turns on Performance Mode.

## Install

1. Copy `themes/bubblegum-360/` into the LastWave plugins folder, or enable it from the Plugin Store.
2. Pick **BUBBLEGUM 360** in Settings > Themes, or pick a variant from the Store card.
3. To switch home playback mode, use the icon buttons on the Home stage or the 360° Studio switches.
4. To show the custom mini player, turn on **Settings > Appearance > Mini player > Use theme for mini player**.

## Notes

- The theme needs LastWave 3.0.0 or newer (theme API 1).
- Fonts load from Google Fonts through `@import` in `theme.css` and fall back to system fonts when offline.
- Preferences are stored with `LastWave.storage(pluginId)`.
- The script returns a cleanup function from its top level and removes listeners, observers, timers and injected nodes.
