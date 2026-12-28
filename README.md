<p align="center">
  <img src="./docs/header.svg" width="100%" alt="Discord PTB palette. A keycap changing from blue to green to red" />
</p>

Discord and Discord PTB have nearly the same icon. This recolours the PTB one, in the taskbar, the tray and your shortcuts, so you can tell them apart.

## Change the colour

You need Windows, [Discord PTB](https://discord.com/download) and Python 3. Quit PTB first, from the tray too. Then, in the folder where you downloaded the repository:

```powershell
pip install pillow
python apply_theme.py green
```

Start PTB again. If an old icon stays on the taskbar, unpin it and pin it again.

| Command | Icon |
| --- | --- |
| `python apply_theme.py green` | Dark green |
| `python apply_theme.py red` | Red |
| `python apply_theme.py default` | Back to blue |

## What it touches

1. Makes a new icon in `themes/` from the one in `%LOCALAPPDATA%\DiscordPTB`, and leaves that original alone.
2. Copies it into PTB's current version folder and recolours the tray pictures there.
3. Points your Start menu and desktop shortcuts for PTB at the new icon.
4. Adds a desktop shortcut that applies the colour again. You'll want it, because PTB updates bring the old icon back.
5. Asks Windows to refresh its icons.

`default` puts the original icon back on your shortcuts and turns the tray pictures blue again. The tray pictures are recoloured in place, so they may not match the originals exactly. Reinstalling PTB resets everything.

## In the code

[apply_theme.py](./apply_theme.py) runs the steps and [core](./core) holds them. To add a colour, copy an entry in `THEME_SPECS` in [recolor_engine.py](./core/recolor_engine.py). `src/`, `scripts/` and `tests/` are separate experiments, and `requirements.txt` isn't a working list, so install Pillow directly as shown above.

This is an unofficial tool that changes files in Discord's folder. It isn't connected with Discord.

<p align="center">
  <a href="https://github.com/raghavatgit/FoodStaticWebs"><img src="./docs/next.svg" width="100%" alt="Next stop: Delicious" /></a>
</p>

[Raghav Goyal](https://github.com/raghavatgit) · [Issues](https://github.com/raghavatgit/discord-ptb-palette/issues) · [MIT license](./LICENSE)
