> [!TIP]\
> All file paths mentioned in this FAQ are relative to your game folder, e.g. `BepInEx/LogOutput.log` = `[game folder]/BepInEx/LogOutput.log`, where `[game folder]` is the path to the folder containing the game's executable (e.g. `Supermarket Simulator.exe`).
> 
> Steam users can find this folder by right-clicking the game in their Steam library and selecting `Manage` -> `Browse local files`.

## What is this?

BepInEx is a general purpose framework for Unity modding. This is a BepInEx pack for Supermarket Simulator, preconfigured and ready to use.

## Is it compatible with MelonLoader?

Unfortunately, not since the v1.1 update to Supermarket Simulator was released. This update made many signifcant changes to the game which collectively have rendered all mods broken, and the magic glue we previously used to load MelonLoader mods with BepInEx is not supported for the latest IL2CPP game builds.

As such, we have made the decision to drop MelonLoader support as the majority of active mod developers for Supermarket Simulator are using BepInEx.

If you do choose to install MelonLoader, any BepInEx mods you have installed will stop working until you uninstall MelonLoader.

## What happened to macOS support?

With the release of the v1.1 update to Supermarket Simulator, the game developers have decided to enable IL2CPP, which fundamentally changes how the game works under the hood. Unfortunately, as of yet we have not found a way to get any mod loaders to work with the IL2CPP build of the game on macOS.

You may find some success if you are willing to use tools like CrossOver or HyperPlay to install a Windows copy of Steam and the game, and configure your bottle with the environment variable `WINEDLLOVERRIDES="winhttp=n,b"` or modify its Wine Configuration to add `winhttp` as an override in the **Libraries** tab. Please note that I offer no support for this.

## I'm running a pirated copy of the game and something isn't working right!

Tough luck. I won't be helping you with that. If you have problems running mods on a pirated copy of a game, 99% of the time it's the pirated copy that's the problem, not the mods.

Mods operate under the assumption that the game is in a specific state, has specific code which does specific things that they can rely on. If these assumptions are proven false, then their mod is not going to be able to function correctly.

Pirated copies of games frequently break these assumptions, and therefore frequently break mods. If you're getting bugs when running a pirated copy of a game, the most likely solution is to run a legitimate copy of the game. No developer is going to want to help you until you try that first, because otherwise you're just wasting their time.

However, you can try the following links:
- [Easy tutorial video to get all mods working on pirated copies](https://youtu.be/i8ju_10NkGY?si=w7jjDDHX4hT3XrzN)
- [Detailed guide on how to mod pirated games](https://youtu.be/dQw4w9WgXcQ?si=tj-EV6VnMPtDtB6Z)
- [The _**only**_ legitimate solution to problems with pirated copies](https://isthereanydeal.com/game/supermarket-simulator--3/info/)

## It's not working!

> [!WARNING]
> **If you ever had MelonLoader (or BepInEx x MelonLoader) installed, make sure to remove `version.dll` from your game folder!**
> 
> This file hasn't been relevant since October 2025, and will cause the game to crash when your mods start loading. Throw it in the bin!

**This pack doesn't make any noticeable changes in-game by itself.** This pack simply loads BepInEx mods, and it is up to _them_ to make changes to your game!

So, if you haven't yet actually installed any mods, BepInEx is probably working fine. You can verify this by checking the `LogOutput.log` file which should have been generated in your `BepInEx` folder.

If the `LogOutput.log` file is not being generated or updated when you run the game, the first thing to do is to reinstall the latest version of the pack, carefully following the instructions.

If BepInEx itself seems to be working, but you have installed mods for BepInEx which aren't working, please see the following sections:
- [BepInEx loads, but none of my mods are working!](#bepinex-loads-but-none-of-my-mods-are-working)
- [Some of my BepInEx plugins aren't working!](#some-of-my-bepinex-plugins-arent-working)
- [Some of my MelonLoader mods aren't working!](#some-of-my-melonloader-mods-arent-working)
- [I'm running a pirated copy of the game and believe I am entitled to your help!](#im-running-a-pirated-copy-of-the-game-and-something-isnt-working-right)

## BepInEx loads, but none of my mods are working!

First things first, make sure you actually installed the mods to the right place. Refer to the [Installing mods](https://github.com/toebeann/BepInEx.SupermarketSimulator#installing-mods) section of the [README](https://github.com/toebeann/BepInEx.SupermarketSimulator/blob/main/README.md#installing-mods) for details.

If _none_ of your mods are working, first try restarting your computer. Genuinely, sometimes things just go wonky with computers and a reboot will fix it.

Otherwise, see the section [Some of my BepInEx plugins aren't working!](#some-of-my-bepinex-plugins-arent-working).

## Some of my BepInEx plugins aren't working!

Issues with BepInEx plugins are usually going to be either an installation issue caused by a mod manager, some manner of [PEBCAK issue](https://en.wikipedia.org/wiki/User_error), or a bug with the plugin itself.

At the moment, the best you can do is reach out to the wider modding community for help. I recommend the [Modded Supermarket Simulator discord server](https://discord.gg/hjGpjB3GXA). Head to the `#general-support` channel, describe the problem you need help with, and upload your full log file (found at `BepInEx/LogOutput.log`) for the people there to look over. Make sure to be patient and polite, as these people are volunteering their free time to help you!

## Some of my MelonLoader mods aren't working!

MelonLoader is no longer supported by this pack. See the section [Is it compatible with MelonLoader](#is-it-compatible-with-melonloader) for details.

## I have a problem that isn't described above!

You could reach out to the wider modding community for help. I recommend the [Modded Supermarket Simulator discord server](https://discord.gg/hjGpjB3GXA). Head to the `#general-support` channel, describe the problem you need help with, and upload your full log file (found at `BepInEx/LogOutput.log`) for the people there to look over. Make sure to be patient and polite, as these people are volunteering their free time to help you!

Alternatively, feel free to post a comment on [the posts tab of this pack on Nexus Mods](https://www.nexusmods.com/supermarketsimulator/mods/9/?tab=posts) describing your issue, and I'll try to help you out. But be forewarned: if you're just going to ask a question which could have been answered by [reading the instructions](https://github.com/toebeann/BepInEx.SupermarketSimulator#readme) or this FAQ, there's a good chance you'll get a snarky response.