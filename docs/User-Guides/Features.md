# Features

The Unofficial Crusader Patch 3 has three parts:

* **The launcher (UCP3 GUI)** installs and updates the UCP, manages your content and starts the game.
* **The framework** loads into Stronghold Crusader or Stronghold Crusader Extreme 1.41 and runs your active extensions.
* **Extensions** add the features. *Modules* change how the game works. *Plugins* bring content and settings: AI lords, castles, maps, textures, balance and ready-made setups.

You install every extension below from the launcher's **Store** tab. A new installation starts with **UCP3 Basics + Fixes**. To get started, see the [Installation](Getting-Started/Installation.md) guide and the [Configuration Guide](Getting-Started/Configuration-Guide.md).

---

## Launcher

* **Overview:** install, update and remove the UCP for a game folder.
* **Store:** install and update extensions. When you uninstall something, the launcher also lists the packages that depend on it and can remove dependencies nothing else uses. After an update, it can remove old versions your setup no longer uses; you can keep any version.
* **Content:** activate extensions and set their order. See what each one needs and what uses it, and open its folder. An extension with a newer version in the Store shows **Update available**.
* **Search and tags:** search names, descriptions and tags in your launcher language, and filter by tags such as **Mod packs** or **Bug fixes**.
* **Families:** some content comes in several versions, such as difficulties, of which only one can be active. Pick one; the launcher shows what changes first.
* **Required settings:** when a plugin requires a value, the launcher sets it and shows each change as old → new.
* **Saved games:** before you deactivate, remove or upgrade away a module your saves need, the launcher names it and asks first.
* **Customisations:** every setting of your active extensions in one place.
* **Launch:** start Crusader or Crusader Extreme, also several games at once.

## Framework

* Loads extensions in the right order and checks their versions and dependencies.
* If an extension fails to start, the framework logs its name, skips the extensions that need it, and starts all others.
* Shows a short code for the active setup on the main menu, so players can check they use the same setup.
* Asks before it runs when security checks were switched off from the command line.
* Supports Stronghold Crusader and Stronghold Crusader Extreme 1.41.

---

## Ready-made Setups

| Plugin | What it selects | Authors |
| :--- | :--- | :--- |
| UCP3 Basics | The UCP2 default settings with their AI files and fixed vanilla castles, and the Graphics API Replacer | UCP contributors |
| UCP3 Basics + Fixes | UCP3 Basics plus the reviewed bug fixes. New installations start with it. | UCP contributors |
| UCP3 Recommended | UCP3 Basics + Fixes plus Conquering Arabia textures, the lobby options of Interface and Visual Fixes, and Build Over Workers | UCP contributors |
| UCP3 Fixes | The reviewed bug fixes on their own | UCP contributors |
| UCP2-Legacy: Default Settings | The settings of UCP 2.15 | gynt |

UCP3 Basics, UCP3 Basics + Fixes and UCP3 Recommended are one family: only one of them is active at a time.

Attack Move, Gatehouse Fixes, Improved Siegeengines, Improved Tunnelers, Map Editor Improvements, Outpost Control, Smarter Buildings, Smarter Pathing, Smarter Recruits, Smarter Walls and Themed Buildings each come with two plugins in one family: **Vanilla** switches every option of the module off, **Recommended** uses the recommended settings. Every option can still be changed in Customisations.

---

## Modules

### Fixes

| Module | What it does | Authors |
| :--- | :--- | :--- |
| Worker Delivery Fix | Workers deliver to granaries and armories they can reach when the way to the keep is blocked. | UCP contributors |
| Gatehouse Capture Fix | Only living troops capture or hold a gatehouse. | UCP contributors |
| Hunter Targeting Fix | Hunters find nearby deer and move closer when a shot is blocked. | UCP contributors |
| Fixed Engineers | Cleans up siege crews, protects engineers leaving siege equipment, and keeps catapults and trebuchets still when they target a unit. | UCP contributors |
| Scenario Settings Fix | Troops, weapons and goods a map forbids stay forbidden in skirmish, multiplayer and Play a Map. | UCP contributors |
| Map Layer Fixes | Stops parts of the map from being cut off from each other, which left lords unable to reach their workplaces and made their workers vanish, and fixes an error in the AI's moat selection when there is no moat. | Krarilotus |
| AI: Hop Farm Counting Fix | Hop farms count towards the AI's farm limit. | Daniel Fleger (Samurai) |
| Interface and Visual Fixes | Fixes missing lobby information and visual glitches in building previews, towers, terrain and scenery. | Krarilotus, Monsterfish |
| Audio Fixes | Fixes startup, video and positional sound. | Krarilotus |
| Gatehouse Fixes | Gatehouses close by enemy distance, with options for roof access and ranged damage. | Monsterfish & Krarilotus |
| Smarter Walls | Easier wall drawing; fixes repairs, ladders and how troops use walls. | Monsterfish & Krarilotus |
| Smarter Pathing | Workers recover from blocked routes; assassins resume their orders after a fight. | Monsterfish & Krarilotus |
| Smarter Buildings | Blocked workers try another door; more repair controls; fire brigade, farm, hunting and stable settings. | Monsterfish & Krarilotus |
| Worker improvements | Keeps workers productive and avoids despawning and stuck workers. | gynt |

