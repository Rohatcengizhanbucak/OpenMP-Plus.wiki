# Troubleshooting

## Server Loads But ASI Is Not Detected

Symptom:

```text
IsUsingSAMPP=0
```

Check:

- `sampp_client.asi` is next to `gta_sa.exe`.
- An ASI loader is installed.
- The ASI file is the current safe build.
- The game server port is correct.
- The side-channel port is reachable.
- Firewall is not blocking `server_port + 1`.

## Side-Channel Port Is Wrong

Expected:

```text
game port 7777 -> side-channel 7778
```

Server log should contain:

```text
[SA-MP+] Using server port 7777, SA-MP+ port 7778
```

If it does not, check `config.json`:

```json
"network": {
  "port": 7777
}
```

## Filterscript Changes Do Not Appear In-Game

open.mp may still be running the old `.amx`.

Fix:

1. Recompile the `.pwn`.
2. Copy the new `.amx` to the server `filterscripts` folder.
3. Restart `omp-server.exe`.

## Keybind Does Not Fire

Check:

- `IsUsingSAMPP(playerid)` is true.
- The key is bound after `OnPlayerSAMPPJoin`.
- The game window is focused.
- The callback filters the correct `keyid`.
- The callback filters the correct `action[]`.
- Another script did not call `SAMPP_ClearKeyBinds`.

Debug:

```pawn
format(message, sizeof message, "key=%d state=%d action=%s", keyid, keystate, action);
SendClientMessage(playerid, -1, message);
```

## E Or M Works Once Then Stops

Likely cause:

- Another filterscript clears all binds.

Fix:

- Use `SAMPP_UnbindKey` only for the key your script owns.
- Avoid `SAMPP_ClearKeyBinds` in shared filterscript environments.

## TextDraw Menu Does Not Show

Check:

- `sampp_menudemo.amx` is loaded.
- `M` is bound through `OnPlayerSAMPPJoin`.
- Try `/menu` or `/menutoggle` as a fallback.
- Watch chat for `[MenuDemo]` messages.

## Item Pickup Does Not Work

Check:

- `sampp_itemdemo.amx` is loaded.
- Use `/itemadd`.
- Move within pickup range.
- Press `E`.
- Try `/itempickup` as a fallback.

## Client Crashes With Old ASI

Do not use the archived full-hook ASI for this port. The safe ASI is the intended current client.
The old client applies hook behavior immediately and can crash on GTA SA 1.0 US in the open.mp test path.

## GitHub Wiki Repo Not Found

If:

```text
OpenMP-Plus.wiki.git
```

returns repository not found, the GitHub Wiki may not be enabled or no first wiki page exists yet.
Enable Wiki in repository settings or create the first page in the GitHub UI, then push the wiki repository.
