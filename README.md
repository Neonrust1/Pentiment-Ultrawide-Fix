<h1 align="center">Pentiment Ultrawide Fix</h1>

<p align="center">
  <strong>More of Tassing on both sides. The same illustrated detail.</strong><br>
  3440 × 1440 &nbsp; · &nbsp; Windows x64 &nbsp; · &nbsp; Steam &nbsp; · &nbsp; Experimental 0.4.2
</p>

<p align="center">
  <a href="https://github.com/Neonrust1/Pentiment-Ultrawide-Fix/releases"><strong>Releases</strong></a> &nbsp; · &nbsp;
  <a href="#installation">Installation</a> &nbsp; · &nbsp;
  <a href="#settings">Settings</a> &nbsp; · &nbsp;
  <a href="#compatibility">Compatibility</a> &nbsp; · &nbsp;
  <a href="https://github.com/Neonrust1/Pentiment-Ultrawide-Fix/issues">Report a bug</a>
</p>

<p align="center">
  <a href="assets/farm-wide.png"><img src="assets/farm-wide.png" width="100%" alt="Ultrawide view of Gertner farm with the seated farmer on the left and the animal pen on the right"></a>
  <br><sub><strong>Ultrawide</strong> &nbsp; 3440 × 1440 &nbsp; · &nbsp; 43:18</sub>
</p>

<p align="center">
  <a href="assets/farm-original.png"><img src="assets/farm-original.png" width="74.42%" alt="The same camera position on Gertner farm at the original 16:9 framing"></a>
  <br><sub><strong>Original framing</strong> &nbsp; 2560 × 1440 &nbsp; · &nbsp; 16:9</sub>
</p>

At Gertner farm, the wider view reveals **440 extra pixels on each side**. You can see the seated farmer on the left and more of the pen on the right. The camera keeps the same position, vertical framing and character scale. That’s **34.375% more width** without stretching the image or cropping the top and bottom.

Both PNGs were captured in the same gameplay session with the fix enabled and paused. Click either image to inspect the original pixels. Some animals moved between captures.

## What changes in game

- **Exploration.** The game renders more scenery where the illustration allows it. On Gertner farm, the camera stops earlier at either end so Andreas can keep walking in a wide frame.
- **Dialogue.** Supported conversations stay wide during close-ups. If the scene runs out of artwork, the plugin can center a narrower view.
- **Main menu.** The title and controls move toward the left edge while the book keeps its proportions.
- **Quick toggle.** Press **F8** to pause the fix. Press it again to resume.

<details>
<summary><strong>See the main menu and an early Act I conversation</strong> · Polish UI</summary>

#### Main menu
![Pentiment main menu at 3440 × 1440 with the title on the left and the book on the right](assets/menu.png)

#### Dialogue near the left edge of the farm
![Andreas speaking to Big Jorg at 3440 × 1440 with a speech bubble above the speaker](assets/dialogue.png)

</details>

## Installation

> [!IMPORTANT]
> Tested on **Pentiment 1.3.1846**, Steam build **25003986**, Windows x64. Back up your saves and settings before testing. The ASI loader is a separate download.

1. Close Pentiment. In Steam, open **Manage → Browse local files** and find the folder containing `Pentiment.exe`.
2. Check for an existing loader. If you see `version.dll`, `winhttp.dll`, `dinput8.dll`, `dxgi.dll`, other ASI plugins or a mod loader folder, identify it before continuing. **Never overwrite an existing DLL.** Disable other aspect-ratio fixes.
3. On a clean installation, download `Ultimate-ASI-Loader-NoPDB_x64.zip` from [Ultimate ASI Loader v10.1.4](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases/tag/v10.1.4). Copy its `dinput8.dll` beside `Pentiment.exe` and rename that copy to `version.dll`.
4. Get the Windows mod ZIP from [Releases](https://github.com/Neonrust1/Pentiment-Ultrawide-Fix/releases) when available. Extract it into the same folder. The source code archives do not contain the compiled plugin.
5. Set your desktop to **3440 × 1440**, enable fullscreen in the game and launch it with your usual Steam shortcut. Give the main menu a moment to switch.

```text
Pentiment/
├── Pentiment.exe
├── version.dll           ← Ultimate ASI Loader
├── PentimentWide.asi     ← the fix
├── PentimentWide.ini     ← settings
└── PentimentWide-docs/   ← English and Polish guides
```

## Settings

Edit `PentimentWide.ini` while the game is closed. Keep the `[Wide]` section and restart after making changes.

| Setting | Default | What it does |
| --- | --- | --- |
| `Enabled` | `1` | Set to `0` to disable the plugin across launches. |
| `Mode` | `3440x1440` | Must match your desktop. `2560x1080` is experimental. |
| `Menu` | `1` | Expands the main menu. |
| `Dialogue` | `1` | Expands recognized conversations and cinematic shots when possible. |
| `Viewport` | `1` | Keeps the wide buffer while centering a narrower view when needed. Try `0` if clicks or sidebars look wrong. |
| `Log` | `0` | Set to `1` to write local diagnostics to `PentimentWide.log`. |

## Compatibility

| Area | Test coverage |
| --- | --- |
| 3440 × 1440 on Windows Steam | Verified in the main menu and early Act I gameplay. |
| Gertner farm | Checked both ends of the farm and conversations with Big Jorg and Sick Peter across test builds. |
| Narrow rooms and scripted scenes | Some retain 16:9, including the opening courtyard. Loading screens can temporarily switch back to 16:9. |
| Later acts, journal, maps, minigames and controller input | Full coverage is still pending. |
| Game Pass, Proton, Vortex and 32:9 | Untested. |

The plugin checks the game files before enabling itself. A game update may disable the fix. It makes no permanent changes to the game executable or assets.

<details>
<summary><strong>Troubleshooting and bug reports</strong></summary>

**The resolution menu only lists 16:9 modes.** The plugin requests borderless output directly. Check that the desktop matches `Mode` and that the game is in fullscreen.

**The image switched back to 16:9.** The scene may be too narrow, a camera may be unsupported, or the plugin may be paused. A safety guard disables the fix until restart if the viewport changes too rapidly.

**A conversation flickers or I can’t click an answer.** Press **F8**. If the issue continues, close the game and set `Enabled=0` before resuming.

[Open an issue](https://github.com/Neonrust1/Pentiment-Ultrawide-Fix/issues) with your game build, resolution, location, language, font setting, input device and steps to reproduce. Mention whether F8 helped. Remove personal information from logs and mark spoilers.

</details>

<details>
<summary><strong>Update or uninstall</strong></summary>

Close the game first. To update, replace only `PentimentWide.asi` and compare your settings with the new example INI.

To uninstall, remove `PentimentWide.asi`, `PentimentWide.ini`, the optional `PentimentWide.log` and `PentimentWide-docs`. Remove `version.dll` only if you installed it exclusively for this fix. Recheck the display settings in game.

</details>

## Credits and license

Project direction and gameplay testing by [Neonrust1](https://github.com/Neonrust1). OpenAI Codex generated the C implementation, build scripts, automated tests and documentation. The screenshots are in-game captures.

Thanks to [ThirteenAG](https://github.com/ThirteenAG/Ultimate-ASI-Loader) for Ultimate ASI Loader. This project is independent of [TLin-Y’s aspect-ratio fix](https://www.nexusmods.com/pentiment/mods/3). Use only one camera fix at a time.

The project code is available under the [MIT License](LICENSE). Pentiment and its artwork belong to their respective rights holders. This is an unofficial fan project.
