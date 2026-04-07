# Task Plan: Auto Reels Creator Website

## Project Overview
Mobile-first website where Instagram users OAuth in, AI analyzes their best-performing content to learn their style, then generates download-ready posts/reels with edited media, captions in their voice, and trending music recommendations.

## Core User Flow
1. User logs in with Instagram OAuth
2. AI fetches & analyzes all their posts/reels — learns what performs best and why, their caption voice, their visual style
3. User picks **"Create Reel"** or **"Create Post"**
4. User uploads raw photos/videos
5. AI edits media to match their style, writes caption in their voice, finds trending music
6. User downloads a bundle: edited media + caption + music recommendation
7. User opens Instagram, posts manually, picks the recommended trending music

## Tech Stack
| Layer | Tech |
|---|---|
| Frontend | Next.js 14 (App Router), Tailwind CSS, mobile-first PWA |
| Backend | Next.js API Routes |
| Storage | GCP Cloud Storage |
| Video Processing | FFmpeg (fluent-ffmpeg) |
| AI | Claude API (vision analysis + caption generation) |
| Auth | Instagram OAuth via Meta Graph API |
| Fallback (temp) | instaloader for data fetching until Meta dev account approved |

## Key Constraints
- Instagram API **cannot** add music — provide recommendation (song name + artist) for user to search in Instagram
- Instagram API **cannot** publish with music — user downloads bundle and posts manually
- Test users only for now: **prettythingsdepot**, **viatest53**
- Meta App Review deferred — using test user mode
- Need from Meta Console: App ID, App Secret, Redirect URI, `instagram_basic` permission toggled on

---

## Phases

### Phase 1: Project Setup & Auth
**Goal:** Next.js project scaffolded, Instagram OAuth working, fallback scraping with instaloader

