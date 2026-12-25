[![status-badge](https://woodpecker.phyberapex.de/api/badges/1/status.svg)](https://woodpecker.phyberapex.de/repos/1)

# Virtual Camera Overlay

A Vue.js-based overlay for displaying fitness tracking data from Home Assistant on your webcam during video meetings.

## Overview

This application connects to a Home Assistant instance via WebSockets and displays real-time fitness metrics (steps, speed, distance, heart rate) on top of your webcam feed. Open it in Chrome app mode and window-capture that window with OBS Studio's **virtual camera** to use it in video conferencing apps (Zoom, Teams, Meet, etc.) so you can work out on a treadmill or exercise bike during meetings while showing colleagues you're actively engaged.

## Features

- **Real-time Data**: Connects to Home Assistant via WebSockets for instant fitness metrics
- **Meeting-Appropriate**: Visible enough to show activity, subtle enough not to distract
- **Widget System**: Modular display of steps, speed, distance, heart rate with color-coded zones
- **Webcam Included**: The page shows your webcam (1920x1080 stage, cover-fitted) under the widgets, with a placeholder and automatic retry if the camera drops
- **Configurable**: Easily customize connection settings via environment variables

## Setup

### Prerequisites

- Node.js 18+ and pnpm
- Home Assistant instance with long-lived access token
- A webcam, Google Chrome and OBS Studio (to expose the Chrome window as a virtual camera)
- Video conferencing app (Zoom, Teams, Meet, etc.)

### Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/yourusername/fitness-tracker-overlay.git
   cd fitness-tracker-overlay
   ```

2. Install dependencies:

   ```bash
   pnpm install
   ```

3. Configure environment variables:
   - Copy the example environment file:
     ```bash
     cp .env.example .env
     ```
   - Edit `.env` and add your Home Assistant access token and other configuration:
     ```
     VITE_HA_TOKEN=your_long_lived_access_token_here
     VITE_HA_DEV_HOST=192.168.0.13
     VITE_HA_DEV_PORT=8123
     ```

4. Start the development server:

   ```bash
   pnpm dev
   ```

5. Build for production:
   ```bash
   pnpm build
   ```

### Using the overlay as your camera

The page owns the webcam: it requests the default camera on load (ideal 1920x1080 at 30 fps) and draws the widgets on top.

1. **Open it as a direct https URL.** Camera access needs a secure context, so load the overlay
   from its own `https://` address (or `http://localhost` in development). Embedding it in a Home
   Assistant iframe panel does not work.
2. **Launch Chrome in app mode** on the meeting machine so the page gets a chromeless window:

   ```bash
   # macOS
   open -na "Google Chrome" --args --app=https://your-overlay-host/
   # Linux
   google-chrome --app=https://your-overlay-host/
   ```

3. **Choose the camera once** in Chrome's settings (Settings → Privacy and security → Site settings
   → Camera): pick the default camera and allow it for the overlay's URL. The page always uses that
   default camera.
4. **Mirror or tune the picture** with the `camera` section of `public/overlay-config.json` (see
   [Customizing Entities and Widgets](#customizing-entities-and-widgets)).
5. **In OBS**, add a Window Capture of the Chrome window, start the virtual camera and select it in
   your meeting app.

While Be Right Back is on, the video is heavily blurred beneath the Be Right Back screen and
sharpens again when it is turned off.

If the camera is denied, missing or unplugged, a dark placeholder fills the stage while the widgets keep updating, and the page retries every few seconds. In development, press `u` for the DevPanel and switch the video source to a local sample clip at `public/dev-sample.mp4` (gitignored).

## Configuration

### Environment Variables

| Variable           | Description                            | Default      |
| ------------------ | -------------------------------------- | ------------ |
| `VITE_HA_TOKEN`    | Home Assistant long-lived access token | -            |
| `VITE_HA_DEV_HOST` | Host IP/domain for development         | 192.168.0.13 |
| `VITE_HA_DEV_PORT` | Dev server websocket port              | 8123         |

### Runtime token configuration

For production builds the overlay now reads `app-config.json` at runtime.
Create `public/app-config.json` (or copy `public/app-config.example.json`) with:

```json
{
  "haToken": "your_long_lived_access_token_here"
}
```

When deploying via Woodpecker the pipeline writes this file automatically using the `HA_TOKEN` secret.
If the file is missing, the overlay falls back to the compile-time `VITE_HA_TOKEN` env variable (useful for local dev).

### Development Mode

When in development mode (`pnpm dev`), a **Development Panel** appears (press `u` to toggle). It allows you to:

- Mock step and heart rate data without a real Home Assistant connection
- Manually control connection state
- Toggle special overlays (Be Right Back, Heart Rate visualization, Compact steps mode)
- Monitor current metric values

This makes it easy to test and develop the overlay without needing a running treadmill or Home Assistant instance.

### Customizing Entities and Widgets

Which Home Assistant entities feed the overlay, and which widgets appear where, is declared in
`public/overlay-config.json` — a committed file deployed alongside the build (fetched relative to
the current page, so it keeps working under Home Assistant's `/local/`). No entity ID or widget
layout is hard-coded in `src/`.

```json
{
  "maxHeartRate": 185,
  "heartRate": {
    "anchor": "top-left",
    "offset": { "x": 20, "y": 20 }
  },
  "entities": {
    "steps": "sensor.ksmb_v1_7aed_current_step_count",
    "distance": "sensor.ksmb_v1_7aed_current_distance",
    "speed": "number.ksmb_v1_7aed_speed_level",
    "heartRate": "sensor.galaxy_watch5_rrry_heart_rate",
    "brbToggle": "input_boolean.janis_vco_brb",
    "heartToggle": "input_boolean.janis_vco_heart",
    "compactToggle": "input_boolean.janis_vco_compact"
  },
  "widgets": [
    {
      "id": "steps-display",
      "type": "steps",
      "anchor": "bottom-right",
      "offset": { "x": 30, "y": 30 },
      "size": { "width": 240, "height": 190 }
    }
  ]
}
```

- `entities` maps every Home Assistant entity the overlay reads to its entity ID. Point the
  overlay at a different treadmill or watch by editing these values.
- `widgets` is a list of widgets to render. Each entry has an `id`, a `type` (`steps`,
  `temperature`, or `sensor`), an `anchor` (`top-left`, `top-right`, `bottom-left`, or
  `bottom-right`), an `offset` from that corner, a `size`, and type-specific `props` (`entityId`,
  `unit`, `displayName` — not needed for `steps`, which reads from the entities above). Add a
  `temperature` or `sensor` entry to light up those widgets; no code change is required. A `steps`
  entry may also set `compactSize` (`{width, height}`), used instead of the built-in 600×72
  default while compact mode is on; omit it to keep that default.
  Widget `id`s must be unique, `size`/`compactSize` need a positive `width` and `height`, and
  `temperature`/`sensor` widgets need a non-empty `props.entityId`. Violating any of these fails
  validation: a single console error names the first failing field (e.g. `widgets[0].size.height: expected a positive finite number`) and the overlay renders nothing.
- `maxHeartRate` configures the heart-rate zone thresholds (see `DESIGN.md`). It must be a positive
  finite number; if absent it silently uses 185; if present but invalid (including 0 or negative), a warning is
  logged and it falls back to 185.
- `heartRate` controls where the BPM display and its pulse-wave animation render — an `anchor` and
  `offset`, same shape as a widget's. They always move together, anchored to the same corner. The
  full-screen pulsing screen border is unaffected and always stays inset to the viewport. If
  `heartRate` is missing, `HeartRate` silently uses `top-left`, `{x: 20, y: 20}`; if it is present
  but fails validation, it uses the same default and one warning is logged to the console — unlike
  `entities`/`widgets`, an invalid `heartRate` doesn't take down the rest of the overlay.
- `beRightBack` customises the Be Right Back screen's content: `title`, `subtitle` (non-empty
  strings) and `particles` (an array of image paths, resolved relative to the page like `rain/`).
  The 15 particles cycle through the list; an empty list shows none. Each field is optional:
  absent silently keeps the built-in copy and images, an invalid one logs one warning and uses its
  default. Position, the opaque full-screen background and the privacy role are not configurable.
- `camera` is optional: `mirror` (boolean, default `false`) flips the webcam horizontally. Absent
  keeps the default; an invalid value logs one warning and uses the default.
  `camera.framing` tunes auto-framing, where an in-browser face landmarker (MediaPipe, bundled with
  the app, no CDN) keeps your face around the upper third of the picture. All fields are optional:
  `maxZoom` (at least 1, default `1.5`), `deadZone` (0 up to 1, share of the stage a change must
  exceed before the picture moves, default `0.05`), `easeMs` (positive, default `500`) and
  `targetY` (0 to 1, default `1/3`). When the face is lost the framing holds for one second, then
  eases back to the full frame. Invalid fields log one warning and use their default.

If the file is missing, isn't valid JSON, or is missing/mistypes a required `entities` or
`widgets` field (including a malformed `compactSize`), the overlay renders nothing and logs one
error to the console rather than running with partial or stale configuration. See
`docs/adr/0001-overlay-config-file.md` and `docs/adr/0002-heart-rate-position-and-steps-compact-size.md`
for the full rationale.

### Home Assistant Toggles

These `input_boolean` helpers can be flipped live from Home Assistant to control the overlay without a redeploy:

| Entity                            | Effect                                                     |
| --------------------------------- | ---------------------------------------------------------- |
| `input_boolean.janis_vco_brb`     | Shows the "Be Right Back" overlay                          |
| `input_boolean.janis_vco_heart`   | Enables the heart-rate pulse visualization                 |
| `input_boolean.janis_vco_compact` | Collapses the steps widget into a compact, header-less row |

If a helper doesn't exist in Home Assistant, its toggle simply has no effect; the overlay behaves as if it were off.

## Troubleshooting

- **Connection Issues**: Check that your Home Assistant instance is accessible and that your token is valid.
- **No Data Showing**: Verify that the entity IDs in `public/overlay-config.json` match your Home Assistant entity IDs.
- **No Video**: Allow camera access for the page in the browser; the overlay retries every few seconds.

## Author

Made by [Janis Walliser (PhyberApex)](https://phyberapex.de).

## License

MIT License - See LICENSE file for details.

## Credits

- Built with [Vue.js](https://vuejs.org/) and [Vite](https://vitejs.dev/)
- Styling with [Tailwind CSS](https://tailwindcss.com/)
