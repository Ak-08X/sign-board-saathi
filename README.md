# Sign Board Saathi

A mobile-first web app that reads a photo of a sign and explains its meaning, suggested action, warning, and original text in Hindi, English, Bengali, Tamil, Telugu, or Marathi.

## Run locally
- Node.js 20+
- Set `GEMINI_API_KEY` in your environment.
- Optional: set `GEMINI_MODEL`; default is `gemini-3.8-flash`.
- Run `npm start` and open the local URL printed by your host.

## Deploy on Render using your phone
1. Open Render and create a new **Web Service**.
2. Connect this GitHub repository: `Ak-08X/sign-board-saathi`.
3. Render should detect `render.yaml`; otherwise use build command `npm install` and start command `npm start`.
4. In Render Environment, add `GEMINI_API_KEY` as a secret. Never put the key in this repository or in browser code.
5. Deploy, then open the HTTPS URL Render provides.
6. Test `/health`; it should return `{"ok":true,"aiConfigured":true}` once the secret is configured.

## Endpoints
- `GET /` - app page
- `GET /health` - reports whether a key is configured, without revealing it
- `POST /explain` - sends the selected image to Gemini using the server-side key

## Android photo picker
The file input intentionally does not use the `capture` attribute. Android browsers can offer the system photo picker/gallery and camera options.

The app does not fake AI results when a key is missing. AI can make mistakes; verify important safety, medical, and legal signs with a trusted person.
