# Ocarina Reborn

The project website: **https://ocarina-pc-native-build.github.io/**

**Current release: v1.1.12 · December 27, 2026**

[Download / Releases](https://github.com/ocarina-pc-native-build/ocarina-pc-native-build.github.io/releases/latest) · [Discord](https://discord.gg/vDPAcc6JnY)

The website includes the forest background, feature cards, update section and community links. The current launcher and downloadable installer are v1.1.12: GPU memory and shader cache changes.

## Updating

Restart the launcher and click **Update**, then install over your existing installation. Afterwards, let the launcher update the game components. Saves and settings stay; existing working game data is reused.

## Latest update

**Ocarina Reborn v1.1.12 - GPU memory and shader cache**

- **Rendering** - Fixed a lookup that could miss part of a larger GPU memory region when a smaller one overlapped it.
- **Memory tracking** - The renderer can now grow its list of memory regions. Releasing the same region twice no longer removes another active entry.
- **Steam on Windows** - Disabled duplicate Vulkan shader recording for this process. NVIDIA users launching through Steam may see less repeat shader preparation when Steam redirects the game to an empty cache. Existing cache files stay in place.

Restart the launcher and select **Update**. No gameplay or regression tests were run. If you see missing graphics or repeated shader preparation, please post a fresh **Debug Package** in **#post-your-logs-here** and mention whether you launched through Steam.

## Licenses

The engine is distributed under [GPL-3.0-or-later](LICENSE). [License notices and corresponding source](CREDITS.md) are provided with the releases.

This repository's main branch contains the website. The actual launcher, engine and build source is in [OoT2026-PC-Recomp](https://github.com/misterrageguy-cyber/OoT2026-PC-Recomp), also linked from each release. Existing launchers use this repository's latest stable release and the `Ocarina-Reborn-Alpha-Setup.exe` asset name.

[Optional project support](https://buymeacoffee.com/hotdevilsauce) · [Publishing procedure](PUBLISHING.md)

Ocarina Reborn is an unofficial community project, not affiliated with Nintendo. No game files or encryption keys are provided.
