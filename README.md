# TeslaCam Viewer

A fast single-file viewer for reviewing and clearing Tesla dashcam footage (`SavedClips` and `SentryClips`). No install, no server, no cloud: open `TeslaCam-Viewer.html` in Chrome or Edge, pick the `TeslaCam` folder, done. Your videos never leave the drive.

## Why?

For every event the car writes an `event.json` that says **why** it was recorded (horn, voice command, dashcam button, sentry object detection), **when**, and **which camera**. The viewer reads it and jumps straight to the relevant moment, so you can quickly decide whether to keep a clip, and delete it with all its cameras and one-minute segments.

## Features

- List of all events with thumbnail, reason, place, length and size
- Starts 10 seconds before the event, event time marked on the timeline
- All cameras in sync, the triggering camera highlighted (⚡)
- Click to open a single camera, hotkeys to switch
- All one-minute segments of an event play as one continuous video
- Delete a whole event with all its files (with confirmation), then jump to the next one
- "Keep" marker, Saved/Sentry filters
- German and English, switchable

## Usage

1. Download `TeslaCam-Viewer.html` and open it in **Chrome or Edge** (Safari and Firefox lack the required folder API).
2. Click "Choose TeslaCam folder" and select the `TeslaCam` folder (or the whole drive). Allow read and write access.
3. Review, sort, delete.

## Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Pause / play |
| ← / → | Back / forward 5 s |
| J / L | Back / forward 30 s |
| , / . | Frame step back / forward |
| 1 – 6 | Select camera |
| Q | All cameras / single view |
| E | Jump to event |
| 9 / 0 | Slower / faster |
| ↓ / ↑ | Next / previous event |
| K | Mark as "keep" |
| ⌫ or Del | Delete event (asks first, Enter confirms) |

## ⚠️ Deletion is permanent

Deleting removes the whole event folder from the drive **irreversibly**. There is no trash. Back up anything you still need first. Use at your own risk (see license).

## Notes

- The mapping of the camera number in `event.json` to a camera (0 and 1 front, 5 left, 6 right) was derived by comparing thumbnails and tested on one vehicle only. Number 5 rests on very few cases. For unknown numbers the viewer opens the front camera and shows a warning.
- The video may stutter briefly at the boundary between two minutes while the next segment loads.
- Not affiliated with Tesla; "Tesla" is a trademark of Tesla, Inc.

## License

MIT, see [LICENSE](LICENSE). Free, no warranty, no liability.
