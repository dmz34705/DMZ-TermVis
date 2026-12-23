# DMZ TermVis

A real-time audio visualizer that runs entirely in your terminal. It turns music into animated text using colored block characters, braille dots and scrolling code. It's a single standalone program with nothing to install.

- **43 modes:** Castaway, Regatta, Shoal, Scuba, Whaleshark, Voyage, Morpho, Mercury, Cathedral, Infinity, Journey, Skyline, Saturn, Helix, Fireworks, Mandala, Marble, Eclipse, Silk, Prism, Rosette, Kaleido, Tendrils, Cells, Terrain, Retro, Warp, Tunnel, Nebula, Radar, Reactor, Ocean, Reef, Jellyfish, Aurora, plus the original Bars, Mirror, Wave (oscilloscope), Waterfall (spectrogram), Rain (falling code), Code (scrolling source code lit up by the spectrum), Radial, and **Scope**, a true XY oscilloscope for [oscilloscope music](#oscilloscope-music-scope-mode)
- **46 color themes:** Hibiscus, Spinnaker, Parrotfish, Diveblue, Pelagic, Atoll, Papillon, Quicksilver, Mosaic, Ultraviolet, Lucid, Afterhours, Solstice, Ion, Festival, Lotus, Sorbet, Supernova, Orchid, Dichroic, Opal, Arcade, Starlight, Laser, Cosmic, Sonar, Plasma, Lagoon, Coral, Abyss, Borealis, plus Fire, Ocean, Neon, Matrix, Rainbow, Mono, Synthwave, Cyberpunk, Sunset, Amber, Ice, Toxic, Blood, Vapor, Phosphor
- **4 glyph styles** for bars: Blocks, ASCII, Code, Dots
- A **context-aware settings panel** with controls for the selected effect and automatically saved preferences
- **Windows:** visualizes whatever your PC is playing (no setup needed), or the microphone
- **macOS:** visualizes the default input device (mic, or system audio via [BlackHole](#visualizing-system-audio-on-macos))

## Download

Find published builds on the [DMZ TermVis releases page](https://github.com/dmz34705/DMZ-TermVis/releases). The new scenes require version 1.7 or later.

| System | File |
|---|---|
| Windows 10/11 (64-bit) | `DMZ-TermVis-1.7-windows-x64.zip` |
| Mac with Apple Silicon (M1 and later) | `DMZ-TermVis-1.7-macos-arm64.tar.gz` |
| Mac with Intel processor | `DMZ-TermVis-1.7-macos-intel-x64.tar.gz` |

### Windows

1. Extract the zip.
2. Double-click `termvis.exe`, or run it from a terminal.
3. Play some music.

It looks best in **Windows Terminal**, the default on Windows 11. If Windows SmartScreen warns about an unknown publisher, click **More info → Run anyway**.

### macOS

TermVis isn't registered with Apple, so macOS needs a one-time setup before it will run it. Do these steps in **Terminal**, not by double-clicking files in Finder.

1. **Extract the download.** Double-click the `.tar.gz` file in your Downloads folder. This creates a folder like `DMZ-TermVis-1.7-macos-arm64`.

2. **Open Terminal** (Applications → Utilities → Terminal, or press ⌘ Space and type *Terminal*).

3. **Go to the folder.** Use `macos-intel-x64` instead if you downloaded the Intel version:
   ```sh
   cd ~/Downloads/DMZ-TermVis-1.7-macos-arm64
   ```

4. **Run the one-time setup:**
   ```sh
   sh setup-mac.sh
   ```
   It should finish with **"DMZ TermVis is ready."** The script does two things macOS requires:
   - It removes the "downloaded from the internet" quarantine flag, which causes the *"cannot verify it is free of malware"* warning.
   - It signs the program locally. Apple Silicon Macs (M1 and later) won't run unsigned programs at all.

5. **Start TermVis:**
   ```sh
   ./termvis
   ```

6. **Allow microphone access.** The first time, macOS asks whether Terminal may use the microphone. Click **Allow**. TermVis needs this to hear any audio, including system audio through BlackHole.

Next time, open Terminal and run `cd ~/Downloads/DMZ-TermVis-1.7-macos-arm64` and then `./termvis`. You can move the folder anywhere you like and `cd` there instead.

#### macOS troubleshooting

**"termvis" can't be opened because Apple cannot verify it is free of malware**

This happens if you double-click `termvis` before running the setup. Either run `sh setup-mac.sh` as above, or allow it in System Settings:
1. Click **Done** on the warning.
2. Open **System Settings → Privacy & Security**.
3. Scroll down to **Security**. Next to *"termvis" was blocked to protect your Mac*, click **Open Anyway** and enter your password.
4. Run `./termvis` again and click **Open**.

The **Open Anyway** button only appears for about an hour after the blocked attempt. If it's missing, try opening `termvis` again first. On Apple Silicon Macs you still need to run `sh setup-mac.sh` afterwards to sign the program.

**`zsh: killed ./termvis`**

The program isn't signed yet. This is common on Apple Silicon Macs. Run `sh setup-mac.sh` in the TermVis folder, then try again.

**The setup says "Signing failed"**

Install Apple's command-line tools with `xcode-select --install`, then run `sh setup-mac.sh` again.

**It runs, but nothing moves**

Terminal probably doesn't have microphone access. Open **System Settings → Privacy & Security → Microphone**, turn on **Terminal** (or the terminal app you use), then quit and reopen it. Also check that sound is reaching the input device: check **System Settings → Sound → Input** and watch the input level meter.

**Colors look wrong or blocky**

Your terminal may not support 24-bit color. Run `./termvis --colors 256`, or change **Terminal colors** in the Tab settings panel.

It looks best in a terminal with 24-bit color, such as [iTerm2](https://iterm2.com), Ghostty, WezTerm or Terminal on recent macOS. In other terminals TermVis switches to 256 colors automatically.

## Visualizing system audio on macOS

macOS doesn't let apps listen to system audio directly. The free [BlackHole](https://existential.audio/blackhole/) virtual audio device works around this:

1. Install **BlackHole 2ch**.
2. Open **Audio MIDI Setup**, click **+**, and choose **Create Multi-Output Device**. Tick both your speakers or headphones and **BlackHole 2ch**.
3. In **System Settings → Sound**, set **Output** to the Multi-Output Device and **Input** to **BlackHole 2ch**.
4. Run `./termvis`. It now shows whatever your Mac is playing, and you still hear it.

To go back, set Output to your speakers and Input to your microphone.

## Find effects and colors

Press **F** for effects or **L** for palettes with color swatches. Type part of a name to filter, use Backspace to edit, and browse with Up/Down. Changes preview live. Press Enter to keep the selection or Esc to restore the original. From Tab settings, press Enter on Mode or Color theme to open the same picker. Home/End and Page Up/Down jump through both pickers and settings.

## Ocean scenes in 1.7

Press **F**, type **Voyage**, press **Enter**, then **T** for the Atoll palette. A wide window around 160 columns by 45 rows gives the palms, fins and rigging room to show. For more detail, maximize the terminal and reduce its font size.

| # | Scene | What the music changes | Tab controls | Suggested palette |
|---|---|---|---|---|
| 38 | Castaway | Bass moves the surf, mids bend the palms and highs catch the light on the water. Switch on Moonlight for stars and glowing waves. | Moonlight, palm trees, sun size, surf height | Hibiscus |
| 39 | Regatta | Sailboats rise on the bass, their sails fill with the mids and sunlight glints across the waves. | Sailboats, sail size, ocean swell | Spinnaker |
| 40 | Shoal | A school of striped fish swims above branching coral. Different frequencies light shafts of water and lift the reef. | Reef fish, fish size, coral density | Parrotfish |
| 41 | Scuba | A diver explores a sunken boat. Bass brightens the torch, mids drive the fins and highs swell the bubbles. | Torch reach, bubble count, wreck size | Diveblue |
| 42 | Whaleshark | A spotted whale shark cruises with pilot fish. Its fins, tail and spots respond to lows, mids and highs. | Shark size, pilot fish, spot brightness | Pelagic |
| 43 | Voyage | Castaway → Regatta → Shoal → Scuba → Whaleshark, then back to the island. | Seconds per scene, crossfade length | Atoll |

Each mode remembers **Motion speed** and **Audio response**. Voyage uses its own speed, audio response and selected palette, plus the appearance controls you set in each individual scene. Its default interval is 20 seconds, including a four-second crossfade. Set **Crossfade length** to 0% for a direct cut or up to 50% for a longer dissolve. The interval stays steady as the music changes.

For a night sail, try `termvis.exe --mode castaway --theme hibiscus --castaway.night 1`. For a quick tour, try `termvis.exe --mode voyage --theme atoll --voyage.seconds 6 --voyage.fade 0.2`. On macOS use `./termvis` in place of `termvis.exe`.

## Journey and the new scenes in 1.6

Press **F**, type **Journey**, press **Enter**, then **T** to pair it with Lucid. The four scenes flow into each other, keeping your selected colors across every transition. To stay with one scene, search for it by name.

| # | Scene | What to watch | Suggested palette |
|---|---|---|---|
| 33 | Morpho | Bass spreads the butterfly’s wings while treble brings out glowing spots along the veins. | Papillon |
| 34 | Mercury | Drops respond to different frequency bands, merging and separating under shifting reflections. | Quicksilver |
| 35 | Cathedral | A rotating stained-glass window folds the spectrum into rings of light. | Mosaic |
| 36 | Infinity | Five luminous paths spiral into the distance. Reverse the twist to change direction. | Ultraviolet |
| 37 | Journey | Morpho → Mercury → Cathedral → Infinity, with a crossfade over the last quarter of each interval. | Lucid |

Use **Tab** to adjust speed, audio response, zoom and glow. Journey cycles every 24 seconds per scene by default. Adjust **Seconds per scene** from 6 to 90 independently of the music. Journey uses the vein count, drop count, facet count and twist you set in the individual scenes.

For a slower session, try `termvis.exe --mode journey --theme lucid --journey.speed 0.5 --journey.glow 0.75 --journey.seconds 48`. On macOS use `./termvis` in place of `termvis.exe`.

## Scenes added in 1.5

Press **F**, type a scene name and press **Enter**. Press **T** to try its matching palette or **L** to pick your own. **Tab** opens each scene’s controls, including motion speed and audio response.

| Mode | What moves with the music | Controls | Palette |
|---|---|---|---|
| 29 · Skyline | Each tower follows a frequency band. Bass swells the moon and treble lights the windows above rippling reflections. | Tower count, moon size, water ripples | Afterhours |
| 30 · Saturn | Bass brings the planet closer, mids open the rings and highs brighten the ice. | Ring tilt, cloud bands, zoom | Solstice |
| 31 · Helix | Two strands trade places as bass widens the spiral. Individual frequencies light the connecting rungs. | Helix turns, rung count, strand width | Ion |
| 32 · Fireworks | Bass accelerates launches, mids shift the colors and highs make the falling embers sparkle. | Burst count, sparks per burst, spark trails | Festival |

Try `run.bat --mode saturn --theme solstice --saturn.tilt -24` on Windows or `./termvis --mode skyline --theme afterhours --skyline.moon 1.3` on macOS.

## Psychedelic scenes

These six scenes each remember motion speed, audio response, zoom and two appearance controls. Press **T** after choosing an effect to apply its suggested palette.

| Mode number | Scene | Controls | Palette |
|---|---|---|---|
| 23 | Mandala | Petals, petal twist | Lotus |
| 24 | Marble | Vein density, turbulence | Sorbet |
| 25 | Eclipse | Spiral arms, spiral twist | Supernova |
| 26 | Silk | Ribbons, ribbon sway | Orchid |
| 27 | Prism | Facet density, refraction | Dichroic |
| 28 | Rosette | Loops, weave twist | Opal |

## Scene effects

Press **M / Shift+M** to browse all modes, or use **Tab → Mode**. Press **T** to try the suggested palette for a mode. Colors stay independent of modes, so **C / Shift+C** still lets you mix any effect with any palette.

| Mode | Look and audio response | Suggested palette |
|---|---|---|
| Retro | Striped sunset, moving perspective grid, spectrum mountains | Arcade |
| Warp | Flight through a star field; bass and spectrum lengthen the streaks | Starlight |
| Tunnel | Twisting polygon rings with spectrum-shaped walls | Laser |
| Nebula | Rotating spiral galaxy with arms that ripple to the spectrum | Cosmic |
| Radar | Sweeping scanner with fading frequency-reactive contacts | Sonar |
| Reactor | Counter-rotating segmented rings and a pulsing energy core | Plasma |
| Ocean | Layered rolling swells with bass-driven crests | Lagoon |
| Reef | Swaying branching sea plants and rising bubbles | Coral |
| Jellyfish | Floating bells with frequency-reactive, flowing tentacles | Abyss |
| Aurora | Moving curtains of light over a star field | Borealis |

The **Tab settings panel follows the selected mode**. Change its first row, **Mode**, with Left/Right and the controls update immediately. Unrelated settings are hidden: Scope shows beam controls, Rain shows rain controls, and Jellyfish shows jellyfish controls. The title names the current effect. Use Up/Down to select a setting and Left/Right to adjust it; changes appear immediately behind the panel.

All thirty-five scenes have their own **Motion speed** and **Audio response**, plus these controls:

| Effect | Appearance controls |
|---|---|
| Retro | Grid lines, sun size |
| Warp | Star count, streak length, star spread |
| Tunnel | Ring count, polygon sides, twist |
| Nebula | Particle count, galaxy arms, arm spread |
| Radar | Contact count, range rings, sweep trail |
| Reactor | Ring count, ring rotation, core size |
| Ocean | Wave layers, wave height, wavelength |
| Reef | Plant count, bubble count, plant sway |
| Jellyfish | Jellyfish count (1–20), size, tentacle count (2–16), tentacle length |
| Aurora | Light curtains, curtain height, star count |
| Kaleido | Mirror folds |
| Tendrils | Tendril count |
| Cells | Cell count |
| Terrain | Terrain layers |

These scene settings are independent and saved for every effect, including inactive ones. For example, changing Warp's speed leaves Jellyfish's speed alone. **Reset this effect** restores the current effect's appearance controls; **R** still resets all preferences. Palette, audio input, gain and terminal settings remain shared. Bars, Mirror and Code retain their existing shared bar layout preferences.

The original modes also have relevant controls: Wave zoom; Waterfall scroll speed; Rain speed, density and trail length; Code scroll speed and glitch amount; Radial spin, spectrum bands and ring size; and Scope's beam controls. Lower particle/layer counts can help on large terminals. Scenes keep gentle ambient motion during silence; **Audio response** controls how strongly the music changes their motion and geometry, and zero disables the audio reaction.

Older saved `effectspeed` and `effectdetail` values are still read and used to initialize the new scene settings. Subsequent saves use individual keys such as `warp.speed`, `warp.stars`, `jellyfish.count` and `jellyfish.tentacles`.

Try `run.bat --mode warp --theme starlight` on Windows, or `./termvis --mode ocean --theme lagoon` on macOS. Numeric `--mode` values 9–18 select Retro through Aurora; 19–22 select Kaleido, Tendrils, Cells and Terrain. The v1.2 keyboard shortcuts 9/0/-/= and saved mode names still select the same effects.

## Oscilloscope music (Scope mode)

Press **8** for Scope mode. It works like a real analog oscilloscope in **XY mode**: the **left channel moves the beam horizontally** and the **right channel moves it vertically**. Oscilloscope music is composed so that this draws pictures, such as shapes, text and animations, while you listen. Ordinary stereo music shows a shifting, cloud-like pattern, and mono audio shows a diagonal line.

To look like a real scope:
- **Every sample is traced** (48,000 per second), smoothed between samples by default, the way a scope's beam moves continuously.
- **Beam brightness follows speed.** Where the beam moves slowly, the phosphor glows bright; fast jumps between shapes leave only a faint line.
- **Phosphor afterglow:** each trace fades over a short time, like a CRT screen.
- **The screen is square,** with a 1:1 aspect ratio and an 8×8 graticule (grid).
- **Silence parks the beam** as a dot in the center.

For the classic look, pick the **Phosphor** theme (green CRT). The settings panel (**Tab**) has these scope options:

| Setting | What it does |
|---|---|
| Scope zoom | Sizes the picture (**↑/↓** gain also works) |
| Scope persistence | How long the phosphor glows (default 60 ms) |
| Beam intensity | Overall brightness of the trace |
| Scope smooth beam | Smooth curves between samples (on) or straight lines (off) |
| Scope graticule | Shows or hides the grid |

**For an accurate picture:**
- Play lossless or high-quality files. Lossy streaming, especially low-bitrate video sites, smears the shapes.
- Turn off anything that changes the stereo signal: Windows **Spatial sound** or **audio enhancements**, macOS **Spatialize Stereo**, equalizers and "loudness" effects.
- **macOS:** use BlackHole 2ch (see above) so both channels arrive intact. A built-in microphone is mono and only draws a diagonal line.
- For music made for scopes, try Jerobeam Fenderson's *Oscilloscope Music* album.

## Controls

Press **H** at any time to see these on screen, or **Tab** to open the settings panel.

| Key | Action |
|---|---|
| **F** / **L** | Search and preview effects / palettes |
| **M** / **Shift+M** | Next / previous mode (all 43) |
| **1–8** | Jump to an original mode (Bars through Scope) |
| **9 / 0 / - / =** | Kaleido / Tendrils / Cells / Terrain |
| **Space** | Play / pause music |
| **N / P** | Next / previous track |
| **T** | Apply the suggested palette for the current mode |
| **C** / **Shift+C** | Next / previous color theme |
| **K** | Glyph style: blocks, ascii, code, dots |
| **V** | Color by: height, frequency, loudness |
| **S** | Source: system audio / microphone (Windows) |
| **↑ / ↓** | Gain |
| **A** | Auto-gain on/off |
| **← / →** | Bar width |
| **G** | Gaps between bars |
| **Shift+P** | Peak markers |
| **[ / ]** | Less / more smoothing |
| **Tab** or **E** | Settings panel (↑↓ select, ←→ change) |
| **B** | Status bar on/off |
| **R** | Reset to defaults |
| **Q** / **Esc** | Quit |

The settings panel shows the current effect's appearance controls alongside relevant audio controls, frame rate and terminal color mode. Its list updates immediately when you select another mode.

Settings are saved to `termvis.ini` next to the program about a second after any change, so closing the window keeps them. You can also edit that file by hand.

## Playback controls

TermVis controls your external music player; it does not load or play audio files itself.

- **Windows:** sends standard media keys to the player registered with Windows, including supported browser players.
- **macOS:** controls running Spotify or Music apps. It prefers a currently playing app, then the last controlled app, then Spotify if both are paused. Open your player first. macOS may ask you to allow your terminal to control it under **Privacy & Security → Automation**. Browser playback is not controlled on macOS.
- Commands run in the background. A short message reports the selected player or an error. Playback controls also work with the settings panel open.

## Experimental visualizations

| Mode | Shortcut | Motion |
|---|---|---|
| Kaleido | **9** | Eightfold interference tunnel; bass drives travel, mids warp the folds, highs add ripples |
| Tendrils | **0** | A colony of curling roots or jellyfish limbs, with individual frequency bands stretching each limb |
| Cells | **-** | Drifting liquid membranes that fuse and separate, with spectral energy changing their size |
| Terrain | **=** | A moving topographic ocean; bass raises hills and treble ruffles the ridges |

All modes use the current color theme and gain/smoothing settings. Try Neon or Vapor with Kaleido, Ocean with Tendrils, Toxic with Cells, and Phosphor with Terrain. They retain gentle motion in silence.

## Command-line options

```
termvis [options]
  --mic                 Windows: visualize the microphone instead of system audio
  --system              Windows: visualize system audio (default)
  --mode <name|1-43>    bars, mirror, wave, waterfall, rain, code, radial, scope,
                        retro, warp, tunnel, nebula, radar, reactor,
                        ocean, reef, jellyfish, aurora, kaleido, tendrils, cells, terrain,
                        mandala, marble, eclipse, silk, prism, rosette,
                        skyline, saturn, helix, fireworks,
                        morpho, mercury, cathedral, infinity, journey,
                        castaway, regatta, shoal, scuba, whaleshark, voyage
  --theme <name>        fire, ocean, neon, matrix, rainbow, mono, synthwave,
                        cyberpunk, sunset, amber, ice, toxic, blood, vapor, phosphor,
                        arcade, starlight, laser, cosmic, sonar, plasma,
                        lagoon, coral, abyss, borealis,
                        lotus, sorbet, supernova, orchid, dichroic, opal,
                        afterhours, solstice, ion, festival,
                        papillon, quicksilver, mosaic, ultraviolet, lucid,
                        hibiscus, spinnaker, parrotfish, diveblue, pelagic, atoll
  --effectspeed <n>     set all scene speeds, 0.25..4 (legacy shortcut)
  --effectdetail <n>    set scene count multipliers, 0.5..2 (legacy shortcut)
  --jellyfish.count <n> jellyfish count, 1..20
  --warp.stars <n>      warp star count, 20..1000
  --<mode>.<key> <n>    any individual effect key from termvis.ini
  --glyphs <name>       blocks, ascii, code, dots
  --colorby <name>      height, frequency, loudness
  --gain <dB>           extra gain, -30..30
  --range <dB>          dynamic range shown, 20..90
  --lowcut <Hz>         lowest frequency, 20..500
  --highcut <Hz>        highest frequency, 2000..22000
  --tilt <dB/oct>       treble boost, 0..6
  --fps <n>             frames per second, 10..144 (default 60)
  --colors <mode>       auto, 24-bit, 256
  --barwidth <n>        bar width in columns, 1..8
  --reset               ignore saved settings
```

## Building from source

Everything is in one file, `termvis.cs`.

For local development with the .NET 8 SDK:

```sh
dotnet run --project TermVis.csproj -- --mode kaleido --theme neon
```

The original Windows framework-compiler build remains supported. See `tests/README.md` for renderer and media-routing checks.

- **Windows, quick:** `run.bat` compiles and runs it in memory using the C# compiler built into Windows. You don't need an SDK. `build.bat` makes a `termvis.exe` the same way.
- **Release builds:** install the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) and Python 3, then run `release.ps1`. It writes self-contained Windows and macOS archives to `dist/`.

## How it works

Audio is captured with WASAPI loopback on Windows and AudioQueue on macOS. It's analyzed with a 4096-point FFT, split into log-spaced frequency bands, and drawn as one full frame per tick using ANSI escape codes.

## License

[MIT](LICENSE)
