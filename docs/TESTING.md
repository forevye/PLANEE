# Testing — 1.4.0

## Automated browser checks performed
- Chromium desktop viewport: 1536×864.
- Chromium mobile viewport: 390×844 with touch input enabled.
- Menu, hangar, flight, pause, and settings flows opened without browser exceptions.
- All six aircraft were selected individually; aircraft name and performance bars updated for each.
- Flight starts at 100% hull condition.
- Desktop hides touch controls; mobile shows touch controls while flying.
- Pause panel opens correctly.
- Sky Beacon collection was exercised in a controlled browser test: beacon counter increased to `01` and score increased by 180.
- JavaScript syntax checked with Node.js.

## Run manually
Open `index.html` in a modern browser. No local server or build step is required.
