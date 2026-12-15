# 🌙 Moonlight Chat

**Live chat: https://sxndhu604.github.io/moonlight-chat/**

A public chat room for **Canada 🇨🇦 and India 🇮🇳** — instant, free, no sign-up, no history. Pictures welcome.

## How to use it

1. Open the live link above — you are in right away, no account needed.
2. Add your name (or stay a guest) and pick 🇨🇦 Canada or 🇮🇳 India.
3. Type and press **Send**, or tap 📷 to send a picture (you can also paste or drag a picture in).
4. Tap **🔗 Share** to send the link to friends and family.

## No history, by design

- Messages and pictures are sent **live only** — they are never retained or stored by this page.
- Refreshing or leaving clears everything. People who arrive later cannot see what was said before.
- Only your display name and country choice are remembered on your own device.

## Please remember

This is a **public** room: anyone with the link can read and join. Never share passwords, addresses, or private details. Be kind. 💛

## Hosting (free)

- The page is a single `index.html`, hosted free on **GitHub Pages** from the `main` branch.
- Live delivery uses free public relays over secure WebSockets — ephemeral Nostr events (kind 23333, which relays do not store) plus a non-retained MQTT relay (`broker.emqx.io`) — so there is no chat database and no history to keep. Whichever relay a visitor's network allows carries the chat; duplicates are ignored.
- Pictures are shrunk on the sender's device before sending, to keep them fast on mobile data in both countries.
