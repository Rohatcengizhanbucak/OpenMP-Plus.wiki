# Release Packaging

OpenMP-Plus release packaging should be boring, explicit, and safe. Do not ship
old installers or stale binaries from the archived project.

## Windows Release Contents

Recommended release archive:

```text
OpenMP-Plus-win32.zip
  server/
    components/
      omp-plus.dll
    qawno/
      include/
        sampp.inc
  client/
    sampp_client.asi
    README.txt
  examples/
    filterscripts/
      sampp_smoketest.pwn
      sampp_smoketest.amx
      sampp_itemdemo.pwn
      sampp_itemdemo.amx
      sampp_menudemo.pwn
      sampp_menudemo.amx
      sampp_targetdemo.pwn
      sampp_targetdemo.amx
  docs/
    INSTALL.md
    OPENMP_PORT.md
    README.md
```

Optional legacy fallback package:

```text
legacy/
  plugins/
    sampp_server.dll
```

## Do Not Ship

Do not ship:

- Old `sampp-installer.exe`.
- Old NSIS installer scripts targeting the archived project.
- Stale `sampp_server.so`.
- Unsafe ASI builds as the default client.
- Temporary object files.
- Documentation that presents legacy side-channel mode as the default path.

## Binary Validation

Native server component:

```text
Build/Release/omp-plus.dll
```

Safe ASI:

```text
Build/Release/sampp_client.asi
```

The current safe ASI profile may include the verified Target UI overlay/input
path. Do not ship an ASI that re-enables the archived broad D3D/Input hook
bundle as the default client.

## Smoke Test Before Release

Before publishing a release:

1. Start open.mp with `components/omp-plus.dll`.
2. Confirm native component log line for RPC `220`.
3. Connect with `sampp_client.asi`.
4. Run `/sampp`.
5. Confirm `IsUsingSAMPP=1`.
6. Toggle HUD components.
7. Press `F2` and `B`.
8. Run `/itemadd`, press `E`.
9. Press `M` for the TextDraw menu.
10. Run `/targetveh`, open the target menu with `ALT`, select a vehicle option.
11. Restart server once and repeat a quick join test.

## Versioning

Recommended version format:

```text
0.x.y-openmp
```

Until the full port is complete, prefer pre-1.0 versioning and explicit release
notes.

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
- Windows native open.mp component
- Safe ASI

## Known Limitations
- Linux binary not shipped.
- Safe ASI only.
- Legacy side-channel fallback is not the default transport.
```