### AI

| Module | What it does | Authors |
| :--- | :--- | :--- |
| AI Swapper | Choose the AI for each lord and mix personalities, castles, voices and other parts. | TheRedDaemon, gynt & Krarilotus |
| AIC Tactics | Set how AI lords recruit, raid, attack, lay siege and help allies; each personality can bring its own tactics. | Krarilotus, Monsterfish |
| AI: AIV Troop Behaviour | Restores missing defender positions in AI castles; choose whether AI troops defend or dig, and whether defenders hold or patrol. | Krarilotus, Daniel Fleger (Samurai) |
| AI: Ox Tethers | Controls how many ox tethers the AI builds for each quarry. | gynt & Krarilotus |
| Improved Siegeengines | Better AI catapults, trebuchets, siege towers and shields; troops can board siege towers. | Monsterfish & Krarilotus |
| Improved Tunnelers | Better tunnel digging, targets and breaches; separate attack and dig commands. | Monsterfish & Krarilotus |
| Outpost Control | Set the defenders, wave size, growth and timing of outposts. | Monsterfish & Krarilotus |

### Gameplay and Controls

| Module | What it does | Authors |
| :--- | :--- | :--- |
| UCP2-Legacy | The UCP2 features, ported to UCP3. | — |
| Rebalancer | Changes game balance from a JSON file. | CIO |
| Running Units | Macemen, spearmen, slingers and slaves can run; choose how AI lords use it. | gynt & Krarilotus |
| Start Resources & Troops | Starting troops, gold and goods for Normal, Crusader and Deathmatch. | gynt & Krarilotus |
| Custom Projectiles | Change what units fire, how often, how far and at what. | Krarilotus |
| Citizens | Turn off drunkards, chickens, mothers, children or the jester. | gynt |
| Custom Hotkeys | Rebind keys and mouse buttons, with Game Default, Modern RTS and Grid layouts. | Krarilotus, Monsterfish |
| Attack Move | Shift-click to give troops a route they follow in their combat stance. | Monsterfish & Krarilotus |
| Smarter Recruits | Rally orders and stances for new recruits. | Monsterfish & Krarilotus |
| Build Over Workers | Place buildings and walls where your workers stand; they step aside. | Monsterfish |
| Ally Deliveries | Send goods to an ally again every month, quarter or year, up to three goods per ally. | Krarilotus |
| Auto market (BETA) | Buy and sell goods automatically to keep your stock levels. | gynt & Krarilotus |
| Autosave | Rotating autosaves in single player. | Monsterfish & Krarilotus |
| Smooth Zoom | Smooth map zoom with the mouse wheel. | Monsterfish & Krarilotus |
| Full Minimap | The minimap shows the whole map on every map size. | Krarilotus |
| AutoClicker | Hold Shift over a market or recruit button to repeat the click. | americanpotato & Krarilotus |
| Themed Buildings | Chapels, churches and cathedrals match their lord's culture. | Monsterfish & Krarilotus |

### Maps, Trails and Graphics

| Module | What it does | Authors |
| :--- | :--- | :--- |
| Custom Skirmish Trails | Play or build skirmish trails with their own missions, maps, briefings and progress. | gynt, Monsterfish, Heroesflorian, Krarilotus |
| Map Editor Improvements | More terrain and castle tools in the map editor, including undo. | Monsterfish, Heroesflorian & Krarilotus |
| Map PNG | Import and export terrain and height maps as PNG images in the map editor. | Krarilotus, Monsterfish |
| Map Weather | Draws weather over the map. | Krarilotus |
| Graphics API Replacer | Shows the game through DirectX 11 or OpenGL instead of DirectDraw, with window size options. | TheRedDaemon & Krarilotus |

### Multiplayer and Replays

| Module | What it does | Authors |
| :--- | :--- | :--- |
| Steam Multiplayer (beta) | Play multiplayer through Steam. | Gynt |
| UCP-Recorder | Records skirmishes and multiplayer matches and plays them back from the battle history. | Corax |

### Shared Modules

These are installed automatically when other content needs them.

