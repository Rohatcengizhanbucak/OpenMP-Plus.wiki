# Safety and Porting Policy

OpenMP-Plus is intentionally conservative. The priority is a stable open.mp-compatible foundation,
not a blind reactivation of every archived SA-MP+ hook.

## Core Rules

1. Keep the safe ASI as the default.
2. Enable one RPC group at a time.
3. Validate packet lengths and inputs.
4. Add a PAWN smoke test.
5. Test in-game.
6. Document the feature.
7. Only then call the feature supported.

## Risk Tiers

| Tier | Examples | Policy |
| --- | --- | --- |
| Low | HUD toggles, read-only checks | Good first candidates |
| Medium | HUD colours, key polling, radio state | Needs smoke tests and validation |
| High | Pause menu, mouse callbacks, D3D/Input proxy hooks | Needs narrow design |
| Highest | Weapon patches, checkpoints internals, cross-version GTA addresses | Avoid until foundation is mature |

## Why The Old Full Hook Client Is Not Default

The archived client was written for a different compatibility target and applies broad hooks immediately.
In the current open.mp port, the old binary can crash during GTA SA 1.0 US load testing.

The safe ASI avoids:

- Direct3D hook bundle.
- DirectInput hook bundle.
- Large startup patch sets.

## Packet Handling Expectations

Every RPC handler should:

- Check the player has a side-channel connection.
- Validate packet size.
- Clamp enum or component values.
- Clamp string lengths.
- Fail safely on malformed input.
- Avoid trusting client data for server authority.

## PAWN API Expectations

For every restored native:

- Keep source compatibility when practical.
- Return safely when the client is not connected.
- Document whether the native is verified or only declared.
- Provide a demo command or filterscript example.

## Multiplayer Hardening

Known future hardening areas:

- Matching side-channel connections when multiple players share a public IP.
- Rate limiting client-originating callbacks.
- Better client version and capability negotiation.
- Structured feature flags per player.
