# Repository Guidelines

## Project Structure & Module Organization

This is an Unreal Engine 5.8 C++ sample built around the Flow Graph plugin. Runtime code lives in `Source/FlowGame`: public headers belong under `Public/`, implementations under `Private/`, and both are grouped by feature (`Flow/`, `Gameplay/`, and `Player/`). Game assets are in `Content/`; maps are under `Content/Maps`, while Flow stories and activities have their own folders. Project settings live in `Config/`. `Plugins/FlowGraph` is a Git submodule; avoid mixing plugin changes into game-focused commits. Do not commit generated `Binaries/`, `Intermediate/`, `DerivedDataCache/`, or `Saved/` content.

## Setup, Build, and Development Commands

Install Git LFS before cloning or pulling assets, then initialize dependencies:

```powershell
git lfs install
git submodule update --init --recursive
```

With `UE_ROOT` pointing to the Unreal Engine installation:

```powershell
& "$env:UE_ROOT\Engine\Build\BatchFiles\Build.bat" FlowGameEditor Win64 Development "$PWD\FlowGame.uproject" -WaitMutex
& "$env:UE_ROOT\Engine\Binaries\Win64\UnrealEditor.exe" "$PWD\FlowGame.uproject"
```

The first command compiles the editor target; the second opens the project for asset work and Play In Editor (PIE) checks. Regenerate IDE project files from the `.uproject` context menu after adding modules or source files.

## Coding Style & Naming Conventions

Follow Unreal Engine C++ conventions and the existing code. Indent with tabs, keep braces on separate lines, and preserve the copyright header. Use Unreal reflection and type prefixes (`A`, `U`, `F`, `E`, `I`), PascalCase types/functions, and descriptive booleans beginning with `b`. Match header/source paths, for example `Public/Flow/Nodes/Foo.h` and `Private/Flow/Nodes/Foo.cpp`. Follow existing asset suffixes such as `_BP`, `_IA`, and `_MI`. `FlowGame.DotSettings` contains the repository's Rider/ReSharper formatting preferences.

## Testing Guidelines

No project-specific automated tests or coverage requirement currently exists. Before submitting, build `FlowGameEditor`, open the affected map or Flow asset, and exercise the change in PIE. Add new C++ tests with Unreal's Automation Testing framework and name them by behavior, for example `FlowGame.Flow.Checkpoint.SavesState`.

## Commit & Pull Request Guidelines

History favors short, direct subjects such as `Update FlowGraph`, `compilation fix`, and `resaved graphs with Log node`. Keep commits focused and use an imperative, specific subject. Pull requests should explain behavior changes, list manual test steps, link relevant issues, and include screenshots or video for map, UI, or Flow Graph changes. Note any submodule revision or required asset migration explicitly.
