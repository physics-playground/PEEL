# Physics Engine Evaluation Lab (PEEL)

[![Build](https://github.com/physics-playground/PEEL/actions/workflows/build.yml/badge.svg)](https://github.com/physics-playground/PEEL/actions/workflows/build.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=physics-playground_PEEL&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=physics-playground_PEEL)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=physics-playground_PEEL&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=physics-playground_PEEL)

![PEEL Logo](./Media/peel.png)

[Pierre Terdiman](https://github.com/Pierre-Terdiman) created PEEL to compare physics engines and
catch performance regressions. You can run the same scene in different engines, watch how they
behave, and compare the time and memory each one uses.

This fork builds on the work Pierre began with [the original PEEL](https://github.com/Pierre-Terdiman/PEEL)
and continues today in [PEEL 2.0 (PhysX Edition)](https://github.com/Pierre-Terdiman/PEEL_PhysX_Edition).
Thank you, Pierre, for creating PEEL, building such a rich collection of test scenes, and continuing
to share your work.

## Why this fork exists

**This branch focuses on improving the user experience.** We want to make it easier to build PEEL,
run your first simulation, and try another scene. [Joel Van Eenwyk](https://github.com/joelvaneenwyk)
maintains this fork and brings in updates from Pierre’s project.

- A single CMake project builds PEEL and the PhysX 4 plugin together.
- Git submodules pin the engine sources so everyone builds against the same versions.
- [GitHub Actions](./.github/workflows/build.yml) checks both Debug and Release builds on Windows.

## Build and run on Windows

Use Git, Visual Studio 2022 with the **Desktop development with C++** workload, and CMake 3.28–3.31.
These PowerShell commands follow the Windows x64 build we test in CI.

```powershell
git clone --recurse-submodules https://github.com/physics-playground/PEEL.git
Set-Location PEEL
cmake -S . -B Build/x64_vs2022 -G "Visual Studio 17 2022" -A x64
cmake --build Build/x64_vs2022 --config Release
```

If you already have a checkout, run `git submodule update --init --recursive` from the repository
root and start with the first `cmake` command. CMake generates `Build/x64_vs2022/PEEL.sln` for
Visual Studio.

The default build includes **PhysX 4**. Git also checks out Jolt as a submodule, but the current
CMake configuration skips the Jolt plugin.

### Run your first scene

From the repository root, switch to the output directory so PEEL can find its plugins and media.
Launch it with the PhysX 4 plugin selected.

```powershell
Set-Location .\Build\x64_vs2022\Release
.\PEEL.exe -p PINT_PhysX4.dll
```

Use **Up** and **Down** to browse tests, **Left** and **Right** to jump between categories, and
**Enter** to run the highlighted scene. Press **Enter** again to return to the menu or **H** for help.
Pierre’s [PEEL User Manual](./Docs/PEEL%20User%20Manual.md) covers more controls and features.
Some details reflect earlier versions.

To run the highlights script instead, use the same Release directory.

```powershell
.\PEEL.exe -p PINT_PhysX4.dll -s Highlights.Script.txt
```

## Screenshots

### Dominoes

![Dominoes](./Media/Screenshots/Screenshot00.jpg?raw=true)

### CylinderStack

![CylinderStack](./Media/Screenshots/Screenshot01.jpg?raw=true)

### ThreeLegoGears

![ThreeLegoGears](./Media/Screenshots/Screenshot02.jpg?raw=true)

### SphericalJointNet

![SphericalJointNet](./Media/Screenshots/Screenshot03.jpg?raw=true)

### PortalScene2

![PortalScene2](./Media/Screenshots/Screenshot04.jpg?raw=true)

### ArticulatedChain_MCArticulation

![ArticulatedChain_MCArticulation](./Media/Screenshots/Screenshot05.jpg?raw=true)

### LegoExploding

![LegoExploding](./Media/Screenshots/Screenshot06.jpg?raw=true)

### ConvexGalore3

![ConvexGalore3](./Media/Screenshots/Screenshot07.jpg?raw=true)

### VoronoiFracture2

![VoronoiFracture2](./Media/Screenshots/Screenshot08.jpg?raw=true)

### VoronoiFracture5

![VoronoiFracture5](./Media/Screenshots/Screenshot09.jpg?raw=true)

### LegoSpeedChampions_DodgeChallenger

![LegoSpeedChampions_DodgeChallenger](./Media/Screenshots/Screenshot10.jpg?raw=true)

### LegoPolicePursuitTruck

![LegoPolicePursuitTruck](./Media/Screenshots/Screenshot11.jpg?raw=true)

### SceneConvexSweepVsStaticMeshes_TessBunny

![SceneConvexSweepVsStaticMeshes_TessBunny](./Media/Screenshots/Screenshot12.jpg?raw=true)

### LegoStaticMesh (1)

![LegoStaticMesh](./Media/Screenshots/Screenshot13.jpg?raw=true)

### LegoStaticMesh (2)

![LegoStaticMesh](./Media/Screenshots/Screenshot14.jpg?raw=true)

### SceneRaycastVsStaticMeshes_TessBunnyShort

![SceneRaycastVsStaticMeshes_TessBunnyShort](./Media/Screenshots/Screenshot15.jpg?raw=true)

### StaticMesh

![StaticMesh](./Media/Screenshots/Screenshot16.jpg?raw=true)

### CaterpillarTrack

![CaterpillarTrack](./Media/Screenshots/Screenshot17.jpg?raw=true)

### BulldozerTest

![BulldozerTest](./Media/Screenshots/Screenshot18.jpg?raw=true)

### ConvexCompoundChain

![ConvexCompoundChain](./Media/Screenshots/Screenshot19.jpg?raw=true)

### OverlapObjects_DynamicSpheres

![OverlapObjects_DynamicSpheres](./Media/Screenshots/Screenshot20.jpg?raw=true)
