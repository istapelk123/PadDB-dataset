[README.md](https://github.com/user-attachments/files/35509190/README.md)
# PadDB: GPU thermal pad thickness database

Thermal pad sizes (VRAM, VRM, backplate) for graphics cards from NVIDIA RTX 20 to RTX 50 and AMD RX 6000 to RX 9000.
This is the open dataset behind [paddb.com](https://www.paddb.com). It syncs automatically from the site once a day.

## Files

| File | What |
|---|---|
| [`data/paddb.csv`](data/paddb.csv) | One row per card (UTF-8, opens in Excel) |
| [`data/paddb.json`](data/paddb.json) | Same data as JSON |

## Columns

| Column | Meaning |
|---|---|
| `id` | Card id, same as the PadDB URL |
| `gpu`, `brand`, `model`, `revisions` | Which card it is |
| `pad_thicknesses` | Pad sizes per zone, e.g. `VRAM front: 2.0 mm; VRM: 1.5 mm`. Empty when not documented |
| `pad_sizes` | Length × width × thickness per pad in mm, e.g. `VRAM front: 2× 50.6×14.2×2.0`. Only for some cards |
| `documented` | `yes` or `no` |
| `source_type` | `Official`, `Measured` or `Community` |
| `notes` | Tips and the full source for the pad sizes |
| `url` | The card page on PadDB |

## Sources

Pad sizes come from manufacturer data, teardown measurements (TechPowerUp, GPU repair shops such as GpuZelenograd) and community reports.
The source of each card is in its `notes`. Always measure your old pads before cutting new ones: the same model can change between production runs.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to use, share and adapt, also commercially. Credit "PadDB (paddb.com)",
and where a card's notes name another source, credit that source too.

## Contribute

Opened a card? Send your measurements via the card's page on [paddb.com](https://www.paddb.com).
