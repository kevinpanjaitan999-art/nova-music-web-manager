# NOVA MUSIC — Web Manager

Responsive Next.js dashboard prototype for managing a Roblox music catalog.

## Run locally
1. Install Node.js 20 or newer.
2. In this folder run `npm install`.
3. Run `npm run dev`.
4. Open `http://localhost:3000`.

## Current state
- Responsive dark dashboard UI for desktop and Android/mobile.
- Add/edit/delete track rows in the current browser session.
- Fields: title, artist, Roblox Audio ID, cover URL/asset ID, playback speed (0.25x–2.00x).
- Search library.

**Important:** This is a front-end prototype. Track changes currently live only in page memory and are not shared or persistent. Google + Roblox sign-in, allowlist enforcement, Supabase database, secure server API, Vercel deployment, and Roblox DataStore/Open Cloud synchronization still need to be configured and implemented. Do not paste passwords, API keys, or OAuth client secrets into source files or chat.

## Suggested next integration
Use Supabase Auth for Google sign-in, Roblox OAuth/OIDC verification on the server, an allowlist check requiring both identities, and a protected server API for catalog writes. Keep Roblox Open Cloud credentials in server-only environment variables. The Roblox game server should fetch validated catalog updates and broadcast them to connected players.
