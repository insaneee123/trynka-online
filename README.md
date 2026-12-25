# Трынька Online

React + Vite + Supabase Realtime starter.

## Local setup
1. Install Node.js 20+.
2. Copy `.env.example` to `.env`.
3. Set `VITE_SUPABASE_URL` to `https://jrqxoxlsjeuojovacixn.supabase.co`.
4. Set `VITE_SUPABASE_ANON_KEY` to the Supabase Publishable key.
5. Run `npm install` and `npm run dev`.

## Deploy
Push this folder to a GitHub repository, import the repository in Vercel, and add the two environment variables above in Vercel Project Settings → Environment Variables. Redeploy after adding them.

## Important realtime setup
Supabase Dashboard → Project Settings → Realtime: ensure Realtime is enabled. This prototype uses public Broadcast/Presence channels named `trynka-ROOMCODE` and does not create database tables. Anyone who knows a room code can join; use it only for casual private games with friends. Do not put a database password or `service_role`/secret key in frontend variables.

## Rules currently encoded
- 48-card deck; 6s removed; 7♠ is the joker.
- 7=7, 8=8, 9=9, 10/J/Q/K=10, A=11.
- Same-suit cards add; if no suit repeats, only the highest card counts.
- Three of a kind: three 7s = 34; three aces = 33; other triples use rank value × 3.
- Joker is substituted by the best available rank/suit candidate.
- Highest score wins; tied leaders replay among themselves.

This is an initial playable prototype. Before using for serious games, test edge cases and harden room-state authority/security.
