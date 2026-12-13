# RealmsBangkok Client (Unofficial Fork From OneClient)

An unofficial modification of the [OneClient main menu mod](https://github.com/Polyfrost/OneClient) that gives the Minecraft title screen a RealmsBangkok theme and connects you to the RealmsBangkok server.

> **Unofficial. Use with caution.** This project is not an official Polyfrost release and is not endorsed by Polyfrost nor Realmsbangkok.

**Server:** `play.realmsbangkok.com`
**Supported version:** Minecraft 26.3 on Fabric

## Features

- RealmsBangkok-themed main menu, interface and styling
- Direct connection to the RealmsBangkok server
- Fixed server destination, with no server selection in the client menu
- Cosmetics and News shown grayed out and disabled, with explanatory tooltips
- PolyPlus owns its companion features; this menu does not add duplicate Wardrobe, News, or Cosmetics controls

To play on other servers, use a separate, unmodified instance.

The current logo and mod icon are clearly marked placeholders because no RealmsBangkok brand assets were supplied. Replace them with an approved client logo (transparent SVG or high-resolution PNG), matching square mod icon, and official brand colors when available.

## Requirements

- Minecraft 26.3, Java 25, and [Fabric Loader](https://fabricmc.net/) 0.19.5 or newer
- [OneConfig](https://modrinth.com/mod/oneconfig) 1.11.2 or newer
- [PolyCompose](https://repo.polyfrost.org/releases/) 3.1.5 or newer
- [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin) 1.14.4 or newer
- Fabric API 0.166.2+26.3, matching Minecraft 26.3

Use one compatible copy of each shared library. PolyPlus supplies the additional required dependency on Fabric API; do not install duplicate library jars.

The [OneClient launcher](https://github.com/Polyfrost/OneLauncher) is the recommended way to set up the instance.

This custom OneClient fork is designed to work best with the [RealmsBangkok PolyPlus fork](https://github.com/RimakiTaema/PolyPlus-RealmsbangkokUnofficial). Install the two RealmsBangkok forks together for the recommended setup. Replace the original OneClient main menu mod and original PolyPlus mod with these customized builds; do not install duplicate original and customized copies side by side.

## Installation

1. Install the [OneClient launcher](https://github.com/Polyfrost/OneLauncher).
2. Create a dedicated Minecraft 26.3 Fabric instance for RealmsBangkok.
3. Open the instance's `mods` folder and back it up.
4. Remove the original OneClient main menu mod and original PolyPlus mod, if present. Keep required dependencies.
5. Add the RealmsBangkok Client `.jar`, the [RealmsBangkok PolyPlus fork](https://github.com/RimakiTaema/PolyPlus-RealmsbangkokUnofficial) `.jar`, and the compatible dependencies listed above.
6. Make sure you have only one build of each mod installed; do not keep original and customized copies side by side.
7. Launch the instance.
8. On the main menu, select the RealmsBangkok connection option.

## Downloading a Build

Each push to `main` builds the Minecraft 26.3 Fabric jar in GitHub Actions. To build one on demand, open the repository's **Actions** tab, choose **Build Client Artifact**, and select **Run workflow**. After the run succeeds, download the `realmsbangkokclient-minecraft-26.3-fabric-...` artifact from the run summary. Artifacts expire after 14 days; this workflow does not create a release or publish the mod.

## PolyPlus Integration

This custom OneClient fork is intended to be paired with the [RealmsBangkok PolyPlus fork](https://github.com/RimakiTaema/PolyPlus-RealmsbangkokUnofficial). The custom OneClient fork provides the RealmsBangkok client menu, while the PolyPlus fork supplies its companion features.

The custom OneClient fork owns the title screen and fixed server connection. PolyPlus must not replace that menu; it provides its other companion features. Cosmetics and News remain disabled until a compatible RealmsBangkok API or data source is implemented and working. PolyPlus Wardrobe remains in the companion mod but is disabled while its required cosmetics API is unavailable. Neither fork should show fabricated RealmsBangkok announcements or cosmetics.

| Feature | Tooltip |
| --- | --- |
| Cosmetics | "Not available: API limitations prevent the client from retrieving server cosmetics." |
| News | "Not available: RealmsBangkok news cannot currently be retrieved." |

## Server Rules and Bans

Using this client does not exempt anyone, including its developer, from RealmsBangkok server rules. The server's owners and administrators may kick, restrict, suspend or ban any player at their discretion.

The client developer and maintainer are not responsible for bans or other moderation decisions and cannot provide an unban. Send appeals to the server administration team.

## Support

- **Client issues:** contact the project maintainer.
- **Server issues and ban appeals:** contact the RealmsBangkok server team.

Polyfrost does not provide support for this modification.

## AI Usage Disclosure

All RealmsBangkok-specific code and documentation were produced with AI assistance, including implementation, debugging and this README. The project owner sets requirements, reviews changes and manages the project. Upstream code from OneClient is the work of its original authors.

## Credits

- [OneClient main menu mod](https://github.com/Polyfrost/OneClient) by [Polyfrost](https://polyfrost.org/): the original this project modifies
- [RealmsBangkok PolyPlus fork](https://github.com/RimakiTaema/PolyPlus-RealmsbangkokUnofficial): recommended companion mod for this custom client
- [PolyPlus](https://github.com/Polyfrost/PolyPlus) by [Polyfrost](https://polyfrost.org/): upstream companion project
- [OneConfig](https://modrinth.com/mod/oneconfig): configuration framework
- [Fabric](https://fabricmc.net/): mod loader

## License

This project retains the upstream GNU General Public License, version 3.0, in [`LICENSE.md`](LICENSE.md). The OneClient-derived source remains credited to Polyfrost; this unofficial fork is independently maintained.

## Disclaimer

This is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.

This is my own independent fork, developed and maintained by me. It is not an official fork or client of Polyfrost or the RealmsBangkok server, and neither of them is responsible for it. Install and use it at your own discretion.
