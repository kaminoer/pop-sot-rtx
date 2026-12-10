# Prince of Persia: The Sands of Time RTX Remix compatibility mod
This modification converts SoT's shader based rendering pipeline into fixed-function rendering, which enables compatibility with RTX Remix.

[![SoT RTX Remix](http://img.youtube.com/vi/aBABWcmLp1M/0.jpg)](http://www.youtube.com/watch?v=aBABWcmLp1M "SoT hall of learning RTX")

# Current status
> [!CAUTION]
> This is now deprecated and superseded by [OpenJade RTX](https://github.com/kaminoer/openjade-rtx).

# Installation
1. Install the game.
2. Install the [Sands of Time fix compilation](https://www.moddb.com/games/prince-of-persia-the-sands-of-time/downloads/sands-of-time-fix-compilation).
3. Install the [RTX Remix toolkit and unpack the remix runtime to your SoT directory](https://github.com/NVIDIAGameWorks/rtx-remix/releases).
4. Rename remix's `d3d9.dll` to `d3d9_remix.dll`.
5. Place [`d3d9.dll`](https://github.com/kaminoer/pop-sot-rtx/releases) in the game folder (for example `C:\Program Files (x86)\Ubisoft\Ubisoft Game Launcher\games\Prince of Persia Sands of Time`).
6. If you want, you can use my `rtx.conf` file (place it in the game folder next to `d3d9.dll`). It has some initial work done with tagged light, UI, sky, etc. textures. Note that this is NOT complete.