| Module | What it does | Authors |
| :--- | :--- | :--- |
| AIC Loader | Loads AI personalities (see [AI Character Parameters](../Stronghold-Crusader-Wiki/AI-Lords/AI-Character-Parameters.md)). | gynt, TheRedDaemon & Krarilotus |
| AIV Loader | Loads AI castle layouts. | gynt, TheRedDaemon & Krarilotus |
| files | Lets extensions replace game files. | gynt, TheRedDaemon, Krarilotus |
| maploader | Loads maps and saves from a chosen folder. | gynt |
| Map Extensions | Stores extra data in map and save files. | gynt & Krarilotus |
| Map Render | Lets modules draw on the map picture. | Krarilotus, Monsterfish |
| Route Search | Lets modules combine their routing rules. | Krarilotus, Monsterfish |
| protocol | Keeps actions added by modules in sync in multiplayer. | gynt & Krarilotus |
| chat | Lets modules read and answer chat, and opens chat in every game mode. | gynt & Krarilotus |
| ui | Extends the game's user interface. | gynt |
| Gm Resource Modifier | Changes the game's images while it runs. | TheRedDaemon |
| Text Resource Modifier | Replaces game texts. | TheRedDaemon |
| WinProc Handler | Shares the game window's input with modules. | TheRedDaemon |
| Time Provider | Shares timing with modules. | TheRedDaemon |
| luajit | Runs heavy module code faster. | gynt |
| cffi | Lets modules call game code directly. | gynt |

---

## Plugins

### Scenarios

| Plugin | What it is | Authors |
| :--- | :--- | :--- |
| A Crusader's Christmas | An advent calendar of 25 castles on the Extreme trail; one more door opens each day in December. Comes in Normal, Story and Hard. | Krarilotus |

### AI Lords

| Plugin | Authors |
| :--- | :--- |
| Aggressive AI Behaviour (+ Applied) | Krarilotus |
| ApeX AI Behaviour (+ Applied) | Xander10alpha |
| Legends Of The Orient AI | Crusader Pilaw |
| Schlossgespenst AI (+ files) | Schlossgespenst |
| Ascension (PvP balance) - Early pressure AIs | Schlossgespenst |
| Ascension AI | Ascension Group |
| Community Paket (+ Files) | Nevikov |
| Die-neuen-Herrscher-KI-Files | Hacksuelze |
| Kirito Kun KI | Xander10alpha |
| Kommander-AI | Xander10alpha |
| Seraphine & Der Verehrer | Krarilotus, Xander10alpha |
| Mod-KI-Team-Liga | Pilaw, Nevikov, Tobbi, Heavens |
| Ascension-AI-Tournament | Xander10alpha & Krarilotus |
| UCP2-Legacy: Revised AI Files | UCP-Team |
| UCP2-Legacy: Patched AI Behaviour Applied | UCP-Team |

### Castles

| Plugin | Authors |
| :--- | :--- |
| Vanilla Interpretation Castles (+ Applied) | Krarilotus |
| Evrey Castles Applied | Evrey & UCP-Team |
| Tatha Castles Applied | Tatha & UCP-Team |
| Vanilla Fixed Castles Applied | Evrey & UCP-Team |

### Mod Packs and Balance

| Plugin | Authors |
| :--- | :--- |
| Vanilla Retraced Unlocked | Krarilotus & Crusader Pilaw |
| Legends Of The Orient | Crusader Pilaw |
| Die-neuen-Herrscher | Hacksuelze |
| Xanders-Plug-and-Play | Xander10alpha |
| Xanders-UCP-AI-Default | Xander10alpha |
| Ascension-Multiplayer | Ascension Group |
| Ascension-Balance | Krarilotus |
| Ascension-AI-Balance | Krarilotus |
| New Balance (Nevikov) | Nevikov |

### Maps

| Plugin | Authors |
| :--- | :--- |
| Ascension-Maps | Ascension Group including Altaruss'28, CIO61, Lord Hühnerfutter, F2erni8, Krarilotus, Crusader Pilaw, Heroesflorian and more |
| AI Tournament Maps | Krarilotus, Crusader Pilaw, Nevikov, Hacksülze |

### Textures

| Plugin | Authors |
| :--- | :--- |
| Conquering Arabia | Monsterfish_ |
| Conquering Europe | Monsterfish_ |
| Conquering Christmas | Monsterfish_ & Krarilotus |

---

## Tools

* **[AI Toolkit](https://github.com/Schlossgespensty/AI-Toolkit/releases/latest):** the official editor for UCP AIs. Download the `windows-x64` zip from the latest release; the Toolkit updates itself from there.

## More

* [Installation](Getting-Started/Installation.md)
* [Configuration Guide](Getting-Started/Configuration-Guide.md)
* [AI Character Parameters](../Stronghold-Crusader-Wiki/AI-Lords/AI-Character-Parameters.md)
* [Creating a Plugin](../Modding-with-UCP/Creating-Extensions/Creating-a-Plugin.md)
