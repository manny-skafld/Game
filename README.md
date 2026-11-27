# Iron Rescue

A browser-playable 16-bit arcade run-and-gun tribute built with Phaser 3.

## Play locally

Serve this repository over HTTP rather than opening `index.html` directly:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173/` in a browser. The Phaser runtime and all sprite artwork are stored locally under `assets/`.

## GitHub Pages

Enable **Settings → Pages → Deploy from branch → main → / (root)**. The resulting HTTPS URL can be opened in Safari and added to the iPhone Home Screen.

## Controls

- Arrow keys / WASD: move and aim
- Space / Z: jump or board the tank
- J / X: fire
- K / C: bomb or tank cannon
- Portrait iPhone mode includes touch controls below the game viewport.
