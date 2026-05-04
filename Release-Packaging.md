# Release Packaging

OpenMP-Plus release packaging should be boring, explicit, and safe. Do not ship old installers or stale
binaries from the archived project.

## Windows Release Contents

Recommended release archive:

```text
OpenMP-Plus-win32.zip
  server/
    plugins/
      sampp_server.dll
  client/
    sampp_client.asi
    README.txt
  pawn/
    include/
      sampp.inc
  examples/
    filterscripts/
      sampp_smoketest.pwn
      sampp_smoketest.amx
      sampp_itemdemo.pwn
      sampp_itemdemo.amx
      sampp_menudemo.pwn
      sampp_menudemo.amx
  docs/
    OPENMP_PORT.md
    README.md
```

## Do Not Ship

Do not ship:

- Old `sampp-installer.exe`.
- Old NSIS installer scripts targeting the archived project.
- Stale `sampp_server.so`.
- Unsafe ASI builds as the default client.
- Temporary object files.

## Binary Validation

Server DLL exports:

```text
Load
Unload
Supports
ProcessTick
AmxLoad
AmxUnload
```

Safe ASI dependencies:

```text
WS2_32.dll
USER32.dll
msvcrt.dll
KERNEL32.dll
```

If the ASI imports Direct3D or DirectInput libraries, it is not the current safe ASI profile.

## Smoke Test Before Release

Before publishing a release:

1. Start open.mp with `sampp_server.dll`.
2. Confirm side-channel port in logs.
3. Connect with `sampp_client.asi`.
4. Run `/sampp`.
5. Toggle HUD components.
6. Press `F2` and `B`.
7. Run `/itemadd`, press `E`.
8. Press `M` for the TextDraw menu.
9. Restart server once and repeat a quick join test.

## Versioning

Recommended version format:

```text
0.x.y-openmp
```

Until the full port is complete, prefer pre-1.0 versioning and explicit release notes.

## Release Notes Template

```markdown
## Added
- ...

## Changed
- ...

## Fixed
- ...

## Verified
- GTA SA 1.0 US
- open.mp client
- Windows server plugin

## Known Limitations
- Linux binary not shipped.
- Safe ASI only.
```
