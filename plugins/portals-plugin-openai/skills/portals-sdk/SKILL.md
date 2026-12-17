---
name: portals-sdk
description: Use the Portals SDK in a hosted web game for player identity and sign-in, saved progress, casual and private leaderboards, analytics events and the Analytics tab, the player's username and playable avatar, the loading screen, round results, playtest reports, real-world map lookups, screensharing, and the host-owned UI safe area. Use when working with the global Portals object, _portals/sdk.js, Portals.ready, Portals.identity.requestLogin, Portals.player.get, Portals.avatar.openPicker, saveState/loadState, submitScore, getLeaderboard, session.board, private leaderboard links, Portals.track, Portals.loading.done/setProgress, Portals.quit, playerId, session.party or Portals.party (which party a player is in, keeping a party on one team), Portals.reportResult (a round's places and scores), Portals.playtest, Portals.maps (OpenStreetMap places, Wikipedia landmarks), Portals.screenshare, standalone vs room host context, or the top-left Portals controls.
---

# Portals SDK

The `Portals` global connects a hosted web game to the Portals player and host: identity, the player's party, the player's public username and playable avatar, saved progress, casual scores, leaderboard reads, round results, analytics events, the loading screen, and closing the game.

Read [references/portals-sdk.md](references/portals-sdk.md) for the full API, code examples, and the method reference table. It is the official documentation, copied verbatim.

## Wiring

Portals stamps the SDK into every processed preview and published bundle. Include it from the game's own origin, before game code:

```html
<script src="./_portals/sdk.js"></script>
<script src="./game.js"></script>
```

Never download, edit, or bundle `_portals/sdk.js` — Portals replaces the managed copy on every process and publish. TypeScript declarations live at `https://portals.to/portals-sdk/portals.d.ts`; they are not part of the game's files.

## Loading screen

While a game loads, the Portals game page covers it with a loading screen: the game's cover, its name and a progress bar. Tell Portals when the first screen is up and the game appears at once (SDK 1.25.0):

```js
await loadAssets((loaded, total) => Portals.loading.setProgress(loaded / total)); // optional, 0 to 1
renderMenu();
requestAnimationFrame(() => Portals.loading.done()); // once the menu's first frame has drawn
```

- Call `Portals.loading.done()` after the first frame of the menu or game has rendered, for example in the first `requestAnimationFrame` after drawing it. Never call it at script start or when `Portals.ready()` resolves: `ready()` is the SDK's handshake, which settles before anything is drawn, so the player would see a blank game.
- Without `done()`, the loading screen stays about 3 seconds after the game's page loads (30 seconds at most), whether or not the game has drawn.
- `Portals.loading.setProgress(fraction)` is optional and fills the bar. It is safe to call every frame: the value is clamped to 0 to 1, never moves the bar backwards, NaN and non-numbers are ignored, and the SDK passes on a few reports a second. Once a game reports progress, Portals waits for `done()` instead of the 3 seconds (still 30 seconds at most), so a game that calls `setProgress` must also call `done()`.
- Both return nothing and never throw. Calls made before the host answers the SDK are delivered once it does, repeated `done()` calls do nothing, and outside Portals both do nothing. Published games already run SDK 1.25.0; no republish is needed.

## Host UI reserve

Every launched game keeps a trusted Portals controls trigger above the game iframe. The current closed trigger is 44×44 CSS pixels at `left: max(12px, env(safe-area-inset-left))` and `top: max(12px, env(safe-area-inset-top))`; a party badge may extend 4px beyond it. Keep essential and interactive HUD UI outside that top-left footprint. For a top HUD, use `padding-left: calc(max(12px, env(safe-area-inset-left)) + 56px)`; for a left HUD, use the equivalent top inset. A full-bleed non-interactive playfield is fine.

The host control is outside and above untrusted game code. Never try to hide, restyle, intercept, or out-z-index it. Its expanded panel may temporarily cover more of the game and owns focus while open, so pause or otherwise keep gameplay safe until focus returns.

