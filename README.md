# Zinc Tablet Alert — v2

A one-page web app that reminds you to take a zinc acetate tablet a set time (default 2 hours) after breakfast, lunch and dinner.

## Features

- Enter each meal time with a time picker or the **Ate now** button
- **−10 min / +10 min** nudges and **Clear** for each meal
- Dose time shown for each meal, plus a live countdown to the next tablet
- Full-screen alert with beeps and vibration when a dose is due
- **I've taken it** (logs the dose) or **Snooze 10 min**
- Turn reminders off for any meal
- Adjustable gap (15–360 minutes) under Settings
- Today's log of tablets taken
- Data saved in the browser (localStorage) on this device only
- Light and dark mode; can be added to the home screen

## What's new in v2

- Fixed: the time picker and the minutes box reset every second, so times couldn't be changed
- Added −10 / +10 minute buttons and a Clear button for each meal
- Added a web app manifest and icon so it can be installed to the home screen

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript in one file) |
| `manifest.webmanifest` | Name, colours and icon for "Add to Home screen" |
| `icon.svg` | App icon |
| `README.md` | This file |

## Host it free on GitHub Pages

1. Create a new repository on GitHub, e.g. `zinc-tablet-alert`.
2. Upload all four files to the root of the repository (**Add file → Upload files**), then commit.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. After a minute your app is live at `https://<your-username>.github.io/zinc-tablet-alert/`.
5. On your phone, open that link and choose **Add to Home screen**.

## Using it

1. Open the app and tap **Test alert** once. This turns sound on and asks for notification permission.
2. After each meal, tap **Ate now** (or set the time you ate).
3. Keep the app open with the screen on. When the tablet is due, it rings; tap **I've taken it**.

## Limitations

- The alert rings only while the page is open. Browsers can't ring a closed web page, so for guaranteed reminders also use your phone's alarm or reminders.
- Data stays on the device and browser you use; it doesn't sync between devices.

## Disclaimer

This is a reminder tool, not medical advice. Follow your doctor's or pharmacist's directions for zinc acetate and any other medicines.
