# SLZ-BS-OS

Build your own Beat Saber AI player, or use one of the open source SLZ AI players in your own game!

## Phase 1 (current)

This repo contains:

- **plugin/**: Beat Saber BSIPA mod (`SLZ-BS-OS.dll`) for 1.39.1
- **app/**: WPF desktop controller (`SLZ-BS-OS`)
- **shared/BsrFormat/**: `.bsr` replay node format (see [docs/BSR-FORMAT.md](docs/BSR-FORMAT.md))
- **native/**: C++ inference core stub (models will live here)
- **python/**: Training pipeline stubs (BeatLeader BSOR ingestion)

## Dev Beat Saber install

Default development instance:

`d:\bsmanager\BSManager\BSInstances\SLZ-BS-OS` (1.39.1)

Override via `Directory.Build.props` (`BeatSaberDir`) or the app folder picker.

## Build

Requirements:

- Visual Studio 2022 with .NET desktop workload
- .NET 8 SDK (WPF app)
- Beat Saber 1.39.1 with BSIPA, SiraUtil, SongCore installed

```powershell
dotnet build SLZ-BS-OS.sln
```

The plugin post-build step copies `SLZ-BS-OS.dll` into your `BeatSaberDir\Plugins` folder.

## Quick test

1. Run the **SLZ-BS-OS** app
2. Confirm the dev install path and click **Install Plugin**
3. Click **Launch fpfc**
4. Press **O** in Beat Saber: HMD and sabers move in circles for 5 seconds
5. Enter a BSR key and click **Generate**, then start a song: plugin plays the stub replay

## Architecture

```text
SLZ-BS-OS App (WPF)  --IPC/file-->  SLZ-BS-OS.dll (Beat Saber)
       |                                    |
  BSR generator                       Transform override
  Python (phase 2)                    Verify / playback / shutdown
  C++ models (phase 2)
```

## License

Open source. See repository license file when added.