## Rules that are easy to get wrong

- `await Portals.ready()` before reading the player or using any hosted capability. `session.context` is `standalone` on a game page, `room` inside a Portals room.
- Call `Portals.identity.requestLogin()` only from a direct player action such as a button click. Portals owns the sign-in UI — never ask for a Portals password or account credential in-game.
- `playerId` is stable per player *within one game* and deliberately different across games. It is not a Portals account ID and must not be used to correlate a player across games. It is `null` for signed-out players, so always render a fallback name.
- `session.party` (SDK 1.27.0) is the player's Portals party **in this game**: everyone in the party who has the game open gets the same value, so use it to keep a party together, for example sent over `Portals.net` to put a party on one team. It is not the party's join link and differs in every game, so never build invite links from it or treat it as stable across games. It is `null` for a signed-out player in no party, while the rest of the party plays another game, and outside Portals; a player on their own is a party of one, so it never means the player has company. It can be `null` at `ready()` and arrive a moment later, and it changes when the player switches parties: follow `Portals.party.onChange(listener)` (fires once per change, returns an unsubscribe) or read `Portals.party.current()`. `Portals.net` already brings a party into the same session; in a managed match (`Portals.matchmaking.current()` non-null) still call `net.join()` with no channel.
- `Portals.player.get()` reads the current public profile — `username` without the `@`, and `avatar`, the playable look saved on the Portals `/avatar` screen. `avatarUrl` is only a 2D profile image; never load it as a 3D character. Both are `null` for a guest. The first signed-in read is cached for the game load, so call it again after `requestLogin()`.
- `Portals.avatar.openPicker()` opens the trusted global avatar UI from a direct click and resolves to the refreshed profile once the player saves; **Cancel** rejects. It is unavailable in the editor preview — catch the rejection, keep the preview playable, and verify the flow in a published host. Games never read inventory or equip items by ID; `avatar.wearables` is render data, not ownership proof.
- Saved state must be JSON-serializable and at most 64 KB encoded. Signed-out players cannot save; `loadState()` returns `null` when nothing is saved. Version the shape (`schemaVersion`) when it may change.
- Saves require sign-in; scores do not. A signed-out player (`playerId === null`) may post a score only with `{ name }` — 1 to 24 characters, collected by your game — and the submission is rejected without it. The option is ignored for a signed-in player, whose Portals profile name always wins. That name is all the board shows for the row: no avatar, no profile link. It reaches a public board exactly as typed, so constrain the input rather than accepting free text. A score mode is lowercase letters, numbers, and hyphens, max 32 characters, defaulting to `default`. `getLeaderboard` takes a limit of 1–100, default 10.
- `submitScore` keeps the player's best score for a mode according to the mode's **ranking**, set in **My Games → your game → Settings → Leaderboard ranking**: **Highest score** (the default), **Lowest score** (golf strokes, moves, mistakes), **Shortest time**, or **Longest time**. Pass `{ replace: true }` as the third argument — `Portals.submitScore(score, mode, { replace: true })` — only when the game's score can legitimately get worse and the new value must replace the stored one.
- A time mode takes elapsed **milliseconds** (`Math.round(performance.now() - startedAt)`) on a dedicated mode. Play once in the editor preview so the mode exists, then set its ranking before publishing — a mode ranks as highest-score until changed. `getLeaderboard` returns raw milliseconds and no ranking, so an in-game board formats them itself; the game page formats a time mode as `m:ss.mmm`.
- Scores are client-reported. Never use them to award currency, paid prizes, access, or any other valuable entitlement.
- The leaderboard works in draft play too — `submitScore` and `getLeaderboard` are live in the editor preview and behind a shared `?draft=` link. Draft play uses a separate draft board, so test a leaderboard before publishing; those scores never reach the published game's ranking, and the published board starts empty.
- A **private leaderboard** is created with the `create_private_leaderboard` MCP tool, or by the creator in **My Games → your game → Settings → Private leaderboards**; share the `?board=<name>` play link it returns: every `submitScore` and `getLeaderboard` in that session goes to that board instead of the public one, with no game change needed. Read `(await Portals.ready()).board` — `null` on the public board — only to label it; both calls also take an explicit `{ board }` (lowercase letters, numbers, hyphens, max 64). Only a board the creator created exists, so never invent a board name: any other key silently plays the public board. A session on a private board cannot read the public one.
- `Portals.track(name, props?)` records an analytics event. It returns nothing, is a no-op outside a Portals host, and throws on an invalid name or props. A name starts with a letter and uses only letters, numbers, underscores, colons, or hyphens (max 64); `portals:` is reserved. Props are optional: at most 20 keys (letter first, then letters, numbers, underscores; max 40) with string (max 256), finite-number, or boolean values. A game gets at most 100 distinct event names and events with a new name beyond that are dropped, so put what varies in props — `track("level_complete", { level: 3 })`, never `track("level_3_complete")`. It needs SDK 1.14; a game published earlier must be published again.
- Sessions, active and new players, and play time are recorded automatically for every published play — do not re-implement them with `track`. Editor-preview and draft-link events are stored as test events and never count toward the published numbers, so a creator can check their calls in the editor first.
- The **Analytics** tab is in **My Games → your game → Analytics**; link straight to it with `https://portals.to/my-games/web/<gameId>?tab=analytics`. It shows daily sessions and players, each event's count and unique players, a breakdown by one property the creator picks there (it counts events recorded after it is picked, up to 50 values a day, the rest as `(other)`), and the recent individual events, with **show test events** for preview play. Its **ask** box answers a question the charts don't cover (a number, daily trend, breakdown, funnel of up to 5 events, or retention) from the last 90 days of individual events, and each answer uses the creator's plan credits, usually 1. A game may use up to 100 distinct event names, so put what varies in props (`{ level: 3 }`, not `level_3_complete`). Days are UTC, individual events are kept 90 days, and a game records at most 250,000 events a day. Events are client-reported like scores: never use them to award anything.
- Newer APIs are documented in the reference: `Portals.reportResult` (SDK 1.26.0) records who placed where in a round of a party's own session and shows it in the party's Lobby — a game with a server script reports from there with `server.reportResult` instead; `Portals.playtest` (1.23.0) uploads performance while a consenting player is recorded in a draft playtest; `Portals.maps` (1.24.0) looks up addresses, areas and landmarks through Portals, since the game frame cannot call those services itself; `Portals.screenshare` (1.19) shows a creator's or collaborator's shared screen on a Three.js surface on the standalone game page. Like scores, a round result is client-reported: never use it to award anything.
- Every async method can reject — no host, invalid request, missing access, network failure. Catch at the player action that caused it and keep the game playable when an optional Portals feature is unavailable.
- Never put API keys, Firebase tokens, payment details, or signed asset URLs in game code, saved state, score modes, logs, or leaderboard UI.

## Related

- Selling in-game products for Coins — the one sanctioned way to grant a paid entitlement: the `portals-game-economy` skill.
- Real-time multiplayer, text chat, and voice: the `portals-multiplayer-and-voice` skill.
- Authoritative server-side game logic: the `portals-server-scripts` skill.
- Player avatars in a Three.js game: the `portals-avatars` skill.

## Threaded WASM imports

For an already-built browser export requiring SharedArrayBuffer (including a compatible
Unreal web export), set `"crossOriginIsolation": true` in root `portals.json`, preserve
other manifest fields, push the built directory, and test its hosted draft. Read the
threaded-WASM section in the bundled reference before claiming compatibility. This is
desktop Chromium Document Isolation Policy support, not general Unreal, Safari/Firefox,
or mobile support. No SDK API change is needed. Verify actual frame isolation, worker
shared memory, full game startup and the Portals bridge; never publish just to test it.
The hosting backend and CDN must both have this support deployed.
