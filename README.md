# Signal Cult has moved

[Signal Cult for VCV Rack](https://rewired.github.io/signal-cult-rack/) · [Documentation](https://rewired.github.io/signal-cult-rack/patchport/) · [Source and issues](https://github.com/rewired/signal-cult-rack) · [Current releases](https://github.com/rewired/signal-cult-rack/releases)

This repository preserves earlier releases, downloads and links. The original README follows for historical reference.

---

# Signal Cult Patchport

[Signal Cult for VCV Rack](https://rewired.github.io/signal-cult-vcv/) · [Visual manual](https://rewired.github.io/signal-cult-vst3-vcv/) · [Downloads](https://github.com/rewired/signal-cult-vst3-vcv/releases/latest)

Play a VST3 instrument from a Rack sequencer, send a stereo mix through a VST3 effect or move a plugin parameter with an LFO. Patchport runs each instrument or effect in a separate Windows process. It is an independent plugin for **VCV Rack 2 on Windows x64**.

[![Trigger Notes sending gate and pitch to Patchport, with CV In on the left and Audio Out on the right](docs/captures/overview-dark.png)](https://rewired.github.io/signal-cult-vst3-vcv/#start)

| Module | What to patch |
| --- | --- |
| [Patchport](https://rewired.github.io/signal-cult-vst3-vcv/#host) | Host one instrument or effect. Play up to 16 notes, feed stereo audio, sync tempo and map six CV inputs. |
| [Patchport CV In](https://rewired.github.io/signal-cult-vst3-vcv/#cv) | Place directly to the **left** of the host for eight more modulation inputs. |
| [Patchport Audio Out](https://rewired.github.io/signal-cult-vst3-vcv/#out) | Place directly to the **right** to assign eight additional output pairs, subject to plugin support. |
| [Patchport Trigger Notes](https://rewired.github.io/signal-cult-vst3-vcv/#notes) | Turn up to 16 trigger channels into matching polyphonic pitch and gate cables. This module works anywhere in the rack. |

## Install

1. Close Rack. Download the `Patchport-<version>-win-x64.vcvplugin` file from [GitHub Releases](https://github.com/rewired/signal-cult-vst3-vcv/releases/latest). The plugin and worker ship together. No Signal Cult Audio installation is required.
2. Copy the file intact to `%LOCALAPPDATA%\Rack2\plugins-win-x64` for the standard Windows profile. See [Rack’s installation guide](https://vcvrack.com/manual/Installing#Installing-plugins-not-available-on-the-VCV-Library) for custom user folders.
3. Start Rack, open the module browser and search for **Patchport** under **Signal Cult**. Install your own 64-bit Windows VST3 instruments and effects separately.
4. To read offline, download [Patchport.html](https://github.com/rewired/signal-cult-vst3-vcv/releases/latest/download/Patchport.html) and open it in a browser. All panel images, controls and search work locally.

## First sound

Start with the monitor level down. Choose **Load VST3**, search for an instrument and open **Editor** to select a preset. Connect the sequencer’s pitch and gate to **V/OCT** and **GATE**. Route **OUT L/R** through a mixer to your audio interface. For an effect, connect audio to **IN L/R** instead. A mono feed on **IN L** supplies both inputs.

Click the first CV caption, select **Learn** and move a parameter in the editor. If the plugin does not report the edit, choose the parameter in **All parameters**. Set the input range to match your source. In **Modulation** mode, drag the knob center vertically for the base and the rim for signed Influence. Try the [interactive CV example](https://rewired.github.io/signal-cult-vst3-vcv/#mapping).

## Saving and recovery

Rack saves the plugin path, class ID, available VST3 state, mappings and routing. A patch does not contain the VST3 itself. Install the same plugin on another machine and check the paths. The Rack slug remains `Patchport`.

Each host uses its own `vst-worker.exe`. Isolation limits the impact of a crash. Workers run with your user account’s file and network permissions, so load only trusted plugins. Keep the matching worker beside `plugin.dll`.

If a worker stops, turn down the output before using **Restart worker (last saved state)** in the module menu. Audio can pass through dry while the plugin is unavailable. Changes since the last successful capture may be lost. See [timing and troubleshooting](https://rewired.github.io/signal-cult-vst3-vcv/#recovery) for diagnostics, file overrides and buffering.

## Build and test

Use an MSYS2 **MINGW64** shell. Extract the [Rack 2.6.6 Windows SDK](https://vcvrack.com/downloads/Rack-SDK-2.6.6-win-x64.zip) to `.deps/Rack-SDK` in this checkout. From the project root run

```sh
pacman -S --needed git make jq tar zstd mingw-w64-x86_64-gcc
git clone --branch v3.8.1_build_84 --recurse-submodules https://github.com/steinbergmedia/vst3sdk.git .deps/vst3sdk
make -j4 all
# Adjust this to the folder containing libRack.dll.
PATH="/c/Program Files/VCV:$PATH" make regression
make dist
```

Set `RACK_DIR` and `VST3_SDK_DIR` for existing SDK checkouts. The package is written to `dist/`. The regression executable uses test processes to exercise IPC, state capture, timing, note recovery and CV. It needs no third-party VST3.

Run `python docs/build.py` to regenerate the GitHub Pages manual in `docs/index.html` and the self-contained `Patchport.html`. The English source is in `docs/guide.in.html` and the panel images are Rack 2.6.6 captures. Run `node docs/check.cjs` with Playwright and Chromium installed to test both editions. Set `BROWSER_EXE` to use a local Chromium browser.

## License

Patchport and its worker are [GPL-3.0-or-later](LICENSE). When redistributing binaries, provide corresponding source including the build scripts as required by section 6. See [third-party notices](NOTICE.md) for the VST3 SDK, Oxanium, Signal Cult artwork and Rack components. Carla and Cardinal were technical references. See the [current source comparison](docs/PROVENANCE.en.md) and [earlier German review](docs/PROVENANCE.md).
