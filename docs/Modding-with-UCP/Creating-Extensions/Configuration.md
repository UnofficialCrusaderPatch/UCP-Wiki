[< Back to Creating Extensions](../Creating-Extensions.md)

# Configuration (`options.yml` & `config.yml`)

The UCP's configuration system allows for incredible flexibility. Module creators can expose options to users, and plugin creators can then combine and configure these modules to create unique gameplay experiences. This system revolves around two key files: `options.yml` and `config.yml`.

## The URL System

Every configurable option is identified by a unique "URL" or key. This is a dot-separated string that creates a structured hierarchy, like `moduleName.feature.option`. This ensures that every setting has a unique identifier and keeps configuration files organized.

**Example:** An option for AI wood purchasing might have the URL `AIImprovements.economy.woodPurchaseAmount`.

---

## `options.yml`: Providing Options to Users

An extension can include an `options.yml` file to define settings that end-users can change in the UCP GUI. Modules should use this to expose their features, allowing for maximum customization.

* **Goal:** Make your module unopinionated. Provide toggles, sliders, and choices to let users tailor the experience.
* **Defaults:** The default values in `options.yml` should, whenever possible, replicate the vanilla game's behavior.

### Example `options.yml`

This file defines a slider, a switch, and a choice dropdown.

```yaml
# options.yml
meta:
  version: 1.0.0
options:
  - url: myModule.features.exampleSlider
    text: "Example Slider"
    tooltip: "Controls the intensity of the feature."
    display: Slider
    contents:
      type: number
      min: 0
      max: 100
      step: 5
      value: 50 # Default value

  - url: myModule.features.enableSwitch
    text: "Enable Feature"
    tooltip: "Toggles the entire feature on or off."
    display: Switch
    contents:
      type: boolean
      value: true # Default value

  - url: myModule.behavior.difficulty
    text: "AI Difficulty"
    tooltip: "Select the AI's combat difficulty."
    display: Choice
    contents:
      type: choice
      choices:
        - name: easy
          text: "Easy Peasy"
        - name: normal
          text: "Normal"
        - name: hard
          text: "Nightmare"
      value: normal # Default value
```

### Where your options appear: `category`

An option or a `GroupBox` can carry a `category`: the path of headings under which the launcher's Customisations page shows it. The launcher merges headings that have exactly the same text, so options from many extensions share one tree.

* **Use the shared headings.** Place your options by what they do for the player, under the existing top-level headings: **AI**, **Balance Changes**, **Bugfixes**, **Quality of Life**, **Stability** and **Start resources**, and the subheadings below them (for example *Quality of Life → Display and camera* or *Bugfixes → Lobby and multiplayer*).
* **Don't add a heading named after your extension.** Your module's name is already shown on its options; a top-level heading per module turns the page into a long list.
* **Match the text in every language.** Write each heading as a locale key (`'{{qol}}'`) and give it the same text as an extension that already uses that heading, in each of your locale files. A heading that differs by one character becomes a new heading.
* **Keep headings short.** If a heading gets more than about five entries, look for a subheading by purpose; above ten, split it.

```yaml
# options.yml
- display: GroupBox
  category: ['{{qol}}', '{{cat_economy_controls}}']
  header: '{{group}}'
  children:
    - url: myModule.enabled
      # ...
```

```yaml
# locale/en.yml
qol: Quality of Life
cat_economy_controls: Economy controls
```

---

## `config.yml`: Demanding Configurations

An extension can also include a `config.yml` file to **demand** specific settings from its dependencies. This is how a "total conversion" plugin can ensure all the modules it relies on are configured correctly.

* **Goal:** Create a specific, curated experience. An "Ultimate AI Pack" plugin would use `config.yml` to set the health of units, the aggression of AI, and other parameters from different modules.

### Required vs. Suggested

To provide flexibility, demands can be either **required** or **suggested**.

* `required-value`: This is a hard requirement. If two active extensions have conflicting `required-value` demands for the same option, the GUI reports a conflict.
* `suggested-value`: This acts as a new default value. It can be overridden by other suggestions higher in the load order or by any `required-` demand.

### What Players See

A `required-` value is locked in the launcher's **Customisations**, and the launcher tells the player which extension requires which value.

When a player's saved setting differs from a required value, the launcher changes the saved setting to the required value and lists each change as *old → new*, with the extension that requires it:

* before the player activates or upgrades your extension (**Required settings will change**), and
* when a saved setup loads (**Loaded settings changed**).

The saved setting keeps the required value, even after your extension is removed again. The player's guide to this is in the [Configuration Guide](../../User-Guides/Getting-Started/Configuration-Guide.md).

### Example `config.yml`

Imagine a plugin "MyBalancePack" that depends on "myModule" from the example above. It suggests a default value of 90 for the slider and forces the difficulty to `hard`.

```yaml
# config.yml for MyBalancePack
# This file specifies demands on other extensions.
meta:
  version: 1.0.0
config-sparse:
  modules:
    myModule: # Name of the module this config applies to
      config:
        features:
          exampleSlider:
            contents:
              suggested-value: 90
        behavior:
          difficulty:
            contents:
              required-value: "hard" # Force the difficulty to 'hard'
```

## The Final Configuration

The UCP backend processes the `options.yml` from all modules and then applies the `config.yml` demands from all active extensions in their specified load order. This resolves all requirements and suggestions into a single, final configuration that is passed to the game. The GUI is responsible for detecting and reporting any conflicts to the user before they launch the game.