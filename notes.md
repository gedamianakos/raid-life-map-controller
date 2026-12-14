First public build of the Raid Life Map Controller app, for the Raid Life handlebar remote (a 2-way lever and three buttons on an ESP32-C6, talking to the phone over Bluetooth LE).

## What it does

**Maps (Google Maps, DMD2 navigation)**
- Hold the lever to pan the map, as one smooth continuous drag
- BTN0 re-centers the map
- BTN1 zooms in and BTN2 zooms out

**Roadbooks**
- **DMD2 roadbook:** the lever scrolls the page. BTN1 and BTN2 tap TOTAL + and TOTAL –. BTN0 opens Trip meters, then resets the Partial meter, with a confirmation.
- **Rally Roadbooks:** the lever steps the page. BTN1 and BTN2 tap ODO+ and ODO-. BTN0 presses "OK, I understand", or toggles AUTO SCROLLING.
- Odometer and total taps repeat while you hold the button, and speed up the longer you hold it.
- DMD2 switches between its navigation and roadbook views automatically.

**Link safety**
- The controller sends a heartbeat five times a second. If it goes silent, all controls are released within half a second.
- A notification tells you when the controller disconnects.

**App**
- Setup screen with status rows for Bluetooth permission, pairing and the Accessibility service. Tap a red row to fix it.
- Profiles list for the supported apps, with tap-to-open
- **Full** build: Material design, a launch animation and a turn-off button. **Lite** build: a plain setup screen. They install side by side.

## Install

1. Download **Full** (recommended) or **Lite** below, and allow *Install unknown apps* for your browser.
2. Open the app and allow the Bluetooth and notification permissions.
3. Pair the phone with **Raid Life Remote Control** in Bluetooth settings.
4. Turn on the app's **Accessibility service**.

Requires Android 12 or newer.

## Good to know

- Updating the app switches the Accessibility service off. Turn it on again after each update.
- In the maps, holding BTN1 or BTN2 zooms one step per press. There is no repeat for zoom yet.
- DMD2 and Rally Roadbooks depend on what is on screen, so a change in those apps can affect the controls.
- OffRaid has no profile yet. Apps without a profile use the default map drag.
- These are debug-signed builds for sideloading, not Play Store releases.
