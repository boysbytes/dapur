# Dapur

A recipe app for the Thermomix TM6: guided steps with timers, a shopping list, and favourites. It installs as an app and works offline.

**Open it:** https://boysbytes.github.io/dapur/

To install it, use "Install app" in Chrome or Edge, or Share > "Add to Home Screen" in Safari on iPhone.

## Files

| File | Contents |
| --- | --- |
| `recipes.json` | The built-in recipes |
| `index.html` | The app: layout, styles, and code |
| `sw.js` | Offline support |
| `manifest.webmanifest`, `icons/` | Install name and icons |

## Add or fix a recipe

Edit `recipes.json` and push. Everyone gets the change the next time they open the app online. Keep each `id` unique and do not change it later, because favourites refer to it.

Each step has these fields:

- `t`: the instruction.
- `time`: seconds, or `null`.
- `temp`: degrees Celsius, `"Varoma"`, or `null`.
- `speed`: a number, a range such as `"5-9"`, `"spoon"`, `"dough"`, `"turbo"`, or `null`.
- `rev`: `true` for reverse blade direction.

Recipes added inside the app stay in that browser only.

## Run it locally

The app loads `recipes.json` over HTTP, so opening `index.html` directly does not work. Run `python -m http.server` in this folder, then open http://localhost:8000.

## Recipe sources

Recipes with a `source` take their quantities and machine settings from the linked page, with the method reworded. This is an unofficial project, not affiliated with or endorsed by Vorwerk. Thermomix is a trademark of Vorwerk.
