# Progress Log: Auto Reels Creator

## Session 1 — 2026-04-07

### Planning Phase
- [x] Discussed project requirements and scope
- [x] Researched Instagram Graph API — full endpoint audit
- [x] Confirmed: no API for adding music to reels
- [x] Confirmed: OAuth + `instagram_basic` = access to all user posts/captions/metrics
- [x] Confirmed: need Meta Developer Account for OAuth (no workaround)
- [x] User's Meta account banned on creation — 48hr review
- [x] Friend will set up Meta Console — instructions provided
- [x] Test accounts identified: prettythingsdepot, viatest53
- [x] Tech stack decided: Next.js 14, Tailwind, GCP, FFmpeg, Claude API
- [x] Created task_plan.md, findings.md, progress.md

### Decisions Made
- Use GCP Cloud Storage (user preference)
- Custom OAuth (not NextAuth) — simpler for Instagram-only
- instaloader as temporary fallback for today's testing
- User downloads bundle and posts manually (no auto-publish with music)
- Music: recommend trending song name, user searches in Instagram

### Waiting On
- App ID and App Secret from friend's Meta Developer Console
- Both test accounts to accept tester invites

### Next Up
- Phase 1: Scaffold Next.js project, build OAuth flow + instaloader fallback
