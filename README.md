# Super Mario 64 DS

A Nintendo DS development preview using the shared [ndsrecomp engine](https://github.com/RetroPortingToolKit/ndsrecomp).
The repository supplies original-cartridge identity, executable entry-point metadata and artwork. The engine owns the application, input, Mods, generation and packaging.

## Play

Extract a Windows build and open `nds-recomp.exe`. Select your original European revision-0 cartridge when prompted; the launcher remembers it. FreeBIOS and generated console firmware are included through the engine, so the cartridge is the required player input.

The upper gameplay screen supports the Widescreen mod and Fit to screen. The lower touchscreen remains native and clickable. **HD Rendering is enabled at 4x internal resolution by default**; change it under Mods > HD Rendering > Internal resolution. It increases 3D detail while leaving 2D layers at their original resolution. Existing saved choices are retained. Diagnostics is a separate saved mod.

Native progress uses `saves/sm64ds_europe.sav`. Existing beside-application preferences can be imported through the shared launcher's declared legacy-settings seam.

## Supported cartridge

| Field | Value |
|---|---|
| Game | Super Mario 64 DS |
| Edition | Europe, revision0 (ASMP) |
| Size | 16MiB |
| SHA-1 | `1367529f2cb23e76ef295cb1727333ae8f0a6cd7` |
| SHA-256 | `ce5829aaa79f06c67140ed1f45cbca738b0a9d0180538c8c1498472d859db032` |

The original image remains unchanged. Mods may update guest RAM and the loaded cartridge image.

## Build from source

Initialize submodules recursively and install the engine's Python dependencies, including `ndspy`. Use the engine entry point with the original image and a non-system build directory:

```powershell
python ndsrecomp/tools/nds.py --title game.toml --rom "Super Mario 64 DS.nds" --build-dir build --profile review --toolchain-bin /path/to/mingw/bin build
python ndsrecomp/tools/nds.py --title game.toml --build-dir build --profile review --toolchain-bin /path/to/mingw/bin stage
```

The `review` profile builds an optimized application with its private development connection. The engine also provides `quick`, `release`, `lle` and `qa-stop-on-miss` selections. Release packaging uses the engine's `package` command from clean default-branch source; a review build cannot be packaged as a release.

The bank declarations in `game.toml` identify the original ARM9/ARM7 images and their autoload modules. The engine extracts them from the supplied cartridge. `coverage/original-entry-points.json` contains address/mode metadata, not capture bytes. Runtime-native execution and the counted interpreter floor cover execution outside those compiled roots. Build outputs, runtime snapshots and generated C stay outside source control.

The pinned [SM64DS decompilation](https://github.com/tangosdev/sm64ds-decomp) supplies original MIT-licensed function metadata; its C implementation is not compiled or copied here. `sm64ds-decomp.pin` records that reference. Historical performance and pin documents under `docs` describe earlier builds, not current build instructions.

## Showcase

![Expanded upper gameplay screen](docs/showcase/sm64ds-adaptive-21x9.webp)

## Licensing

This repository's original source and metadata retain the terms in [LICENSE](LICENSE). Nintendo owns the launcher cover artwork; see [its attribution](assets/README.md). The engine and its dependencies retain their own licenses. Combined runner binaries are GPL-3.0-or-later because the engine includes melonDS; see [LICENSE-GPL](LICENSE-GPL) and the engine's component notices. Supply corresponding source when distributing binaries.

No cartridge, BIOS, firmware, extracted asset, raw capture, save or generated source is included in this repository. Compiled game code belongs in the built executable.
