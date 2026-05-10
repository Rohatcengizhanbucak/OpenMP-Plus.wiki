# Advanced Usage

This page collects higher-level patterns for building real systems on top of OpenMP-Plus.

## Feature Detection Gate

Wrap client-only actions:

```pawn
stock bool:RequireOpenMPPlus(playerid)
{
    if (!IsUsingSAMPP(playerid))
    {
        SendClientMessage(playerid, 0xFFB86CFF, "OpenMP-Plus client is required.");
        return false;
    }
    return true;
}
```

Use it:

```pawn
if (!RequireOpenMPPlus(playerid))
{
    return 1;
}
```

## Per-System Action Prefixes

For larger gamemodes, prefix action names:

```pawn
"inventory_pickup"
"inventory_drop"
"menu_toggle"
"job_interact"
"debug_hud"
```

This keeps filterscripts from accidentally handling each other's callbacks.

## Key Ownership Table

Maintain a simple ownership map in your codebase:

| Key | Owner | Action |
| --- | --- | --- |
| `E` | Inventory | `inventory_interact` |
| `M` | Menu | `menu_toggle` |
| `F2` | Help | `help` |

## World Interaction Pattern

For an interaction key:

1. Bind the key on `OnPlayerSAMPPJoin`.
2. On callback, verify key state.
3. Verify action string.
4. Check player world and interior.
5. Check distance.
6. Apply server-side gameplay.
7. Send feedback.

Never trust the key event alone.

## Target UI Pattern

Use Target UI when a nearby world entity has multiple possible actions.

Recommended flow:

1. Detect the best current target on the server.
2. Build a stable `targetid`.
3. Add only options the player may use right now.
4. Commit a short-lived context.
5. Clear the context when the player walks away or looks away.
6. Re-validate everything in `OnPlayerOMPPlusTargetSelect`.

Example target namespaces:

| Type | ID range |
| --- | --- |
| Vehicle | `1000000 + vehicleid` |
| Item | `2000000 + itemid` |
| Door | `3000000 + doorid` |
| NPC | `4000000 + npcid` |

Do not trust option labels. Use numeric `optionid` values for gameplay.

For large gamemodes, centralize target publication:

```text
Vehicle system -> proposes target options
Door system    -> proposes target options
NPC system     -> proposes target options
TargetManager  -> chooses one context and calls SAMPP_TargetCommit
```

This prevents two filterscripts from overwriting each other's target context.
See [[Target UI]] for the complete lifecycle.

## UI Toggle Pattern

For TextDraw menus:

1. Create player TextDraws lazily.
2. Store a per-player `shown` state.
3. Toggle on key callback.
4. Destroy on disconnect.
5. Provide a command fallback.

## Runtime Reload Pattern

When editing demo filterscripts:

1. Compile `.pwn` to `.amx`.
2. Copy `.amx` to the server `filterscripts` folder.
3. Restart open.mp.

If the server stays open, it may keep running an older `.amx`.

## Debugging Pattern

During development, print:

```pawn
format(message, sizeof message, "key=%d state=%d action=%s", keyid, keystate, action);
```

For production, filter first and only log actions owned by the script.
