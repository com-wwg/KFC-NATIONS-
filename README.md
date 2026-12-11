# KFC Partners V4

This package preserves the supplied **KFC Partners — Dark Mode Mobile Platform.html**
as `index.html` without changing its HTML, CSS, or JavaScript content.

## Project structure

- `index.html` — the original single-file platform.

## Local preview

From this folder, run:

```bash
python -m http.server 8000
```

Then open `http://127.0.0.1:8000` in a browser.

## Deployment

This is a static single-page frontend. It can be deployed from the repository root
using a static hosting service (for example, Cloudflare Pages with no build command
and `.` as the output directory).

## Important implementation note

The supplied file stores application data in the browser using `localStorage`.
This package does not add a server, database, payment gateway, or cross-device
synchronization. Those require a separately designed and secured backend.
