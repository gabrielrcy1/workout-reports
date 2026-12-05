# workout-reports

Data files for Gabriel's iPhone home-screen widgets (built with the Scriptable app).
Each widget downloads one small JSON file from this repo. Nothing here runs on its own.

## What is in here

| File | Used by | What it holds |
|---|---|---|
| `latest.json` | Workout Report widget | The most recent post-workout report (lifts, volume, sleep, cardio, next session targets) |
| `heavy-rotation/latest.json` | Heavy Rotation widget | All published Heavy Rotation album reviews: artist, album, headline, score, stamp tier, cover image, review link |

## Heavy Rotation

- Reviews are listed newest first.
- Stamp tiers follow the magazine: 80-89 Certified, 90-99 Top Shelf, 100 Holy Grail.
- Cover images and review links point to the Heavy Rotation site.
- The widget has three layouts, picked with the widget Parameter in iOS: `latest` (default), `scores`, `covers`.

## Notes

- This repo is public. Only put information here that is already public.
- The B3 market report lives in a separate private repo (`b3-report`).
