# Credits & Licenses

## Audio Assets (v0.3.2)

All dice sounds below are real recordings released under Creative Commons Zero (CC0 1.0 Universal) — https://creativecommons.org/publicdomain/zero/1.0/ — which permits commercial use without attribution. Credit is given anyway.
Freesound originals require a login to download, so the public HQ preview MP3 of each sound was used as the source, then trimmed, softened and inlined as base64 MP3.

### 摇骰子声音 candidates (settings → 摇骰子声音)
- **闷声摇骰** (default) — "Dice (6) shake fast in cup closed.wav"
  - Author: 2BACH
  - Source: https://freesound.org/people/2BACH/sounds/185981/
  - License: CC0 1.0 (shown on the source page). The page does not name the cup material.
- **皮盅** — "Cachos y dados.mp3" (description: "The sounds of dices in a leather cup")
  - Author: Frankail
  - Source: https://freesound.org/people/Frankail/sounds/151165/
  - License: CC0 1.0 (shown on the source page)
- **塑料杯** — "dice_shake.wav" (description: "shaking dice in a plastic cup")
  - Author: mackxd
  - Source: https://freesound.org/people/mackxd/sounds/529816/
  - License: CC0 1.0 (shown on the source page)
- **玻璃盅** — "Games, misc, dice, plastic_dice, glass, container, shake, rattle"
  - Author: Oldome
  - Source: https://freesound.org/people/Oldome/sounds/853759/
  - License: CC0 1.0 (shown on the source page). Glass container, not ceramic; no CC0 ceramic-cup recording was found.

### 落桌
- **Dice landing** — `diceThrow2.ogg` from Casino Audio by Kenney Vleugels (Kenney.nl), softened in v0.3.2
  - Source: https://kenney.nl/assets/casino-audio (pack License.txt: Creative Commons Zero, CC0)
  - License: CC0 1.0

### Previous shake sound (v0.3.1, replaced)
- `dieShuffle2.ogg` from Kenney Casino Audio (CC0), https://kenney.nl/assets/casino-audio

Processing for every clip: high-pass ~70 Hz, low-pass 5.5–6.5 kHz, gentle high-shelf cut, 20–30 ms fade-in, 80–110 ms fade-out, peak normalized to about -6.5 dBFS, mono MP3 64 kbps.

## Other Assets
- All UI graphics, dice SVG faces, and other UI sound effects (score chimes, error blip, bank, bust, turn change, win/lose) are original inline SVG / WebAudio synthesis created for this project.

## Button click sounds (v0.4.1: wooden taps)

- **继续扔 click** — `assets/button-click-continue.mp3` / `.wav`: finger tap on wood, from "finger tap table counter wood various.wav" at about 0.617 s
- **收手存分 click** — `assets/button-click-bank.mp3` / `.wav`: a different finger tap on wood from the same recording, at about 1.637 s
  - Author: kyles
  - Source: https://freesound.org/people/kyles/sounds/452621/
  - License: CC0 1.0 (shown on the source page). Real recording of a finger tapping wood.
  - Processing: cut a 75 ms clip starting just before each tap, high-pass 120 Hz, low-pass 6 kHz, 1.5 ms fade-in, 30 ms fade-out, peak −14 dBFS, mono MP3 64 kbps. Played at gain 0.55 (CONFIG.buttonClick).
- Previous (v0.3.4–v0.4.0, replaced in v0.4.1): Kenney UI Audio `click2.wav` / `rollover2.wav`, CC0, https://kenney.nl/assets/ui-audio. These were generic UI clicks, not clearly wooden.

## Cup sounds (v0.4.0) — files in `assets/cups/`

