# Facebook-api

Dedicated **Facebook** API built from the shared `bili-parse-v2` foundation. The request entry point is locked to **facebook** links via `ONLY_PLATFORM`.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fa282504671-afk%2FFacebook-api&project-name=Facebook-api)

## Endpoint

```text
GET /?url=<encoded Facebook URL>
GET /api/parse?url=<encoded Facebook URL>
```

The existing `code/msg/platform/platformName/data` envelope is preserved. The common app-facing data shape includes author homepage fields, image/live/video lists, music fields, audio_url and originUrl. See the foundation repository for the full schema.

## Platform features

Public video/reel/embed parsing, author homepage and optional cookie session support.

Public videos use Facebook embed/mobile pages. Photo albums and many private/age-gated posts require a logged-in browser session and may not be available from a pure serverless HTTP request. Set FB_COOKIE when available.

## Cookie configuration

- Optional environment cookie: `FB_COOKIE`. A per-request `x-platform-cookie` header or `cookie` query parameter is also accepted.

## Fields

- `author` with `name`, `id`, `avatar`, `secUid`/`sec_uid`, `url`/`home_url`.
- `authorHomeUrl`, `secUid`, `originUrl`.
- `type`, `title`, `desc`, `cover`, `url`, `quality`, `width`, `height`, `source` where available.
- `images` / `imageUrls`, `videoList`.
- `livePhoto` / `live_photo` pairs `{ image, video }` when the platform exposes live-photo media.
- `music`, `musicUrl`, `musicTitle`, `musicAuthor`.
- `audio_url` / `audioUrl` for separate DASH audio.

## Notes

- The production legacy `bili-parse` deployment is not modified by this repository.
- This repository is a dedicated build of the all-platform foundation. Shared parser code is kept in sync with `bili-parse-v2`; the entry point rejects other platforms.
- The shared foundation currently applies only to serverless HTTP parsing and respects the platform/URL restrictions of each site.