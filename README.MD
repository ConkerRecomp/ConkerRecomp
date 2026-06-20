# ConkerRecomp

A native PC port of **Conker's Bad Fur Day** (Nintendo 64). The original game is recompiled into a
real desktop application that runs on your own hardware, no emulator required.

> ⚠️ **Work in progress.** The game boots and is playable through multiple chapters but it is not
> finished, expect bugs. See [Status](#status) below.

## Status

The game boots, plays through the intro and title sequence, and **starts a new game from the tavern
hub menu (The Cock & Plucker)**: it loads the first chapter, plays the opening throne-room cutscene,
and hands over to interactive gameplay where you control Conker.

**Working today:**
- Boot, title screen, and the attract/demo sequence
- Starting a new game and loading the first chapter
- Level select through chapters menu
- Rendering — characters and scenery show correct geometry, animation, and colors
- Music
- Controller input and saving
- Stable, correctly-paced gameplay (no constant crashes)

**Not right yet:**
- The follow camera — its resting angle and how it steers Conker (the current focus)
- A handful of in-game behavior bugs

The remaining work is mostly gameplay behavior rather than graphics, sound, or stability.

For detailed progress see [ROADMAP.md](ROADMAP.md). For how the port is built under the hood see
[tech_details.md](tech_details.md).

## PC enhancements

Beyond running the original game faithfully, the port is adding optional PC-native features you can
toggle in the in-game settings menu:

- Widescreen rendering
- Adjustable level of detail / draw distance
- Right-stick analog camera

These are early and opt-in, getting the game running correctly comes first.

## Building & running (macOS)

> You must supply your own legally obtained copy of the game. No game data is included.

**Prerequisites**
- macOS with Xcode (for the Metal shader compiler)
- `brew install sdl2 freetype`
- Your own ROM dump of Conker's Bad Fur Day

**Build**

```bash
# 1. Build the decompressed ROM
python3 tools/build_decompressed_rom.py

# 2. Recompile the game code
./N64Recomp/build/N64Recomp conker.us.toml

# 3. Recompile the audio microcode
./N64Recomp/build/RSPRecomp n_aspMain.us.toml

# 4. Build the executable
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build -j$(sysctl -n hw.ncpu)

# 5. Run
cd build && ./ConkerRecompiled
```

## How it works (in brief)

Rather than emulating the N64, ConkerRecomp translates the game's original machine code into C ahead
of time and compiles it into a native executable, running it alongside a modern graphics, audio, and
input layer. The heavy lifting is done by the
[N64Recomp](https://github.com/N64Recomp/N64Recomp) toolchain

The full engineering write-up (recompilation details, dependency forks, and project layout) lives in
[tech_details.md](tech_details.md).
