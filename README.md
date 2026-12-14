# Kredo — Proof of Work

<img src="logo.png" width="160" alt="Kredo logo">

Roz ka asli kaam, ek trusted link mein. Resume nahi, proof.

## Features (prototype)
- **Daily Proof Grid + Streak**: roz ek snapshot post karo, 60-din ka green heatmap aur Work Streak.
- **Peer Vouching**: har proof ke liye vouch link; dost/client 1 click mein verify karta hai, Verified badge lagta hai.
- **Skill Barter**: kaam ke badle kaam; complete hone par Completed Collab profile pe judta hai.
- **Bio-Link Identity**: `kredo.app/username` dark-mode public profile.

## Run
Koi build step nahi. `index.html` browser mein kholo, ya GitHub Pages pe deploy karo
(Settings -> Pages -> Deploy from branch -> `main` / root).

## Abhi kya fake hai
Data `localStorage` mein hai, yaani sirf ek device pe. Vouch flow sirf usi browser mein poora chalta hai.

## Production roadmap
1. Backend: Supabase (Postgres + Auth + Storage) ya Firebase.
2. Public profile route `/username` (Next.js ya server-side render, taaki link preview aur SEO chale).
3. Vouch link ka server-side token, 1 vouch per account, spam/self-vouch rokna.
4. Phone/Google login, proof ke liye image/file upload.
5. Vouch trust score: vouch dene wale ki khud ki profile ka weight.
6. Push reminder: "Aaj ka proof baaki hai, streak 12 din ki hai".

## Push to GitHub
```
git init && git add . && git commit -m "Kredo prototype"
git branch -M main
git remote add origin https://github.com/<you>/kredo.git
git push -u origin main
```
