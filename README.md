# Zoom With WebRTC

Simple Zoom-style group video chat built with Express, Socket.IO, EJS views, and PeerJS. Each visit to the root URL generates a unique room ID and connects participants via WebRTC for audio/video.

## Features
- One-click room creation with unique UUIDs
- Real-time signaling over Socket.IO
- WebRTC peer connections managed by PeerJS
- EJS templating with a minimal frontend

## Prerequisites
- Node.js 18+ (includes `npm`)
- PeerJS server running locally (for WebRTC signaling). You can run it via `npx peerjs --port 3001` (uses the `peer` package under the hood).

## Quick start
1. Install dependencies:
   ```bash
   npm install
   ```
2. In a separate terminal, start the PeerJS signaling server on port 3001:
   ```bash
   npx peerjs --port 3001
   ```
3. Start the app (Express + Socket.IO) with nodemon:
   ```bash
   npm run devStart
   ```
4. Open http://localhost:3000 in your browser. A new room URL is generated automatically; share it with others to join the same call.

## Scripts
- `npm run devStart` – start the Express server with nodemon reloads on changes.

## Project structure
- `server.js` – Express app, room routing, and Socket.IO signaling events
- `views/room.ejs` – room page template that bootstraps the client
- `public/script.js` – client-side WebRTC + PeerJS logic
- `public/` – static assets served by Express

## Notes
- The project ignores `node_modules`; run `npm install` before starting.
- If you prefer a dedicated PeerJS server process, install it globally once: `npm install -g peer` and run `peerjs --port 3001`.

## License
ISC
