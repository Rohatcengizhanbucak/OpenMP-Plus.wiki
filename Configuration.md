# Configuration

The server plugin reads open.mp `config.json` first, then falls back to legacy `server.cfg` keys.

## open.mp Keys

OpenMP-Plus reads:

| Key | Meaning |
| --- | --- |
| `network.port` | Game server port |
| `network.bind` | Bind address |
| `max_players` | Player capacity |

Example:

```json
"network": {
  "bind": "",
  "port": 7777
},
"max_players": 50
```

## Legacy Fallback Keys

If `config.json` values are unavailable, the plugin can fall back to:

| Key | Meaning |
| --- | --- |
| `port` | Game server port |
| `bind` | Bind address |
| `maxplayers` | Player capacity |

## Plugin Loading

Use open.mp legacy plugin loading:

```json
"pawn": {
  "legacy_plugins": [
    "sampp_server"
  ]
}
```

The plugin file must be named:

```text
sampp_server.dll
```

and placed in:

```text
plugins/
```

## Filterscript Loading

Example demo setup:

```json
"pawn": {
  "side_scripts": [
    "filterscripts/sampp_smoketest",
    "filterscripts/sampp_itemdemo",
    "filterscripts/sampp_menudemo"
  ]
}
```

Restart the server after changing `side_scripts`.

## Port Conflicts

For a server on port `7777`, the side-channel uses `7778`.

If the server logs show load success but the ASI never connects:

- Check that `7778` is not used by another service.
- Check local firewall rules.
- Check that the client is connecting to the same server address.
- Check the GTA folder actually contains the current `sampp_client.asi`.

## Runtime Logs

Useful log lines:

```text
[SA-MP+] Loaded
[SA-MP+] Using server port 7777, SA-MP+ port 7778, max players 50
[SA-MP+] Player connecting, has the SA-MP+ plugin: 1
```

If `has the SA-MP+ plugin` is `0`, the server plugin is loaded but the client ASI is not connected.
