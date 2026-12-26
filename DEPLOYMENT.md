# Deployment Guide (Vercel + Supabase + LiveKit Cloud)

## 1. Prerequisites & Cost Notes
All three providers offer **free starter tiers** suitable for development and early launch:
- **Vercel (Hobby/Pro):** Hosts Next.js frontend and serverless API routes. `vercel.json` pins deployment to `sin1` (Singapore) for optimal latency to Bangladesh.
- **Supabase (Free/Pro):** Managed PostgreSQL, Auth, Realtime. See [SUPABASE_SETUP.md](./SUPABASE_SETUP.md).
- **LiveKit Cloud (Build/Ship/Scale):** Managed WebRTC SFU with built-in STUN/TURN relay. Audio-only streams consume dramatically less bandwidth than video. Monitor participant-minutes inside the LiveKit Cloud dashboard as traffic scales.

> **Important:** LiveKit Cloud and Supabase require account registration and API keys before real two-user voice calls and matchmaking can run.

## 2. LiveKit Cloud Configuration
1. Sign up at https://cloud.livekit.io and create a new project (choose Singapore/Asia region if available).
2. Go to **Settings → Keys** and create a new API Key pair.
3. Save these values (you will not be shown the secret again):
   - `NEXT_PUBLIC_LIVEKIT_URL` (`wss://...livekit.cloud`)
   - `LIVEKIT_API_KEY`
   - `LIVEKIT_API_SECRET` (**server-only**)
4. Leave Egress/Recording **disabled** to honor Kotha's no-recording privacy policy.

## 3. Deploy to Vercel
1. Push this repository to GitHub / GitLab / Bitbucket.
2. Import the repository into Vercel (Framework Preset: **Next.js**).
3. Add **all** environment variables from `.env.example` under **Project Settings → Environment Variables**:
   - `NEXT_PUBLIC_APP_URL`
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `NEXT_PUBLIC_LIVEKIT_URL`
   - `LIVEKIT_API_KEY`
   - `LIVEKIT_API_SECRET`
   - `NEXT_PUBLIC_SUPPORT_EMAIL`
   - `NEXT_PUBLIC_BRAND_NAME`
   - `CRON_SECRET` (generate with `openssl rand -hex 32`)
4. Deploy. Verify `https://your-domain.com/api/health` returns:
   ```json
   {
     "ok": true,
     "audioOnly": true,
     "services": {
       "supabaseClient": true,
       "supabaseAdmin": true,
       "livekit": true
     }
   }
   ```

## 4. Production Hardening Checklist
- [ ] Run Supabase SQL migrations `0001`, `0002`, `0003`.
- [ ] Confirm Anonymous Sign-Ins are enabled in Supabase Auth.
- [ ] Verify Vercel Cron job `/api/internal/cleanup` is active and `CRON_SECRET` is configured.
- [ ] Review `/privacy`, `/terms`, `/guidelines`, and `/safety` with qualified legal counsel.
- [ ] Restrict Supabase Auth rate limits and enable CAPTCHA/bot protection on email signup if spam traffic grows.
- [ ] Monitor Supabase CPU/connection pooling (Supavisor) and LiveKit participant-minutes as concurrent users scale into the thousands.
- [ ] Never commit `.env.local` or expose `SUPABASE_SERVICE_ROLE_KEY` / `LIVEKIT_API_SECRET` in client code.
