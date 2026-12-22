# Cur QR API

Cur's [frontend](https://github.com/CrhisBenitz/qr-fe) runs on GitHub Pages.
It sends the text and styling options to this Flask service on Render, which
uses `qrcode` and Pillow to return a PNG.

## Run locally

From the repository root with Python 3.11:

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app app run
```

In another terminal, save a QR code:

```sh
curl -f 'http://127.0.0.1:5000/qr-be?text=hello' -o hello.png
```

Running Flask locally does not redirect the hosted frontend. Both frontend
pages must target the same API endpoint for local testing. The API allows
cross-origin browser reads from `https://crhisbenitz.github.io` only.
A locally served page can display the PNG in an `<img>`, but cross-origin
`fetch` for sharing or downloading needs a same-origin proxy or a CORS change.

## `GET /qr-be`

Supply a nonempty `text` query parameter. Success returns `200 image/png`.
Missing or empty `text` returns `400` with `Missing 'text' parameter`.
URL-encode values, especially embedded URLs and `#` in hex colors (`%23`).

| Optional parameters | Effect and defaults |
| --- | --- |
| `main-color`, `main-bg` | White modules on a black background. |
| `innereyes-color`, `innereyes-bg` | Centers of the three corner markers. |
| `outereyes-color`, `outereyes-bg` | Outer rings of the corner markers. |
| `main-drawer`, `innereyes-drawer`, `outereyes-drawer` | Independently set each shape. All default to `squares`. |
| `logoURL` | Center a logo at one quarter of the QR width. |
| `imageURL` | Color the modules with an image instead of `main-color`. |

Use `#rrggbb` or `rgb(r,g,b)` for colors. Each marker layer uses the main
colors or image until you set its foreground color. Its background then
defaults to `main-bg`. Shape choices are `squares`, `circles`, `gapped-squares`,
`gapped-circles`, `vertical-bars` and `horizontal-bars`.

Both image options require URLs the server can fetch. A failed image fetch
or decode returns `400`.
