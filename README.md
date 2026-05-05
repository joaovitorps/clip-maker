# Clip Maker

Create shareable short clips from a longer video: upload, let AI pick the most engaging moment, then preview the clipped result.

## Demo

1. Open the app in your browser.
2. Paste your Google API key in the "API key" field.
3. Upload a video and wait for the clip preview to load.

## How It Works (High Level)

- Video upload uses the Cloudinary Upload Widget.
- After upload, the app waits for a transcript to be available for the uploaded asset.
- The transcript is sent to Google Gemini with a strict prompt to return only `so_<start>,eo_<end>`.
- The app builds a Cloudinary transformation URL using those timestamps and plays the resulting clipped MP4.

## Configuration

This app reads a local runtime `.env` file (served next to `index.html`).

Required keys (see `.env.example`):

- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_UPLOAD_PRESET`
- `GEMINI_MODEL`

## Roadmap

- Replace transcript polling with a small server that receives a Cloudinary webhook when transcription is ready
- Move the Gemini call server-side (avoid exposing user keys in the browser)
- Clip history, multi-clip suggestions, and a manual trim UI
- Optional captions and format presets (9:16, 1:1, 16:9)

## Credits / Tech

- Cloudinary Upload Widget
- Google Gemini API
- Tailwind CSS (CDN)
- GSAP
- Lucide
