# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a fork of QMK Firmware containing a custom Dactyl Manuform 3x5_3 keyboard variant. The 3x5_3 variant is NOT in upstream QMK - it's a custom split keyboard configuration with:
- 3x5 key matrix per hand
- 3 thumb keys per hand (arranged as 2+1)
- Split keyboard using serial communication (SOFT_SERIAL_PIN D2)
- EE_HANDS for handedness detection (can be overridden with MASTER_LEFT)
- VIA support for real-time keymap configuration

## Custom Keyboard Location

**Main keyboard files:** `keyboards/handwired/dactyl_manuform/3x5_3/`
- `3x5_3.h` - Layout macro definition (LAYOUT_3x5_3)
- `config.h` - Minimal hardware configuration
- `keyboard.json` - Primary hardware configuration (pins, USB IDs, features, layouts)
- `rules.mk` - Build options (now minimal, most moved to keyboard.json)
- `keymaps/default/` - Default keymap with 6 layers

**Parent directory files:**
- `keyboards/handwired/dactyl_manuform/config.h` - Shared config (mouse keys, PERMISSIVE_HOLD)
- `keyboards/handwired/dactyl_manuform/dactyl_manuform.h` - Includes reference to 3x5_3 variant

**Community layout (VIA support):**
- `layouts/community/split_3x5_3/via/` - VIA keymap using LAYOUT_split_3x5_3 macro
  - Supports 6 layers (BASE, NUMBER, NAV, FUNCTION, GAME1, GAME2)
  - Uses MASTER_LEFT for simplified handedness detection

## Building Firmware

**Prerequisites:**
Install the QMK CLI following instructions at https://docs.qmk.fm/newbs_getting_started

**Build commands:**
```sh
# Compile VIA firmware
qmk compile -kb handwired/dactyl_manuform/3x5_3 -km via

# Flash to keyboard
qmk flash -kb handwired/dactyl_manuform/3x5_3 -km via
```

## QMK Configuration System

This keyboard uses modern QMK data-driven configuration:
- Hardware config → `keyboard.json` (matrix pins, USB IDs, features, split config)
- Build options → `keyboard.json` features section
- Keymap-specific settings → keymap `config.h` files
- Deprecated defines (PRODUCT_ID, DEVICE_VER, PRODUCT, matrix pins, etc.) removed from config.h

**Important:** Configuration follows this precedence:
1. `keyboard.json` - Primary hardware configuration
2. `config.h` - Additional settings not in JSON (VIA layer count, deprecated cleanup)
3. Keymap `config.h` - Keymap-specific overrides

## Documentation

Official docs: https://docs.qmk.fm
- Building firmware: `docs/newbs_building_firmware.md`
- Split keyboards: `docs/features/split_keyboard.md`
- Config options: `docs/config_options.md`
