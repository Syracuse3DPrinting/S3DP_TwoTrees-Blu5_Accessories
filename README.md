# S3DP_TwoTrees-Blu5_Accessories

Accessories for the Twotrees BLU-5 FDM printer: cable strain reliefs for the
heated bed and the hotend, each with its SOLIDWORKS source.

## Parts

Sizes are the bounding box of each STL as it is oriented in the file.

| Part | STL | Source | Size (mm) |
|---|---|---|---|
| Bed strain relief | `STL Files/Two Trees Blue-5 Bed Strain Relief.STL` | `Two Trees Blue-5 Bed Strain Relief.SLDPRT` | 32.0 x 15.0 x 54.0 |
| Hotend strain relief | `STL Files/Two Trees Blue-5 Hotend Strain Relief.STL` | `Two Trees Blue-5 Hotend Strain Relief.SLDPRT` | 28.0 x 37.2 x 8.7 |
| Hotend strain relief v2 | `STL Files/Two Trees Blue-5 Hotend Strain Relief v2.STL` | `Two Trees Blue-5 Hotend Strain Relief v2.SLDPRT` | 32.0 x 37.2 x 8.7 |
| Hotend strain relief v2, S3DP fan board version | `STL Files/Two Trees Blue-5 Hotend Strain Relief v2 S3DP Fan Board.STL` | `Two Trees Blue-5 Hotend Strain Relief v2 S3DP Fan Board.SLDPRT` | 53.3 x 47.5 x 17.2 |

The v2 hotend strain relief is 4 mm wider than the first version. The three
hotend strain reliefs are versions of the same part, so one of them is enough.

## Files

| File | Contents |
|---|---|
| `STL Files/` | The printable parts as binary STL, in millimetres |
| `*.SLDPRT` | SOLIDWORKS parts, saved in SOLIDWORKS 2021 (they open in 2021 or newer) |
| `S3DP FCM.SLDPRT` | Reference model of the S3DP FCM board. It is there for fit and is not printed |
| `Hotend Strain Relief and FCM.SLDASM` | Assembly of the fan board version of the hotend strain relief with the S3DP FCM board |

## Development

After cloning, turn on the repository's git hooks:

```sh
git config core.hooksPath .githooks
```

They check commit messages and pushes with `scripts/attribution-check.sh`, and
the Attribution workflow runs the same check in CI.
