# esphome-mipi-display

## Purpose
MIPI DSI displays and touch controllers: DSI link options, generic command mode, I2C writes in init sequences,
video-only bridges (DSI to HDMI), up to three frame buffers with a scanout interface LVGL draws into,
touch drivers (GSL3680, EDT-M06, FT5x06, HI8561) and I2C bus recovery. Display models such as the Raspberry Pi 7" v1
live here.

## How it works
- `mipi_dsi` drives the ESP32-P4's DSI host: the model's init sequence (DCS, generic commands, I2C writes to a bridge
  or backlight controller), then the video stream out of frame buffers in PSRAM; it needs `esp_ldo` for the DSI PHY.
- With 2-3 `frame_buffers` the display scans out of one buffer while LVGL or a video writer draws into another
  (scanout interface); the buffers flip at the frame end.
- `lvgl` (the lvgl topic [esphome-lvgl](https://github.com/p1ngb4ck/esphome-lvgl)) renders straight into those
  frame buffers.
- The touch drivers (`gsl3680`, `ft5x06`, `ft63x6`, `hi8561`) and `i2c` bus recovery work on every chip. A touchscreen is
  also an input of `hid` (esphome-hid), for components that take touches as input.
- This repo owns `display`, `mipi`, `mipi_dsi`, `mipi_dsi_model`, `i2c`, `i2c_device`, `touchscreen`, `ft5x06`, `ft63x6`,
  `gsl3680`, `hi8561`.

## Quick start
Chips: ESP32-P4
Needs: [esphome-hid](https://github.com/p1ngb4ck/esphome-hid) (`hid`, for the touchscreen),
[esphome-lvgl](https://github.com/p1ngb4ck/esphome-lvgl) (`lvgl`),
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`, for `lvgl`)
```yaml
external_components:
  - source: github://p1ngb4ck/esphome-mipi-display@main
    components: [mipi, mipi_dsi, display, i2c, touchscreen, gsl3680]
  - source: github://p1ngb4ck/esphome-hid@main
    components: [hid]
  - source: github://p1ngb4ck/esphome-lvgl@main
    components: [font, image, lvgl]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]
esp_ldo:
  - {channel: 3, voltage: 2.5V}
i2c: {sda: GPIO7, scl: GPIO8}
display:
  - platform: mipi_dsi
    id: main_display
    model: WAVESHARE-4.3-DSI
    frame_buffers: 2
touchscreen:
  - {platform: gsl3680, display: main_display, interrupt_pin: GPIO21, reset_pin: GPIO22}
lvgl: {displays: [main_display]}
```
Use your board's pins and your panel's model. Take these components only from here, not from other topic repos.

## Main options

| Option | What it does | Default |
|---|---|---|
| [`frame_buffers`](CONFIGURATION.md#mipi_dsi-display) | frame buffers in PSRAM, 1-3; 2+ = scanout and flip | `1` |
| [`command_mode`](CONFIGURATION.md#mipi_dsi-display) | `dcs`, or `generic` for bridge chips | `dcs` |
| [`video_mode`](CONFIGURATION.md#mipi_dsi-display) | `burst` or a `non_burst_sync_*` mode | `burst` |
| [`video_mode_only`](CONFIGURATION.md#mipi_dsi-display) | no DBI / DCS commands (video-only bridges) | `false` |
| [`continuous_clock`](CONFIGURATION.md#mipi_dsi-display) | DSI clock lane stays in high-speed mode | `false` |
| [`read_registers`](CONFIGURATION.md#mipi_dsi-display) | `generic` mode: registers read back and logged | `[]` |
| [`firmware_reads`](CONFIGURATION.md#touch) | ft5x06: touches as the controller's firmware reports them | `false` |
| [`boot_image`](CONFIGURATION.md#mipi_dsi-display) | a picture with progress while the device starts (needs our core) | - |
| [`output: i2c_device`](CONFIGURATION.md#i2c_device-output) | a backlight behind a small controller on the I2C bus | - |
| [`bus_recovery`](CONFIGURATION.md#touch) | i2c: recover a stuck bus before use | on |
| [`nvs_namespace`](CONFIGURATION.md#i2c-bus-from-the-nvs) | i2c: pins and frequency from the internal NVS | - |

## Catalog
- Components (folders on main; [display options](CONFIGURATION.md#mipi_dsi-display),
  [touch and i2c options](CONFIGURATION.md#touch)):
  - [mipi](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/mipi): init sequences of the MIPI
    displays, with I2C writes.
  - [mipi_dsi](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/mipi_dsi): MIPI DSI displays and
    their models.
  - [mipi_dsi_model](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/mipi_dsi_model): gives a
    `mipi_dsi` display its model as a block of its own ([options](CONFIGURATION.md#mipi_dsi_model)).
  - [display](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/display): display base with the
    scanout interface, size, rotation and backlight for the components that draw; `light` platform for the backlight
    ([options](CONFIGURATION.md#display-light)).
  - [touchscreen](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/touchscreen): touch base, hands
    the touches to `hid` too.
  - [ft5x06](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/ft5x06),
    [ft63x6](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/ft63x6),
    [gsl3680](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/gsl3680),
    [hi8561](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/hi8561): touch controller drivers.
  - [i2c_device](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/i2c_device): ESPHome's plain I2C
    device with an `output` platform that writes one register ([options](CONFIGURATION.md#i2c_device-output)).
  - [i2c](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main/components/i2c): I2C bus with recovery and pins
    from the NVS.
- Branches: [main](https://github.com/p1ngb4ck/esphome-mipi-display/tree/main),
  [pr/ft5x06-firmware-reads](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/ft5x06-firmware-reads),
  [pr/ft5x06-vendor-ids](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/ft5x06-vendor-ids),
  [pr/ft63x6-edt-m06](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/ft63x6-edt-m06),
  [pr/gsl3680](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/gsl3680),
  [pr/i2c-bus-recovery-option](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/i2c-bus-recovery-option),
  [pr/lvgl-color-depth-32](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/lvgl-color-depth-32),
  [pr/mipi-dsi-generic-commands](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/mipi-dsi-generic-commands),
  [pr/mipi-dsi-link-options](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/mipi-dsi-link-options),
  [pr/mipi-dsi-read-registers](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/mipi-dsi-read-registers),
  [pr/mipi-dsi-rpi-7inch-v1](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/mipi-dsi-rpi-7inch-v1),
  [pr/mipi-dsi-scanout](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/mipi-dsi-scanout),
  [pr/mipi-dsi-video-mode](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/mipi-dsi-video-mode),
  [pr/mipi-dsi-video-mode-only](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/mipi-dsi-video-mode-only),
  [pr/mipi-i2c-init-writes](https://github.com/p1ngb4ck/esphome-mipi-display/tree/pr/mipi-i2c-init-writes).
- Needs, always: nothing for `mipi`, `mipi_dsi`, `display` and `i2c`; for every touchscreen
  [esphome-hid](https://github.com/p1ngb4ck/esphome-hid) (`hid`).
- Needs, only with:
  - `lvgl:` on the display: [esphome-lvgl](https://github.com/p1ngb4ck/esphome-lvgl) (`font`, `image`, `lvgl`), with
    [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`).
  - the actions `i2c.bus_*`: [esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers)
    (`preferences`). `esp_ldo` can be ESPHome's own or the one from there.
  - `boot_image:` of `mipi_dsi`: the ESPHome core of
    [esphome-package-manager](https://github.com/p1ngb4ck/esphome-package-manager). It works in
    [p1ngb4ck/esphome](https://github.com/p1ngb4ck/esphome) `dev`, not through `external_components` on a stock
    ESPHome. Without this option `mipi_dsi` runs on a stock ESPHome.
- The package system's part of these components is in
  [esphome-package-manager](https://github.com/p1ngb4ck/esphome-package-manager) (`patches/`).
- All topics together: install [p1ngb4ck/esphome](https://github.com/p1ngb4ck/esphome) `dev` as the ESPHome:
  `pip install https://github.com/p1ngb4ck/esphome/archive/dev.zip`.

---

# Detailed version

MIPI DSI displays on the ESP32-P4 and touch controllers on every chip: link options for bridge chips and difficult
panels, generic command mode, I2C writes in init sequences, video-only bridges (DSI to HDMI), up to three frame
buffers with a scanout interface that LVGL and video writers draw into directly, and touch drivers
(GSL3680, EDT-M06 variants, FT5x06 fixes, I2C bus recovery).

It takes over [esphome-rpi-7inch-display](https://github.com/p1ngb4ck/esphome-rpi-7inch-display) (the Raspberry Pi
7" Touch Display v1, model `RPI-7INCH-V1`) and
[esphome-dfrobot-dfr0550-display](https://github.com/p1ngb4ck/esphome-dfrobot-dfr0550-display) (FT5x06 firmware
reads, I2C bus recovery, model `DFR0550`); both are superseded by this repository. They still exist with their own,
diverged copies of `ft5x06` / `mipi_dsi`.

## Examples

A DSI panel with two frame buffers, LVGL drawing straight into them, and a GSL3680 touch controller:

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-mipi-display@main
    components: [mipi, mipi_dsi, display, touchscreen, ft5x06, ft63x6, gsl3680, i2c]
  - source: github://p1ngb4ck/esphome-hid@main
    components: [hid]
  - source: github://p1ngb4ck/esphome-lvgl@main
    components: [font, image, lvgl]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]

esp_ldo:
  - channel: 3
    voltage: 2.5V

i2c:
  sda: GPIO7
  scl: GPIO8

display:
  - platform: mipi_dsi
    id: main_display
    model: WAVESHARE-4.3-DSI
    frame_buffers: 2

lvgl:
  displays: [main_display]
```

A GSL3680 touch controller:

```yaml
touchscreen:
  - platform: gsl3680
    display: main_display
    interrupt_pin: GPIO21
    reset_pin: GPIO22
```

Use your board's pins and your panel's model. `mipi_dsi` depends on `esp_ldo` and `psram`.

Take `display`, `mipi`, `mipi_dsi`, `i2c`, `touchscreen`, `ft5x06`, `ft63x6` and `gsl3680` from this repository and
`lvgl` from [esphome-lvgl](https://github.com/p1ngb4ck/esphome-lvgl). Other topic repos (esphome-esp-video,
esphome-browser, esphome-emulator, esphome-remote-desktop, esphome-usb-drivers) carry no copies of these components;
they name this repository as a dependency.

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: every new option - DSI link options, command modes, register read-back,
video-only bridges and their models, frame buffers and scanout, the touch options.

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `d09d54a773`.

- `pr/mipi-dsi-link-options` (ESP32-P4): mipi_dsi DSI link options for bridge chips and difficult panels.
- `pr/mipi-dsi-generic-commands` (ESP32-P4): mipi_dsi generic command mode.
- `pr/mipi-dsi-read-registers` (ESP32-P4): mipi_dsi `read_registers`: in generic command mode each listed 16-bit
  register read back after the init sequence and logged.
- `pr/mipi-dsi-video-mode` (ESP32-P4): mipi_dsi video mode.
- `pr/mipi-dsi-video-mode-only` (ESP32-P4): mipi_dsi `video_mode_only` (no DBI / DCS commands; delays and I2C writes
  only), models `ECA20-MHA1-I` (DSI to HDMI) and `WAVESHARE-4.3-DSI`.
- `pr/mipi-i2c-init-writes` (ESP32-P4): mipi: I2C writes in init sequences.
- `pr/mipi-dsi-rpi-7inch-v1` (ESP32-P4): mipi_dsi model `RPI-7INCH-V1`.
- `pr/mipi-dsi-scanout` (ESP32-P4): mipi_dsi `frame_buffers` (up to 3), the frame buffers handed to a direct client
  and flipped at the frame end, the scanout interface; LVGL drawing straight into the frame buffers is the lvgl part,
  in the lvgl topic [esphome-lvgl](https://github.com/p1ngb4ck/esphome-lvgl) (same branch name).
- `pr/lvgl-color-depth-32` (ESP32-P4): the display side of lvgl `color_depth: 32` (RGB888, 3 bytes per pixel); the
  lvgl part is in [esphome-lvgl](https://github.com/p1ngb4ck/esphome-lvgl) (same branch name).
- `pr/ft63x6-edt-m06` (all): ft63x6, touchscreen: EDT-M06 work-mode reads (`edt_read_variant`).
- `pr/gsl3680` (all): gsl3680 touchscreen driver.
- `pr/ft5x06-firmware-reads` (all): ft5x06 `firmware_reads`.
- `pr/ft5x06-vendor-ids` (all): ft5x06: unknown vendor ids.
- `pr/i2c-bus-recovery-option` (all): i2c `bus_recovery`.

`external_components` replaces components only; the ESPHome core of the build host stays as installed.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).
- Third-party code keeps its own licence:
  - `gsl3680/`: the GSL3680 firmware and driver parts carry Silead's GPL notice.
  - `mipi_dsi/models/`: timings and init sequences taken from other projects, named in
    [CREDITS.md](components/mipi_dsi/models/CREDITS.md) (MIT, Apache-2.0) and at the model itself.

## Thanks

The GSL3680 driver comes from Konstantin's ([kvj](https://github.com/kvj/esphome)) `jd9365_gsl3680`, which
reached this repository through [NonaSuomy](https://github.com/NonaSuomy)'s esphomebrew - thank you both. Silead's
GPL notice stays in its files. Six of the DSI panels come from Yasir K. Qureshi's
[ESP32-P4-DSI-Support-Hub](https://github.com/embenix/ESP32-P4-DSI-Support-Hub), the values of the LilyGO T-Display-P4
TFT and the register protocol of `hi8561` from LilyGO's [LilyGoLib](https://github.com/Xinyuan-LilyGO/LilyGoLib)
(Apache-2.0), the lane rate of `MAKERFABS-P4-7` from Makerfabs' board support files. Everyone this project builds on:
[ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Every branch holds only this topic's components in `components/` (for `external_components`); the ESPHome core and every other component come from the installed ESPHome or from the topic repos named above. Each `pr/` branch holds one part of this topic and says in its `BRANCH.md` what it is based on.
`main` holds all of them.

| Branch | Based on |
|---|---|
| `pr/ft5x06-firmware-reads` | upstream only |
| `pr/ft5x06-vendor-ids` | upstream only |
| `pr/ft63x6-edt-m06` | `pr/ft5x06-firmware-reads`, `pr/ft5x06-vendor-ids`, `pr/i2c-bus-recovery-option` |
| `pr/gsl3680` | `pr/ft5x06-firmware-reads`, `pr/ft5x06-vendor-ids`, `pr/i2c-bus-recovery-option` |
| `pr/i2c-bus-recovery-option` | upstream only |
| `pr/lvgl-color-depth-32` | `pr/ft5x06-firmware-reads`, `pr/ft5x06-vendor-ids`, `pr/i2c-bus-recovery-option` |
| `pr/mipi-dsi-generic-commands` | upstream only |
| `pr/mipi-dsi-link-options` | upstream only |
| `pr/mipi-dsi-read-registers` | `pr/ft5x06-firmware-reads`, `pr/ft5x06-vendor-ids`, `pr/i2c-bus-recovery-option` |
| `pr/mipi-dsi-rpi-7inch-v1` | upstream only |
| `pr/mipi-dsi-scanout` | `pr/ft5x06-firmware-reads`, `pr/ft5x06-vendor-ids`, `pr/i2c-bus-recovery-option` |
| `pr/mipi-dsi-video-mode` | `pr/ft5x06-vendor-ids` |
| `pr/mipi-dsi-video-mode-only` | `pr/ft5x06-firmware-reads`, `pr/ft5x06-vendor-ids`, `pr/i2c-bus-recovery-option` |
| `pr/mipi-i2c-init-writes` | upstream only |

`pr/gsl3680`, `pr/ft63x6-edt-m06` and `pr/lvgl-color-depth-32` also carry `mipi` / `mipi_dsi` changes that are not
their own change.
