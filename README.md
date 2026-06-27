# FocusFlow

A minimal focus timer and task tracker that runs entirely in the browser. No accounts, no servers — everything stays on your device.

## Features

- **Countdown timer** — configurable duration (default 25 min), with pause and reset
- **Task list** — add tasks, select one as your current focus, mark done, delete, or clear completed
- **Time logging** — tracks minutes logged per task after each timer session
- **Alarm** — audio beeps and vibration when the timer finishes
- **PWA** — works offline and can be installed to your home screen on Android and iOS

## Usage

Open `index.html` in any modern browser, or serve the directory with any static file server:

```bash
npx serve .
# or
python3 -m http.server
```

Add a task, select it, set your duration, and hit **Start**. When the timer finishes, dismiss the alarm and move to your next task.

## Installing as an app

- **Android (Chrome):** tap the install banner or use "Add to Home Screen" from the browser menu
- **iOS (Safari):** tap Share → "Add to Home Screen"

## Stack

Single HTML file + service worker. No build step, no dependencies, no frameworks. Data is stored in `localStorage`.

## License

MIT