- [ ] Initialize Next.js 14 project with Tailwind CSS
- [ ] Set up project structure (pages, components, api routes, lib)
- [ ] Environment variables setup (.env.local template)
- [ ] Instagram OAuth flow (login → token → store session)
- [ ] instaloader fallback for fetching posts without OAuth (for today's testing)
- [ ] Basic mobile-first layout shell (header, nav, responsive container)

**Decision:** Use NextAuth.js for OAuth or build custom? → Custom is simpler for Instagram-only auth
**Decision:** Session storage? → JWT in httpOnly cookie, no database needed yet

---

### Phase 2: Profile Analysis Engine
**Goal:** Fetch all user posts/reels, analyze performance, build a style profile

- [ ] Fetch all posts via Instagram API (`GET /{user-id}/media` with pagination)
- [ ] Store post data: caption, like_count, comments_count, timestamp, media_type, media_url
- [ ] Performance scoring — rank posts by engagement (likes + comments relative to follower count)
- [ ] Claude AI analysis of top-performing posts:
  - Caption style: tone, length, emoji usage, hashtag patterns, CTA patterns
  - Visual style: colors, composition, filters, aesthetic (analyze media_url with Claude Vision)
  - Timing patterns: when do their best posts go out
  - Content themes: what topics/subjects perform best
- [ ] Generate a "creator style profile" JSON that feeds into later generation steps
- [ ] UI: show the user their profile analysis (best posts, style summary, insights)

**Key API calls:**
- `GET /{user-id}/media?fields=id,caption,like_count,comments_count,timestamp,media_type,media_url,permalink,media_product_type`
- `GET /{user-id}?fields=followers_count,media_count,biography,username`

---

### Phase 3: Media Upload & GCP Storage
**Goal:** User can upload photos/videos, stored in GCP Cloud Storage

- [ ] GCP Cloud Storage bucket setup (signed URLs for upload)
- [ ] File upload UI — drag & drop, mobile camera/gallery picker
- [ ] Support multiple files (for carousel posts or multi-clip reels)
- [ ] File validation: max size, supported formats (JPEG, PNG, MP4, MOV)
- [ ] Upload progress indicator
- [ ] Temporary storage with auto-cleanup (delete after 24hrs)

**Specs:**
- Reel: 9:16 aspect ratio, 1080x1920, MP4, max 90 seconds
- Post: 1:1 or 4:5 aspect ratio, JPEG/PNG
- Carousel: up to 10 items

---

### Phase 4: AI Media Editing Pipeline
**Goal:** Auto-edit uploaded media to match user's visual style

- [ ] Photo editing:
  - Color grading / filter matching (match user's typical color palette)
  - Smart cropping to Instagram aspect ratios (1:1, 4:5, 9:16)
  - Basic enhancements (brightness, contrast, saturation)
- [ ] Video/Reel editing:
  - Stitch multiple clips into one reel
  - Ken Burns effect on photos used in reels
  - Transitions between clips (fade, slide, zoom)
  - Trim/crop to 9:16
  - Output: MP4, H.264, AAC audio, 1080x1920
- [ ] FFmpeg pipeline on backend
- [ ] Processing queue (don't block the API)
- [ ] Preview before finalizing

**Tools:** FFmpeg via fluent-ffmpeg, Sharp for image processing

---

### Phase 5: Caption Generation
**Goal:** AI writes a caption in the user's voice, optimized for engagement

- [ ] Input to Claude:
  - Creator style profile (from Phase 2)
  - Media analysis (what's in the photos/videos — Claude Vision)
  - Top-performing caption patterns
  - Current trending hashtags in their niche
- [ ] Output:
  - Caption text in their voice/tone
  - Relevant hashtags (mix of niche + trending)
  - Optional: multiple caption variants to choose from
- [ ] UI: editable caption preview, copy button

---

### Phase 6: Trending Music Discovery
**Goal:** Recommend trending Instagram music that fits the reel's vibe

- [ ] Research: how to get trending Instagram audio data (no official API)
  - Option A: Scrape Instagram Reels explore page for trending audio
  - Option B: Use third-party APIs (TokBoard, TrendTok, etc.)
  - Option C: Cross-reference with Spotify/TikTok trending (often overlaps)
- [ ] Match music to content vibe (Claude analyzes media mood → suggests genre/tempo)
- [ ] Output: song name + artist + "search this in Instagram" instruction
- [ ] UI: music recommendation card with search term to copy

---

### Phase 7: Bundle Creation & Download
**Goal:** Package everything into a downloadable bundle

- [ ] Bundle contents:
  - Edited photo(s) or reel video
  - Caption text file (or copy-to-clipboard)
  - Music recommendation
  - Posting instructions (best time to post based on their analytics)
- [ ] Download as ZIP or individual files
- [ ] Mobile-friendly: share sheet / download to camera roll
- [ ] "Copy caption" button that copies to clipboard

---

### Phase 8: Polish & PWA
**Goal:** Production-ready mobile experience

- [ ] PWA manifest + service worker (Add to Home Screen)
- [ ] Loading states, error handling, empty states
- [ ] Mobile UI polish (touch targets, swipe gestures, haptics)
- [ ] Dark mode
- [ ] History: past bundles created
- [ ] Onboarding flow for first-time users
- [ ] Rate limiting / abuse prevention

---

## Architecture Decisions Log

| Decision | Choice | Reason |
|---|---|---|
| Framework | Next.js 14 App Router | SSR + API routes in one, great mobile perf |
| Auth | Custom OAuth (not NextAuth) | Simpler for Instagram-only, more control |
| Storage | GCP Cloud Storage | User requested GCP |
| Video processing | FFmpeg on server | Industry standard, handles all formats |
| AI | Claude API | Vision + text in one API, best reasoning |
| Music discovery | TBD | No Instagram API — need to research scraping options |
| Session | JWT in httpOnly cookie | Stateless, no DB needed for auth |
| Deployment | TBD | Vercel (frontend) + Cloud Run (FFmpeg backend) likely |
