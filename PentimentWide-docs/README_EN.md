# Pentiment Wide 0.4.2-test

Experimental Steam build. Scene edges, transitions, journal and dialogue are not fully tested. Keep away from valuable saves. Report the location, display mode, language and steps to reproduce any issue.

On the Gertner farm, regular gameplay lets the camera stop earlier to keep the wide frame at both ends. The main menu and conversations with enough scenery can use 43:18. Limited artwork retains 16:9. Other locations can return to 16:9 near their edges.

- Windows x64, Steam 1205520 build 25003986 only. Close the game, back up Saved Games/Pentiment, AppData/LocalLow/Obsidian Entertainment/Pentiment and game registry preferences. Use an empty slot.
- Look for version.dll, winhttp.dll, dinput8.dll, dxgi.dll, ASI files and scripts, plugins or BepInEx folders beside Pentiment.exe. Stop if a loader or aspect fix is present. Never overwrite another file.
- Obtain [Ultimate ASI Loader v10.1.4](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases/tag/v10.1.4) separately. Copy dinput8.dll from Ultimate-ASI-Loader-NoPDB_x64.zip as version.dll beside Pentiment.exe. Extract the mod there. Use only trusted ASIs, since the loader can load other plugins.
- Start fullscreen at 16:9 on a 3440×1440 desktop. The plugin automatically requests borderless widescreen for a single eligible orthographic camera with enough room inside its level polygon. F8 pauses and restores previous dimensions in borderless mode. Repeat to resume. Transitions near edges can be visible. Pause if the artwork ends or interaction fails. Avoid changing modes from the options menu while expanded.
- PentimentWide.ini stores Mode=3440x1440 or experimental 2560x1080. The desktop must match. Automatic on startup. Log=1 enables PentimentWide.log. Enabled=0 disables the plugin after restart.
- Menu=0 opts out of wide menus. Dialogue=0 opts out of recognized dialogue and Camera_Cutscene shots. Viewport=1 keeps a wide buffer with a centered narrower fallback. Repeated rapid changes disable the fix until restart. Loading screens can temporarily return to 16:9. Set it to 0 if sidebars or clicks are incorrect. Restart after configuration changes.
- Update only PentimentWide.asi, keeping your INI. Documentation is in PentimentWide-docs. To uninstall, close the game and remove PentimentWide.asi and its INI, optional log and docs. Remove version.dll only if installed solely for this test. Restore display settings in game.

OpenAI Codex generated the code and text using local measurements. No loader included.




