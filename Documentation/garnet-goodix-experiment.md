# Garnet GT9916S CSOT experiments

Status: experiment 1 booted on the target handset but stopped at the VDDIO check;
experiment 2 is host-tested, touch operation not yet verified on hardware. This is a separate branch, not a
replacement for upstream FocalTech builds.

Android evidence from the target phone:
- `spi1.0`, `spi:gt9916S`, bound driver `gtx8_spi`
- `/soc/spi@a8c000/n16-touch@0`: both Goodix and FocalTech compatible strings
- GPIO 98 interrupt, GPIO 96 reset, SPI max 12 MHz
- panel dimensions 1220 x 2712; common AVDD/IOVDD supplies in the DT node
- firmware/config names: `goodix_firmware_CSOT.bin`, `goodix_cfg_group_CSOT.bin`

The kernel's `touch_goodix=1` boot argument selects Goodix before any FT3683G
probe. Default without the argument remains FocalTech. The experimental module
packs the argument automatically and uses the existing Garnet QUP1 SE3 clock,
SPI/GPI DMA, GPIO and power setup (6 MHz, with FIFO/bitbang fallback). The shared
supplies are inferred from the Android DT and existing board description, not
independently measured.

The first version uses the resident controller firmware, reads and validates
Berlin-D firmware version and v1/v2 IC info, accepts 8-byte finger reports and
acknowledges events. It does not write firmware or panel config, service firmware
requests, or implement stylus, FOD or gesture functionality. Unexpected formats
are rejected. A 250 ms lost-report watchdog prevents stuck contacts; automatic
controller reset/recovery is disabled by default for Goodix.

Host tests: `python3 tests/garnet_goodix_host.py` (C compiler + UBSan required).
They compile and execute the actual protocol and runtime sections against a fake SPI bus.
They are not a full XNU build or a hardware test.

Build: the branch-specific workflow builds the kernel and loader, reuses
SHA-256-pinned upstream v1 root/identity assets, embeds the Goodix boot argument,
and publishes the resulting ZIP as both an Actions artifact and a prerelease.
Check Actions status before considering installing it.

Before testing: retain the known-good module, Android recovery/boot restore
procedure and a copy of any critical data. Do not flash a standalone boot image
to Android boot partitions. If the experimental build boots but touch fails,
capture logs containing `garnet-goodix:` and `ft3683g:`. Useful first lines:
selected controller, ROM/PID, IC-info version and length, report address,
firmware requests, and health counters. Do not upload proprietary firmware here.

## Experiment 2: VDDIO bring-up

The target phone's live Android DT identifies IOVDD (phandle 0x4cf) as
`touch_vddio`, an active-high fixed 1.8 V regulator controlled by GPIO 3,
and AVDD (phandle 0x2bd) as `pm6150l_l9` (3.224 V, RPMh `ldoe9`).
The experiment 1 handset log selected Goodix but reported
`PM6150L GPIO3 (touch_vddio 1.8V) = LOW (0)`; the thread stopped before SPI.

The legacy VDDIO setup mixed legacy and LV/MV mode-control fields and
required the real-time GPIO status bit to be high even for an output-only
pin. Linux's SPMI GPIO driver samples that bit only for input-enabled pins.
Experiment 2 detects the peripheral type/subtype, preserves the existing
VIN selection, checks every SPMI write, and verifies output direction,
level, enable and push-pull drive by control-register readback. The RT_STS
value remains diagnostic. Configuration readback is not a measurement of
physical supply voltage; successful Goodix SPI/version probe is still
required. FocalTech mode retains its previous implementation.

The host test additionally exercises both register layouts, already-high
outputs, status-read failures, denied writes, read-back mismatch and unknown
peripheral IDs. Next handset test: capture `garnet-goodix: VDDIO before`,
`VDDIO after`, and the SPI probe messages.

References: Linux `drivers/pinctrl/qcom/pinctrl-spmi-gpio.c`
(https://github.com/torvalds/linux/blob/master/drivers/pinctrl/qcom/pinctrl-spmi-gpio.c);
existing `drivers/board/goodix.c`, Garnet board.dts, and
https://github.com/goodix/goodix_ts_berlin (Berlin-D wire format).

If GitHub Actions was disabled when the initial commits were pushed, enable Actions
in the fork's settings and use the workflow_dispatch UI with the
`feat/goodix-gt9916s-csot` branch selected, or make a fresh push to that branch.
The workflow always uses the pinned upstream root assets, and publishes a prerelease.
