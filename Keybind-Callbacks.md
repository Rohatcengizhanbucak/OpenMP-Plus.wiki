# Keybind Callbacks

Keybind callbacks are the strongest current proof that the native open.mp
component and client ASI can cooperate through the existing game connection.

## Concept

The server tells the ASI which virtual key to watch. The ASI polls the key state while the game is focused.
When the key changes state, the ASI sends an RPC back to the server. The server then calls PAWN:

```pawn
OnPlayerSAMPPKey(playerid, keyid, keystate, action[])
```

## Flow

```mermaid
sequenceDiagram
  participant P as PAWN
  participant S as omp-plus.dll
  participant A as sampp_client.asi
  participant W as WinAPI

  P->>S: SAMPP_BindKey(playerid, SAMPP_KEY_E, DOWN, "item_pickup")
  S->>A: RPC SET_KEY_BIND over native RPC 251
  A->>W: GetAsyncKeyState(E)
  W-->>A: key down
  A->>S: RPC ON_KEY_STATE_CHANGE over native RPC 251
  S->>P: OnPlayerSAMPPKey(playerid, 69, 1, "item_pickup")
```

## API

```pawn
SAMPP_BindKey(playerid, key, event_mask = SAMPP_KEY_EVENT_DOWN, const action[] = "");
SAMPP_UnbindKey(playerid, key);
SAMPP_ClearKeyBinds(playerid);
```

Callback:

```pawn
public OnPlayerSAMPPKey(playerid, keyid, keystate, action[])
```

## Key States

```pawn
SAMPP_KEY_STATE_UP
SAMPP_KEY_STATE_DOWN
```

## Event Masks

```pawn
SAMPP_KEY_EVENT_DOWN
SAMPP_KEY_EVENT_UP
SAMPP_KEY_EVENT_BOTH
```

## Common Keys

```pawn
SAMPP_KEY_E
SAMPP_KEY_M
SAMPP_KEY_B
SAMPP_KEY_F2
SAMPP_KEY_SPACE
SAMPP_KEY_ENTER
SAMPP_KEY_SHIFT
SAMPP_KEY_CONTROL
SAMPP_KEY_ALT
```

The numeric values are Windows virtual-key codes. Example: `SAMPP_KEY_E` is `0x45`, which arrives as
`keyid=69` in PAWN.

## Action Strings

The `action[]` string lets multiple systems share the key callback safely.

Examples:

```pawn
SAMPP_BindKey(playerid, SAMPP_KEY_E, SAMPP_KEY_EVENT_DOWN, "item_pickup");
SAMPP_BindKey(playerid, SAMPP_KEY_M, SAMPP_KEY_EVENT_DOWN, "menu_toggle");
SAMPP_BindKey(playerid, SAMPP_KEY_B, SAMPP_KEY_EVENT_DOWN, "money");
```

Then each filterscript filters its own action:

```pawn
if (!strcmp(action, "item_pickup", true))
{
    return PickupNearestItem(playerid);
}
```

## Best Practices

- Bind keys in `OnPlayerSAMPPJoin`.
- Check `has_plugin` before binding.
- Use action strings for ownership.
- Use `SAMPP_UnbindKey` for keys owned by your script.
- Avoid `SAMPP_ClearKeyBinds` in independent filterscripts.
- Keep action names short and stable.
- Treat key callbacks as input events, not as authorization.
- Validate distance, world, interior, and state again in PAWN before applying gameplay effects.

## Verified Demos

| Key | Action | Demo |
| --- | --- | --- |
| `F2` | `help` | `sampp_smoketest` |
| `B` | `money` | `sampp_smoketest` |
| `E` | `item_pickup` | `sampp_itemdemo` |
| `M` | `menu_toggle` | `sampp_menudemo` |

## Limitations

- The current safe implementation uses WinAPI polling, not DirectInput hooks.
- The game window must be focused.
- This is not a text input system.
- Keybind callbacks are not anti-cheat proof by themselves.
- Combo keys and hold-duration callbacks are future work.
