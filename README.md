# TM4C123 Card Dealer

An automatic card dealer built on the **TI EK-TM4C123GXL** LaunchPad
(TM4C123GH6PM, Cortex-M4F).

The machine holds a deck in a carousel, indexes to the centre position, and
deals a configurable number of hands. A breadboard keypad drives a 128x160
ST7735 TFT with a small Chinese/English UI; the carousel and the feeder use
two stepper/servo channels with homing offsets.

## Firmware features

- `dealer.c` - dealing state machine (23.7 kB): hands, counts, progress
- `carousel.c` - index-to-position with a per-machine centre offset
- `motor.c` - step/direction driver and timing
- `ui.c` - menus, edit pages, **pause / resume** during a deal
- `st7735.c` + `gfx.c` + `font_cn.c` - TFT driver, primitives, 12/16 px Chinese font
- `bsp_keys.c`, `bsp_sys.c` - debounced keys, system clock

## Layout

```
src/        application sources (CubeIDE/CCS project files included)
firmware/   prebuilt CCS artefacts: pause_fixed.out / original_v39.out (+ .bin)
docs/       wiring notes, photos, flashing and field-test guide (zh)
tools/      build helper
```

## Building

The project was developed with **Code Composer Studio 12** against
**TivaWare**. `src/driverlib/` and `src/inc/` are *not* vendored here - install
TivaWare and point the project at it, or import `src/` into a fresh CCS
workspace.

## Flashing

See `docs/flashing-guide-zh.txt` for the step-by-step CCS / LM Flash
Programmer procedure, the centre-offset calibration, and the pause/resume
acceptance test. Prebuilt binaries are in `firmware/`.
