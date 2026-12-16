<div align="center">

  # Galaxy Far Away

  **A painted desert spaceport in Hermes Desktop: domed adobe cantina streets under twin moons by night, twin suns over dawn dunes by day.**

  One animated space-opera theme for Hermes Desktop, with **Cantina Night** (dark) and **Twin Suns** (light) modes.
  Type to raise dust motes and sparks and charge the energy blade, press **Enter** for an ignition shimmer across the composer, click the little **dome droid** to set its lights flashing, or tap the **blade hilt** to ignite it.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Galaxy Far Away banner showing a domed adobe desert spaceport at dusk under twin moons, with warm window glow and a ship crossing the starfield](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-galaxy
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-galaxy
```

</details>

**2. Turn it on.** Find **Galaxy Far Away** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin galaxy-far-away
```

The window switches immediately with no restart.

## Dark and light modes

Galaxy Far Away follows your Hermes light/dark setting live:

- **Cantina Night (Dark Mode):** Desert dusk over a domed adobe spaceport town — indigo-violet sky, twin moons, a twinkling starfield, warm amber and teal neon window glow, and an occasional small ship silhouette crossing the upper sky with a faint engine trail.
- **Twin Suns (Light Mode):** Dawn over rolling dunes — two low suns on the horizon, pale gold sky, moisture-vaporator silhouettes at the edges, small domed dwellings in the corners, and a gentle heat shimmer above the sand.

## Interactions

- **Typing:** Dust motes and tiny sparks rise from the top edge of the composer as you type, and each keystroke charges the energy blade's brightness.
- **Enter:** An energy-blade ignition shimmer sweeps across the composer, scattering sparks.
- **Dome Droid (left corner):** A small original astromech-style droid perched on the composer. Click it and its dome lights flash in sequence with a spark burst and signal rings; it idly blinks and bobs while you work.
- **Energy-Blade Hilt (right corner):** Click to ignite or extinguish the glowing cyan blade. Typing while it burns makes it flare brighter; typing while it rests makes the emitter smoulder with charge.
- **Landing surge:** Click empty space on the landing screen to call a ship flyby with a star-spark bloom at night, or a twin-sun flare with rising dust by day.
- **Ambient life:** Twinkling parallax starfield and drifting dust at night, golden dust and heat shimmer by day, plus a soft vignette that keeps the centre calm for reading.

## Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Galaxy Far Away: Toggle animation** — freezes or resumes the animated scene (remembered).
- **Galaxy Far Away: Toggle starfield & dust** — keeps the painted scenery while toggling stars, dust motes and the passing ship (remembered).
- **Galaxy Far Away: Ignite blade** — ignites the energy blade with a surge and an ignition shimmer across the composer.
- **Galaxy Far Away: Ship flyby / twin-sun surge** — triggers the landing surge from anywhere.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin galaxy-far-away`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Galaxy Far Away**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

## Pairs well with

Pairs with the Star Wars Hermes Agent profile pack by JPeetz (42 personas).

## Built to stay fast and unobtrusive

- **Zero network requests:** Both painted scenes are embedded as compressed WebP data URIs inside [`desktop/plugin.js`](desktop/plugin.js); the droid and blade are drawn procedurally on canvas. If an image ever fails to decode, a procedural desert scene is painted instead — never a blank window.
- **Readable:** Translucent veils over sidebar and navigation, a frosted composer, and palettes checked for text contrast in both modes.
- **Respectful:** Honours `prefers-reduced-motion` with a static scene, pauses while the window is hidden, throttles when idle, caps pixel ratio at 2, and tears down every canvas, listener and observer when you switch themes or disable the plugin.

## Update or remove

```sh
hermes plugins update galaxy-far-away
hermes plugins remove galaxy-far-away
```

## Clean-room note

This is an unofficial, non-commercial community theme, made clean-room in the spirit of classic space opera. All artwork is original — no official assets, logos, character likenesses or franchise symbols are used — and it is not affiliated with or endorsed by Lucasfilm or Disney. Star Wars and all related names are trademarks of their respective owners.

## License

[MIT](LICENSE) for the theme code and original artwork in this folder.
