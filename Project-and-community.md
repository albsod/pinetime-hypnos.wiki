## Origin

PineTime Hypnos was created by Albin Söderqvist in the spring of 2020 during an internship at Endian Technologies. It started as a fork of najnesnaj's [firmware toolkit](https://github.com/najnesnaj/pinetime-zephyr) with the intention of making a better foundation for a Zephyr-based firmware for the PineTime smartwatch.

## Licensing

The PineTime Hypnos application (in the `hypnos/` directory) is (mostly) under the Mozilla Public License 2.0. Zephyr RTOS itself, along with out-of-tree drivers, devicetree files and build scripts are under Apache 2.0. A few application files copied from the PineTime Hermes project are also under this license. Certain libraries are under MIT/Expat, 3-clause BSD or similar permissive licenses. Look for SPDX lines and check the source tree history to be sure.

The project's documentation -- currently this wiki and and the README -- are under the CC BY-SA 4.0 or any later version.

All the source code is compatible with the GNU LGPL, GPL and AGPL version 3 or any later version.

## How to contribute

Feel free to create a pull request! By doing so you agree to release your contribution under the same license as that of the file(s) that you modify. If you submit a new file, then you should add a copyright line and an SPDX line at the top of the file like this:
```
/*
 * Copyright (c) 2020 Your name
 *
 * SPDX-License-Identifier: MPL-2.0
 */
```
All new application modules should be MPL-2.0 licensed and all new Zephyr driver code should be Apache 2.0 licensed. If you make any substantial changes to existing source files, then you should also add yourself as co-author in the form of a copyright line. 

Please follow the [coding style](https://docs.zephyrproject.org/latest/contribute/index.html#coding-style) of the Zephyr Project. If you use Emacs, then you can add this to your configuration: `(setq c-default-style "linux")`.