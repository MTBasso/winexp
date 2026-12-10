# Wine Tasting

A web app for a wine group that runs tasting events at borrowed venues. Tasters rate each
wine on their phone as it's poured, with no account and no sign-up, and leave with a
shareable carousel of their impressions. The interface is in Brazilian Portuguese.

**Live: https://wine-tasting.araraquarawinexp.workers.dev**

<p>
  <img src="docs/screenshots/pour.png" width="280" alt="The pour currently being served">
  <img src="docs/screenshots/rate.png" width="280" alt="Rating a wine on plain-language axes">
</p>

## What it does

- **Organizers** create an Event, set its lineup of wines, and generate a QR code for it. A passcode
  protects the admin area.
- **Tasters** scan the QR code and rate each pour on plain-language axes, with no wine
  vocabulary needed. They can tap pre-written tasting descriptors or write a short note.
- **The carousel** is a set of images made from their tasting, handed to the phone's share
  sheet so they can save it and post it.

## Stack

TypeScript, React 19, Zustand and Vite on the client. The server is a **Cloudflare Worker**
that serves the built client and a small JSON API backed by **Cloudflare D1** (SQLite).
Vitest covers the API, the carousel composition and the tasting logic.

```sh
npm install
npm run migrate     # apply D1 migrations to the local database
npm run seed        # load sample events
npm run dev         # http://localhost:5173
npm test
npm run typecheck
npm run deploy      # build and deploy with wrangler
```

Deployment details, including the secret handling, are in [`DEPLOY.md`](DEPLOY.md).

## Decisions worth reading

Each of these is a short [ADR](docs/adr) with the alternatives that were considered.

- **Impressions never leave the device.** The group didn't want the review data, so there
  is no reviews table. That avoids a database of personal opinions and the privacy
  consent that would come with it. The missing table is deliberate. ([0002](docs/adr/0002-impressions-never-leave-the-device.md))
- **Slides are pre-rendered.** `navigator.share()` only allows about five seconds after a
  tap, which is too short to render ten images on a mid-range phone. So the carousel
  renders in the background and the share button stays disabled until it's ready. ([0004](docs/adr/0004-slides-are-pre-rendered.md))
- **Share sheet, not the Instagram API.** There is no supported way to post to someone's
  feed from a mobile web page, so the app saves the slides to the camera roll and
  guides the user from there. ([0003](docs/adr/0003-share-sheet-not-instagram-api.md))
- **Cloudflare Workers + D1.** The only server state is the list of events and lineups, so
  the free tier covers it. ([0001](docs/adr/0001-cloudflare-workers-d1.md))

The domain vocabulary (Event, Pour, Lineup, Taster, Impression, Carousel, Slide) is defined in
[`CONTEXT.md`](CONTEXT.md). The planning for the MVP is in [`.scratch/wine-tasting-mvp`](.scratch/wine-tasting-mvp).

## License

MIT, see [LICENSE](LICENSE).
