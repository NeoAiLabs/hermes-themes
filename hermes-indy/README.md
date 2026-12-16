<div align="center">

  # Indy Adventure

  **A torchlit temple and a parchment expedition map in Hermes Desktop: dust shafts and a glowing golden idol in the dark, a red travel line inking itself across the chart in the light, and a fedora and idol guarding your message box.**

  One animated adventure theme for Hermes Desktop, with **Temple Depths** (dark) and **Map Room** (light) modes.
  Type to stir the temple dust — or ink the next stretch of the route — press **Enter** to flare the torches and feel the floor rumble, click the **fedora** for a whip-crack across the screen, or click the **golden idol** and mind the boulder.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Indy Adventure banner showing a torchlit stone temple interior with dust shafts, vines and a glowing golden idol on a distant pedestal](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-indy
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-indy
```

</details>

**2. Turn it on.** Find **Indy Adventure** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin indy-adventure
```

The window switches immediately with no restart.

## Dark and light modes

Indy Adventure follows your Hermes light/dark setting live:

- **Temple Depths (Dark Mode):** Torchlit stone and shadow (`#17100A` / `#251809`), idol gold (`#E0A83C`), torch amber (`#C96F2E`), parchment-cream text (`#F0E0BC`), and translucent frosted-stone panels over the painted temple interior.
- **Map Room (Light Mode):** Aged parchment (`#F3E7CB` / `#FBF3DC`), sepia ink (`#3A2812`), route-line red (`#9C3A1C`), brass-gold accents (`#C08A24`), and soft parchment veils over the expedition chart.

## The temple, the map & the interactive composer

- **Temple Depths backdrop (dark):** An original painting of an ancient stone temple interior — carved pillars, hanging vines, flickering wall torches, animated dust shafts falling from the ceiling, and a golden idol glowing on its pedestal in the distance. Dust motes drift through the light, brightest inside the shafts.
- **Map Room backdrop (light):** An original parchment expedition map with abstract sepia coastlines, sketched ruins and jungle, and a compass rose whose needle shimmers — and spins when you trigger a surge.
- **Typing stirs the dust:** Keystrokes lift dust motes off the message box and swirl the ambient motes in the dark; in the light, each keystroke inks the next stretch of the **red travel line** across the chart, until it reaches the hand-drawn **X** that marks the spot.
- **Enter — torch flare & rumble:** Pressing **Enter** flares every torch, shakes the temple, and knocks dust loose from above; in Map Room it inks a longer leg of the journey.
- **Fedora (left corner):** Click the weathered fedora on the composer's left corner and a whip-crack line snaps across the screen with a crack flash at its tip.
- **Golden idol (right corner):** Click the glowing idol on the right corner to spring the trap — a boulder silhouette rumbles across behind the composer, shaking dust loose as it rolls.
- **Landing surge:** Click open space on the empty landing screen for a hero surge: the distant idol flares in the dark; the compass spins and the route leaps forward in the light.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin indy-adventure`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Indy Adventure**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Indy Adventure: Toggle animation** — freezes or resumes the animated scene (remembered).
- **Indy Adventure: Toggle dust motes** — shows or hides the drifting temple dust (remembered).
- **Indy Adventure: Trigger the trap** — the full surge: torch flare, whip-crack, boulder release and a dust-shaking rumble.
- **Indy Adventure: Whip-crack** — snaps the whip across the screen from the fedora.

## Pairs with

Pairs with the Indiana Jones Hermes Agent profile pack by JPeetz (20 personas).

## Built to stay fast and unobtrusive

- **Active chat readability:** Full vibrancy on the empty landing screen; a readable veil settles behind active conversations, and panels stay frosted and translucent so the art shows through without fighting your text.
- **Lightweight:** Dual-canvas rendering with a capped device-pixel ratio, an idle throttle, and automatic pausing when the window is hidden or under `prefers-reduced-motion: reduce` (which renders a still scene).
- **Zero network requests:** Both painted backdrops are embedded as compressed WebP data URIs inside [`desktop/plugin.js`](desktop/plugin.js); the fedora, idol, whip and boulder are drawn procedurally on canvas.
- **Clean lifecycle:** Both canvases (`pointer-events: none`) and all passive listeners tear down completely when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update indy-adventure
hermes plugins remove indy-adventure
```

## Clean-room note

This is an unofficial, non-commercial community theme, made in the spirit of classic pulp adventure serials. All artwork is original — no logos, no character likenesses, no film stills and no readable text in the paintings — and it is not affiliated with or endorsed by any film studio or franchise owner.

## License

[MIT](LICENSE).
