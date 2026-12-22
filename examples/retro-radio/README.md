# Zeno Retro Radio

Turn a podcast into a 24/7 radio station that plays its episodes on shuffle.

- **Sources:** one of your shows on Zeno Retro Podcasts (`../retro-podcasts`), or any podcast RSS feed.
- **How it plays:** each station is a Zeno radio station whose AutoDJ holds the episodes, shuffle on.
- **Backend:** shared with Zeno Retro Podcasts. Same Supabase project (logins, `radio_stations` and
  `radio_tracks` tables) and the same `zeno-worker` Edge Function, which uploads tracks to the AutoDJ,
  refreshes RSS stations every 30 minutes, and removes unpublished episodes. Migrations and the worker live
  in `../retro-podcasts/supabase`.

## Run it

Set up [retro-podcasts](../retro-podcasts) first: this app uses its database and worker.

```bash
cp .env.example .env.local   # same values as ../retro-podcasts/.env.local, site URL :3001
npm install
npm run dev                  # http://localhost:3001
```

`lib/zeno-client.ts` and `lib/feed.ts` are copies of `../retro-podcasts/supabase/functions/_shared/`.
Change them there first, redeploy the worker, then copy them here.

> **Before going live:** sign-up creates accounts without confirming the email address, which keeps the demo
> simple. Add email confirmation in `app/api/auth/signup/route.ts` for a real site.

## Demo data

```bash
npm run seed         # 7 fake stations built from the podcast app's seed shows
npm run seed:clean   # remove them
```

Run `npm run seed` in `../retro-podcasts` first: each demo station uses one of its
seed podcasts and their published episodes. Demo stations are marked `is_demo`
and exist only in Supabase, never in Zeno. They have no stream, their
"now playing" is simulated, and a database trigger keeps their tracks out of
the zeno-worker's queue. Real stations are never touched.
