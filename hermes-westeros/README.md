<div align="center">

  # Westeros

  **Hold court in Hermes Desktop: snow falls over a torchlit northern castle while a raven waits with your scroll and a direwolf paces the message box — or sail south into golden harbour light and red-tile roofs.**

  One standalone theme for Hermes Desktop with **Winterfell Night** (dark) and **King's Landing Gold** (light) modes.
  Typing stirs snowflakes toward the composer, **Enter** sends a torch-flare gust across its top edge, and every so often a dragon shadow crosses the sky.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Westeros banner showing a torchlit grey-stone castle above a snowy pine forest under a veiled winter moon](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-westeros
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-westeros
```

</details>

**2. Turn it on.** Find **Westeros** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin westeros
```

The window switches immediately with no restart.

## Dark and light modes

Westeros follows your Hermes light/dark setting live:

- **Winterfell Night (Dark Mode):** Cold blue-grey stone (`#0E141E` / `#16202E`), snow ink (`#E8E4D8`), torch amber (`#E0A458`) and old gold (`#D8B26A`) over a painted castle silhouette, pine forest and falling snow in three parallax layers, with breathing torch glows.
- **King's Landing Gold (Light Mode):** Pale gold sky and parchment (`#F6ECD8` / `#EFE0C2`), umber ink (`#33261A`), harbour bronze (`#9A6218`) and red tile (`#A84A30`) over a sunlit harbour of red-tile roofs, small sails, glittering water, drifting gold motes and ravens circling overhead.

## Ravens, direwolf & composer props

- **Painted backdrop:** Original full-bleed artwork with subtle cursor parallax, a readability veil over active chats, and a rich procedural fallback scene if the art ever fails to decode.
- **Dragon shadow:** Every so often a vast winged shadow crosses the sky, wings beating slowly — or summon one any time from the command palette.
- **Typing stirs the snow:** Keystrokes loosen snowflakes (gold motes by day) that swirl and stream toward the composer ledge, where a dusting of snow settles along its top edge at night.
- **Torch-flare gust on Enter:** Pressing **Enter** sweeps a flaring gust of flame, embers and snow across the composer with a brief calligraphic whisper (*"THE TORCHES FLARE"*, *"SNOW ON THE LEDGE"*, *"THE HARBOUR GLOWS"*).
- **Raven (left corner):** A perched raven tilts its head, blinks and ruffles beside a spare scroll tube. Click it and it takes flight across the front canvas carrying a sealed scroll, shedding the odd feather, loops the room and settles back on its perch.
- **Direwolf (right corner):** A direwolf silhouette paces the composer ledge, tail swaying, breath misting in the cold. Click it and it halts, raises its head and breathes out a puff of mist.
- **Landing click:** Click the empty landing scene to send a raven surge — a gust of snow, a flock crossing the sky, dual torch flares and the raven away with its scroll.

Pairs with the Game of Thrones Hermes Agent profile pack by JPeetz (42 personas).

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin westeros`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Westeros**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Westeros: Toggle animation** — freezes or resumes the animated scene (remembered).
- **Westeros: Toggle snowfall** — keeps the painted backdrop while stilling the falling snow and gold motes (remembered).
- **Westeros: Send a raven** — sends the raven away with its scroll in a gusting surge.
- **Westeros: Dragon shadow** — calls the dragon shadow across the sky.

## Built to stay fast and unobtrusive

- **Active chat readability:** Full painted grandeur on the empty landing screen; a calm veil fades in behind active conversations.
- **Lightweight:** Back canvas runs at 30 fps with a cached static scene, front canvas stays at display rate, and animation pauses when hidden, idle (60 s focused / 6 s unfocused), or under `prefers-reduced-motion: reduce` (static scene, no particle motion).
- **Zero network requests:** Both painted scenes are embedded as compact WebP data URIs inside [`desktop/plugin.js`](desktop/plugin.js); the raven, direwolf and dragon are drawn procedurally on canvas.
- **Clean lifecycle:** Both canvases (`pointer-events: none`), observers and passive listeners tear down completely when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update westeros
hermes plugins remove westeros
```

## License

[MIT](LICENSE).

> **Community project**
>
> Unofficial clean-room, non-commercial community theme for Hermes Desktop, inspired by northern-castle and southern-harbour fantasy aesthetics. All artwork and code are original; no logos, character likenesses or franchise text are used, and it is not affiliated with or endorsed by any rights holder.
