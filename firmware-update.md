# Voron 2 — Klipper & Firmware Update Notes

- Printer: **voron2** (host `voronpi2`, user `pi`)
- Layout: Fysetc Spider mainboard over **USB**, dedicated **candleLight** USB-CAN dongle = `can0`, BTT EBB36 toolhead over **CAN**
- Host: Raspberry Pi (MainsailOS 1.2.1, aarch64 / 32-bit userland)
- Klipper firmware repo: `~/klipper` = **Kalico** (https://github.com/KalicoCrew/kalico), branch `bleeding-edge-v2`
- Config repo: https://github.com/erlis/voron2-config

Do **not** flash the mainboard as USB-CAN-bridge. This machine already has a CAN adapter. Bridge firmware makes the Spider show up as a second `gs_usb` device (`can1`) and Klipper loses the USB serial MCU.

## Hardware identity (verified 2026-08-29)

| Role | Hardware | How Linux sees it |
|---|---|---|
| Mainboard | Fysetc Spider **STM32F446**, 12 MHz crystal | `/dev/serial/by-id/usb-Klipper_stm32f446xx_3D000A000850315239323320-if00` |
| Mainboard Katapult | 32 KiB application start (`0x8008000`) | USB ID `1d50:6177` `katapult stm32f446xx` while in bootloader |
| CAN adapter | **candleLight** (manuf `bytewerk`, product `candleLight USB to CAN adapter`) | USB ID `1d50:606f`, serial `0041003C5542501120303939` → **`can0`** |
| Toolhead | BTT **EBB36 v1.1/v1.2** STM32G0B1 | CAN UUID **`eaf7caa0c197`** on `can0` |
| Probe | Beacon RevH | `/dev/serial/by-id/usb-Beacon_Beacon_RevH_C9CE66F95154364134202020FF153417-if00` |

`ls /dev/serial/by-id/` is USB only (mainboard + Beacon). `flashtool.py -i can0 -q` is the CAN bus (toolhead). Different worlds — do not mix.

If `can1` ever appears, a second `1d50:606f` / `Klipper stm32f446xx` gs_usb device is the Spider in USB-CAN-bridge mode. Recover by flashing the mainboard back to **USB** (see below). Do not unplug the candleLight for a normal update.

## The two Esoterical guides — which one to use

| Guide | Icon | URL | Use for |
|---|---|---|---|
| **CANBus Guide** | **GREEN** logo | https://canbus.esoterical.online | Toolhead over CAN; Katapult-on-CAN |
| **USB Flash Guide** | **YELLOW** logo | https://usb.esoterical.online | Mainboard over USB (Katapult-USB / DFU) |

This machine:

- **Toolhead (EBB36)** → green CANBus guide → Toolhead Updating, flash over `can0` via Katapult
- **Mainboard (Fysetc Spider)** → yellow USB guide → USB serial + Katapult (32 KiB offset). **Not** the CAN-bridge mainboard pages.
- **Katapult bootloader updates** → https://canbus.esoterical.online/katapult_updating.html (toolhead over CAN)
- CAN speed changes → https://canbus.esoterical.online/updating_can_speed.html

> Using the USB-CAN-bridge mainboard steps on this printer is what created `can1` on 2026-08-29.

## menuconfig (copy these; they are the working settings)

Only one `~/klipper/out/klipper.bin` exists at a time. Always `make menuconfig` + `make clean && make` when switching boards.

### Mainboard — Fysetc Spider (USB)

```
[*] Enable extra low-level configuration options
    Micro-controller Architecture (STMicroelectronics STM32)
    Processor model (STM32F446)
    Bootloader offset (32KiB bootloader)
    Clock Reference (12 MHz crystal)
    Communication interface (USB (on PA11/PA12))     ← NOT "USB to CAN bus bridge"
[*] Optimize stepper code for 'step on both edges'
()  GPIO pins to set at micro-controller startup
[ ] High-precision stepping support (slow)
```

### Toolhead — EBB36 v1.1/v1.2 (CAN)

```
[*] Enable extra low-level configuration options
    Micro-controller Architecture (STMicroelectronics STM32)
    Processor model (STM32G0B1)
    Bootloader offset (8KiB bootloader)
    Clock Reference (8 MHz crystal)
    Communication interface (CAN bus (on PB0/PB1))   ← NOT USB, NOT USB-CAN-bridge
(1000000) CAN bus speed
[*] Optimize stepper code for 'step on both edges'
()  GPIO pins to set at micro-controller startup
[ ] High-precision stepping support (slow)
```

Katapult on the EBB36: MCU `stm32g0b1xx`, application start `0x8002000` (8 KiB). Flashtool will refuse a binary whose MCU does not match (e.g. F446 onto G0B1).

## Always first: update Kalico on the Pi

Do this **before** `make menuconfig` / flashing any MCU. Moonraker’s UPDATE button is unreliable for Kalico (it expects official Klipper `master`). Build MCU firmware only after `~/klipper` is on `origin/bleeding-edge-v2`.

```bash
cd ~/klipper
git fetch origin
git reset --hard origin/bleeding-edge-v2
git log -1 --oneline
```

Confirm `HEAD -> bleeding-edge-v2, origin/bleeding-edge-v2`. Then reflash **every** MCU (Spider USB + EBB36 CAN) so firmware matches the host.

Example (2026-08-29): `e0a57a0b Fixed config checks for ringing test (#755)` → host version `v2026.07.00-48-ge0a57a0b`.

## Updating Kalico (Moonraker notes)

Normal UI updates: **UPDATE** in Mainsail/Fluidd. If that leaves the repo behind or INVALID, use the SSH block above, then reflash MCUs.

### Warnings that are expected and harmless — ignore them

- `Unofficial remote url: https://github.com/KalicoCrew/kalico`
- `Repo not on official remote/branch, expected: origin/master, detected: origin/bleeding-edge-v2`

Moonraker hardcodes official Klipper (Klipper3d/klipper, branch `master`) for its built-in klipper entry, and this is **not configurable**. Do NOT add a `[update_manager klipper]` section with `type`/`path`/`origin`/`primary_branch` — Moonraker ignores those options ("Unparsed config option" warnings; only `channel`, `pinned_commit`, `refresh_interval`, `report_anomalies` are valid there).

### If klipper entry shows INVALID ("Repo has diverged from remote")

The UI **Recover** buttons (Soft/Hard) do **NOT** work for the klipper entry on Moonraker v0.11.0 — both assume branch `master`. Fix over SSH (this also performs the update):

```bash
cd ~/klipper
git fetch origin
git reset --hard origin/bleeding-edge-v2
```

The motors-sync symlink survives this.

### Warning "Repo has untracked source files: klippy/extras/motors_sync.py"

That is the **motors-sync** plugin (https://github.com/MRX8024/motors-sync), symlinked from `~/motors-sync` into `~/klipper/klippy/extras/`. Keep it invisible to git:

```bash
grep -qxF "klippy/extras/motors_sync.py" ~/klipper/.git/info/exclude || echo "klippy/extras/motors_sync.py" >> ~/klipper/.git/info/exclude
```

If `~/klipper` ever gets deleted/re-cloned, re-link with `bash ~/motors-sync/install.sh`.

## Updating the mainboard (Fysetc Spider) — USB + Katapult, no button if serial is up

The board **does** have Katapult (32 KiB offset). You do **not** need DFU or to reach the RESET button under the printer when Klipper USB serial is present.

```bash
# FIRST: git fetch / reset --hard origin/bleeding-edge-v2  (see "Always first" above)
sudo service klipper stop
cd ~/klipper
make menuconfig          # MAINBOARD settings above
make clean && make

# Jump Spider into Katapult over USB (no RESET press)
python3 ~/katapult/scripts/flashtool.py -r -d /dev/serial/by-id/usb-Klipper_stm32f446xx_3D000A000850315239323320-if00

ls /dev/serial/by-id/    # must show usb-katapult_stm32f446xx_...  (Beacon may still be listed)

python3 ~/katapult/scripts/flashtool.py -f ~/klipper/out/klipper.bin -d /dev/serial/by-id/usb-katapult_stm32f446xx_3D000A000850315239323320-if00
# if by-id is not there yet, flashtool may print a tty (e.g. /dev/ttyACM1) — use that -d path

ls /dev/serial/by-id/    # usb-Klipper_stm32f446xx_3D000A000850315239323320-if00 is back
```

Do **not** start Klipper yet if the toolhead still needs a matching Kalico binary.

Fallback if USB jump fails: double-press RESET on the Spider, or DFU (BOOT jumper + RESET, `lsusb` shows `0483:df11`, `make flash FLASH_DEVICE=0483:df11`). DFU is the hard path; Katapult USB is the normal one.

`"Flash success"` / `"Bootloader Request Complete"` on the `-r` command is **not** a firmware flash. Continue with `-f`.

## Updating the toolhead (EBB36) — green guide, over CAN, no USB

```bash
# FIRST: git fetch / reset --hard origin/bleeding-edge-v2  (skip if just done for the mainboard)
cd ~/klipper
make menuconfig          # TOOLHEAD settings above (this overwrites the mainboard .config)
make clean && make
sudo service klipper stop   # skip if already stopped from the mainboard flash

python3 ~/katapult/scripts/flashtool.py -i can0 -f ~/klipper/out/klipper.bin -u eaf7caa0c197
```

Confirm in the output:

- `Detected Klipper binary ... MCU: stm32g0b1xx`
- `MCU type: stm32g0b1xx` (Katapult)
- `Application Start: 0x8002000`
- `Programming Complete`

If those MCU lines differ, **stop** — wrong `klipper.bin` (this is how the F446 image was refused on 2026-08-29).

Optional verify:

```bash
python3 ~/katapult/scripts/flashtool.py -i can0 -q    # Application: Klipper, UUID eaf7caa0c197
sudo service klipper start
```

Fallback: double-press toolhead RESET, then `-q` until `Application: Katapult`, then flash with `-f` / `-u` as above.

### Updating Katapult on the toolhead — all over CAN, no USB

Toolhead Katapult never appears as `usb-katapult_...`. Per https://canbus.esoterical.online/katapult_updating.html:

```bash
cd ~/katapult && make menuconfig   # EBB36: G0B1, CAN PB0/PB1, 8KiB, enable "Build Katapult deployment application"
make clean && make
python3 ~/katapult/scripts/flashtool.py -i can0 -r -u eaf7caa0c197   # "Flash success" = bootloader request only
python3 ~/katapult/scripts/flashtool.py -q                           # must show "Application: Katapult"
python3 ~/katapult/scripts/flashtool.py -i can0 -u eaf7caa0c197 -f ~/katapult/out/deployer.bin
```

## After a Kalico update

- Watch for deprecated config options: https://docs.kalico.gg/Config_Changes.html
- MCU firmware version/config mismatch → reflash that MCU (green = toolhead over CAN, yellow = mainboard over USB)
- Mainsail System Loads should show **one** CAN interface (`can0`), and:

| MCU in Mainsail | Chip | Same Kalico version as Host |
|---|---|---|
| `mcu` | stm32f446xx | yes |
| `mcu can0` | stm32g0b1xx | yes |
| `mcu beacon` | beacon | Beacon firmware, not Kalico |

## Recovery: accidental USB-CAN-bridge on the Spider

Symptoms: `can0` + `can1` in Mainsail; `lsusb` shows two `1d50:606f` devices; `/dev/serial/by-id/` has Beacon but **no** `usb-Klipper_stm32f446xx_...`.

Identify:

```text
can0  product: candleLight USB to CAN adapter   manuf: bytewerk   ← keep this
can1  product: stm32f446xx                      manuf: Klipper    ← the Spider, wrongly in bridge mode
```

The Spider MCU UUID on **`can1`** (only while in bridge mode) is **`9ceb3e2c24ba`**. The toolhead UUID `eaf7caa0c197` is on **`can0`** — do **not** send `-r` to the toolhead UUID thinking it is the mainboard.

```bash
sudo ip link set can1 up type can bitrate 1000000
python3 ~/katapult/scripts/flashtool.py -i can1 -q          # 9ceb3e2c24ba, Application: Klipper
python3 ~/katapult/scripts/flashtool.py -i can1 -r -u 9ceb3e2c24ba
# "Katapult detected at serial port /dev/ttyACM…"
python3 ~/katapult/scripts/flashtool.py -f ~/klipper/out/klipper.bin -d /dev/ttyACM1
# binary MUST be the USB F446 image (32KiB), not bridge, not G0B1
```

Leave the candleLight plugged in the whole time.

## Last successful full MCU flash

- Date: 2026-08-29
- Kalico: `v2026.07.00-48-ge0a57a0b` on host, Spider, and EBB36
- Mainboard: USB F446 / 32 KiB Katapult / flashed via Katapult serial after `can1 -r` recovery
- Toolhead: G0B1 CAN PB0/PB1 / 8 KiB / `flashtool.py -i can0 -f … -u eaf7caa0c197`
- SHA toolhead: `D1ADB82A7FDF2DFF91405C6C894F0E7F481E2AD5`
- SHA mainboard: `8F9705B3809FB3FC49EFF117ED020E8E8BFF8004`
