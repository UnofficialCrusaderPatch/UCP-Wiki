# Configuration Guide

This guide shows how to find, install, choose and set up content in the UCP launcher (the UCP3 GUI). It describes launcher 1.0.19 with UCP 3.0.8. If you haven't installed the UCP yet, start with the [Installation](Installation.md) guide.

The launcher has four tabs you use most:

* **Store:** download and remove content.
* **Content:** choose which installed extensions are active, and in which order.
* **Customisations:** change the settings of your active extensions.
* **Launch:** start the game.

---

## Your Starting Setup

A new installation starts with **UCP3 Basics + Fixes**: the UCP2 default settings with their AI files and fixed vanilla castles, plus a set of reviewed bug fixes. You can switch to **UCP3 Basics** (without the fixes) or **UCP3 Recommended** (with new textures and a few extra features) as described under *Choosing One Option of a Family* below. See [Recommended Setups](Recommended-Setups.md) for other setups to try.

## Finding Content

The **Store** and **Content** tabs both have a search field and a tag filter.

* Type in **Search names and descriptions** to search names, descriptions and tags in your launcher language.
* Open **Tags** to filter by tag. For example, the **Mod packs** tag shows complete setups, and **Bug fixes**, **Maps**, **Textures** or **AI behavior** show what their names say.
* With several tags selected, **OR** shows content with any of them and **AND** only content with all of them.
* **Whole words** finds whole words only. Without it, the search also finds parts of words and small typing mistakes.
* **Exclude modules** hides the technical modules, so you see only plugins. **Clear filters** resets everything.

## Installing from the Store

1.  Open the **Store** tab and select the content you want.
2.  Click **Install**. Everything it needs is installed with it.
3.  Open the **Content** tab. Find the new content under **Available extensions** and click **Activate**.
4.  Click **Apply** to save your setup for the game.

In the **Activated extensions** list, extensions listed higher can override the settings of extensions listed lower. Use the arrows to change the order.

> **Tip:** In the **Launch** tab, open **View launch options** and turn on **Save (apply) configuration before launching the game** so you never start the game with unsaved changes.

## Choosing One Option of a Family

Some content comes as a **family**: several versions of the same thing, of which only one can be active. For example, **UCP3 Basics**, **UCP3 Basics + Fixes** and **UCP3 Recommended** are one family, and **A Crusader's Christmas** comes in three difficulties: **Normal**, **Story** and **Hard**.

* **In the Store**, a family shows as one row. Click ▸ to expand it and install the members you want.
* **In Content**, click **Select configuration** on the member you want. The active one shows **Selected configuration**.
* Before anything changes, the **Switch configuration** window lists the extensions that are **Added**, **Removed** or change to an **Other version**.
* If a saved setup selects two members of one family, the launcher asks you to **Choose one configuration per family**. Nothing loads until you choose.

## Settings a Plugin Requires

A plugin can require a value for a setting, for example a mod pack that needs a module switched on. In **Customisations**, such a setting is locked, and the launcher tells you which extension requires which value.

When one of your saved settings differs from a required value, the launcher changes it and shows each change as **old → new**, with the extension that requires it:

* **Required settings will change** appears before you activate or upgrade an extension. **Cancel** leaves your setup as it was.
* **Loaded settings changed** appears when you load a setup whose saved settings don't match. It shows your **Saved preference** next to the **Game setting**.

A changed setting keeps its new value, even after you remove the extension that required it. **Customisations** always shows the value the game uses.

## Updating Content

* In the **Content** tab, an installed extension with a newer version in the Store shows **Update available**. Click it to install that version with everything it needs. The extension keeps its place in the load order and its settings.
* After an update, the launcher can remove old versions that your setup no longer uses. It lists them first, and you can keep any version, for example for saved games made with it.

## Uninstalling from the Store

You can uninstall content from the **Store** tab, even while it is active.

1.  Select the installed content and click **Uninstall**.
2.  The **Review uninstall** window lists:
    * the **Selected packages**,
    * the **Dependent packages that must also be removed**, because they need what you remove,
    * for each version, whether it **can be reinstalled from the Store** or is **not in the Store: removal is permanent**.
3.  Tick **Remove unused dependencies too** to also remove packages that only the removed content needed. Packages that other content still uses are kept.

Active packages are deactivated first, and your current setup is saved before any files are removed.

## Saved Games

Some modules store their own data in saved games. Before you deactivate, uninstall or upgrade away such a module, the launcher warns you with **Saved games use these modules** and says, for each module:

* whether your saves still load without it (the game then skips its data), or
* whether saves made with it won't load without it.

**Cancel** leaves everything unchanged.

## Opening Folders

In the **Content** tab:

* The folder button at the top opens your game's `ucp` folder with all installed modules and plugins.
* The folder button on an extension shows that extension in File Explorer, active or not.

## Running Several Games at Once

To start a second game while one is already running, for example to test a LAN match on one PC:

1.  Open the **Launch** tab and click **View launch options**.
2.  Turn on **Allow Multiple Games**.

Each game writes its own log. Both games share saves and settings, unless you give one of them its own folder with **Change Game Data Directory**.

## When an Extension Fails to Start

The game still starts. The UCP logs an error that names the extension that failed and skips the extensions that need it; all other extensions still run. Deactivate or update the named extension. To share the logs with others, use **Troubleshooting** → **Export crash logs**.
