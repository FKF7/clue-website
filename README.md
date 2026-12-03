# Clue browser game

A local multiplayer deduction game in progress. The UI and product copy are in English.

## Run locally

Requires Node.js 22 or newer.

```bash
npm install
npm run dev
```

Open `http://localhost:5173`. The API and Socket.IO server run at `http://127.0.0.1:3001` by default. For a different frontend origin, set `WEB_ORIGIN` for the server and `VITE_SERVER_URL` for the web app. To test multiplayer, copy the room link from the lobby and open it in a different browser or a private window; tabs sharing the same browser profile resume the same player.

```bash
npm run build
npm test
```

Format all source files, including the inventory concept, with `npm run format`. Use
`npm run format:check` to verify formatting without changing files. Generated build
output and installed dependencies are excluded.

## What works

- Create a private room at `/room/<uuid>`, optionally with a password. Players can rejoin with a browser session stored in `localStorage`; one browser profile cannot occupy multiple rooms or tabs at once.
- In the lobby, edit avatars, chat, configure cards and game timers, assign co-hosts, transfer leadership, mute players, and remove players. General game settings remain viewable during the match.
- Configure suspect, item, and place cards, including custom cards. The server deals private hands and keeps the solution private until it becomes available through the Case File.
- Confirm initial clues, make guesses, answer in turn order, show matching evidence privately, and review each result. Configurable timers handle guesses, responses, acknowledgments, card reveals, and disconnects; the guess timeout can skip a turn or make a random guess using any partial selection.
- Make a final accusation at any time or only on your turn, according to the room setting. Accusations made during a guess wait until its result is shown. Correct accusations may earn a podium place; wrong accusations eliminate the player. Depending on settings, a former player's cards are revealed or a bot answers future guesses.
- Finish with a podium of up to three places. Eligible correct accusers rank first; if places remain when everyone is out, wrong accusers rank ahead of players who left or were removed. The configured tie-breaker ranks wrong accusations by recency or by cards correct. Correct accusers outside the podium receive an honorable mention.
- After the final accusation presentation, the host can start a new room with the same settings and card setup. Other players can join that new room through Play Again.
- Open detective notes over the game, switch among card categories, and manually mark each player or crime cell as no, yes, or unknown. Notes are saved privately on the server and in browser storage for that room and player. The separate My Cards panel keeps the player's private hand available throughout the game.
- Chat freely in the lobby and after the game, with a choice between text and catalog emotes. During the game, players who have not accused send emotes; players whose accusations have been announced send text or emotes visible only to other players who have accused. All messages appear in one timeline for eligible viewers. Player messages are delivered live without server history. Structured case announcements are shown in the same timeline; lasting case events, including revealed cards, remain available after reconnection.

Chat emote files live in `apps/web/public/emotes/`. Their public paths are listed in `packages/protocol/src/emotes.json`, which is shared by the client and server. Each entry is a path such as `/emotes/smile.webp`.

## Avatar assets

Colors and items live in the shared [avatar catalog](packages/avatar-catalog/README.md). Add image files under `apps/web/public/avatar/` and record their `iconUrl` and `wearUrl` in the catalog JSON. `background` is an equipment slot rendered behind the penguin. Run `npm run avatar:check` after editing the catalog; the standalone inventory concept uses the same data and images.

## Graphic credits

The medal images in `apps/web/public/ui/medals/`, `apps/web/public/ui/accusation.svg`, and `apps/web/public/ui/gear.svg` are Twemoji graphics by Twitter, Inc. and other contributors: `1stPlace.svg` ([1f947.svg](https://github.com/twitter/twemoji/blob/master/assets/svg/1f947.svg)), `2ndPlace.svg` ([1f948.svg](https://github.com/twitter/twemoji/blob/master/assets/svg/1f948.svg)), `3rdPlace.svg` ([1f949.svg](https://github.com/twitter/twemoji/blob/master/assets/svg/1f949.svg)), `medal.svg` ([1f3c5.svg](https://github.com/twitter/twemoji/blob/master/assets/svg/1f3c5.svg)), `accusation.svg` ([1faf5.svg](https://github.com/twitter/twemoji/blob/master/assets/svg/1faf5.svg)), and `gear.svg` ([2699.svg](https://github.com/twitter/twemoji/blob/master/assets/svg/2699.svg)). Copyright 2019 Twitter, Inc. and other contributors. These graphics are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see the [Twemoji graphics license](https://github.com/twitter/twemoji/blob/master/LICENSE-GRAPHICS). This credit applies only to those graphics.

`apps/web/public/ui/notes.svg` is the [OpenMoji Memo graphic (1F4DD)](https://github.com/hfg-gmuend/openmoji/blob/master/color/svg/1F4DD.svg) by [OpenMoji](https://openmoji.org/), the open-source emoji and icon project. It is licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). This credit and license apply only to the note graphic.

`apps/web/public/ui/folder.svg` for the Case File tab came from [SVG Repo](https://www.svgrepo.com/svg/229838/folder). The source was supplied as CC0; this link records its provenance without adding visual credit to the site.

`apps/web/public/ui/keyboard.svg` came from [SVG Repo](https://www.svgrepo.com/svg/529658/keyboard), which lists it under the [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/). This link records its provenance without adding visual credit to the site.

`apps/web/public/ui/emote.svg` came from [SVG Repo](https://www.svgrepo.com/svg/447618/emoticon-smile), which lists it under the [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/). Its color and eye geometry were adjusted for this project; this link records its provenance without adding visual credit to the site.

## Current limits

Rooms are stored only in server memory and disappear on restart. Lobby rooms expire after 30 minutes or when empty. An ongoing game pauses after a sustained player disconnect; the host can use a temporary bot or remove that player, or wait for them to return. If everyone disconnects, the game expires after the four-second reconnection window plus ten minutes with nobody online. The host-transfer countdown stops while everyone is offline. Finished rooms expire after five minutes, or immediately when empty. The opening and accusation scenes still use placeholder presentation.

See [architecture](docs/architecture.md) for the boundaries and next steps. The separate inventory experiment remains in `concepts/penguin-inventory`.
