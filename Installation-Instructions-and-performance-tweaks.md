If you're having trouble with D3D10 on Windows (typically it will revert to software rendering, which limits your resolution and performance, and **causes objects to warp and draw on top of each other incorrectly**), you probably need to install [vc_redist 17](https://aka.ms/vs/17/release/vc_redist.x64.exe) or [vc_redist 10](http://download.microsoft.com/download/C/6/D/C6D0FD4E-9E53-4897-9B91-836EBA2AACD3/vcredist_x86.exe). Otherwise use D3D9 or OpenGL (and check the Rando ➜ Visuals menu for Brightness Boost).

When editing config files, lines that start with a semicolon (`;`) are ignored.

For downloads or to read patch notes go to [the Releases page](https://github.com/Die4Ever/deus-ex-randomizer/releases) and look in the "Assets" section at the bottom of each release for downloads.

For Nvidia users, setting ultra low latency mode for DXRando.exe can help performance.

Below are instructions for doing installation manually, however the DXRando Installer program already does everything below automatically, and more! We highly recommend the installer program as it also does compatibility fixes like Kentie's Launcher, Engine.dll fix, D3D10, and DXVK. For new releases the package files (`.u` files) are inside the root of the repo.

# Manual Installation Instructions for Vanilla
<details>
<summary>Click to expand Installation Instructions...</summary>

1. Get our `DeusEx.u` file, and if you don't already have LDDP installed then the `FemJC.u` file too.
1. Then copy them into your `Deus Ex\System\` folder, which is probably `C:\Program Files (x86)\Steam\steamapps\common\Deus Ex\System` (make a backup of the original `DeusEx.u`).

If you also want mirrored maps, [download `dx.mirrored.maps.zip` from here](https://github.com/Die4Ever/unreal-map-flipper/releases) and put the `.dx` files into the game's Maps folder.

</details>

***

# Manual Installation Instructions for Lay D Denton
<details>
<summary>Click to expand Lay D Denton Installation Instructions...</summary>

1. [Download Lay D Denton version 1.1 or newer from here](https://www.moddb.com/mods/the-lay-d-denton-project/downloads)
1. Install Lay D Denton by copying all the files into your Deus Ex folder.
1. Then copy Deus Ex Randomizers's `DeusEx.u` file into your `Deus Ex\System\` folder, which is probably `C:\Program Files (x86)\Steam\steamapps\common\Deus Ex\System`. This will overwrite the `DeusEx.u` file from Lay D Denton.

If you also want mirrored maps, [download `dx.mirrored.maps.zip` from here](https://github.com/Die4Ever/unreal-map-flipper/releases) and put the `.dx` files into the game's Maps folder.

</details>


***

# Manual Installation Instructions for GMDX
<details>
<summary>Click to expand GMDX Installation Instructions...</summary>

1. Install GMDX
    * v9 from https://www.moddb.com/mods/gmdx/downloads/gmdxv90-release
    * Or v10 https://www.moddb.com/mods/gmdx-v10-community-update/downloads/gmdxv10-092020-update
    * Or RSD https://www.moddb.com/mods/gmdx/addons/version-rsd-beta-10-future-official-update
1. Get our `GMDXRandomizer.u` file.
1. Copy `GMDXRandomizer.u` into the game's `System` folder, which is probably `C:\Program Files (x86)\Steam\steamapps\common\Deus Ex\System\`
1. Find the GMDX config file to edit it
    * For v9: `GMDX.ini` will probably be in `%UserProfile%\Documents\Deus Ex\GMDXv9\System\`
    * For RSD: `GMDX.ini` will probably be in `%UserProfile%\Documents\Deus Ex\GMDXvRSD\System\`
    * For v10: `GMDXv10.ini` is probably in `C:\Program Files (x86)\Steam\steamapps\common\Deus Ex\System\`
1. In the `[Engine.Engine]` section, change `DefaultGame` to `DefaultGame=GMDXRandomizer.DXRandoGameInfo` and change `Root` to `Root=GMDXRandomizer.DXRandoRootWindow`

GMDX Randomizer is in alpha testing and does not support all of the features that the vanilla randomizer has.

</details>

***

# Manual Installation Instructions for Revision
<details>
<summary>Click to expand Revision Installation Instructions...</summary>

1. Install Revision [from Steam](https://store.steampowered.com/app/397550/Deus_Ex_Revision/) or [their ModDB page](https://www.moddb.com/mods/deus-ex-revision/downloads/deus-ex-revision)
1. Get our `RevRandomizer.u` file.
1. Copy `RevRandomizer.u` into the game's `Revision\System` folder, which is probably `C:\Program Files (x86)\Steam\steamapps\common\Deus Ex\Revision\System`
1. Open the `Revision.ini` file which is probably in `C:\Program Files (x86)\Steam\steamapps\common\Deus Ex\Revision\System`
1. In the `[Engine.Engine]` section, change `DefaultGame` from `DefaultGame=Revision.RevGameInfo` to `DefaultGame=RevRandomizer.DXRandoGameInfo` and change `Root` from `Root=Revision.RevRootWindow` to `Root=RevRandomizer.DXRandoRootWindow`

Revision Randomizer is in alpha testing and does not support all of the features that the vanilla randomizer has.

</details>

***

# Manual Installation Instructions for Vanilla? Madder.
<details>
<summary>Click to expand Vanilla? Madder. Installation Instructions...</summary>

1. Install VMD Phase 1.75 from https://www.moddb.com/mods/vanilla-madder-actual-phase-1/downloads/vmd-phase-175-installer-175
1. Get our `VMDRandomizer.u` file.
1. Copy `VMDRandomizer.u` into the game's `System` folder, which is probably `C:\Program Files (x86)\Steam\steamapps\common\Deus Ex\System`
1. Open the `VMDSim.ini` file which is probably in `C:\Program Files (x86)\Steam\steamapps\common\Deus Ex\System`
1. In the `[Engine.Engine]` section, change `DefaultGame` from `DefaultGame=DeusEx.DeusExGameInfo` to `DefaultGame=VMDRandomizer.DXRandoGameInfo` and change `Root` from `Root=DeusEx.DeusExRootWindow` to `Root=VMDRandomizer.DXRandoRootWindow`

VMD Randomizer is in beta testing and does not support all of the features that the vanilla randomizer has.

</details>

***

# Manual Installation Instructions for HX (Co-op)
<details>
<summary>Click to expand HX Installation Instructions...</summary>

1. Make sure to use the DeusEx.u file from the original game for co-op.
1. First download and install HX-0.9.89.4.zip from https://builds.hx.hanfling.de/testing/
1. Then copy our `HXRandomizer.u` and `HXRandomizer.int` files into the `System` directory of the game.

HXRandomizer is in alpha testing and does not support all of the features that the single player vanilla randomizer has.

</details>

***

# Manual Installation Recommended tweaks for running Deus Ex on modern computers

<details>

<summary>Click to expand performance fixes...</summary>

Only needed for manual installations.

Recommended to use it with [Kentie's Deus Exe Launcher](http://www.kentie.net/article/dxguide/), or [Han's Launcher](https://coding.hanfling.de/launch/#binaries). The [Deus Ex Speedup Fix mod. The Deus Ex Speedup Fix mod (download at the bottom of linked page)](https://steamcommunity.com/sharedfiles/filedetails/?id=2048525175) allows you to disable the fps cap (the fps cap in the game can cause stutters, but capping frame rate in nvidia control panel works perfectly) If you use that mod, then edit your `Documents\Deus Ex\System\DeusEx.ini` file and search for `FPSLimit=` and set it to 0 to manually remove the fps cap because I've noticed that Kentie's Launcher doesn't always do it correctly, and also disable vsync with your graphics driver. If you use the speedup fix then you'll probably want to use the [Direct3D 10](https://kentie.net/article/d3d10drv/) renderer. I use my graphics driver to enforce a 120fps limit with Direct3D 10.

</details>
