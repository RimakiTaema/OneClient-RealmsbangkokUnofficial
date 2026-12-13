# RealmsBangkok Client (Unofficial Fork From OneClient)

An unofficial modification of the [OneClient main menu mod](https://github.com/Polyfrost/OneClient) that gives the Minecraft title screen a RealmsBangkok theme and connects you to the RealmsBangkok server.

> **Unofficial. Use with caution.** This project is not an official Polyfrost release and is not endorsed by Polyfrost nor Realmsbangkok.

**Server:** `play.realmsbangkok.com`
**Supported version:** Minecraft 26.3 on Fabric

## Features

- RealmsBangkok-themed main menu, interface and styling
- Direct connection to the RealmsBangkok server
- Fixed server destination, with no server selection in the client menu
- PolyPlus features shown in the menu, grayed out and disabled
- No wardrobe (removed from this client)

To play on other servers, use a separate, unmodified instance.

## Requirements

- [Fabric Loader](https://fabricmc.net/)
- [OneConfig](https://modrinth.com/mod/oneconfig)
- [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin)

The [OneClient launcher](https://github.com/Polyfrost/OneLauncher) is the recommended way to set up the instance.

RealmsBangkok Client replaces the OneClient main menu mod. Do not install both. It also should not be installed alongside PolyPlus, which includes its own copy of that menu.

## Installation

1. Install the [OneClient launcher](https://github.com/Polyfrost/OneLauncher).
2. Create a dedicated Minecraft 26.3 Fabric instance for RealmsBangkok.
3. Open the instance's `mods` folder and back it up.
4. Remove the OneClient main menu mod and PolyPlus, if present.
5. Add the RealmsBangkok Client `.jar`, OneConfig and Fabric Language Kotlin.
6. Launch the instance.
7. On the main menu, select the RealmsBangkok connection option.

## Disabled PolyPlus Features

This is a custom client, and PolyPlus features are disabled in it. They stay visible but grayed out and cannot be opened or selected. Hovering over one explains why.

| Feature | Tooltip |
| --- | --- |
| Cosmetics | "Not available: API limitations prevent the client from retrieving server cosmetics." |
| News | "Not available: RealmsBangkok news cannot currently be retrieved." |
| Other PolyPlus features | "Not available: this feature is disabled in RealmsBangkok Client." |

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
- [PolyPlus](https://github.com/Polyfrost/PolyPlus) by [Polyfrost](https://polyfrost.org/): the features shown disabled in this client
- [OneConfig](https://modrinth.com/mod/oneconfig): configuration framework
- [Fabric](https://fabricmc.net/): mod loader

## License

<!-- TODO: state the license of the upstream mod (check its LICENSE file), add it to this repository, and link to your source code. -->

## Disclaimer

This is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.

This is my own independent fork, developed and maintained by me. It is not an official fork or client of Polyfrost or the RealmsBangkok server, and neither of them is responsible for it. Install and use it at your own discretion.
