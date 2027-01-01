# PocketChess

A fast, lightweight, 100% offline-capable chess Progressive Web App (PWA) inspired by Lichess—designed to run smoothly on mobile and desktop with zero backend server required.

## Features

- **20-Level Offline Bot:** Powered by single-threaded **Stockfish 19 Lite** WebAssembly (tuned for low battery and memory usage on mobile) with a built-in lightweight fallback engine.
- **Zero-Server Local Wi-Fi Multiplayer:** Pair two devices on the same Wi-Fi directly using **WebRTC + QR codes**—no central game server needed.
- **Analysis Board:** Live evaluation bar, best-move arrow, move-by-move navigation, and FEN import/export.
- **Pass & Play:** Local two-player mode with optional auto-flip and Blitz/Rapid clocks.
- **Chat & Quick Chat:** Real-time messaging synced over Local Wi-Fi P2P.
- **Custom Skins & Themes:** 4 UI themes, 6 board skins, and 3 piece styles.
- **Mobile-First Zero-Scroll UI:** Fits cleanly on a single screen with a bottom navigation bar, slide-up drawers, and automatic local save (`localStorage`) for games, settings, and Win/Draw/Loss stats.

## Play & Install Offline

1. Open the live web app in Chrome (Android) or Safari (iOS).
2. Tap **Install app** or **Add to Home Screen**.
3. Once installed, the Service Worker caches the app and Stockfish locally so you can play anywhere—even in Airplane Mode.

## Self-Host on Vercel

1. Fork or clone this repository.
2. Import it into [Vercel](https://vercel.com) (free Hobby plan).
3. Deploy with default settings—Vercel automatically bundles `stockfish-19-lite-single` during the build.

## License

Built with open-source web standards and [Stockfish](https://stockfishchess.org/) (GPL-3.0).
