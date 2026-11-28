# Rebuilding the database

The Supabase project **Salsaviva Suim** (`incumqqgmueyovtzvenl`, Seoul) was
deleted on 28 November 2026 to stop its billing (about $10 a month on the
Pro organization "Jim Prototypes"; paid-plan projects cannot be paused).
Everything needed to bring it back is in this repo.

## What was kept, and where

| What | Where |
| --- | --- |
| The whole schema: tables, RLS, `private` helpers, triggers, `practice_days` | `supabase/migrations/` — 16 files, the same 16 that were applied live, in order |
| A starting catalogue for an empty database | `supabase/seed.sql` |
| The catalogue as it was on the day (stage, 3 menus, 12 routines, 3 items, 4 clips with their Cloudflare ids) | `supabase/backup/catalogue-2026-11-28.json` |
| The footage | Cloudflare Stream, untouched (`provider_uid` in the backup) |

**Not kept:** the one auth user (you; sign in again and promote yourself),
practice history (it was empty) and the auth settings, which live in the
dashboard, not in SQL.

The live database also held three empty `ryu_cup_*` tables and a
`ryu-cup-photos` bucket with two test photos, left from before Ryu Cup moved
to its own project (`RyuCup`, `tqjwdukdrnwomqisosyj`), which still has them.
They are not part of this app.

## Steps

1. **Create a project** in Supabase (region ap-northeast-2, Seoul, to stay
   next to the Vercel functions pinned to `icn1`).
2. **Apply the migrations** in filename order (`supabase db push` with the CLI
   linked to the new project, or each file in the SQL editor).
3. **Seed:** run `supabase/seed.sql`, or rebuild the catalogue from the JSON
   backup — the clips' `provider_uid` still points at live Cloudflare footage,
   so their rows can be inserted as they were (`status = 'ready'`).
4. **Auth settings** (Dashboard → Authentication):
   - Site URL `https://www.salsadrill.com`
   - Redirect URLs: `https://www.salsadrill.com/auth/callback`,
     `http://localhost:4478/auth/callback`, and a wildcard for the Vercel
     preview domains if you sign in on previews
   - Email magic link on. The old project's exact auth settings (templates,
     any custom SMTP) were dashboard-only and are not recorded here; see
     BUILD-PLAN on transactional email.
5. **Environment variables** in Vercel (`veriveri/salsavivasuim`, Production
   and Preview) and `.env.local`, from the new project's API settings:
   `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`,
   `SUPABASE_SECRET_KEY`. The `CLOUDFLARE_*` variables stay as they are.
   Redeploy.
6. **Admin:** sign in once, then
   `update profiles set role = 'admin' where id = (select id from auth.users where email = '…');`
7. **Check** the Cloudflare Stream webhook still points at
   `https://www.salsadrill.com/api/stream/webhook` (it does not depend on
   Supabase, but it writes to the new database through the secret key).

## While it is gone

salsadrill.com still deploys, but every page that reads the catalogue or a
session fails, because the Supabase URL in Vercel points at a project that no
longer exists. Removing the three Supabase variables from Vercel makes the app
build and run in its "not configured" mode (`lib/supabase/config.ts`) instead
of erroring.
