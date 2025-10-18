# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a fork of QMK Firmware containing a custom Dactyl Manuform 3x5_3 keyboard variant. The 3x5_3 variant is NOT in upstream QMK - it's a custom split keyboard configuration with:
- 3x5 key matrix per hand
- 3 thumb keys per hand (arranged as 2+1)
- Split keyboard using serial communication (SOFT_SERIAL_PIN D2)
- EE_HANDS for handedness detection

## Custom Keyboard Location

**Main keyboard files:** `keyboards/handwired/dactyl_manuform/3x5_3/`
- `3x5_3.h` - Layout macro definition (LAYOUT_3x5_3)
- `config.h` - Hardware configuration (matrix pins, product ID, etc.)
- `rules.mk` - Build options (split keyboard enabled)
- `keymaps/default/` - Default keymap with custom caps_word implementation
- `keymaps/working/` - Alternative keymap

**Parent directory files:**
- `keyboards/handwired/dactyl_manuform/config.h` - Shared config (mouse keys, debounce, serial pin)
- `keyboards/handwired/dactyl_manuform/dactyl_manuform.h` - Includes reference to 3x5_3 variant

## Building Firmware

**Prerequisites:**
Install the QMK CLI following instructions at https://docs.qmk.fm/newbs_getting_started

**Build commands:**
```sh
# Compile firmware for this keyboard
qmk compile -kb handwired/dactyl_manuform/3x5_3 -km default

# Flash to keyboard
qmk flash -kb handwired/dactyl_manuform/3x5_3 -km default
```

## QMK Configuration System

QMK is transitioning from config.h/rules.mk to keyboard.json. This keyboard still uses the old system:
- Hardware config → `config.h` files
- Build options → `rules.mk` files
- Newer keyboards use `keyboard.json` instead

## Documentation

Official docs: https://docs.qmk.fm
- Building firmware: `docs/newbs_building_firmware.md`
- Split keyboards: `docs/features/split_keyboard.md`
- Config options: `docs/config_options.md`
