> [!TIP]\
> All file paths mentioned in this FAQ are relative to your game folder, i.e. `BepInEx/LogOutput.log` = `[game folder]/BepInEx/LogOutput.log`, where `[game folder]` is the path to the folder containing the game's executable (e.g. `Supermarket Simulator.exe`).\
> \
> Steam users can find this folder by right-clicking the game in their Steam library and selecting `Manage` -> `Browse local files`.

## What is this?

BepInEx is a general purpose framework for Unity modding. This is a BepInEx pack for Supermarket Simulator, preconfigured and ready to use.

## Is it compatible with MelonLoader?

Yes! Please see the [Compatibility with MelonLoader](https://github.com/toebeann/BepInEx.SupermarketSimulator#compatibility-with-melonloader) section of the [README](https://github.com/toebeann/BepInEx.SupermarketSimulator/blob/main/README.md#compatibility-with-melonloader) for more information.

## Nothing has changed in-game after I installed this!

**This pack doesn't make any noticeable changes in-game by itself.** This pack simply loads BepInEx plugins and patchers (and MelonLoader mods and plugins), and it is up to _them_ to make changes to your game!

So, if you haven't yet actually installed any mods, BepInEx is probably working fine. You can verify this by checking the `LogOutput.log` file which should have been generated in your `BepInEx` folder.

If BepInEx itself seems to be working, but you have installed mods for BepInEx or MelonLoader which aren't working, see the below sections:
- [BepInEx loads, but none of my mods are working!](#bepinex-loads-but-none-of-my-mods-are-working)
- [Some of my BepInEx plugins aren't working!](#some-of-my-bepinex-plugins-arent-working)
- [Some of my MelonLoader mods or plugins anre't working!](#some-of-my-melonloader-mods-or-plugins-arent-working)

## BepInEx loads, but **none** of my mods are working!

First things first, make sure you actually installed the mods to the right place. Refer to the [Installing mods](https://github.com/toebeann/BepInEx.SupermarketSimulator#installing-mods) section of the [README](https://github.com/toebeann/BepInEx.SupermarketSimulator/blob/main/README.md#installing-mods) for details.

If _none_ of your mods are working, first try restarting your computer. Genuinely, sometimes things just go wonky with computers and a reboot will fix it.

Otherwise, see the below sections:
- [Some of my BepInEx plugins aren't working!](#some-of-my-bepinex-plugins-arent-working)
- [Some of my MelonLoader mods or plugins anre't working!](#some-of-my-melonloader-mods-or-plugins-arent-working)

## Some of my BepInEx plugins aren't working!

Issues with BepInEx plugins are usually going to be either an installation issue caused by a mod manager, some manager of [PEBCAK issue](https://en.wikipedia.org/wiki/User_error), or a bug with the plugin itself.

This BepInEx pack includes [Tobeys Plugin Doctor for BepInEx 5](https://github.com/toebeann/Tobey.PluginDoctor), a utility to help with troubleshooting common problems with BepInEx plugins.

If simply prints a report of all found issues in the logs for you to read over, advising you on how to handle them.

To access the report, simply load the file `BepInEx/LogOutput.log` in the text-editor of your choice, and search for `PLUGIN DOCTOR REPORT` (with Ctrl+F where available).

If the report advises you to consult with the developer of a plugin, you should go to wherever you downloaded that plugin from and find a means to contact them there, e.g. the posts or bugs tab on Nexus Mods, the issues or discussions page on GitHub, et cetera. Failing that you can reach out to the wider modding community (see below).

If the report advises you to consult with the modding community, at this time there is not a well-known discord server for me to recomend. In the meantime, you can make use of [the posts tab of this pack on Nexus Mods](https://www.nexusmods.com/supermarketsimulator/mods/9/?tab=posts), or [the disvussions section of this pack's GitHub repository](https://github.com/toebeann/BepInEx.SupermarketSimulator/discussions).

## Some of my MelonLoader mods or plugins anre't working!

Please refer to [BepInEx.MelonLoader.Loader's troubleshooting guide](https://github.com/BepInEx/BepInEx.MelonLoader.Loader#troubleshooting-issues-with-melonloader-modsplugins).

## I'm running a pirated copy of the game and something isn't working right!

Tough luck. I won't be helping you with that. If you have problems running mods on a pirated copy of a game, 99% of the time it's the pirated copy that's the problem, not the mods.

Mods operate under the assumption that the game is in a specific state, has specific code which does specific things that they can rely on. If these assumptions are proven false, then their mod is not going to be able to function correctly.

Pirated copies of games frequently break these assumptions, and therefore frequently break mods. If you're getting bugs when running a pirated copy of a game, the most likely solution is to run a legitimate copy of the game. No developer is going to want to help you until you try that first, because otherwise you're just wasting their time.

## I have a problem that isn't described above!

Feel free to post a comment on [the posts tab of this pack on Nexus Mods](https://www.nexusmods.com/supermarketsimulator/mods/9/?tab=posts) describing your issue, and I'll try to help you out. But be forewarned: if you're just going to ask a question which could have been answered by [reading the instructions](https://github.com/toebeann/BepInEx.SupermarketSimulator#readme) or this FAQ, there's a good chance you'll get a snarky response.