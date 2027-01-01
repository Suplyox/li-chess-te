# PocketChess

A fast, lightweight, offline-capable chess Progressive Web App (PWA) inspired by Lichess—designed to run smoothly on mobile and desktop with zero backend server required.

## Features

- **20-Level Offline Bot:** Powered by single-threaded **Stockfish 19 Lite** WebAssembly (tuned for low battery and memory usage on mobile) with a built-in fallback engine.
- **Online Multiplayer ($0 Server):** Play strangers with **Quick Match**, or play friends anywhere via **4-digit Room Codes** and clickable **Invite Links** (`?room=XXXX`).
- **Offline Local Wi-Fi QR Multiplayer:** Pair two devices on the same Wi-Fi directly using WebRTC + QR codes with zero internet.
- **Analysis Board:** Live evaluation bar, best-move arrow, move-by-move navigation, and FEN import/export.
- **Pass & Play, Chat & Quick Chat, Custom Skins & Auto-Save.**

## Deploy Free on Vercel

1. Fork or upload this repository to GitHub.
2. Import into [Vercel](https://vercel.com) (Hobby plan) and deploy with default settings—Vercel automatically bundles `stockfish-19-lite-single` during the build.
