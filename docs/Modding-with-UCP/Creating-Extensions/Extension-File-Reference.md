# Extension File Reference

This page provides a detailed breakdown of the common file structure used by all UCP extensions.

* `/definition.yml` **(Required)**
    * Defines the extension's metadata: its unique name, version, author, and dependencies on other extensions.
    * `save-state` (modules only, optional): set it when your module writes its own data into saved games. `optional` means saves still load without the module and its data is skipped; `required` means saves made with the module won't load without it. Leave it out if the module writes nothing into saves. The launcher warns players before such a module leaves their setup. Details: [save-state](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/blob/main/docs/save-state.md).
    * `family` (plugins only, optional): groups alternative plugins, such as difficulties or a Bare and an Applied version, so that only one of them is active. The root plugin lists the other members in `members` and can name the member the launcher offers first in `default`; members only name the family. Details: [extension families](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/blob/main/docs/extension-families.md).
    * `tags` (optional): a list of tag IDs that players can filter by in the launcher, such as `modpack`. Label them with `tags.<id>` keys in your locale files.

* `/options.yml` (Optional)
    * Defines configuration options that will be displayed to the user in the UCP GUI, such as toggles, sliders, or dropdowns. You must specify UI display information and default values here.

* `/config.yml` (Optional)
    * Specifies configuration *demands* placed on other extensions (dependencies). For example, a balance mod can require a specific setting from a core UCP module.

* `/locale/en.yml` (Optional)
    * Contains localization strings for translating your extension's UI options for different languages.
    * `family.<id>` and `family.<id>.configuration` label a family and this plugin's choice in it, for example `family.example: Example` and `family.example.configuration: Applied`.

* `/locale/description-en.md` (Optional)
    * A Markdown file containing a rich description of your extension, displayed when a user selects it in the GUI.
    * It can link pages from your locale files with `[label](#page:key)` (the launcher adds a Back button), colour text with `[text](#color:#rrggbb)`, and show images from your extension's folder or zip.

* `/init.lua` (Required for modules)
    * The entry point for any scripted logic. If present, it must return a table with `enable` and `disable` functions. The `enable` function is called when the framework starts up.

    ```lua
    return {
      enable = function(self, config)
        -- Your setup code goes here
      end,
      disable = function(self, config)
        -- Not called by the framework
      end,
    }
    ```