[< Back to Home](Home.md)

# Developer Zone

This guide covers the rules for building UCP3 extensions and the APIs the UCP3 framework provides. UCP3 is a Lua 5.4 modding framework for 32-bit Stronghold Crusader and Stronghold Crusader Extreme 1.41.

For a walkthrough of creating a content plugin, see [Creating Extensions](Modding-with-UCP/Creating-Extensions.md). For how UCP3 injects and loads extensions, see [Framework Architecture](Modding-with-UCP/Creating-Extensions/Framework-Architecture.md).

---

## Extension Rules

* **Modules vs. plugins:**
  * **Modules** live in `ucp/modules/<name>-<semver>/` (distributed as `<name>-<semver>.zip`, signed in the Store) and may patch game memory or load 32-bit DLLs.
  * **Plugins** live unzipped in `ucp/plugins/<name>-<semver>/`, ship content (`resources/`) and config only, and cannot touch memory directly.
  * Folder names must match `<name>-<semver>`, where `name` uses `[A-Za-z0-9-]+` and `version` matches `definition.yml`. Use the unversioned path aliases `ucp/modules/<name>/` and `ucp/plugins/<name>/` in configs (`io.resolveAliasedPath` expands them).
* **Modules stay neutral; plugins own presets:** Keep modules unopinionated with granular toggles and vanilla defaults in `options.yml`. Put curated presets, balance packs and alternative choices (`family`) in plugins with `config.yml`.
* **Declare dependencies and reuse owner modules:** List every extension you call or configure under `dependencies` in `definition.yml` — this controls load order. Reuse the framework and existing owner modules (such as `files`, `aicloader`, `ui`, `textResourceModifier`, `gmResourceModifier` and `map-extensions`) instead of duplicating hooks. See the [UCP3 API map](https://github.com/UnofficialCrusaderPatch/ucp-agent-guide/blob/main/docs/where-to-find.md) and [common mistakes](https://github.com/UnofficialCrusaderPatch/ucp-agent-guide/blob/main/docs/mistakes.md).
* **Patch with AOB scans, never fixed addresses:** Locate game code with AOB patterns (`core.AOBScan`, `utils.AOBExtract`), resolved once at startup. Check once, offline, that each pattern matches exactly one place in both Stronghold Crusader and Crusader Extreme 1.41; at runtime `core.AOBScan` is enough. If a pattern is missing or ambiguous, log an `ERROR` and leave that feature off so unrelated features still run and the framework's startup report names the failure. Keep per-tick and per-frame hooks minimal, and defer startup work that can wait.
* **Write data only through `userdata`:** Installed module and plugin files are read-only. Store persistent per-user files through `userdata.interface()`.
* **Use the game's language:** Read `data.version.getGameLanguage()` (after `afterInit`) for in-game text instead of adding an extension language option. Keep launcher descriptions and locale strings short and focused on current behaviour.
* **Do not hash package files:** Identify active setups by extension versions and effective settings (or `data.version.getDigest()`), not by hashing installed files.

---

## Module Structure and `init.lua`

A typical module contains:

* `definition.yml` **(Required):** name, display name, author, version, `type: module`, `meta: { version: 1.0.0 }`, and `dependencies` (as a map, e.g. `framework: ^3.0.0`). See [Extension File Reference](Modding-with-UCP/Creating-Extensions/Extension-File-Reference.md).
* `init.lua` **(Required for modules, optional for plugins):** entry point returning the module table and optional public export list.
* `options.yml` **(Optional):** user-facing options and defaults shown in the launcher.
* `config.yml` **(Optional):** configuration demands on other extensions.
* `locale/en.yml` and `locale/description-en.md` **(Optional):** UI strings and launcher description (add `-de`, `-fr`, etc. as needed).
* `*.lua` and optional 32-bit `*.dll` files (modules only; compiled against the framework's Lua 5.4 library).

### Startup Order

1. Every active extension's `init.lua` is loaded in load order.
2. Every active extension's `enable(self, config)` is called in load order.
3. The game runs its loading screen.
4. `afterInit` callbacks run just before the main game loop.

### The `init.lua` Contract

```lua
local feature = require("feature") -- loads ./feature.lua or ./feature/init.lua

local exports = {}

function exports:enable(config)
  -- Option URLs have the extension-name prefix stripped and values resolved:
  --   myModule.myFeature.enabled -> config.myFeature.enabled
  -- Missing branches can be nil; guard before reading.
  if config.myFeature and config.myFeature.enabled then
    feature.apply(config.myFeature.amount)
  end
end

function exports:disable(config)
  -- Not called by the framework; keep as a no-op.
end

function exports:doThing(x)
  return x * 2
end

-- List function names in `public` so plugins can call them via modules.myModule:doThing(...)
return exports, { public = { "doThing" } }
```

### Sandbox Rules

* **No global assignments:** Assigning to a global variable (`x = 1`) raises an error. Declare everything `local` or store state on `self`.
* **`require`:** Paths are relative to your extension root, using `.` for subfolders and **no** `.lua` suffix (adding `.lua` errors). Results are cached per extension. Modules can load a native DLL in their folder with `require("myLib.dll")`. Framework libraries are already globals, not requireable.
* **Logging:** `print(msg)` and `log(LEVEL, msg)` automatically prefix your extension name. Modules have the log level constants `FATAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG` and `VERBOSE`.
* **Environments:** Plugins only receive `modules` (public members), `plugins`, `utils`, `table`, `string`, `type`, `pairs`, `ipairs`, `log`, `print`, `require` and `userdata`. Modules also have `_G`, including `core`, `hooks`, `data`, `io`, `json`, `yaml` and `sha`.

---

## Framework API

### `core` (Modules)

* **AOB scanning:**
  * `core.AOBScanUnique(pattern)` — scans executable sections of the game image and returns `address`, or `nil, reason` (`"not found"`, `"found more than once"`, `"not searched completely"`). Not cached.
  * `core.AOBScan(pattern[, start[, stop]])` — returns the first match (cached for the default image range) or throws if not found. Pass `start` when setting `stop`.
  * `core.scanForAOB(pattern[, min[, max]])` — returns the first match or `nil`.
  * `core.matchesAOB(pattern, address)` — checks whether `address` matches `pattern`.
* **Data memory:** `core.readInteger`, `core.readSmallInteger`, `core.readByte`, `core.readBytes(addr, size)`, `core.readString(addr[, length])`, `core.writeInteger`, `core.writeSmallInteger`, `core.writeByte`, `core.writeBytes`, `core.writeString`, `core.allocate(size[, zero])`, `core.deallocate(addr)`, `core.copyMemory(dst, src, length)`, `core.setMemory(dst, value, length)`, `core.registerString(str)` (permanent), `core.CString(str)` (returns a garbage-collected object with `.address` and `:free()`), and `core.allocateGarbageCollectedObject(size[, zero])`.
* **Code patching and assembly:**
  * `core.writeCode(addr, codeTable[, compile])` — writes to executable memory; when `compile` is `true` (default), numbers `0x00`–`0xFF` emit 1 byte, other numbers emit 4-byte little-endian integers, nested tables flatten, and strings act as labels.
  * `core.writeCodeByte`, `core.writeCodeBytes`, `core.writeCodeInteger`, `core.writeCodeSmallInteger` write without compiling.
  * `core.allocateCode(sizeOrTable)`, `core.deallocateCode(addr)`, and `core.insertCode(addr, patchSize, codeTable[, returnTo][, "before"|"after"])` (jumps to new code and back; `"before"`/`"after"` copies overwritten bytes verbatim without relocating relative jumps or calls).
  * `core.assemble(script, valueMapping, origin)`, `core.allocateAssembly(script, valueMapping)`, and `core.AssemblyLambda(script, valueMapping)` assemble 32-bit FASM source.
  * Code-table helpers: `core.callTo`, `core.jmpTo`, `core.jeTo`, `core.relTo`, `core.relToLabel`, `core.relToCall`, `core.byteRelTo`, `core.shortRelTo`, `core.itob`, `core.stob`, `core.btoub`.
* **Hooking and calling game functions:**
  * `core.hookCode(luaFn, addr, argCount, callingConvention, hookSize)` — calls `luaFn` with integer arguments (`this` first for `CallingConvention.THISCALL`) and returns a function to invoke the original. Supports `CallingConvention.CDECL` and `CallingConvention.THISCALL` (`STDCALL` is not implemented).
  * `core.detourCode(luaFn, addr, detourSize)` — calls `luaFn(registers)` with `EAX`, `EBX`, `ECX`, `EDX`, `ESP`, `EBP`, `EDI`, `ESI`; **must return `registers`**. `detourSize` must be at least 5 and end on an instruction boundary.
  * `core.exposeCode(addr, argCount, callingConvention)` — exposes a game function to Lua; returns an integer (`TRUE` = `1`, `FALSE` = `0`).
* **DLLs:** `core.openLibraryHandle(path)` opens a DLL under `ucp/code` or `ucp/modules/` and returns a handle with `:require(module)` and `:getProcAddress(funcName)`.

Example of finding and patching game code safely:

```lua
local function applyFeaturePatch()
  -- The pattern was checked offline to match once in Crusader and in Extreme.
  local ok, addr = pcall(core.AOBScan, "8B 4D 08 83 C1 04 51")
  if not ok then
    log(ERROR, "My feature is off: its game code was not found")
    return
  end

  -- Replace the matched instructions with NOPs
  core.writeCodeBytes(addr, { 0x90, 0x90, 0x90, 0x90, 0x90, 0x90, 0x90 })
end
```

### `utils`

* `utils.AOBExtract(pattern[, start[, stop[, unpacked]]])` — scans with `core.AOBScan` and extracts captures: `@(...)` resolves a 5-byte relative `call`/`jmp` to an absolute target address, `I(...)` reads a 4-byte integer, and `(...)` reads a byte table.
* `utils.createLuaFunctionWrapper(callback)` — allocates an executable stub that detours into `callback(registers)`.
* Packing and helpers: `utils.intToBytes` (`utils.itob`), `utils.smallIntegerToBytes`, `utils.intToHex`, `utils.bytesToAOBString`, `utils.pack`, `utils.unpack`, `utils.OrderedTable`, plus `table.find`, `table.keys`, `table.values`, `table.length`, `table.update`, `table.dump`, `table.join` and `string.split`.

### `hooks` (Modules)

`hooks.registerHookCallback("afterInit", fn)` registers a callback that runs once the game has initialized its own objects, just before the main loop. Use it for UI, AI data, `data.version.getGameLanguage()`, and `userdata.interface()`. Errors thrown inside callbacks are caught and logged.

### Extension Interfaces (`modules.<name>` and `plugins.<name>`)

Always call methods on another extension with `:`:

```lua
modules.files:overrideFileWith("gfx/foo.tgx", "ucp/plugins/myPlugin/resources/foo.tgx")
```

* Proxies bind `self` to the target extension and block `enable`, `disable` and `init`.
* Returned tables become read-only proxies, and only the **first** return value passes through — return a table when you need multiple values.
* Assigning fields on `modules.<name>` or `plugins.<name>` raises an error.
* Plugins can only access names listed in the target's `public` table.

### `userdata` and Files

* **`userdata.interface()`** (modules and plugins; returns `nil` before `afterInit`) returns an interface scoped to `ucp/userdata/<extension>/`:
  * `ud:open(path, mode)` — open a file inside the extension's userdata folder (forward slashes only, no `..`).
  * `ud:mkdir(path, parents)` and `ud:remove(path, recurse)`.
  * `ud:rename(from, to)` — rename within the extension's userdata folder.
  * `ud.version` and `ud:setVersion(newVersion)` — track your saved data format version in `meta.json`.
* **`io` (modules):** `io.open` is restricted to the game directory. The framework also provides `io.mkdir`, `io.remove`, `io.resolveAliasedPath`, `io.lastWriteTime` and `io.gameRelativePath`.

### Game and Setup Info (`data.version`, Modules)

* `data.version.isExtreme()` — `true` on Stronghold Crusader Extreme.
* `data.version.getGameVersionMajor()` / `data.version.getGameVersionMinor()` — game version numbers.
* `data.version.getGameLanguage()` — lowercase language name (returns `nil` before `afterInit`).
* `data.version.getDigest()` — 40-character setup digest shown shortened in the main menu.

---

## Options and Locale (`options.yml` & `locale/`)

Define user-facing controls in `options.yml` with URLs prefixed by your extension name and vanilla defaults. Use `{{key}}` placeholders backed by `locale/en.yml` so the launcher can translate your options:

```yaml
# options.yml
meta:
  version: 1.0.0
options:
  - name: grp
    display: GroupBox
    header: "{{my_header}}"
    text: "{{my_descr}}"
    children:
      - url: myModule.myFeature.enabled
        display: Switch
        text: "{{enable_feature}}"
        contents:
          type: boolean
          value: false # Keep vanilla behaviour by default
```

In `locale/en.yml`, map each key to its text (`enable_feature: Enable feature`), along with optional `tags.<id>` and `family.<id>` / `family.<id>.configuration` labels. Add `locale/description-en.md` for the extension's launcher page. See [Configuration](Modding-with-UCP/Creating-Extensions/Configuration.md) and [Extension File Reference](Modding-with-UCP/Creating-Extensions/Extension-File-Reference.md) for all display types (`GroupBox`, `Switch`, `Number`, `Slider`, `Choice`, `CustomMenu`) and `config.yml` demands.

---

## Getting Started

1. **Use the Developer Build:** Download the Developer build of UCP3 to test unsigned local modules during development.
2. **Read Existing Modules:** Inspect existing modules (for example `extension-files`, `extension-aicloader` or `ucp_startResources`) to see real patterns in use.
3. **Ask on Discord:** Join the UCP Discord server for help with game internals, AOB patterns and module reviews.
