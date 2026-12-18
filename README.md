# Photo coach

A single-page photography coach for three phones: **Galaxy S24**, **iPhone 12** and **iPhone 16**.

## What it does

- **Shoot**: pick a scene (people, food, landscapes, sunsets, night, indoor lights, kids and pets, close-ups, buildings). It shows which of the three phones suits it best, which zoom to use, where to stand, and what to avoid.
- **Check**: take or choose a photo. The page reads the camera settings stored in the file (shutter, ISO, lens, digital zoom, flash) and measures it: blown highlights and crushed shadows, the sharpest area, and whether straight lines are tilted. Then:
  - get a critique from Claude: the one change that matters most, reshoot steps for your phone, skill scores, a suggested crop and an edit;
  - preview that edit with sliders (brightness, contrast, highlights, shadows, warmth, vibrance, straighten, crop) and save a full-size copy;
  - add 2–4 photos of the same scene and let Claude pick the best one, with reasons.
- **Practice**: 16 ten-minute drills. Each can be checked against its goal, and passing ticks it off. Scores per skill and a progress chart show what to work on next.
- **Light**: golden-hour and blue-hour times for any day, for a chosen city or coordinates.
- **Phones**: lens map, which phone to use for each scene, and a one-time setup checklist per phone.

## Running it

It is one HTML file with no build step:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Claude critiques, comparing photos and syncing practice between devices need the Claude artifact runtime (`window.claude`), so they work when the page is opened as a Claude artifact. Opened anywhere else, everything else still works. Practice progress is kept in the browser, and the critique button becomes "Copy the question", which you can paste into a Claude chat with your photo.

## Deploying to Netlify

Connect this repository in Netlify (Add new project → Import an existing project → GitHub). `netlify.toml` sets the publish directory to the repository root with no build command, so the defaults are already right. Every push to `main` redeploys the site.

## Privacy

Photos are analysed in the browser. A critique sends a resized copy, re-encoded without location data. Saved edits are re-encoded too, so they carry no location data. The practice log stores the advice and scores, plus a small thumbnail only if you turn that on.
