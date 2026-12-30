# מעקבי מרקטפלייס — Marketplace Tracker

Standalone Android app showing the single best Facebook Marketplace deal for each item yuval wants.

- `data/data.json` + `data/photos/*.b64` (base64 JPEGs) are the live synced data. The app fetches them from this repo on launch and falls back to the bundled copy offline.
- Muse's Marketplace watches update `data/` when a new matching listing is found. Each listing in `data/data.json` carries: `location`, `distanceFromMazkeretKm`, `distanceFromTelAvivKm` (approximate road km), `description`, `suggestedOpeningPriceIls`, `museNote` (Muse's review/opinion), and `draftMessage` (editable Hebrew opener the app copies before opening the listing), alongside id/title/priceIls/condition/url/sellerPhotos.
- GitHub Actions builds `marketplace-tracker.apk` (debug-signed, sideloadable) on every push and publishes it to the `latest` release.
