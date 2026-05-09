# Configuration

Native mode has very little OpenMP-Plus-specific configuration. The component is
loaded by placing `omp-plus.dll` in the open.mp `components` directory, and its
network traffic uses the existing player connection.

## Component Loading

Recommended native install:

```text
<openmp-server>/components/omp-plus.dll
```

Do not add this as the only top-level `components` list:

```json
"components": [
  "omp-plus"
]
```

That can replace the default component set and prevent the Pawn component from
loading. Leave the top-level `components` key absent unless your server already
uses a complete explicit component list.

If you do use an explicit list, add `omp-plus` to the complete list without
removing the default components required by your open.mp package.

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

## Legacy Fallback Plugin

The old side-channel fallback uses `sampp_server.dll` as an open.mp legacy
plugin:

```json
"pawn": {
  "legacy_plugins": [
    "sampp_server"
  ]
}
```

The legacy plugin reads open.mp `config.json` first, then falls back to legacy
`server.cfg` keys.

open.mp keys:

| Key | Meaning |
| --- | --- |
| `network.port` | Game server port |
| `network.bind` | Bind address |
| `max_players` | Player capacity |

Legacy fallback keys:

| Key | Meaning |
| --- | --- |
| `port` | Game server port |
| `bind` | Bind address |
| `maxplayers` | Player capacity |

Legacy mode opens `server_port + 1`. Native mode does not.

## Runtime Logs

Native component success:

```text
[OpenMP-Plus] Native INetwork transport loaded on RPC 220.
```

Client native transport success:

```text
Starting native open.mp RakClient mode
Native RakClient transport registered RPC 220
```

If the server logs `Pawn component not found`, the open.mp Pawn component did not
load. The usual cause is an incomplete top-level `components` list.
