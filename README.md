# Kotha — Random Voice & Text Chat Platform

**Kotha** (কথা) is a production-oriented, **audio-only** random voice and text chat platform built with **Next.js 15**, **React 19**, **TypeScript**, **Tailwind CSS v4**, **Supabase** (PostgreSQL, Auth, Realtime), and **LiveKit Cloud** (SFU + STUN/TURN).

> **Zero video by architecture:** No camera APIs, no video tracks, browser `Permissions-Policy: camera=()` header, and LiveKit server-side tokens strictly restricted to `TrackSource.MICROPHONE`.

## Key Features

- **Spontaneous 1-on-1 Random Matching:** Atomic PostgreSQL matchmaking queue (`FOR UPDATE SKIP LOCKED`) with language, country, shared-interest scoring, worldwide fallback, rematch cooldowns, and duplicate-session prevention.
- **Real-Time Audio-Only Voice:** Encrypted LiveKit rooms with server-generated 15-minute access tokens, mic mute/unmute, audio input device selection, speaking indicators, connection quality indicator, automatic reconnection, and no voice recording by default.
- **Side Text Chat:** Real-time Supabase Realtime messaging linked strictly to the active conversation, delivery/error states, Zod validation, distributed rate limiting, spam/link filtering, and 24-hour automatic expiration.
- **Safety & Moderation:** 18+ age gate, 7 report categories, instant block list preventing future rematching, automated multi-report cooling restriction, and a server-protected `/admin` moderation dashboard.
- **Bangladesh-Ready & Global:** Optimized defaults for Bangladesh (`BD`, Bengali `bn`, Vercel `sin1` Singapore region) with full international country and language support.
- **Monetization Ready:** Database schema includes `profiles.tier` (`free` | `plus`) and feature flags in `src/lib/constants.ts` while keeping core voice chat free.

## Quick Start (Local Development)

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment variables
Copy `.env.example` to `.env.local` and fill in your credentials:
```bash
cp .env.example .env.local
```

Required external services (both offer free tiers):
- **Supabase** — PostgreSQL database, Authentication (enable Anonymous Sign-Ins), Realtime. See [SUPABASE_SETUP.md](./SUPABASE_SETUP.md).
- **LiveKit Cloud** — Audio-only WebRTC SFU with STUN/TURN relay. Create a project at https://cloud.livekit.io and copy your WebSocket URL, API Key, and API Secret.

### 3. Run the development server
```bash
npm run dev
```
Open `http://localhost:3000`.

### 4. Verify build, types, and unit tests
```bash
npm run typecheck
npm run lint
npm run build
```

## Project Pages

| Route | Purpose |
| :--- | :--- |
| `/` | Landing page with hero, country/language/interest selector, live online counter, how it works, features, safety |
| `/chat` | Random voice chat workspace (`idle`, `searching`, `connecting`, `connected`, `disconnected`, `error`) + side text chat |
| `/settings` | Matching preferences, microphone selector, sound/notifications, theme, account deletion |
| `/auth` | Anonymous guest sign-in, optional email registration/login, logout, account deletion |
| `/admin` | Protected admin & moderator dashboard (metrics, reports queue, user bans, country distribution) |
| `/privacy`, `/terms`, `/guidelines`, `/safety`, `/contact` | Legal & safety pages (marked for professional legal review) |

## Two-User Testing Checklist

Once Supabase and LiveKit credentials are set in `.env.local`:
1. Open Browser A (normal window) and Browser B (Incognito or second device).
2. Confirm 18+ age gate on both and click **Start Talking** with compatible language/country settings.
3. Verify both users connect, hear live two-way audio, see speaking waveforms, and exchange text messages.
4. Test **Mute/Unmute**, **Next/Skip** (verify rematch cooldown), **End**, **Block**, and **Report**.
5. Test denying microphone permission (verify clear `Error` state & retry button).
6. Test opening a second tab under the same user session (verify no duplicate active match).
7. Test unauthorized API access to another conversation's `room_name` / messages (expect `403 Forbidden`).

## License & Legal Note

Legal pages in `/privacy`, `/terms`, `/guidelines`, and `/safety` are operational starter templates and **must be reviewed by qualified legal counsel** prior to commercial launch.
