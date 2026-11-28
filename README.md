# OmiPower: a SolidCraft plugin (in development)

Power parts to 3D print: battery holders for AA, AAA, 9V, Li-ion and more with any number of cells and metal contacts sized to yours, motor and servo mounts, and battery trays.

**Nothing to install yet.** OmiPower is planned. Its first release will target the SolidCraft release
current when it is ready (0.51 or later), and its progress is tracked in omicore: the
[OmiPower issues](https://github.com/omigamedev/omicore/issues?q=is%3Aissue+label%3Aomipower) and the
[milestones](https://github.com/omigamedev/omicore/milestones).

## What it will make

| Command | What it makes |
|---|---|
| `battery` | Holders for AA, AAA, C, D, 9V, 18650 and more: any number of cells in series or parallel, contacts sized to your metal parts, springs and wire exits |
| `motor-mount` | Mounts for DC motors from N20 to 775, gearmotors and brushless motors |
| `servo-mount` | Servo mounts for micro to standard servos |
| `tray` | LiPo and NiMH battery trays with straps |
| `edit` | Reopens the form of any OmiPower part, to change it |

Every part is a component you can move, copy and join. Each prints without supports in the
orientation it marks, and takes its fits from the printer profile and its size from the scale
(`omi_scale`), design parameters that every Omi plugin shares. The details, with every parameter and its range, are in the
[plan](https://github.com/omigamedev/omicore/blob/main/docs/vehicle-parts-plan.md).

## How this repository works

OmiPower's code is in [omicore](https://github.com/omigamedev/omicore), the library all the Omi plugins are built from.
This repository holds it in `core/` as a git submodule, pinned to the commit each release is built
from, beside what is OmiPower's own: its Workshop listing (`solidcraft-workshop.json`) and
its release notes. Changes to the plugin are made, and issues opened, in omicore.

```bash
git clone --recursive https://github.com/omigamedev/omipower
cd omipower
./build.sh          # builds omipower-<version>.zip from core/, once omicore has OmiPower
```

## License

[MIT](LICENSE).
