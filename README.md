# Shadow Generator (Three.js)

Browser-based Shadow Generator using Three.js with depth-map displacement and high-resolution orthographic export.

## Features

- Real-time scene built with `three.js`
- Displacement-based depth warp (using a depth map) for realistic shadows
- Interactive controls via `lil-gui` and `OrbitControls`
- High-resolution orthographic export (downloadable JPEG)
- Lightweight; no build step required

## Tech Stack

- three.js (r0.160)
- lil-gui for controls
- Native ES Modules + importmap (runs in modern browsers)

## Quick start (local)

Prerequisites: Node.js (optional, for `npm start`). You can also serve the folder with any static server.

1. Install dev deps (optional):

```bash
npm install
```

2. Start a local server:

```bash
npm start
# or (without installing) use npx
npx http-server -c-1 -p 8080
```

3. Open the app:

http://localhost:8080

## Usage notes

- Place your assets (`background.JPG`, `depth_map.png`, `foreground1.JPG`) next to `index.html`.
- If you get a CORS/security error when exporting the high-res image, ensure textures are served from the same origin or the server sets `Access-Control-Allow-Origin: *`.
- For best displacement results, keep `PlaneGeometry` subdivisions high (the project already uses 256×256).

## Deploy to GitHub Pages

This repository includes a GitHub Actions workflow to publish the site to GitHub Pages on push to `main` or `master`.

1. Push this repository to GitHub.
2. Ensure GitHub Pages is enabled (the workflow will publish to `gh-pages`).

## Contributing

See `CONTRIBUTING.md` for basic contribution guidelines.

## License

This project is licensed under the MIT License. See `LICENSE`.
