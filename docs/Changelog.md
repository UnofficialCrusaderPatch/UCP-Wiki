# Changelog

## December 2026 — UCP 3.0.8

Install or update through the launcher (UCP3 GUI 1.0.19). New to the launcher? See the [Configuration Guide](User-Guides/Getting-Started/Configuration-Guide.md).

### Framework 3.0.8

- Run more than one game at once with **Allow Multiple Games** in the launcher's launch options. Each game writes its own log.
- The game starts faster.
- If an extension fails to start, only the extensions that need it are skipped. All others still run, and the log names the extension that failed.
- The main menu shows a short code for the active setup, so players can check they use the same setup.
- The game asks before it runs with security disabled from the command line.
- The game language is read from the game files when the game reports English or an unknown language, so Russian games are detected.

[Full framework changelog](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch3/releases/tag/v3.0.8)

### Launcher 1.0.17 to 1.0.19

- New installations start with **UCP3 Basics + Fixes** from the Store.
- Search content by name, description and tags, and filter by tags such as **Mod packs**.
- Choose one configuration of a family, for example a difficulty. The launcher shows what changes first.
- When an extension requires a different value for one of your settings, the launcher applies it and shows each change as old → new.
- Before you deactivate, uninstall or upgrade away a module your saved games depend on, the launcher names it and asks first.
- Uninstall content from the Store even while it is active. The review lists what goes with it and can remove dependencies nothing else uses.
- The **Content** tab opens your extensions folder and shows any installed extension in File Explorer.
- The launcher starts and reloads faster.
- An installed extension with a newer version in the Store shows **Update available** in the **Content** tab. The update keeps its place in the load order and its settings.
- After an update, the launcher can remove old versions that your setup no longer uses. It lists them first, and you can keep any version.
- The launcher updates itself in the folder it runs from.

[Full launcher changelog](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/releases/tag/v1.0.19)

### Store 3.0.8

- **A Crusader's Christmas:** an advent calendar of 25 winter maps on the Extreme trail, with one more door each day in December. Comes in Normal, Story and Hard.
- **UCP3 Basics**, **UCP3 Basics + Fixes** and **UCP3 Recommended**: ready-made setups to start from, shown as one family with three choices.
- **Vanilla and Recommended choices:** Attack Move, Gatehouse Fixes, Improved Siegeengines, Improved Tunnelers, Map Editor Improvements, Outpost Control, Smarter Buildings, Smarter Pathing, Smarter Recruits, Smarter Walls and Themed Buildings each come with two plugins. *Vanilla* switches every option off, *Recommended* uses the recommended settings.
- **Aggressive AI Behaviour** and **Vanilla Interpretation Castles** each have a **Bare** choice, which only adds the files, and an **Applied** choice, which also assigns them to the AI lords.
- New modules: AIC Tactics, Ally Deliveries, Attack Move, Autosave, Custom Projectiles, Full Minimap, Gatehouse Fixes, Improved Siegeengines, Improved Tunnelers, Map Editor Improvements, Map Layer Fixes, Map Weather, Outpost Control, Scenario Settings Fix, Smarter Buildings, Smarter Pathing, Smarter Recruits, Smarter Walls, Smooth Zoom and Themed Buildings.
- New helper modules that other extensions use: chat, Map Render, Route Search and Time Provider.
- Updates include AI Swapper 1.5.0, AIC Loader 1.1.11, AutoClicker 1.0.3, Custom Skirmish Trails 1.5.5, Map Extensions 1.2.3, UCP2-Legacy 2.15.5 and UCP-Recorder 0.52.2.

See [Features](User-Guides/Features.md) for every extension in the Store, and the [Store release](https://github.com/UnofficialCrusaderPatch/UCP3-extensions-store/releases/tag/v3.0.8) for all versions.

For developers: a [Release Checklist](Developer-Zone/Release-Checklist.md) lists every step of a UCP release.

## September 2026 — UCP 3.0.7 store

- [Interface and Visual Fixes 0.1.5](https://github.com/UnofficialCrusaderPatch/UCP3-extensions-store/pull/50): improve compatibility checks and crash diagnostics, and correct lower tower doors. [Crash-reporting guide](https://github.com/Krarilotus/extension-interface-visual-fixes/blob/140758314f1acc7cfbf93925bc9d5ab8a4408a28/docs/crash-reporting.md).
- [Interface and Visual Fixes 0.1.4](https://github.com/UnofficialCrusaderPatch/UCP3-extensions-store/pull/39): stop repeating cliff textures along diagonal edges.
- [Interface and Visual Fixes 0.1.3](https://github.com/UnofficialCrusaderPatch/UCP3-extensions-store/pull/38): enable fixes by default, support Extreme and taller cliff textures.
- [Interface and Visual Fixes 0.1.2](https://github.com/UnofficialCrusaderPatch/UCP3-extensions-store/pull/37): connect cliff textures and keep tower doors aligned and visible.
- Interface and Visual Fixes 0.1.1: add concise translated descriptions and two feature screenshots.
- Add Interface and Visual Fixes: clearer lobbies, smoother building previews, distinct dead-tree stages, tower doors with cliff foundations and connected cliff textures. Enable each fix separately.

[Details and screenshots](https://github.com/UnofficialCrusaderPatch/UCP3-extensions-store/pull/34)