| File | Used for | Source | Author | License |
|---|---|---|---|---|
| `muffled-shake.mp3/.wav` | 闷声摇骰 (default) | "Dice (6) shake fast in cup closed.wav" https://freesound.org/people/2BACH/sounds/185981/ | 2BACH | CC0 1.0 |
| `leather-shake.mp3/.wav` | 皮盅 | "Cachos y dados.mp3" https://freesound.org/people/Frankail/sounds/151165/ | Frankail | CC0 1.0 |
| `plastic-shake.mp3/.wav` | 塑料杯 | "dice_shake.wav" https://freesound.org/people/mackxd/sounds/529816/ | mackxd | CC0 1.0 |
| `land-default.mp3/.wav` | landing for all cups except 水晶盅 | `diceThrow2.ogg`, Kenney Casino Audio https://kenney.nl/assets/casino-audio | Kenney | CC0 1.0 |
| `glass-shake.mp3/.wav` | 玻璃盅 (replaces the v0.3.2 glass clip) | "Games, misc, dice, plastic_dice, glass, container, shake, rattle" https://freesound.org/people/Oldome/sounds/853759/ | Oldome | CC0 1.0 |
| `wood-shake.mp3/.wav` | 木盅 (v0.4.1) | "Games, misc, dice, plastic-dice, twenty-sided, shake-in-wooden-cup, roll-on-wooden-board, dice-x3", shake fragment 6.80–8.22 s only. https://freesound.org/people/Oldome/sounds/854521/ | Oldome | CC0 1.0 |
| `wood-shake-processed.mp3/.wav` | 木盅（加工版）, comparison option | Processed from the 2BACH muffled recording above (not a real wooden-cup recording); this was `wood-shake` in v0.4.0 | 2BACH + processing for this project | CC0 1.0 (source) |
| `crystal-shake.mp3/.wav` | 水晶盅 shake | Layer: mackxd plastic-cup shake (above) + "Wind Chime Gentle.mp3" https://freesound.org/people/_natiKatz/sounds/530603/ | mackxd, _natiKatz | CC0 1.0 |
| `crystal-land.mp3/.wav` | 水晶盅 landing | Layer: Kenney `diceThrow2.ogg` landing (above) + "OWI_Crystal class ping.wav" https://freesound.org/people/matthewHoldenSound/sounds/542561/ | Kenney, matthewHoldenSound | CC0 1.0 |

Processing notes:
- **glass-shake**: the v0.3.2 softened Oldome glass clip plus a light synthetic reverb (decaying filtered noise impulse, decay ~0.32 s, ~20% wet; the reverb is generated, not recorded), low-pass 6.5 kHz, fades, peak −7 dBFS.
  Other glass candidates compared: "dice in a glass bowl.wav" by digital.arts.MA, https://freesound.org/people/digital.arts.MA/sounds/626203/ (CC0) — real dice in glass, but very bright/harsh (about 70–80% of energy above 6 kHz, centroid ~7–8 kHz). Not dice, so not used: glass jar / bead rattles such as Vrymaa "Glass + Beads - Rattle" (freesound 785119).
- **wood-shake (v0.4.1)**: real wooden-cup recording by Oldome (CC0). The source file contains alternating shakes in the wooden cup and louder rolls on a wooden board. Only the shake fragment from 6.80 s to 8.22 s was used; it is one continuous shake with many small rattles (about 24 onsets) and no board-roll impact. It was not looped or joined. Processing: high-pass 90 Hz, low-pass 5.5 kHz, peaking EQ +3.5 dB at 450 Hz and +2 dB at 250 Hz, 25 ms fade-in, 120 ms fade-out, trimmed to 1.15 s, peak −6.5 dBFS (same as the other cups).
  The louder, short events in the source (for example around 1.9 s, 8.5 s, 16.6 s, 21.6 s, 24.1 s, 30.9 s and 38.2 s, peaks about −18 to −21 dB) were treated as the rolls on the wooden board and not used.
- **wood-shake-processed**: the v0.4.0 木盅 sound, kept for comparison. Made from the softened 闷声摇骰 clip: peaking EQ +4.5 dB at 420 Hz and +2.5 dB at 230 Hz, short resonances (comb filters at 520 Hz and 310 Hz), low-pass 5.5 kHz, fades, peak −6.5 dBFS.
- **crystal-shake**: plastic-cup shake as the bed, with 11 short grains cut from the _natiKatz wind-chime recording scattered across ~1 s (each grain high-passed 1.2 kHz, low-passed 6.5 kHz, faded), light synthetic reverb, fades, peak −8 dBFS.
- **crystal-land**: the matthewHoldenSound crystal ping (high-passed 600 Hz, low-passed 6.5 kHz) over the softened Kenney landing at lower level, light synthetic reverb, peak −7 dBFS.

## Cup art (v0.4.0)
- `assets/cup-plastic.png` / `assets/cup-plastic.webp`: semi-transparent plastic dice cup, generated for this project (image generation), background removed and cropped. Source image kept as `assets/cup-plastic-source.jpg`.
