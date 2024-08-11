This page contains lists of common files and filetypes that can be omitted from the DOSZ packs.

## General
The following files/filetypes are unnecessary and can be removed:
- `EREGCARD.EXE` and `EREGCARD.INI` - Electronic registration cards. Note that some .bat files may need to be edited so they'll stop running these whenever the game is launched
- `LICENSE.DOC` and similar text files with licenses
- `ORDERFRM.TXT`, `ORDER.FRM`, or other text files that were meant to be physically printed, filled out, and mailed to the game publisher
- `.BAT` files that aren't helpful
- `.CFG`, `.INI`, and other types of configuration files that can vary and aren't needed to run the game
- `.EXE` and `.DLL` files that only run in Windows
- `.PIF` shortcut files
- Files related to obsolete online multiplayer services such as DWANGO and TEN (Total Entertainment Network)
- Readme and documentation files are helpful, but can be removed if necessary for compatibility between different releases

## GOG Variants
The following files/filetypes appear in some way in most GOG installations, but are unnecessary for this project and can be removed:
- `DOSBOX` (sub-directory)
  - `Documentation` (sub-directory)
    - `dosbox_AUTHORS.txt` or `AUTHORS.txt`
    - `dosbox_COPYING.txt` or `COPYING.txt`
    - `dosbox_INSTALL.txt` or `INSTALL.txt`
    - `dosbox_NEWS.txt` or `NEWS.txt`
    - `dosbox_README.txt` or `README.txt`
    - `dosbox_THANKS.txt` or `THANKS.txt`
  - `Video Codec` (sub-directory)
    - `Video Instructions.txt`
    - `zmbv.dll`
    - `zmbv.inf`
  - `DOSBox 0.74-2 Manual.txt`
  - `DOSBox.exe`
  - `dosbox-0.74.gz` or `dosbox-0.74-2.1.tar.gz`
  - `GOGDOSconfig.exe`
  - `SDL.dll`
  - `SDL_net.dll`
- `__support` (sub-directory)
  - `####` (sub-directory)
    - `app` (sub-directory)
    - `save` (sub-directory)
- `cloud_saves` (sub-directory)
- `DOSBox Configuration` or `DOSBox Configurator`
- `DOSBox Configuration` (Shortcut)
- `dosbox<Game>.conf`
- `dosbox<Game>.client.conf`
- `dosbox<Game>.editor.conf`
- `dosbox<Game>.server.conf`
- `dosbox<Game>_settings.conf`
- `dosbox<Game>_single.conf`
- `EULA.txt`
- `GameuxInstallHelper.dll`
- `gog.ico`
- `goggame.dll`
- `goggame-####.dll`
- `goggame-####.hashdb`
- `goggame-####.ico`
- `goggame-####.info`
- `goggame-galaxyFileList.ini`
- `goglog.ini`
- `Launch <Game>` (Shortcut)
- `Launch Graphic Mode Setup` (Shortcut)
- `Launch Multiplayer` (Shortcut)
- `Launch Settings` (Shortcut)
- `manual.pdf` (it's recommended to rename these and add them to the [Lost Level Archive's Extras DAT](https://github.com/televandalist/lost-level-archive/blob/main/Extra/DOSBox%20Pure%20Extras/Lost%20Level%20Archive%20-%20PureDOSDAT_Extras.xml)
- `SEHELP.HLP`
- `STHELP.HLP`
- `Support.ico`
- `unins000.dat`
- `unins000.exe`
- `unins000.ini`
- `unins000.msg`
- `webcache.zip`