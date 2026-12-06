# Installation

You install the UCP in two steps: first the launcher (the UCP3 GUI), then the UCP framework from inside the launcher. The UCP works with Stronghold Crusader and Stronghold Crusader Extreme, version 1.41.

## Standard Installation

1.  **Download the launcher:** Get the latest **UCP3 GUI** from its [GitHub Releases page](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/releases/latest). On Windows, download the file ending in `x64-setup.exe` and run it. For Linux, see the [Linux guide](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/blob/main/LINUX.md).
2.  **Choose your game folder:** Start the launcher. Under *Browse to a Stronghold Crusader installation folder to get started*, click **Browse...** and select the folder that contains `Stronghold Crusader.exe`. On Steam, you find it with right-click on the game → **Manage** → **Browse local files**.
3.  **Install the framework:** In the **Overview** tab, click **Install the modding framework**. The launcher downloads the latest UCP and installs the **UCP3 Basics + Fixes** setup from the Store. When it asks to reload, confirm.
4.  **Launch:** Open the **Launch** tab and click the Crusader or Crusader Extreme logo. Once the UCP is installed, it also loads when you start the game from Steam or with `Stronghold Crusader.exe` or `Stronghold_Crusader_Extreme.exe`.

Next, see [Recommended Setups](Recommended-Setups.md) for other setups to try and the [Configuration Guide](Configuration-Guide.md) to change settings and install more content.

## Updating

* **The UCP:** When a new version is out, the launcher tells you. In the **Overview** tab, click **Check for updates for the modding framework**, then **Update modding framework installation**.
* **The launcher:** In the **Overview** tab, click **Check for frontend updates**.
* **Extensions:** In the **Content** tab, click **Update available** on an extension, or install the newer version from the **Store** tab.

## Uninstalling

In the **Overview** tab, click **Uninstall modding framework from this folder**. This removes the `ucp` folder with **every** module and plugin in it, including ones you made or added yourself, and your current configuration. Back up anything you want to keep first.

## Developer Build

The developer build allows you to create and test your own modules with unverified code. It bypasses the security measures that prevent arbitrary code execution, so **only use it for development purposes**.

Download the file ending in `-Developer.zip` from the [UCP3 releases page](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch3/releases/latest). In the launcher's **Overview** tab, click **Install modding framework to folder from Zip** and select that file.