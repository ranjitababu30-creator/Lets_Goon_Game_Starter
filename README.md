# Lets Goon — starter website

A lightweight, editable browser-game starter using Node.js, Express and Socket.IO.

## Run it
1. Install Node.js (LTS).
2. Extract this ZIP.
3. Open a terminal inside the `lets-goon` folder.
4. Run `npm install`
5. Run `npm start`
6. Open `http://localhost:3000`

To test multiplayer locally, open the same address in 5 separate browser tabs/windows and join the same room code.

## Included
- Pink meme homepage and supplied Lets Goon logo.
- Supplied theme/character reference images extracted into `public/assets`.
- Guest usernames, room creation/joining and 5–10 player lobby.
- Secret role assignment, night actions, 60-second discussion phase, voting and basic win checks.
- Initial revival flow UI and microphone permission check.
- Responsive layout and simple theme toggle.

## Important: honest limitations
This is a **starter prototype**, not a production-ready online game. The backend synchronizes rooms and basic game events, but it does not yet implement reliable production matchmaking, complete vote tie handling, a real random queue, verified YouTube playback completion, or a secure revival workflow. The microphone button only requests permission; it does not transport live voice. Production live voice needs a dedicated WebRTC provider such as LiveKit or a correctly implemented peer-to-peer mesh. Ghosts and living players must be placed in separate server-authorized voice rooms before public release. The revival button is a prototype and currently trusts a client click; do not treat it as secure.

The supplied PDFs were used as visual references: pink besties homepage direction, pixel-art loading/waiting art, and the role/character reference sheet. The PDFs' embedded images are copied as individual reference assets; replace or rearrange them as desired.

## Add your own assets
- `public/assets/lets-goon-logo.webp` — supplied overall logo.
- `public/assets/theme-*.jpg` — theme/loading/homepage references.
- `public/assets/character-*.jpg` — supplied character references.

Keep your original asset backups. Add sound effects under `public/assets/sounds/` when ready.
