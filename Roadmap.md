# Roadmap

This roadmap is ordered for stability. It avoids enabling high-risk archived behavior before the safe
client and server protocol are mature.

## Phase 1: Foundation

Status: mostly complete.

- open.mp legacy plugin loading.
- `config.json` support.
- Side-channel on `server_port + 1`.
- Safe ASI connection.
- `IsUsingSAMPP`.
- HUD component toggles.
- Keybind callbacks.
- Smoke, item, and menu demos.

## Phase 2: Capability API

Recommended next milestone.

Add per-player feature discovery:

```pawn
GetPlayerSAMPPVersion(playerid, version[], size);
SAMPP_HasFeature(playerid, featureid);
GetPlayerSAMPPClientInfo(playerid, info[], size);
```

Why:

- Scripts can gracefully fall back.
- Future clients can support different feature sets.
- Debugging becomes much easier.

## Phase 3: Diagnostics

Add:

- Side-channel ping.
- Last RPC time.
- Bound key count.
- Feature bitset.
- `/samppdebug` example command.

## Phase 4: Keybind Improvements

Add:

- Hold callbacks.
- Repeat suppression.
- Optional debounce.
- Combo support.
- Per-key owner/action introspection.

## Phase 5: More Safe RPC Groups

Candidates:

- HUD colours.
- Radio state.
- Wave height.
- Game speed.
- Blur intensity.

Each needs:

- Safe client implementation.
- Packet validation.
- Smoke command.
- In-game verification.

## Phase 6: Resolution Reporting

Restore resolution reporting with a narrow implementation instead of the original full hook bundle.

## Phase 7: Linux Build

Produce a current Linux server plugin only after:

- 32-bit toolchain setup is documented.
- Build is reproducible.
- Plugin loads under open.mp Linux.
- Smoke tests pass.

## Phase 8: Optional Full Client Work

Only after the safe client is stable:

- Revisit Direct3D overlay features.
- Revisit DirectInput-dependent behavior.
- Keep unsafe/full mode opt-in.
- Document version-specific GTA addresses.
