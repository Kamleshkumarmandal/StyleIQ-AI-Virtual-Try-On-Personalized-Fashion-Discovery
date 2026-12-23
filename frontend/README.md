# StyleIQ web prototype

A dependency-free responsive storefront prototype for the StyleIQ MVP. It provides a sample product discovery page, a browser-local measurement profile, an explainable *illustrative* size comparison, a demo cart, and a real client flow for submitting person + garment images to the existing FastAPI try-on endpoint.

## Run locally

From the repository root:

```bash
cd frontend
python -m http.server 5173
```

Open http://localhost:5173.

Run the backend separately using the instructions in [../backend/README.md](../backend/README.md). The frontend defaults to `http://localhost:8000`. To use another API origin, set `window.STYLEIQ_API_URL` before `app.js` loads, or set `localStorage.styleiq_api_url` in the browser console.

## Implemented in this slice

- Responsive discovery page with four clearly labeled sample products.
- Category filtering and product detail modal.
- Measurement profile stored in the current browser's localStorage; delete control included.
- Deterministic size comparison against explicitly illustrative sample garment measurements. This is not a validated fit model.
- Add/remove demo cart (no checkout or inventory service).
- Consent-gated upload of a person image and garment image to `POST /v1/try-on`, status polling, result display, and temporary job deletion through the existing API.

## Not implemented / not verified

- No production catalog, retailer inventory, payments, user accounts, database, cross-device profile, analytics pipeline, or production privacy controls.
- Measurement-based 3D avatar rendering is not implemented.
- Photo-based avatar reconstruction is not implemented; the photo upload is used only as the person input to virtual try-on.
- Real AI generation still requires the backend, compatible model dependencies, licensed weights, and a working GPU/runtime. This frontend does not fake an AI result.
- Sample product images and measurement tables are illustrative placeholders, not retailer data.

Do not deploy this prototype publicly with personal-photo uploads until authentication, authorization, secure storage/retention, rate limits, and a privacy review are completed.
