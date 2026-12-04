# GO 1 Posture Companion
**[Try it in Chrome on Android →](https://blog.endemics.info/go1-posture-companion/)**

A free, open-source web app for the **original Upright GO** posture trainer (the first model, often called the GO 1).

The official app for the GO 1 has been discontinued, and the current UPRIGHT app only supports the GO 2 and GO S. If your GO 1 never shows up in the app, this project is for you. It runs in Chrome on Android, talks to the device directly over Bluetooth, and needs no account, server or install.

> **Not affiliated with Upright Technologies or DarioHealth.** "Upright" and "Upright GO" are trademarks of their owners and are used here only to say which device this works with.

## What it does

- **Live posture:** a tilt gauge showing how far you're leaning forward, your calibrated baseline and the zone where it vibrates
- **Status:** posture state, whether the device is worn, calibration, mode and battery
- **Calibrate** to your current posture, or use **guided recalibration** to return to a saved baseline after the device has been switched off
- **Training or tracking mode:** vibrate when you slouch, or sense only
- **Device settings,** saved on the GO itself so they keep working with no phone connected:
  - Trainer presets: Stationary, Standard and Active
  - Motion range (1 to 6) and vibration delay (0 to 30 seconds)
  - Vibration pattern: Short, Medium, Long, Knock Knock or Rampup
  - Vibration strength: Strong, Medium or Gentle
  - Resting breaks on or off
- **Stored history download** (read-only, never erased), with a best-effort summary
- **Turn off the GO** and **clear calibration**, each with a confirmation step
- **Session stats:** time upright while worn and slouch alerts

## Getting started

1. **Host `index.html` over HTTPS.** Chrome only allows Bluetooth on secure pages. GitHub Pages works: in this repo's settings, open **Pages** and deploy from the main branch. Any static host is fine too.
2. **Forget the GO in Android's Bluetooth settings** if you ever paired it there. The GO stops advertising while anything is connected to it.
3. **Turn on Location** on the phone. Older Android versions need it for Bluetooth scanning.
4. **Open the page in Chrome on Android**, tap **Connect** and pick "UprightGO". Allow "Nearby devices" if asked.
5. Optional: use Chrome's menu and **Add to Home screen** so it opens like an app.

Once calibrated, the GO trains you on its own. You only need the page to set it up or to watch. Calibration is lost when the device is switched off, which is what guided recalibration is for.

**Browser support:** Chrome or Edge on Android, ChromeOS, Windows, macOS and Linux (desktop Bluetooth support varies). Not iOS Safari or Firefox, which don't support Web Bluetooth.

## Safety

This page only sends the exact values the original app sent. Every write is checked against a fixed list before it goes out:

- The **firmware-update service is never requested** from the browser, so the page can't reach it at all.
- The power control accepts only **turn off**, never the value that starts a firmware update.
- The history service accepts only **start download**, never **erase**.

Even so, this is unofficial software for a discontinued device. **Use it at your own risk.** See [REFERENCE.md](REFERENCE.md) for what is known, what isn't, and what you should never write to the device.

## Device reference

[REFERENCE.md](REFERENCE.md) documents the GO 1's Bluetooth interface: services, characteristics, byte formats and value ranges, plus what the original app offered. It's written so anyone can build their own app for the device without relying on the original app's code.

## Credits

- The live-data protocol (tilt, posture, battery, LEDs, motor, calibration) was first documented by the **[upright-go-1-reverse-engineering](https://github.com/niltonheck/upright-go-1-reverse-engineering)** project (MIT License). Many thanks.
- The settings, power and history details were worked out by studying how the discontinued official app communicated with the device, for interoperability. No code, text or images from that app are included here.

## Licence

- **Code** (`index.html`): [MIT](LICENSE)
- **Documentation** (`README.md`, `REFERENCE.md`): [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

The page loads the Archivo font from Google Fonts, which is under the SIL Open Font License.
