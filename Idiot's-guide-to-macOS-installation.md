**This guide was written for macOS Sequoia. The instructions below should still work for other versions of macOS, but there may be some slight differences.**

If you run into any unexpected issues while following this guide, join the [Modded Supermarket Simulator discord server](https://discord.gg/BRzbYsr3y2) and send a message in the `#general-support` channel describing your problem. Make sure to mention you were following this guide and what step you got stuck on, and I or someone else will help you out.

***

## Automated Installation with gib

By far the easiest, most foolproof way to get BepInEx working for Supermarket Simulator is to to use [gib](https://github.com/toebeann/gib) _(tobey's Guided Installer for BepInEx)_. Unfortunately, gib is currently only available for users of macOS 13 (Ventura) or newer. [Please consider upgrading your macOS version if you can](https://github.com/toebeann/gib/issues/22#issuecomment-3037362220).

For the rest of you, you will have to follow the [manual installation instructions](#manual-installation), which are quite technically challenging. I implore you to consider upgrading to a newer version of macOS if you are able, for your own security if not to be able to use gib or other software which require newer macOS versions.

Assuming you're running Ventura or newer, to get started simply download [Tobey's BepInEx x MelonLoader Pack for Supermarket Simulator](https://www.nexusmods.com/supermarketsimulator/mods/9), then follow the instructions in the [gib README](https://github.com/toebeann/gib#readme) to get BepInEx up and running.

## Manual Installation

If gib doesn't work for you for whatever reason or you're simply a glutton for punishment, follow these instructions to install manually:

1. Step one is to download BepInEx and put the files in your Supermarket Simulator installation folder:
   
   1. Download [Tobey's BepInEx x MelonLoader Pack for Supermarket Simulator](https://www.nexusmods.com/supermarketsimulator/mods/9). You can get this either [from the Files tab on Nexus Mods](https://www.nexusmods.com/supermarketsimulator/mods/9?tab=files), or [here on GitHub](https://github.com/toebeann/BepInEx.SupermarketSimulator/releases/latest), whichever you prefer.
   
   1. Find Supermarket Simulator in your Steam library, then right-click it and choose `Manage` -> `Browse local files`.
      
      ![Navigating to the game folder from Steam](https://github.com/user-attachments/assets/8e601f18-e770-4307-87ca-41e5df961605)
      
   1. Move the contents of the BepInEx archive you downloaded into the Supermarket Simulator folder.
      
      **⚠️** The contents of the archive are the files and folders _inside_ the outer folder generated when you/Safari unzipped the downloaded archive. You want those _inner_ files and folders (`run_bepinex.sh` etc.) directly in the game folder like the below screenshot! Getting this wrong may result in some mods failing to work properly!
      
      ![The files placed correctly in the game folder](https://github.com/user-attachments/assets/f5150eca-ebee-44de-a38e-2a72cc926132)
      
      **ℹ️** _The contents of the archive may have changed since this screenshot was taken - make sure to move all files and folders from inside the downloaded archive into the folder, whether they appear in this screenshot or not. However, the `run_bepinex.sh` file should **always** be here - **in the same folder as the Contents folder** - as it is integral to this guide._
      
1. For step two, we need to make the `run_bepinex.sh` file executable, as this shell script is how we will launch the game with mods:
   
   1. Open Terminal from Launchpad by pressing `Command Space`, typing `terminal` and pressing enter.
      
      <img width="600" alt="image" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/f374da75-5c74-4b49-99c2-25daa296c504">
      
      **ℹ️** _This guide hasn't been tested with iTerm2 or other terminal apps. Use the standard terminal if you have problems._
      
   1. In the Terminal window, type the following command followed by a `Space`. **Don't press enter yet!**
      
      ```sh
      chmod u+x 
      ```
      
      **⚠️** _The `Space` after the `u+x` is important! Better to have too many spaces than not enough_ 😄
      
   1. Now, drag the `run_bepinex.sh` file from your Supermerkat Simulator folder into the Terminal window:
      
      ![Preparing to chmod the run_bepinex.sh script](https://github.com/user-attachments/assets/82615906-5991-406e-b0e7-394c6bf9ca09)
      
   1. Press enter to run the command:
      
      ![The results of granting permission to the run_bepinex.sh script](https://github.com/user-attachments/assets/86b800ca-5544-45fd-a68f-18d54c03b0a9)
      
      **ℹ️** _It's normal for there to be no output after running the command. If you get output, it _probably_ means you did something wrong. Check that you have a `Space` after the `u+x` and before the path to `run_bepinex.sh`, like in the screenshot above._
      
   1. You can now close the Terminal window.
      
1. Step three is telling Steam to launch the game via the `run_bepinex.sh` script:
   
   1. Back in the Finder window of your Supermarket Simulator folder, right-click the `run_bepinex.sh` file, and holding the `Option` key, click `Copy "run_bepinex.sh" as Pathname`.
      
      Your clipboard should now contain the full path to the `run_bepinex.sh` script in your Supermarket Simulator folder when you paste it with `Command V`. For example, on my machine it looks like this:
      
      `'/Users/toebean/Library/Application Support/Steam/steamapps/common/Supermarket Simulator/run_bepinex.sh'`
      
   1. In your Steam library, right-click Supermarket Simulator and this time choose `Properties...` from the menu.
      
   1. In the `General` tab (or the `Shortcut` tab if you have added Supermarket Simulator as a non-Steam game), set your launch options like this, replacing `<PASTE THE PATHNAME HERE>` with the pathname you just copied:
      
      ```
      <PASTE THE PATHNAME HERE> %command%
      ```
      
      ![Screenshot 2025-06-20 at 07 33 53](https://github.com/user-attachments/assets/8a059db4-25cd-4d97-8dcb-6e8f71dd1107)
      
1. Run the game via Steam.
   
   If Steam says the game is launching forever but it never actually loads, follow these steps:

   1. Open a Terminal window in the game folder (navigate to the game folder as before via `Manage -> Browse local files...`, hold `Option`, at the bottom right of the Finder window right-click `Supermarket Simulator` and click `New Terminal at Folder`).
      
   1. Paste the following command:
      
      ```sh
      ./run_bepinex.sh
      ```
      
   1. You should now be able to continue by following the below steps. You'll probably need to force quit Steam (press `Option Command Escape` to open the Force Quit Applications menu) to be able to run the game via Steam again.

   If you see a prompt warning you that `libdoorstop.dylib` cannot be opened, follow these steps:
   
   1. Click `Done` (you may need to do this multiple times) and `Ignore` any warnings about Supermarket Simulator failing to run.
   1. Open `System Preferences`.
   1. Go to `Privacy & Security`.
   1. Towards the bottom you should see a message saying that `libdoorstop.dylib` was blocked. Click `Allow Anyway` and confirm any prompts that pop up.
   1. Run the game via Steam, confirming any prompts that pop up.

At this point, assuming the game opens as normal, you're done! BepInEx is installed! You're ready to go wild installing mods. Have fun!

***

If you ran into any unexpected issues while following this guide, join the [Modded Supermarket Simulator discord server](https://discord.gg/BRzbYsr3y2) and send a message in the `#general-support` channels describing your problem. Make sure to mention you were following this guide and what step you got stuck on, and I or someone else will help you out.