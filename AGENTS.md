# Layout & Hardware Context (`CommandStation-EX`)

This file documents the custom model railroad layout configuration, I2C/PCA9685 wiring, diagnostic commands, and ongoing hardware troubleshooting findings for this repository.

## Hardware & I2C Topology

- **Controller:** Arduino Mega 2560 running DCC-EX, connected to JMRI (PanelPro).
- **PWM Hubs:** 4× PCA9685 16-channel boards arranged in a physical daisy chain of `0x40 -> 0x41 -> 0x43 -> 0x42` (~1 m between boards, ~4 m total; Arduino located near the center).
- **VPIN & Address Mapping** (full pinout in [pca9685_pinout.md](pca9685_pinout.md)):
  - `0x40` → VPIN `100–115` (created by default in `IODevice.cpp`) — Left Main / `CP_101` (ID `101`)
  - `0x41` → VPIN `116–131` (created by default in `IODevice.cpp`) — Crossover West / `CP_103`, `CP_104`, `CP_105`
  - `0x43` → VPIN `132–147` (configured in `myHal.cpp`) — Crossover East & Yard / `CP_106` (ID `106`), `YARD_EXIT` (ID `107`)
  - `0x42` → VPIN `148–163` (configured in `myHal.cpp`) — Right Main / `CP_102` (ID `102`)
- **I2C Clock:** Forced to `50000` Hz in `myHal.cpp` (`I2CManager.forceClock(50000);`). Can be lowered further (e.g. `25000` or `10000` Hz) if extra capacitance margin is needed.

## Dual-Bus Wiring Architecture

To prevent DCC track EMI and servo/LED current spikes from corrupting I2C:

1. **Dedicated 5V Power Bus (`V+` / `GND`):** Separate heavy-gauge 5V power supply wired directly to each PCA9685 board's 2-pin screw terminal for servos and LEDs.
2. **Cat 5/6 Ethernet Inter-Board Bus (Logic & I2C only):** Carries `SDA`, `SCL`, `VCC` (clean 5V from Arduino), and `GND` using twisted-pair shielding:
   - **Pair 1 (Blue / Blue-White):** `SDA` + `GND`
   - **Pair 2 (Green / Green-White):** `SCL` + `GND`
   - **Pair 3 (Orange / Orange-White):** `VCC` (combined)
   - **Pair 4 (Brown / Brown-White):** `GND` (combined)
   - Never run `SDA` and `SCL` on the same twisted pair.

## Useful DCC-EX Diagnostic Commands

- `<D HAL SHOW>` — Scans the I2C bus and lists all configured HAL devices and whether any are `OFFLINE`.
- `<D HAL RESET>` — Re-initializes all HAL devices (recovers software `OFFLINE` state; note that a full power cycle is required if a PCA9685 chip's internal I2C state machine is wedged).
- `<D SERVO <vpin> <pos>>` — Moves a servo VPIN directly for live endpoint testing without reflashing.
- **Important `IO_PCA9685.cpp` behavior:** A single failed I2C write permanently latches a PCA9685 into `DEVSTATE_FAILED` (`OFFLINE`). Subsequent turnout commands still echo `[H <id> <dir>]` to JMRI with no further error messages until `<D HAL RESET>` or reboot.

## Troubleshooting Log — I2C Timeouts After Ethernet Rewiring (2026-12-25)

### Initial Symptom
After upgrading from unshielded flat cable to Ethernet I2C cabling and separating the 5V `V+` power bus, `0x43` (`106`, `107`) stopped responding while `0x40` (`101`) and `0x41` (`105`) worked.

### Isolation Tests & Findings
1. **`<D HAL SHOW>`:** All 4 boards (`0x40`, `0x41`, `0x42`, `0x43`) answered on the I2C scan, confirming physical continuity, while `0x43` was latched `OFFLINE`.
2. **`<D HAL RESET>` + first interaction (DCC track power OFF):** `0x43` came back online, then immediately threw `PCA9685 I2C:0x43 failed I2C bus timeout` on the first `[T 105 1]` → `[H 106 1]` move. Because DCC track power was **off**, DCC track EMI was ruled out as the primary trigger.
3. **Unplugging servo `106` + full power cycle:** All 4 boards ran 30+ consecutive turnout throws (including rapid-firing `107`, `102`, `103`+`104`, `105`) with zero errors. Reconnecting servo `106` and throwing `[T 106 0]` immediately caused `PCA9685 I2C:0x42 failed No response from device (address NAK)`.
4. **Disconnecting `0x42` (and the `0x43 -> 0x42` cable):** With `40 -> 41 -> 43` only and servos `106` & `107` connected, many consecutive throws ran with zero errors.
5. **Connecting `0x42` directly into `0x43` (bypassing the long `0x43 -> 0x42` cable, no peripherals on `0x42`):** Running a locomotive (**DCC track power ON**) and throwing every turnout (`101`–`107`, with `106` and `107` connected on `0x43`) produced **zero timeouts**.

### Conclusions
- The Ethernet cabling from `40 -> 41 -> 43`, board `0x43`, servos `106`/`107`, and board `0x42` itself are all healthy — even with a locomotive running and DCC track power on.
- The fault is isolated to either:
  1. The **long `0x43 -> 0x42` Ethernet cable** (wiring/crimp/twisted-pair issue, or the extra length pushing total bus capacitance over the limit at 50 kHz), or
  2. One of **`0x42`'s peripherals** (servo `102` or its signals).

### Changes Applied
- Added `DELAY(500)` between paired crossover turnouts (`CP_103`/`CP_104` and `CP_105`/`CP_106`) in [myAutomation.h](myAutomation.h) to stagger servo startup inrush current.

### Next Steps to Complete Isolation
1. Reconnect the **long `0x43 -> 0x42` Ethernet cable** with all peripherals still unplugged from `0x42`, and repeat the locomotive + turnout test:
   - **If timeouts return:** Inspect/re-terminate the `0x43 -> 0x42` cable (verify continuity and separate twisted pairs for `SDA`/`SCL`), and/or lower `I2CManager.forceClock(...)` in `myHal.cpp` to `10000` Hz (or add an I2C bus extender/mux such as LTC4311, P82B715, or TCA9548A).
   - **If it stays stable:** Reconnect `0x42`'s peripherals one at a time (servo `102` first, then each signal) to find the culprit.
2. Optional hardware hardening: Add a 470–1000 µF electrolytic capacitor across `V+` and `GND` at the PCA9685 screw terminals to absorb servo current spikes.
3. Ensure `PCA9685::create(148, 16, 0x42);` and `PCA9685::create(132, 16, 0x43);` are uncommented in `myHal.cpp` before building/uploading.
