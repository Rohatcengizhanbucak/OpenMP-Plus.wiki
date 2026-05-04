# Build From Source

This page documents the current build expectations. The repository still contains older Visual Studio
project files and CMake files from the original SA-MP+ codebase, but the open.mp port should be built
and tested carefully.

## Windows Server Plugin

Target:

```text
Build/Release/sampp_server.dll
```

CMake example:

```bat
cmake -S . -B Build\openmp-win32 -A Win32
cmake --build Build\openmp-win32 --config Release --target sampp_server
```

The produced DLL must export:

```text
Load
Unload
Supports
ProcessTick
AmxLoad
AmxUnload
```

Verify with `dumpbin`:

```bat
dumpbin /EXPORTS Build\Release\sampp_server.dll
```

## Windows Client ASI

Target:

```text
Build/Release/sampp_client.asi
```

The safe ASI should not depend on Direct3D or DirectInput DLLs.

Expected dependencies:

```text
WS2_32.dll
USER32.dll
msvcrt.dll
KERNEL32.dll
```

Verify with:

```bat
dumpbin /DEPENDENTS Build\Release\sampp_client.asi
```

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
```

## Linux Server Plugin

Linux is not currently shipped as a verified release artifact.

Planned build shape:

```sh
cmake -S . -B Build/openmp-linux -DCMAKE_BUILD_TYPE=Release
cmake --build Build/openmp-linux --target sampp_server
```

Requirements:

- 32-bit build target.
- Multilib C/C++ runtime.
- open.mp-compatible plugin ABI.
- Fresh smoke tests before release.

## Build Hygiene

Do not commit temporary build object files:

```text
Build/obj-server/
Server/Build/Temp/
```

Do not publish stale release artifacts. If a binary is not current and tested, remove it from release
packaging.
