# mrdmenu — MrRobotOS Dynamic Menu

A patched build of [dmenu](https://tools.suckless.org/dmenu/) for MrRobotOS, customized with the fsociety aesthetic.

## Patches

See [PATCHES.md](PATCHES.md) for the full list of applied patches.

## Dependencies

- `libx11`
- `libxinerama`
- `libxft`
- `fontconfig`
- `freetype2`

## Build & Install

```sh
make
sudo make install
```

Installs `mrdmenu`, `mrdmenu_run`, and `mrdmenu_path` to `/usr/bin/`.

## Uninstall

```sh
sudo make uninstall
```

## License

MIT/X — see [LICENSE](LICENSE)
Original dmenu by suckless.org
MrRobotOS modifications Copyright (C) 2026 Merih Bora Poçan
SPDX-License-Identifier: MIT
