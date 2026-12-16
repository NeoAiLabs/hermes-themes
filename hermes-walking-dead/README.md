<div align="center">

  # Walking Dead

  **Quiet roads, drifting fog and a lantern against the dusk — an atmospheric survivor theme for Hermes Desktop.**

  One animated theme with **Overgrown Highway** (dark) and **Georgia Pines** (light) modes.
  Typing stirs ash and dust toward your message box, **Enter** looses a lantern-flare gust that briefly clears the fog, the **crossbow** on the composer looses a bolt that thunks into its edge, and the **lantern** gutters, then brightens.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR HERMES DESKTOP &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Walking Dead banner showing a dusk highway with abandoned vine-draped cars, drifting fog and pine treelines](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-walking-dead
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-walking-dead
```

</details>

**2. Turn it on.** Find **Walking Dead** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin walking-dead
```

The window switches immediately with no restart.

## Dark and light modes

Walking Dead follows your Hermes light/dark setting live:

- **Overgrown Highway (Dark Mode):** A deserted Georgia highway at dusk — abandoned cars draped in vines at the edges, leaning utility poles, low fog banks drifting across cracked asphalt, falling ash, crows occasionally crossing the amber-grey sky, and a few slow shambling silhouettes far behind on the horizon, kept deliberately subtle. Dusk slate, olive and bone, lit by lantern amber.
- **Georgia Pines (Light Mode):** Hazy morning pine woods — tall trunks framing a pale clearing, dust motes drifting in golden light shafts, a weathered fence line receding into the mist and an abandoned pickup silhouette among the tall grass. Cream, sage and honey.

## Interactions

- **Typing:** Each keystroke stirs ash (dark) or dust (light) that streams in toward the composer and settles.
- **Enter:** A lantern-flare gust sweeps along the composer edge, sparks riding it, and the fog thins for a few breaths before closing back in.
- **Crossbow (composer top-left):** Click it and a bolt looses with a puff of dust, thunks into the composer edge and quivers where it stuck before fading.
- **Lantern (composer top-right):** Click it and the flame gutters down, then brightens past its resting level as the glow radius pulses outward.
- **Open ground:** Click the empty landing screen to **raise the lantern** — a warm surge pushes the fog back and scatters crows across the sky.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin walking-dead`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Walking Dead**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Walking Dead: Toggle animation** — freezes or resumes the animated scene (remembered).
- **Walking Dead: Toggle fog & ash** — keeps the painted scene while toggling fog banks, ash and dust motes (remembered).
- **Walking Dead: Raise the lantern** — the full surge: warm light, fog pushed back, crows scattering.
- **Walking Dead: Loose a bolt** — fires the crossbow without reaching for it.

## Built to stay fast and unobtrusive

- **Readable chats:** Full atmosphere on the empty landing screen; a veil fades in behind active conversations so text stays clear of the scenery.
- **Lightweight:** The back canvas runs at 30 fps, the front canvas at display rate, and animation pauses when hidden, idle, or under `prefers-reduced-motion: reduce` (which renders a still scene).
- **Zero network requests:** Both painted backdrops are embedded as compressed WebP data URIs inside [`desktop/plugin.js`](desktop/plugin.js); the crossbow and lantern are drawn procedurally on canvas.
- **Clean lifecycle:** Both canvases (`pointer-events: none`) and all listeners tear down completely when switching themes or disabling the plugin.

## Pairs well with

Pairs with the Walking Dead Hermes Agent profile pack by JPeetz (50 personas).

## Update or remove

```sh
hermes plugins update walking-dead
hermes plugins remove walking-dead
```

## Disclaimer

Unofficial, clean-room, non-commercial community theme. All artwork is original and painted for this theme — no logos, no character likenesses, no gore. Not affiliated with or endorsed by the creators or rights holders of *The Walking Dead*.

## License

[MIT](LICENSE).
