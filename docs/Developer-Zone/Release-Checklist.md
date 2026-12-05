[< Back to Developer Zone](../Developer-Zone.md)

# Release Checklist

This page lists every step of a UCP release in order. It covers the modding framework, the launcher (UCP3-GUI), the extension store and the release notes. Work from top to bottom and tick each step; a missed step usually means players never see the update or its notes.

A release normally ships the framework, the launcher and a new store together. If you only release one of them, skip the other sections, but always do [Release notes](#5-release-notes).

## Before you start

- [ ] Every change is merged on its owner repo's main branch. Fixes found during testing go to the owner repo too, never only into an install or a zip.
- [ ] The release notes are written, short and player-first: what players notice comes first, notes for extension authors go under a separate heading. You will paste the same text in several places (see [Release notes](#5-release-notes)).
- [ ] The tag you are about to create does not exist yet. An old tag with the same name (for example from a withdrawn release) makes the release workflow fail. Rename the old release to a new tag such as `v1.0.17-withdrawn` instead of reusing it.
- [ ] You have the rights to run the release workflows in UnofficialCrusaderPatch3, UCP3-GUI and UCP3-extensions-store.

## 1. Framework (UnofficialCrusaderPatch3)

The workflow **Build & Release UCP3 backend** builds two packages: the signed, secure **Release** build that players get, and the **DevRelease** (Developer) build for extension authors. The Developer build skips the signature checks and shows a warning at start.

- [ ] Run the workflow with `pre_release` off and the full release notes as `release_message`. The default message links to a framework wiki changelog page that does not exist, so don't keep it.
- [ ] Open the new release and check that it is marked **Latest** and has four files: `UCP3-<version>-<commit>.zip` (Release), `...-Developer.zip`, `...-nupkg.zip` (the package C++ modules build against) and `latest.json`.
- [ ] Check the update feed. The launcher learns about new framework versions from gist `6a7c1de585ed6d60d9ce318c1825d9a7` (owned by `ucp3-machine`). Open its raw `latest.json` and confirm it names the new version.
  - If the workflow's "deploy gist" step failed with *Bad credentials*, the secret `UCP3_MACHINE_GIST_TOKEN` in the framework repo has expired. Ask the token owner to renew it and rerun only that step. You can also run **Sync framework auto-updater feed** in UCP3-GUI, which copies a framework release's `latest.json` into the gist, or copy it by hand. Until the feed is right, players who update still get the old version.

## 2. Launcher (UCP3-GUI)

- [ ] Write the changelog first: `docs/changelog/<version>.md` in the repo and a `# v<version>` section at the top of the [GUI wiki changelog](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/wiki/Changelog). The workflow's default release text links to `Changelog#v<version without dots>`, for example `#v1017`. If that section is missing, the link goes nowhere.
- [ ] Run **Build & Release Tauri app** with `pre_release` off. Paste the release notes as `release_message`, or keep the default link if the wiki section is complete.
- [ ] A test that fails on one platform only (Linux has a known flaky test) can be rerun with "Re-run failed jobs". Don't release with a test that fails twice.
- [ ] Check that the release has the Windows installer (`x64-setup.exe` and its signed `.nsis.zip`), the Linux `.deb` and `.AppImage` (with its signed `.tar.gz`) and `latest.json`. The launcher's own updater reads that `latest.json`. If it is missing, run the workflow again with `publish_existing_only` on.

## 3. Store (UCP3-extensions-store)

The store for framework `X.Y.Z` lives on the branch `X.Y.Z`. A push to that branch builds every recipe, signs the packages and replaces the files of release `vX.Y.Z` (`store.yml` plus one zip per extension). Each entry in `store.yml` carries its package's `hash` and `signature`; the secure framework refuses packages that don't match.

- [ ] Every recipe pins an exact commit (`github-sha`). If an owner can't merge in time, pin your tested fork commit and tell the owner in their PR; repin after they merge.
- [ ] **Any content change needs a new version** in the extension's `definition.yml`. The build reuses an already published package with the same name and version, so a changed package with an old version number is silently replaced by the old one. The only exception is an explicitly approved correction (see `docs/same-version-corrections.md` in the store repo), and installed copies still need a manual reinstall.
- [ ] Write `docs/changelog/X.Y.Z.md`. Its first lines name the framework and launcher versions the store is for.
- [ ] Push or merge to the branch and watch the build. If a C++ module fails with **NU1015**, its project has a `PackageReference` to `UnofficialCrusaderPatch3` without a version; newer NuGet treats that as an error. Fix it in the module repo by adding the version, then repin.
- [ ] Download the released `store.yml` and check the entry count, the versions you meant to ship and that every entry has a hash and a signature.

## 4. Test what players get

Test the released files, not your build folders.

- [ ] Fresh game folder, launcher from the GUI release, framework updated through the launcher, extensions installed from the Store tab.
- [ ] The framework is the signed **Release** build. If the game says the store could not be verified, something is unsigned or out of date; fix the release, never switch the tester to the Developer build to get past it.
- [ ] Start a skirmish in both Crusader and Extreme with the new extensions active. The log has no ERROR lines.
- [ ] Every extension you changed opens its description in the Store tab, before and after installing it.

## 5. Release notes

Players see notes in five places. Each one is filled separately.

- [ ] **Framework release** on GitHub: the release body (edit the release if the workflow wrote only a link).
- [ ] **Launcher release** on GitHub and the **GUI wiki changelog**.
- [ ] **Launcher News panel**: it reads `NEWS/NEWS-<language>.md` from the `main` branch of [UnofficialCrusaderPatch](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch), and `NEWS.md` as the fallback. Add one entry to all nine language files and to `NEWS.md` (see below).
- [ ] **This wiki's [Changelog](../Changelog.md)**: one section per release with links to the full notes.
- [ ] **Announcements** on Discord (under 2000 characters) and other channels, after the test above has passed.

### Writing a News entry

The panel shows the newest entry of each category: `framework`, `frontend` (the launcher), `store` and `community`. A framework release that gets no `framework` entry leaves the old one on display. New entries go at the top:

```markdown
# Modding Framework version 3.0.8 released
[meta]: <> (
timestamp: 2026-12-01
category: framework
)

UCP 3.0.8 is out! ...

---

```

- The meta block ends at the first `)`, so don't use brackets inside it.
- Entries are separated by a line with only `---`.
- Use the launcher's own translations for button and tab names (`resources/lang/sources/<language>.yaml` in UCP3-GUI), so players find what the entry describes.
- Open a pull request with all ten files at once; the panel shows the change as soon as it is merged.

## 6. Plugins and mod packs in the store

These points apply to every plugin release, including updates between framework releases.

- [ ] **Version:** bump it for every content change (see the store section).
- [ ] **Description pictures:** the Store tab shows a description before the extension is installed. Pictures with a relative path (`images/x.png`) and `#page:` links only work after installing. Link pictures with an absolute `https://raw.githubusercontent.com/...` address to the published branch.
- [ ] **Tags:** use the tags the launcher knows, so players can filter by them: `ai`, `aiv`, `aic`, `aia`, `balance`, `bugfixes`, `maps`, `modpack`, `scenarios`, `sounds`, `textures`, `tools`, `behavior`, `economy`, `interface`, `multiplayer`, `replay`. The launcher adds `plugin` or `module`, `family`, `files`, `code`, `config` and `options` by itself. A complete set of maps, AIs and settings is a `modpack`.
- [ ] **README:** the public README is for players: what it is, how to install it, links to the translated descriptions. Build notes, tools and author instructions go into a `docs/` folder.
- [ ] **Dependencies:** a player who uninstalls an extension also loses every extension that depends on it; the launcher lists them first. Make shared content a dependency only where every depender needs it, and use a [family](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/blob/main/docs/extension-families.md) for alternative configurations of the same plugin.
