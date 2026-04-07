# Findings: Auto Reels Creator

## Instagram Graph API

### What we CAN do via API
- OAuth login with `instagram_basic` permission
- Fetch all user posts/reels: `GET /{user-id}/media` → caption, like_count, comments_count, timestamp, media_type, media_url
- Fetch user profile: `GET /{user-id}` → followers_count, biography, username
- Fetch stories: `GET /{user-id}/stories`
- Publish posts/reels (later): `POST /{user-id}/media` + `POST /{user-id}/media_publish`
- Works on personal accounts (not just Business/Creator) via OAuth

### What we CANNOT do via API
- Add music from Instagram's library to reels — no endpoint exists
- Access trending audio/music data — no endpoint exists
- Apply Instagram filters — no endpoint exists
- Auto-publish with music — user must add music in Instagram app

### API Limits
- 100 published posts per 24hr rolling window
- Containers expire after 24hrs if not published
- 30 unique hashtag searches per 7 days

### Permissions Needed
- `instagram_basic` — read profile, posts, captions, likes (Phase 1-2)
- `instagram_content_publish` — publish posts/reels (future)
- `instagram_manage_insights` — detailed analytics like reach, impressions (future, nice-to-have)

### Meta Developer Account Status
- User's own account: banned on creation, under 48hr review
- Workaround: friend setting up Meta Developer Console
- Test accounts: prettythingsdepot, viatest53
- Need from friend: App ID, App Secret, redirect URI configured

## Trending Music Discovery (No Official API)

### Options to Research
- **Scrape Instagram Explore/Reels tab** — fragile, TOS violation, but free
- **TokBoard / TrendTok** — third-party trending audio trackers (may have APIs)
- **Spotify Viral Charts API** — trending music often overlaps with Instagram
- **TikTok trending sounds** — significant overlap with Instagram trending audio
- **Manual curated list** — update weekly, least technical but labor-intensive

### TODO: Deep-dive each option in Phase 6

## instaloader (Temporary Fallback)

- Python library, works on public profiles without any API key
- Can fetch: posts, captions, likes, comments, timestamps, media URLs
- Does NOT need Instagram login for public profiles
- Breaks periodically when Instagram changes their frontend
- Only for today's testing — swap to official API once Meta account is approved

## Video Processing

### Instagram Reel Specs
- Aspect ratio: 9:16
- Resolution: 1080x1920
- Format: MP4 (H.264 video, AAC audio)
- Max duration: 90 seconds
- Max file size: 100MB (for API upload)
- Audio: AAC, 48kHz max, mono or stereo

### Instagram Post Specs
- Square: 1:1 (1080x1080)
- Portrait: 4:5 (1080x1350)
- Landscape: 1.91:1 (1080x566)
- Carousel: up to 10 items, all same aspect ratio
- Format: JPEG/PNG for images, MP4 for video

### FFmpeg Capabilities Needed
- Stitch multiple clips
- Photo → video with Ken Burns / zoom / pan effects
- Transitions (crossfade, slide, zoom)
- Resize/crop to target aspect ratio
- Color grading / LUT application
- Output H.264 + AAC in MP4 container
