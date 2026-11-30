# NASA Time Capsule

**What was humanity looking at on a day that matters to you?**
Pick a date, travel back through NASA's image archive, explore what you find, and seal your favorites in a time capsule for your future self.

**Live site:** https://253-a-final-project-team-nasa.vercel.app

Team NASA (INFO 253A, Fall 2026): Ani Pogula, Chuol Deng, Jabari Cooke, Lilia Sofia Mora Larraga

## Presentation:
**Demo slides:** https://docs.google.com/presentation/d/1NqPTb4gdYg3nU_Nzes651f3T8IsOfUVhXyReo0UJCx4/edit

## How it works

1. **Search.** NASA's Image and Video API can filter by year but not by month and day. The app fetches up to 200 items for a year and keeps the ones closest to the chosen date. "Surprise me" tries up to 4 random years and picks the best match.
2. **Rank.** Keyword rules put real photographs first and push posters, logos and diagrams down (`ntc/src/lib/rank.js`).
3. **Explore.** Each image shows its story, a quiz question, and a "Save to capsule" button. Famous dates show a curated story card (`ntc/src/data/curated.js`).
4. **Keep.** The capsule is saved in the browser. When signed in, sealing it also saves it to Supabase so it opens on any device.

## Stack

| Part | Tool | Role |
|---|---|---|
| Front end | React, Vite, Framer Motion, React Three Fiber | UI, animation, 3D capsule and stars |
| Hosting | Vercel | Hosts the site; `ntc/api/nasa.js` proxies and caches NASA requests for 1 hour |
| Accounts and data | Supabase | Magic-link email sign-in; one `capsules` row per user |

## Security

- **Sign-in:** magic link by email, so there are no passwords to store or leak.
- **Row-level security:** the `capsules` table has a policy that only returns or accepts rows where `user_id` matches the signed-in user's ID (`auth.uid()`). That ID comes from a token signed by Supabase, so it cannot be faked. The rule runs inside the database, so it holds even if someone bypasses the app.
- **Public key:** `VITE_SUPABASE_ANON_KEY` is meant to be public. Without a sign-in token it can read no capsules.
- **Proxy:** `api/nasa.js` only forwards NASA search and asset paths.

## Run locally

```bash
cd ntc
cp .env.example .env    # add the Supabase URL and anon key (ask the team)
npm install
npm run dev             # http://localhost:5173
npm test                # quiz and ranking tests
```

Without `.env` the app still runs, but capsules stay in one browser and sign-in is hidden.

Add `?demo` to the URL for offline demo mode (no network calls).

## Deploys

Vercel is connected to this repo with root directory `ntc`.

- A push to `main` updates the live site.
- A push to any other branch gets its own preview link.
- The two Supabase environment variables are set in Vercel for Production and Preview.

## Known limits

- The unlock date is checked in the browser. A stricter lock would check it on the server (for example, a Supabase Edge Function).
- NASA's `date_created` is unreliable for some items.
- One capsule per user. It syncs to Supabase only when sealed while signed in.
- Quiz stars are stored per device.
