# Safety and Porting Policy

OpenMP-Plus is intentionally conservative. The priority is a stable native
open.mp-compatible foundation, not a blind reactivation of every archived
SA-MP+ hook.

## Core Rules

1. Keep native component transport as the default server path.
2. Keep the safe ASI as the default client path.
3. Enable one RPC group at a time.
4. Validate packet lengths and inputs.
5. Add a PAWN smoke test.
6. Test in-game.
7. Document the feature.
8. Only then call the feature supported.

## Risk Tiers

| Tier | Examples | Policy |
| --- | --- | --- |
| Low | HUD toggles, read-only checks | Good first candidates |
| Medium | HUD colours, key polling, radio state | Needs smoke tests and validation |
| High | Target-style mouse menus, D3D/Input proxy hooks | Needs narrow design and focused tests |
| Highest | Weapon patches, checkpoint internals, cross-version GTA addresses | Avoid until foundation is mature |

## Why The Old Full Hook Client Is Not Default

The archived client was written for a different compatibility target and applies
broad hooks immediately. In the current open.mp port, the old binary can crash
during GTA SA 1.0 US load testing.

The safe ASI avoids:

- The archived broad Direct3D hook bundle.
- The archived broad DirectInput hook bundle.
- Large startup patch sets.

The verified Target UI is an exception with a narrow, purpose-built overlay and
input capture path. It should not be treated as permission to re-enable the old
full hook client.

## Packet Handling Expectations

Every RPC handler should:

- Know which open.mp player sent the packet.
- Validate packet size.
- Validate magic and protocol version.
- Clamp enum or component values.
- Clamp string lengths.
- Rate limit client-originating callbacks.
- Fail safely on malformed input.
- Avoid trusting client data for server authority.

For Target UI specifically, the client is only allowed to send `targetid` and
`optionid`. PAWN must validate distance, player state, permissions, world,
interior, and object validity again before applying gameplay.

## PAWN API Expectations

For every restored native:

- Keep source compatibility when practical.
- Return safely when the client is not connected.
- Document whether the native is verified or only declared.
- Provide a demo command or filterscript example.

## Multiplayer Hardening

Native mode avoids IP-only side-channel matching because packets arrive through
the existing open.mp player connection. Remaining hardening areas:

- Better client version and capability negotiation.
- Structured feature flags per player.
- More detailed diagnostics.
- Rate limiting per callback type.
