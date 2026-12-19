# Mehfil-e-Shayari

A single-page poetry discovery site and client-side vertical reel creator.

## Run locally

Open `index.html` in a modern browser. Reel video recording works best in a current version of Chrome or Edge. The editor stores draft text and design settings in this browser's local storage; uploaded photos are kept only in the active browser session.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` and `.nojekyll` from this folder to the repository root.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Open the published Pages URL shown in that settings panel after deployment completes.

No build command, server, API key, or environment variables are required. Google Fonts are optional; the page has system-font fallbacks.

## Reel export notes

- Story image: PNG, 720 × 1280.
- Video: MP4 when the browser's MediaRecorder supports it; otherwise WebM.
- Video is silent. Add music using the social platform's own licensed audio library when posting.
- The site does not upload poems or photos to a server.
