# Yoga Club

A small accountability app for me and ~5–15 friends. Three required sessions a week (Mon · Wed · Fri). Miss one, you owe $25 to [@AceJalali](https://venmo.com/AceJalali). The vibe is *building a habit together*, not punishing.

## Stack

- Next.js 15 (App Router, TypeScript, Tailwind v4)
- Supabase (Postgres) — free tier
- Self-serve auth: name + email + password (bcrypt-hashed). httpOnly cookie session. No email verification — honor system all the way down.

## Deploying from scratch

### 1. Supabase

1. Create a free project at [supabase.com](https://supabase.com).
2. **SQL Editor** → run `supabase/schema.sql` (creates `members`, `classes`, `check_ins`).
3. **SQL Editor** → run `supabase/seed.sql` (12 curated Yoga With Adriene classes).
4. (Optional) **Table Editor** → `members` → pre-seed anyone you want. Otherwise members self-register on first login (name + email + password).
5. **Project Settings → API** → copy the Project URL, the `anon` public key, and the `service_role` key.

### 2. Vercel

1. Push this repo to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new), import the repo. Framework auto-detects as Next.js.
3. **Environment Variables** — add the three below. Set them for Production, Preview, and Development.
4. Click **Deploy**.

```
NEXT_PUBLIC_SUPABASE_URL       = https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY  = sb_publishable_... (or eyJ... anon public key)
SUPABASE_SERVICE_ROLE_KEY      = sb_secret_...     (or eyJ... service_role key — keep secret)
```

### 3. Local dev

```bash
cp .env.example .env.local   # then fill in the four vars above
npm install
npm run dev
```

Open http://localhost:3000.

## How it works

- Logged-in user marks their own session **Yes** or **No** for the day. Honor system.
- "No" on a required day pops a Venmo modal and adds $25 to the **Group Pot**.
- Past required days with no answer auto-count as missed at midnight (logic recomputes on every page load).
- Leaderboard ranks by fewest missed sessions; calendar shows the designated class for every required day.

## Schedule

- **Mon · Wed · Fri** — required, ~20 min beginner-friendly
- **Tue · Thu · Sat · Sun** — recovery, no penalty
- **Friday** can stretch to 30–40 min restorative

Edit `src/lib/schedule.ts` to change required days, penalty amount, or Venmo handle.

## Features

Beyond the core Yes/No check-in loop above, the app has grown a few more pieces:

- **Challenges** — opt-in monthly challenges, each with its own window, required days, pot, and a join-by cutoff (`src/lib/challenges.ts`, `JoinChallengeCard`). Every required day draws from a per-challenge class library so each week gets one ~10/~15/~20-min session with no repeats, deterministic for everyone (`src/lib/picker.ts`).
- **Profile (`/me`)** — personal stats (current streak, minutes on the mat, challenge history) plus an avatar upload (`src/components/AvatarUploader.tsx`, `/api/profile/avatar`).
- **Session ratings + photos** — an optional star rating and a shared photo per check-in (`RatingPhotoModal`), shown on the calendar and rolled into the recap.
- **Recap ("Wrapped") (`/recap`)** — a shareable end-of-challenge summary (minutes on the mat, time-of-day habits, streaks, group moments) that unlocks once the challenge's `reveal_at` passes, with a downloadable/shareable image card (`src/components/ShareRecapButton.tsx`, `/recap/card`).
- **Password reset + check-in reminders** — a `/forgot` → `/reset/[token]` flow, and a daily cron (`/api/cron/remind`, see `vercel.json`) that emails anyone who hasn't checked in yet on a required day. Both run through `src/lib/email.ts`, which logs to the console instead of sending if `RESEND_API_KEY` isn't set.
- **Auth hardening** — signed, httpOnly session cookies; per-email login rate limiting (10 failures / 15 min, `src/lib/rate-limit.ts`); optional invite-only registration via `CLUB_INVITE_CODE`.

## Adding members later

Just share the URL. New members register themselves on the login screen with name + email + password. No verification, honor system.

## Files of note

- `src/lib/schedule.ts` — required days, $25 penalty, Venmo handle, day-theme metadata
- `src/lib/picker.ts` — deterministic "class of the day" / per-challenge session picker
- `src/lib/challenges.ts` — challenge window, opt-in, and recap-reveal timing helpers
- `src/lib/recap.ts` — "Wrapped" stats computation (minutes on the mat, time-of-day buckets, streaks)
- `src/lib/session.ts` + `src/lib/session-token.ts` — signed session cookie set/verify, `currentMember()`
- `src/lib/rate-limit.ts` — in-memory login failure limiter
- `src/lib/email.ts` — Resend wrapper for password-reset + reminder emails (console fallback)
- `src/components/CheckInRoster.tsx` — Yes/No card + Venmo popup
- `src/components/AvatarUploader.tsx` / `src/components/ShareRecapButton.tsx` — profile photo upload / recap share card
- `supabase/schema.sql` + `supabase/seed.sql` — database setup
