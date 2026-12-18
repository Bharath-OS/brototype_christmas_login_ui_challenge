# Brototype Christmas Student Portal — Login UI

Single-page Christmas-themed login for the Brocamp / Brototype Student Portal.

## Stack

- HTML + CSS only (no JavaScript)
- Optimized festive SVG artwork (`assets/festive-scene.svg`)
- Native form validation + CSS `:has()` / `:valid` / `:user-invalid` states

## Features

- Desktop: festive panel left, login form right, soft S-curve divider
- Mobile: stacked festive header + form
- Phone (`+91`, exactly 10 digits) and password (min 8 characters)
- Two light strings that light when each field becomes valid
- CSS snowfall that pauses while an input is focused
- Error copy: **Santa can't find that number** (shown after invalid interaction)

## Run locally

Open `index.html` in Chrome, or from this folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Viewports

Designed and checked for **1440px** desktop and **375px** mobile.
