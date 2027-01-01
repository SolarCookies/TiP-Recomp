> [!CAUTION]
> **ReTiP is no longer maintained.** Its successor is [DeTiP](https://github.com/SolarCookies/DeTiP), a full x64 source reconstruction. The code is fully readable, runs on host memory, and talks directly to SDL3 and SDL GPU for rendering, input, window creation, etc.
>
> Unlike ReTiP, DeTiP uses AI on the code side. ReTiP will stay AI-free and archived here for anyone who wants to fork and continue it.

<img width="3347" height="2198" alt="image" src="https://github.com/user-attachments/assets/8841c75d-1d5b-43f5-b19e-050b05fb7d08" />

> [!IMPORTANT]
> ReTiP is an unofficial project

> [!NOTE]
> This Recomp has a Anti AI stance, any PRs that are suspected of using AI (Vibecoded) will be closed. However If you used AI to analyze the games struct layouts and enums but programmed the PR it might be accepted after a in depth review. This rule is to prevent slop, not to reject any form of AI out of principle. Third Party librarys might still accept AI and or use it, for example Rexglue itself my contain a decent amount of AI code. Rexglue has caused me a lot of headaches so Ill be achieving this project and replacing it with a decomp, Be on the lookout for that.

# ReTiP

ReTiP recompiles and hooks Viva Pinata Trouble in Paradise in order to better mod support, and QoL features.

This project features a native renderer post 1.13.0, it also fixes every issue xenia has with rendering. it runs better then emulation by a large margin and is fully recommended to play this recomp over xenia.

Showcase Video: https://youtu.be/Kih42KlocII?si=WeSh2FvBYrwQuNB-

Currently only supports windows, Linux, and soon to be MacOS (MacBook Neo)

## Hardware Requirements

Requires the retail Viva Pinata Trouble in Paradise disc.

### Minimum

- OS: Windows, Linux, Mac
- Processor: Intel Core i5-4460 3.2 GHz 4 Core or AMD Ryzen 3 1200, or equivalent
- Memory: 6 GB RAM
- GPU: Nvidia GTX 1050 Ti or better
- Storage: 15 GB available space
- IO: A controller or a gaming mouse with forward and back buttons

### Recommended
- OS: Windows 11, Linux, Mac
- Processor: Intel Core i7-9700K or AMD Ryzen 7 3700X, or equivalent
- Memory: 16 GB RAM
- GPU: Nvidia RTX 3050 or AMD RX 6600 or better
- Storage: 15 GB available space
- IO: A controller or a gaming mouse with forward and back buttons

## How to Install
You can download and install the game from https://gamejolt.com/games/retip/1087631 If you use their launcher you will get trophies on GameJolt for the actual achievements you would get on Xbox Live.
Otherwise you can download it here, Its the same build just without GameJolt.

Once downloaded and ran, you will be prompted to select a Iso file, This should be a copy of the disk from a legitimate copy of the game. You can follow https://github.com/xenia-canary/xenia-canary/wiki/Quickstart#how-to-rip-games for more details.

After extracting, you can press F5 to manage the mods, The latest 1.12.1 update includes a ThunderStore mod browser that allows you to download user made mods directly from the recomp. Im looking into getting r2modman support so that the external Thunderstore Mod manager works.

## Features

Everything below is new to ReTiP. Most of it is configurable via F4 Menu. Id do ingame menus but all the Viva Pinata menus are hardcoded.

### Graphics

- Custom Aspect ratios via "AspectRatio" value in F4 menu.
- Four quality presets, Low through Ultra via launch menu.
- Graphics toggles to help low end hardware by cutting off Shadows, Ambient Occlusion, Post Processing etc.
- Unlocked FPS with optional caps and VSync.
- Texturepacks.

### Quality of Life

- Unlocked frame rate with a way to cap the fps back to the original fps or vsync.
- Field of view adjustment, By adjusting the aspect ratio the FOV will change as well.
- Skip the in-game cutscenes with a mod I uploaded to thunderstore.
- Partial Unlimited Garden space, Its not complete but it does work with store items. (included and enabled by default)
- Ill need to update this list more later... 
- Shovel Qol mods
- other general improvements like to the camera

### Mods

- Built-in mod manager
- TexturePacks
- AudioPacks
- DataPacks
- Lua Script mods

### Platforms and Languages

- Windows on DX12
- Linux, on Vulkan
- macOS, on MkVulkan
- Language can be changed using a cvar (I'll update this readme later with instructions)

## Credits
- [Franksy32](https://https://github.com/Franksy32) For providing the unlimited garden space patches
- [Smash-chu](https://smash-chu.carrd.co/) For the Title Artwork
- [birabittoh](https://github.com/birabittoh) For the Github Building Workflows
- [Zorkats](https://github.com/Zorkats) For Mouse and Keyboard Support
