# Development

Gills & Gams is a C# game on .NET 10 with [raylib](https://www.raylib.com) through [Raylib-cs](https://github.com/raylib-cs/raylib-cs). Art and sound are made in code; the only asset files are the app icon and the Kenney button prompts. Contributions are welcome, especially new mutations, better CPU tactics, commentary lines, controller rumble on macOS, and testing on Windows, Linux and Intel Macs.

## Getting set up

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). [just](https://github.com/casey/just) is optional. Building the `.app` needs macOS (it uses `sips`, `iconutil`, `lipo` and `codesign`).

```bash
just run                    # run the game
just build                  # debug build
just controllers            # live controller diagnostics
just icon                   # re-render the app icon from the in-game fish model
just build-macos            # package Gills & Gams.app for this Mac's architecture into dist/
just build-macos-universal  # package a universal (Apple Silicon and Intel) .app into dist/
just build-linux            # package a self-contained Linux x64 tarball into dist/
just build-windows          # package a self-contained Windows x64 zip into dist/
just run-macos              # package and launch the app
just install-macos          # build the .app and move it into ~/Applications (an older copy goes to the Trash)
just uninstall-macos        # move the installed app to the Trash and forget its Input Monitoring permission
```

Without just, run `dotnet run` and `dotnet build` directly.

## Checking your work

There's no automated test suite yet. After every change:

```bash
dotnet build   # or: just build
```

Then play the part you changed (the Training Room and the screenshot tour make this quick). Include a screenshot in the pull request for visual changes.

## Dev tools

- **Screenshot tour:** `FISHLEGS_SHOTS=/some/dir dotnet run` plays a scripted CPU-vs-CPU tour through every screen and saves screenshots (title, how-to, kickoff, gameplay, goal, draft, victory, Training Room). That's how the images in `docs/images/` were made: scaled to 1280px wide and converted with `cwebp -q 90`.
- **Controller report:** `dotnet run -- --controllers --report` prints the controller diagnostics to the terminal and exits.
- **App icon:** `dotnet run -- --render-icon assets/icon/AppIcon.png` renders the icon from the real fish model.

## Guidelines

- Work on a branch and keep `main` releasable.
- Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat(training): ...`, `fix(input): ...`, `chore(assets): ...`).
- Match the surrounding code style. Keep the tone silly in player-facing text and clear in code.
- Art and sound are generated in code. If you add asset files, they must be licensed for redistribution (CC0 preferred), with the license included next to them.

## Layout

| Path | Contents |
| --- | --- |
| `src/Game.cs` | Match flow, modes and teams, camera, fixed-step simulation |
| `src/Fish.cs` | Fish physics, movement tech, kicking, and rendering (including the legs and hairs) |
| `src/Ball.cs`, `src/Arena.cs` | Ball physics, pitch, goals, crowd and Training Room drawing |
| `src/Upgrades.cs` | Stats and the mutation list (a good first place to contribute) |
| `src/Commentary.cs` | Barry Barracuda's lines |
| `src/Ai.cs` | ROBO-TROUT, the CPU players (with chaser/support roles in 2v2) |
| `src/Training.cs` | Training Room logic and HUD |
| `src/Input.cs`, `src/MacGameController.cs`, `src/Prompts.cs` | Keyboard/controller input, the macOS GameController backend, button prompt icons |
| `src/Roster.cs`, `src/ControllersScreen.cs` | Which device belongs to which player, and the Controllers screen |
| `src/Hud.cs`, `src/Fx.cs`, `src/Audio.cs`, `src/Draw.cs` | UI, particles and popups, synthesised sound, drawing helpers and the lighting shader |
| `src/ControllerCheck.cs`, `src/MacPermissions.cs`, `src/IconRenderer.cs` | Controller diagnostics, macOS permission checks, app icon renderer |
| `scripts/package-mac.sh`, `scripts/package-linux.sh`, `scripts/package-windows.sh` | Packaging for each platform |
| `.github/workflows/release.yml` | Builds every platform and publishes a GitHub release when a `v*` tag is pushed |
| `assets/input-prompts/` | The Kenney prompt icons the game uses (the full pack is git-ignored) |
| `docs/` | These pages; `docs/images/` holds the screenshots |

## Building and releasing

`just build-macos`, `just build-linux` and `just build-windows` package the game into `dist/`. The Linux and Windows packages can be built from macOS too. Every package is self-contained, so players don't need .NET installed.

Pushing a `v*` tag runs `.github/workflows/release.yml`, which builds every platform and publishes them on the repository's [Releases](https://github.com/gridlocdev/gills-and-gams-game/releases) page, with download notes for each file. The version comes from the tag, without its leading `v`.
