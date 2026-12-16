<div align="center">

  # Gotham

  **A rain-streaked gothic skyline in Hermes Desktop: a searchlight sweeping storm clouds over wet neon reflections, a stone gargoyle and a grapple device guarding your message box — and a golden art-deco morning when you switch to light mode.**

  One standalone animated theme for Hermes Desktop, with **Gotham Rain** (dark) and **Metropolis Morning** (light) modes.
  Type and the rain streaks harder toward the composer, press Enter to light the signal, click the gargoyle to wake its amber eyes, or fire the grapple line into the sky.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Gotham banner showing a rain-streaked gothic skyline with a searchlight beam carrying an abstract winged silhouette](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-gotham
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-gotham
```

</details>

**2. Turn it on.** Find **Gotham** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin gotham
```

The window switches immediately with no restart.

## Dark and light modes

Gotham follows your Hermes light/dark setting live:

- **Gotham Rain (Dark Mode):** Slate-indigo storm (`#0B1120`), signal amber (`#F2B544`), and wet-neon teal (`#40C8B8`). A painted gothic skyline — gargoyles, spires, a river of neon reflections — under steady animated rain, with a living searchlight cone sweeping the cloud deck and an abstract winged silhouette riding the beam.
- **Metropolis Morning (Light Mode):** Ivory (`#F7EFDC`), deco gold (`#B97E14`), and sky blue (`#1D4E89`). Shining art-deco towers under a golden sunburst, soft drifting clouds, floating golden motes, and a distant caped silhouette crossing the morning sky every so often.

## Interactions

- **Typing:** Rain streaks intensify and stream in toward the composer as you type (golden motes stir upward in light mode).
- **Enter:** A signal flare — the beam brightens, the silhouette sharpens, the gargoyle's eyes kindle, and a shimmer runs along the composer's top edge. In light mode the sunburst flares instead.
- **Stone gargoyle (composer top-left):** Click it and its eyes glow amber.
- **Grapple device (composer top-right):** Click it and a line shoots up from the composer, hook first, sparks at full reach, then reels back in.
- **Empty landing area:** Click anywhere quiet to light the signal in a full surge.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin gotham`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Gotham**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Gotham: Toggle animation** — pauses or resumes the animated scene and props (remembered).
- **Gotham: Toggle rain** — keeps the city and beam while stilling the rainfall (remembered).
- **Gotham: Light the signal** — fires the full signal surge.
- **Gotham: Fire the grapple** — launches the grapple line from the composer.

## Pairs with

Pairs with the DC Hermes Agent profile pack by JPeetz (36 personas) — give the city its cast, then give the cast its city.

## Built to stay fast and unobtrusive

- **Readable by design:** Both paintings keep a quieter centre, with a soft veil and vignette behind chat text and frosted, translucent sidebar/composer surfaces.
- **Lightweight:** Dual-canvas rendering capped at 2× DPR, pausing when the window is hidden, throttling when idle, and honouring `prefers-reduced-motion` with a static scene. If the embedded art ever fails to decode, a procedural skyline paints instead — never a blank window.
- **Zero network requests:** Self-contained single ESM bundle ([`desktop/plugin.js`](desktop/plugin.js)) with embedded original artwork and clean teardown when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update gotham
hermes plugins remove gotham
```

## A note on provenance

Unofficial clean-room community theme, made in the spirit of the genre: all artwork is original and painted for this theme, with no logos, no character likenesses, and no text in the art. Not affiliated with or endorsed by DC or Warner Bros. Non-commercial fan work.

## License

[MIT](LICENSE).
