# Supabase Setup Guide

Kotha uses **Supabase** for PostgreSQL, Authentication (Anonymous + Email), Realtime, and distributed server-side matchmaking RPCs.

## 1. Create a Supabase Project
1. Go to https://supabase.com/dashboard and create a new project.
2. Select a region closest to Bangladesh (recommended: **Southeast Asia — Singapore `ap-southeast-1`**).
3. Wait for the database to finish provisioning.

## 2. Enable Anonymous Sign-Ins
1. Navigate to **Authentication → Providers** (or **Sign In / Providers → Auth Settings**).
2. Enable **Allow anonymous sign-ins**.
3. Keep **Email** enabled for optional registered accounts.
4. *(Optional)* Configure your Site URL and Redirect URLs under **Authentication → URL Configuration**:
   - Local: `http://localhost:3000`
   - Production: `https://your-domain.com`

## 3. Apply SQL Migrations
Run the three migration files **in exact order** inside the **SQL Editor** (or via Supabase CLI `supabase db push`):

1. `supabase/migrations/20261226000001_initial_schema.sql`
   - Creates all tables, enums, foreign keys, indexes, partial unique concurrency indexes, Realtime publication entries, and the `on_auth_user_created` profile trigger.
2. `supabase/migrations/20261226000002_rls_policies.sql`
   - Enables Row Level Security (RLS) on every table with default-deny policies.
3. `supabase/migrations/20261226000003_matchmaking_rpcs.sql`
   - Installs `join_and_match`, `end_conversation`, `check_rate_limit`, and `cleanup_expired_data` RPCs, locked down strictly to `service_role`.

## 4. Promote Your First Admin Account
1. Register an account through `/auth` on your running app.
2. Open **SQL Editor** and run (replacing your email):
   ```sql
   UPDATE public.profiles
   SET role = 'admin', age_verified_at = COALESCE(age_verified_at, now())
   WHERE id = (
     SELECT id FROM auth.users WHERE email = 'you@example.com' LIMIT 1
   );
   ```
3. You can now access `/admin`.

## 5. Copy API Credentials to `.env.local`
From **Project Settings → API**:
- `NEXT_PUBLIC_SUPABASE_URL` → Project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` → `anon` `public` key
- `SUPABASE_SERVICE_ROLE_KEY` → `service_role` `secret` key (**never expose this to the client**)

## 6. Periodic Data Cleanup
`vercel.json` automatically invokes `/api/internal/cleanup` every 15 minutes (secured via `CRON_SECRET`) to delete expired temporary chat messages (24h), stale queue rows (30s), orphaned conversations, rate limit buckets, and anonymous session records.
