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

## Button click sounds (v0.3.4 → shipped in v0.4.0)

- **继续扔 click** — `assets/button-click-continue.mp3` / `.wav`, from `click2.wav`
- **收手存分 click** — `assets/button-click-bank.mp3` / `.wav`, from `rollover2.wav`
  - Pack: UI Audio (UI SFX Set) by Kenney Vleugels (Kenney.nl)
  - Source: https://kenney.nl/assets/ui-audio (files taken from the CC0 mirror https://github.com/Calinou/kenney-ui-audio, which converts the original Ogg to lossless WAV; pack License.txt: Creative Commons Zero, CC0)
  - License: CC0 1.0
  - Processing: trim leading silence, high-pass 90 Hz, low-pass 7 kHz (×2), 3 ms fade-in, 30 ms fade-out, peak −14 dBFS, mono. Played at gain 0.55 (CONFIG.buttonClick).

## Cup sounds (v0.4.0) — files in `assets/cups/`

| File | Used for | Source | Author | License |
|---|---|---|---|---|
| `muffled-shake.mp3/.wav` | 闷声摇骰 (default) | "Dice (6) shake fast in cup closed.wav" https://freesound.org/people/2BACH/sounds/185981/ | 2BACH | CC0 1.0 |
| `leather-shake.mp3/.wav` | 皮盅 | "Cachos y dados.mp3" https://freesound.org/people/Frankail/sounds/151165/ | Frankail | CC0 1.0 |
| `plastic-shake.mp3/.wav` | 塑料杯 | "dice_shake.wav" https://freesound.org/people/mackxd/sounds/529816/ | mackxd | CC0 1.0 |
| `land-default.mp3/.wav` | landing for all cups except 水晶盅 | `diceThrow2.ogg`, Kenney Casino Audio https://kenney.nl/assets/casino-audio | Kenney | CC0 1.0 |
| `glass-shake.mp3/.wav` | 玻璃盅 (replaces the v0.3.2 glass clip) | "Games, misc, dice, plastic_dice, glass, container, shake, rattle" https://freesound.org/people/Oldome/sounds/853759/ | Oldome | CC0 1.0 |
| `wood-shake.mp3/.wav` | 木盅 | Processed from the 2BACH muffled recording above (not a real wooden-cup recording) | 2BACH + processing for this project | CC0 1.0 (source) |
| `crystal-shake.mp3/.wav` | 水晶盅 shake | Layer: mackxd plastic-cup shake (above) + "Wind Chime Gentle.mp3" https://freesound.org/people/_natiKatz/sounds/530603/ | mackxd, _natiKatz | CC0 1.0 |
| `crystal-land.mp3/.wav` | 水晶盅 landing | Layer: Kenney `diceThrow2.ogg` landing (above) + "OWI_Crystal class ping.wav" https://freesound.org/people/matthewHoldenSound/sounds/542561/ | Kenney, matthewHoldenSound | CC0 1.0 |

Processing notes:
- **glass-shake**: the v0.3.2 softened Oldome glass clip plus a light synthetic reverb (decaying filtered noise impulse, decay ~0.32 s, ~20% wet; the reverb is generated, not recorded), low-pass 6.5 kHz, fades, peak −7 dBFS.
  Other glass candidates compared: "dice in a glass bowl.wav" by digital.arts.MA, https://freesound.org/people/digital.arts.MA/sounds/626203/ (CC0) — real dice in glass, but very bright/harsh (about 70–80% of energy above 6 kHz, centroid ~7–8 kHz). Not dice, so not used: glass jar / bead rattles such as Vrymaa "Glass + Beads - Rattle" (freesound 785119).
- **wood-shake**: no suitable real recording of dice shaken in a wooden cup was found (see candidates below). Made from the softened 闷声摇骰 clip: peaking EQ +4.5 dB at 420 Hz and +2.5 dB at 230 Hz, short resonances (comb filters at 520 Hz and 310 Hz), low-pass 5.5 kHz, fades, peak −6.5 dBFS. The picker labels it 「闷声摇骰加工 · 温暖木质感」.
  Wood candidates checked: Oldome "shake-in-wooden-cup" https://freesound.org/people/Oldome/sounds/854521/ (CC0) — real dice shaken in a wooden cup, but the shakes are short fragments (~0.3–0.65 s), quiet and bright (centroid ~4–5 kHz, 25–55% of energy above 6 kHz), not warm/gentle; Breviceps "Dice Cup" https://freesound.org/people/Breviceps/sounds/466141/ (CC0) — cup material not stated; designerschoice "Dice, Shake, In Cup" https://freesound.org/people/designerschoice/sounds/808136/ (CC-BY 4.0) — material not stated, very bright (centroid ~6 kHz); Garuda1982 "roll the dice with dice cup" https://freesound.org/people/Garuda1982/sounds/555690/ (CC-BY 4.0) — material not stated; Timon_Heckroodt "Wooden dice rolled in a hand" https://freesound.org/people/Timon_Heckroodt/sounds/594038/ (CC BY-NC 3.0, not usable commercially); dominaexcrucior "Roll dice_6d6 in box" https://freesound.org/people/dominaexcrucior/sounds/717000/ (CC-BY 4.0) — velvet-lined rolling box, rolling not shaking.
- **crystal-shake**: plastic-cup shake as the bed, with 11 short grains cut from the _natiKatz wind-chime recording scattered across ~1 s (each grain high-passed 1.2 kHz, low-passed 6.5 kHz, faded), light synthetic reverb, fades, peak −8 dBFS.
- **crystal-land**: the matthewHoldenSound crystal ping (high-passed 600 Hz, low-passed 6.5 kHz) over the softened Kenney landing at lower level, light synthetic reverb, peak −7 dBFS.

## Cup art (v0.4.0)
- `assets/cup-plastic.png` / `assets/cup-plastic.webp`: semi-transparent plastic dice cup, generated for this project (image generation), background removed and cropped. Source image kept as `assets/cup-plastic-source.jpg`.
