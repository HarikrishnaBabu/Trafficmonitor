# Real-Time Traffic Monitor

Browser-based traffic monitor (vehicle / pedestrian / object counting) with a Driver mode
that slows a simulated vehicle when a taught school-zone sign is shown to the camera.
Static site: no backend, no build step. Video never leaves the user's browser.

## Requirement
Must be served over HTTPS (or http://localhost) or the browser will block the camera.

## Deploy

### Netlify (easiest)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. Open the https://....netlify.app link.

### GitHub Pages
1. Create a repo and upload all files in this folder (keep index.html in the root).
2. Settings -> Pages -> Deploy from a branch -> main / (root) -> Save.
3. Live at https://<user>.github.io/<repo>/

### Vercel
1. Install the CLI: npm i -g vercel
2. Run `vercel --prod` inside this folder (framework: Other, no build command).

### Cloudflare Pages
Create a project -> Direct Upload -> upload this folder.

## Run locally
    python -m http.server 8000
Open http://localhost:8000

## Usage
- Monitoring mode: live counts + counting-line totals, CSV export.
- Driver mode: Start driving, then teach the school sign (~30 samples) and
  "not a sign" (~30 samples). Press S to simulate the sign for demos.

## Notes
- Needs internet on first load: TensorFlow.js and the COCO-SSD / MobileNet models
  load from public CDNs.
- Use Chrome or Edge on a laptop with a webcam.
