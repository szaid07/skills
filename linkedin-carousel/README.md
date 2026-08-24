# linkedin-carousel

**Skill:** `linkedin-carousel`  
**Category:** Social & LinkedIn

Post a LinkedIn carousel by uploading a local PDF through Vista Social. LinkedIn renders PDF documents as native swipeable carousels.

## Capabilities

- Exposes local PDF via cloudflared public tunnel
- Uploads to Vista Social CDN via `createMedia`
- Schedules or publishes to LinkedIn via `schedulePost`
- Supports drafts, scheduled posts, and immediate publishing
- Retrieves live LinkedIn URL after publishing

## Prerequisites

- `cloudflared` installed
- Python 3 (for local HTTP server)
- Vista Social MCP connected
- LinkedIn profile ID: 265575 (Samin Yasar)

## Trigger

Use when posting a PDF carousel to LinkedIn via Vista Social.

## Full Skill

See [`linkedin-carousel.md`](./linkedin-carousel.md)
