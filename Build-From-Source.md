# Build From Source

This page documents the current build expectations. The repository still
contains older Visual Studio project files and legacy CMake targets from the
original SA-MP+ codebase, but the default open.mp path is the native component.

## Submodules

Native component builds require the open.mp SDK submodules:

```bat
git submodule update --init --recursive
```

## Windows Native Component

Target:

```text
Build/Release/omp-plus.dll
```

CMake example:

```bat
cmake -S . -B Build\openmp-native-win32 -A Win32 -D OMPPLUS_BUILD_COMPONENT=ON
cmake --build Build\openmp-native-win32 --config Release --target omp_plus_component
```

Install the produced DLL to:

```text
<openmp-server>/components/omp-plus.dll
```

## Windows Client ASI

Target:

```text
Build/Release/sampp_client.asi
```

The safe ASI should avoid the archived broad hook bundle. The verified Target UI
may use a narrow Direct3D9 ImGui overlay and focused input capture path.

Expected dependencies include:

```text
USER32.dll
msvcrt.dll
KERNEL32.dll
```

Verify with:

```bat
dumpbin /DEPENDENTS Build\Release\sampp_client.asi
```

Install the ASI next to the launched `gta_sa.exe`.

## Legacy Fallback Plugin

Target:

```text
Build/Release/sampp_server.dll
```

CMake example:

```bat
cmake -S . -B Build\openmp-win32 -A Win32
cmake --build Build\openmp-win32 --config Release --target sampp_server
```

This plugin is only for legacy side-channel fallback testing.

## PAWN Examples

Compile with `pawncc` and include paths that contain:

```text
open.mp.inc
sampp.inc
```

Example:

```bat
qawno\pawncc.exe examples\filterscripts\sampp_smoketest.pwn -iqawno\include -oexamples\filterscripts\sampp_smoketest.amx
qawno\pawncc.exe examples\filterscripts\sampp_itemdemo.pwn -iqawno\include -oexamples\filterscripts\sampp_itemdemo.amx
qawno\pawncc.exe examples\filterscripts\sampp_menudemo.pwn -iqawno\include -oexamples\filterscripts\sampp_menudemo.amx
qawno\pawncc.exe examples\filterscripts\sampp_targetdemo.pwn -iqawno\include -oexamples\filterscripts\sampp_targetdemo.amx
```

## Linux

Linux binaries are not currently shipped as verified release artifacts. Do not
publish a Linux binary until it is rebuilt from current source and smoke-tested.

Requirements:

- 32-bit build target.
- Multilib C/C++ runtime.
- open.mp-compatible component or plugin ABI.
- Fresh smoke tests before release.

## Build Hygiene

Do not commit temporary build object files:

```text
Build/obj-server/
Server/Build/Temp/
```

Do not publish stale release artifacts. If a binary is not current and tested,
remove it from release packaging.
