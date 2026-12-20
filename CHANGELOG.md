# Changelog

Notable changes to `deki-elecrow-boards`. Engine and editor changes are in the
[engine changelog](https://github.com/dekiengine/deki-engine/blob/master/CHANGELOG.md).

A package's `minEngine` names the engine version it needs. Before 1.0 a
breaking change bumps the minor across the editor, the engine and every
package together, so a package with no changes of its own is still released
alongside one that has them.

## Unreleased

### Added
- **Flashing is faster** on the CrowPanel Advanced 9": its CH340 is flashed
  at 921600 baud, not 460800, so a changed program is written in about 34
  seconds instead of 50. Needs deki-esp32-integration with `flashBaud`; an
  older one flashes at 460800 as before.
- **Camera** on the CrowPanel Advanced 9": the boot scene looks for the SC2336
  module on the board's camera connector (I2C port 1, SDA 12, SCL 13) and
  gives it to the game through deki-camera. A board without one starts all
  the same. The package now brings `deki-camera`.

## 0.60.0

### Added
- **WiFi leaves room for the screen** on the CrowPanel Advanced 9": the
  ESP32-C6 link (esp_hosted over SDIO) runs with shorter queues and its tasks
  and buffers in PSRAM, so it takes about 95 KB of internal RAM. The board
  finds networks and the screen keeps its strips.
- **SD card** on the CrowPanel Advanced 9": the boot scene mounts it at
  `S:/` over SDMMC (CLK 43, CMD 44, D0 39, one data line at 10 MHz). A board
  without a card starts all the same. The package now brings `deki-sdcard`.
- **Speaker**: the I2S amplifier (BCLK 22, LRCLK 21, data 23, enable on
  GPIO 30) through deki-audio, mono at 22050 Hz. The package now brings
  `deki-audio` and `deki-i2s`.
- **The board's own strip height**, 20 rows, as a platform setting: as fast
  as the default 40 here, with 83 KB more internal RAM for the game.

### Fixed
- **WiFi no longer restarts the CrowPanel Advanced 9" when it starts.** The
  link to the ESP32-C6 needs a 30 KB receive buffer the DMA can reach. It was
  asked for in internal RAM, which a full-screen app has used by then, and
  the transport failure that followed reset the board. Its buffers now go in
  PSRAM (`CONFIG_EH_HOST_PORT_DMA_PREFER_SPIRAM`), which the P4's SD host
  reads as well.

## 0.50.0

### Added
- `elecrow_crowpanel_advanced_9_p4`: the CrowPanel Advanced 9" ESP32-P4, with
  its MIPI-DSI display (EK79007, 1024x600) and GT911 touch. Runs on the
  board: display, touch, and Tiny Farm at 44.2 fps with three frame buffers
  and a 256 KB L2 cache (16.6 fps when it first ran). The backlight is driven
  with PWM at 30 kHz (98%), as Elecrow's firmware drives it; held high, the
  panel's brightness flickered.
- WiFi through the board's ESP32-C6, over 4-bit SDIO (deki-esp32-integration's
  `wifiCoprocessor`): only in games that use deki-wifi. Works with the C6's
  own firmware (2.12.3); a scan takes about 2.5 s.
- The board draws in strips in internal RAM, copied into the frame buffer by
  DMA (`drawInStrips`): 27 to 42 fps on the starter scene, 56.4 with
  deki-esp32-integration's larger scaled cache.
