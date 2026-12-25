# THE VINYL ROOM

A GitHub Pages-ready, browser-based vinyl creation studio. Design a record, arrange a tracklist, follow an educational manufacturing simulation, save editions to local shelves, and preview audio files from your device.

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static HTTP server.

## Deploy to GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.

1. In GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions**.
3. Push to `main`. The workflow publishes the site automatically.
4. Your site will be available at `https://kiyanaana.github.io/kvinyl/` after the first successful deployment.

## Current features

- Responsive vintage-analog / modern editorial visual system.
- Vinyl creation starting points: single, album, and playlist.
- Spotify and Apple Music URL recognition with supported embedded-player previews.
- Editable tracklist input (one track per line; `Title — Artist`).
- Customizable record label, disc appearance, sleeve colour, edition and jacket notes.
- Six-step educational manufacturing sequence: mastering, lacquer cutting, electroplating, pressing, finishing, and quality control / packaging.
- Local record shelves, multiple profiles, and uploaded local audio previews.
- Browser-local persistence for record designs and collections.

## Important integration boundaries

This is a static GitHub Pages application. A pasted Spotify or Apple Music URL can be recognized and embedded where the provider allows it, but a URL alone does **not** authorize access to private playlist contents. Automatic playlist-track import requires a proper provider authorization flow and may require a serverless backend for confidential credentials. Do not put client secrets in this public repository.

The app therefore supports editable tracklist paste-in as the working import fallback. The provider iframe is a listening embed, not an audio-file download.

The manufacturing section is an educational visual simulation. It does not master audio for cutting, generate a lacquer master, create stampers, or physically press PVC. Real commercial pressing requires suitable masters, manufacturing equipment, rights clearance, and a pressing plant.

Uploaded audio previews are held in browser memory during the session; the record metadata and design are stored in localStorage. Browser-local data is not synchronized across devices. Do not upload copyrighted audio unless you have the right to do so.

## Tech

Vanilla HTML, CSS and JavaScript. No build step, framework, database, or server required for the current static experience.
