# Kredo — Proof of Work

<img src="logo.png" width="160" alt="Kredo logo">

Your real work, one trusted link. Not a resume. Proof.

## Features (prototype)
- **Daily Proof Grid + Streak**: post a quick snapshot of your work every day and build a 60-day green heatmap and Work Streak.
- **Peer Vouching**: every proof gets a vouch link. A teammate or client verifies it in one click and your proof earns a Verified badge.
- **Skill Barter**: trade work for work. Completed swaps appear on your profile as Completed Collabs.
- **Bio-Link Identity**: a dark-mode public profile (`kredo.app/username`) for your Instagram bio, resume and WhatsApp status.

## Run
No build step. Open `index.html` in a browser, or deploy with GitHub Pages
(Settings -> Pages -> Deploy from a branch -> `main` / root).

## What is fake right now
Data lives in `localStorage`, so it only exists on one device. The vouch flow only works end to end inside the same browser.

## Roadmap
1. Backend: Supabase (Postgres + Auth), text-only proofs with external links.
2. Public profile route `/username` that works on any device, with link previews.
3. Server-side vouch tokens: one vouch per account, block self-vouching and spam.
4. Google / email login.
5. Vouch trust score, weighted by the voucher's own profile.
6. Streak reminders.
