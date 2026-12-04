# Upright GO 1: feature and protocol reference

This document describes the Bluetooth interface of the original Upright GO (GO 1) and the features its discontinued official app offered. It records facts about the device (UUIDs, byte layouts, value ranges) and describes behaviour in our own words, so that anyone can build an app that works with the device.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Not affiliated with Upright Technologies or DarioHealth.

> **Write carefully.** The GO 1 accepts writes without integrity checks, and at least one unit has been reported bricked during exploration. Read before you write, use only the values below, and see [what never to write](#power-control-and-what-never-to-write).

## Summary

- The device advertises as **`UprightGO`**. The GO 2 advertises as `UprightGO2`; current apps only support that model.
- Beyond live posture data, the original app controlled **five device settings**: motion range, vibration delay, vibration pattern, vibration strength and resting breaks. These are stored on the device and keep working without a phone.
- It could also **turn the device off** and **download posture history** the device stored while disconnected.
- Everything else (training plan, daily goals, stats, reminders, account) ran on the phone.
- Characteristic UUIDs use the base `0000XXXX-0000-1000-8000-00805f9b34fb`; this document gives the short `XXXX` form.

## Sources

Facts here come from three places:

- **Community notes:** the [upright-go-1-reverse-engineering](https://github.com/niltonheck/upright-go-1-reverse-engineering) project and its [PROTOCOL.md](https://github.com/niltonheck/upright-go-1-reverse-engineering/blob/main/PROTOCOL.md) (MIT License), which document the live data, outputs and calibration.
- **Interoperability analysis** of the discontinued official Android app (UPRIGHT GO 1.7.2, package `com.uprightpose.upright_go`), used to identify the settings, power and history interfaces. No code, text or images from it are reproduced.
- **Device observation** where noted.

## Features of the original app

| Feature | Where it lives | What it does | In GO 1 Posture Companion |
| --- | --- | --- | --- |
| Calibrate (set posture) | Device | Records your current tilt as upright | Yes, plus guided recalibration |
| Clear calibration | Device | Erases the calibration so the GO stops vibrating | Yes |
| Training / tracking mode | Device | Vibration on, or sense only | Yes |
| Trainers: Stationary, Standard, Active | Device | Presets of motion range + delay: 3 / 2 s, 4 / 4 s, 6 / 8 s | Yes |
| Motion range (sensitivity) | Device | How far you can lean before it counts as a slouch, range 1–6 | Yes |
| Vibration delay | Device | Seconds slouched before it vibrates, 0–30 s | Yes |
| Vibration pattern | Device | Short, Medium, Long, Knock Knock, Rampup, with a preview buzz | Yes |
| Vibration strength | Device | Strong, Medium, Gentle | Yes |
| Resting breaks | Device | After 20 min of training, a long vibration and an automatic switch to tracking | Yes |
| Turn off the GO | Device | Puts the device to sleep | Yes |
| Airplane mode | Device | Stops the device's radio | No |
| Stored history sync | Device memory → phone | Downloads posture data recorded while disconnected, then erases it | Download only, never erases |
| Firmware update | Device | Flashes new firmware over Bluetooth | No, deliberately |
| Live posture, tilt, worn state, battery, charging | Device → phone | Live readouts | Yes |
| Training plan with daily goals and sessions | Phone | Goals that grow over time; a goal counts only in training mode | No |
| Stats and timeline | Phone | Upright-time history built from synced data | Session stats only |
| Reminders and alerts | Phone | Training reminders, low battery, charge overnight, long slouch | No |
| Account and support chat | Phone + Upright servers | Login, cloud sync, in-app support | Not needed |

## Services

| Service | Purpose |
| --- | --- |
| `180a` | Standard Device Information: model, firmware (e.g. `B 1.1.4`), hardware, manufacturer |
| `aaa0` | Power: battery, charging, power control, vibration style |
| `aab0` | Calibration |
| `aac0` | Posture and training: live posture, mode and settings |
| `aad0` | Sensors and outputs: accelerometer, battery voltage, motor, LEDs |
| `aae0` | Stored history |
| `f000ffc0-0451-4000-b000-000000000000` | TI firmware update (OAD). **Never use** |

## Live data

These come from the community notes. All are readable, and most also notify.

| Characteristic | Format | Meaning |
| --- | --- | --- |
| `aaca` | uint16 little-endian, tenths of a degree | Forward tilt, absolute (not relative to calibration) |
| `aac4` | 1 byte | Posture: `00` upright, `01` slouched (grace period), `02` slouched and vibrating |
| `aac3` | 1 byte | Worn: `01` worn, `00` not worn |
| `aac6` | 1 byte | Button: toggles on each press |
| `aac9` | 1 byte, every ~60 s | Bit 7 slouched now, bit 6 paused, low bits count slouch vibrations |
| `aad2` | uint16 little-endian, millivolts | Battery voltage, about 3500 (empty) to 4150 (full) |
| `aaa2` | 1 byte | Charger: `01` connected |
| `aad1` | 4 × int16 little-endian | Accelerometer x, y, z, then tilt |
| `aac5` | uint32 little-endian | Device tick counter |
| `aab2` | 1 byte | Calibration state: `00` not calibrated, `02` calibrated |
| `aab3` | 2 × uint16 **big-endian**, tenths of a degree | Calibrated baseline, then vibration threshold |

The official app also read `aaa1` as a one-byte battery level. The voltage on `aad2` is better understood.

## Device settings

These are the values the original app wrote. Read each characteristic back after writing.

| Setting | Service › characteristic | Bytes written | Values |
| --- | --- | --- | --- |
| Calibrate / clear | `aab0` › `aab1` | 1 byte | `01` calibrate to current posture, `02` clear calibration |
| Training / tracking | `aac0` › `aac7` | 1 byte | `00` training (vibrates), `01` tracking (silent). The writer gets no notification, so read it back |
| Motion range | `aac0` › `aac1` | 1 byte: sensitivity | sensitivity = 7 − range, where range is 1 (strict) to 6 (lenient). On firmware whose version string contains `04`, sensitivity = 10 − range |
| Delay | `aac0` › `aac2` | 4 bytes: delay × 10 as uint16 little-endian, repeat count, then the constant `1e` (30) | delay 0–30 s |
| Pattern + strength | `aaa0` › `aaa5` | 3 bytes: pattern code, strength, preview flag | see below |
| Resting breaks | `aac0` › `aac8` | 1 byte | `00` breaks **on**, `01` breaks **off** (inverted) |

**Pattern codes and repeat counts.** The original app paired each pattern with a fixed repeat count and re-sent the delay setting (`aac2`) with that count whenever the pattern changed:

| Pattern | Code | Repeat count |
| --- | --- | --- |
| Long | `00` | 6 |
| Medium | `01` | 10 |
| Short | `02` | 15 |
| Rampup | `03` | 3 |
| Knock Knock | `04` | 10 |

**Strength:** `00` Strong, `01` Medium, `02` Gentle. **Preview flag:** `01` plays the pattern once.

**Trainer presets** set motion range and delay together: Stationary 3 / 2 s, Standard 4 / 4 s, Active 6 / 8 s.

**Firmware B 0.4.2** takes a 2-byte delay instead: delay × 10, then `00`.

**Example.** Values reported by the community, `aac1` = `03`, `aac2` = `28 00 0a 1e`, `aaa5` = `04 00 00`, decode to range 4, delay 4 s, 10 repeats, Knock Knock at Strong: the Standard trainer with the Knock Knock pattern.

## Power control and what never to write

`aaa0` › `aaa4` is a control register shared by power commands and firmware updates. One wrong byte there starts a firmware update.

| Write to `aaa4` | Effect | Risk |
| --- | --- | --- |
| `07` | Turn off (sleep) | Safe. Calibration is lost, as with the button |
| `08` | Airplane mode: stops transmitting | You may need the button to bring it back |
| `01` | Prepares the device for a firmware update | **Never write** |
| anything else | Unknown | **Never write** |

Never write to:

- **The TI firmware-update service** `f000ffc0-…` (characteristics `f000ffc1-…` and `f000ffc2-…`). This is the firmware path. A web app that never lists this service among its Web Bluetooth `optionalServices` can't reach it.
- **`aae4` and `aae5`** in the history service. The official app never wrote them. Writing to them is a plausible cause of the bricked unit reported by the community.
- **`aac1`, `aac2`, `aac8`** with values outside the ranges above.
- **Any characteristic not documented here.**

## Stored history (`aae0`)

`aae0` is the device's **offline history store**. Earlier community notes suspected it was a firmware path. The device logs posture while no phone is connected. The official app downloaded that log, then erased it.

The official app's sequence:

1. Read the tick counter on `aac5` to anchor timestamps.
2. Subscribe to notifications on `aae3`.
3. Write `01` to `aae2` to start the download. The device sends 20-byte packets on `aae3`.
4. Write `02` to `aae2` to **erase** the stored history. `05` sets a "clean" marker.

To read without losing anything, do steps 2 and 3 only.

Packet contents, partly decoded:

- A marker byte starts each record: `7f` for unsynced data, `0f` for already-synced data.
- Then a 4-byte timestamp in device ticks.
- Then the 2-byte calibrated baseline angle in force at the time.
- Then per-interval bytes, whose low bits count slouch vibrations, as in `aac9`.
- `ff` marks the end of the data in a packet.

**Still unknown:** the exact tick unit (the official app's constant suggests 600 ticks per unit), the byte order of the timestamp, and how per-interval bytes map to minutes. Contributions with captured data are welcome.

## Firmware

- The latest GO 1 firmware is **B 1.2.5**. The official app refused to update devices on **B 0.5.3**.
- Firmware images are copyrighted by Upright and **are not included here**.
- Updating isn't needed for any feature in this document. A failed update over Bluetooth can leave the device unusable.

## Building your own app

- Work from this document and the community notes, not from the official app's code.
- Ship none of Upright's assets: firmware, images, animations, fonts, app text or training-plan wording.
- Don't use "Upright" or "Upright GO" as your app's name or branding. Saying "works with the Upright GO 1" is normal compatibility wording.
- The idea of a training plan with daily goals is free to use; design your own plan and wording.
