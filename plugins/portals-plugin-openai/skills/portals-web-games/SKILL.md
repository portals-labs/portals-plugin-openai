---
name: portals-web-games
description: Build, update, synchronize, configure, and publish browser games on Portals with the portals-web-games MCP server. Use for Portals game projects, portals.to/my-games, pushing or pulling game source, listing media including the trailer and its loop, Portals SDK identity/saves/leaderboards, the loading screen (Portals.loading) and host UI safe areas, Portals.economy Coin microtransactions and product catalogs, Portals.net multiplayer, Portals.voice, Portals avatars, Shop wearable and emote drafts, local multiplayer tokens, and Portals AI Lab image, texture, 3D, speech, sound, or music assets.
---

# Portals Web Games

Use the `portals-web-games` MCP tools for remote Portals state and ordinary workspace tools for local source files.

## Load the platform rules

Before creating or changing a game, read [references/portals-web-games.md](references/portals-web-games.md) completely. Treat it as authoritative for the injected SDK, host-owned UI reserve, Coin products, sandbox restrictions, multiplayer and voice limits, Portals avatar integration, local development, and generated-asset rules. Those instructions are bundled from this MCP project's `src/instructions.ts`.

For the full official documentation on one subsystem, use the dedicated skill instead of guessing at the API:

- `portals-sdk` — identity, the player's party (`session.party`), saved progress, casual scores, leaderboards, host context, the loading screen (`Portals.loading`).
- `portals-multiplayer-and-voice` — `Portals.net` sessions and channels, text chat, `Portals.voice`, dev-token local testing.
- `portals-server-scripts` — a root `server.js` referee for lobbies, ready checks, authoritative countdowns, and kicking.
- `portals-server-sim` — running the game simulation itself on the server: shared physics, snapshots, client prediction, and fallback to host authority.
- `portals-avatars` — Portals avatars, wearables, animation, and the character controller in Three.js.
- `portals-game-economy` — selling in-game products for Coins: the product catalog, `Portals.economy` purchases, and the purchase sandbox.
- `portals-wearables` — making Portals avatar wearables for the Portals Shop: the wearable standard, the rig, budgets, and checking, drafting and submitting them with `validate_wearable`, `create_wearable_draft`, `update_wearable_draft` and `submit_wearable_draft`.
- `portals-emotes` — making emotes for the Portals Shop and playing them in games: the emote standard, limits, where the motion comes from, and checking, drafting and submitting them with `validate_emote`, `create_emote_draft`, `update_emote_draft` and `submit_emote_draft`.
- `portals-playtest-recording` — recording a playtest in a game's draft room and reading it with `list_playtest_recordings` and `get_playtest_recording`: consent, who can read it, 30-day deletion, what caused each lag spike, and the engine's `game.diagnostics`.

## Choose the workflow

### Existing game

1. Call `list_web_games` to resolve the game and confirm its current state.
2. Pull with `pull_web_game_source` before editing unless the user explicitly wants to replace the remote source.
3. Use a dedicated game directory. A pull overwrites matching project files, so never target an unrelated repository root or a directory whose ownership is unclear.
4. Preserve the returned `revision` and pass it as `expectedRevision` to `push_web_game_source`. If the server reports `PROJECT_CHANGED`, stop and reconcile instead of overwriting newer edits.
5. Inspect and test the local build, then push the directory containing `index.html` at its root. Pass the optional `tag` when the user named a label for the push.

### New game

1. Call `create_web_game` and retain the returned game ID and editor URL.
2. Create the game in a dedicated local directory with `index.html` at its root.
3. Implement and test the game using the bundled platform rules.
4. Call `push_web_game_source` with the local game directory, plus the optional `tag` when the user named a label for the push. Relay the returned `share_url` — it lets anyone play the pushed draft immediately, without publishing. Leaderboards work there and in the editor preview, on a separate draft board, so a leaderboard can be tested before publishing.
5. Use `update_web_game_settings` for publishing metadata and media (size the featured image per [Featured image](#featured-image)), including **player support** — `multiplayer` with `maxPlayers` (2–100) and `multiplayerMode` (competitive or coop) for a multiplayer game, or `multiplayer: false` for singleplayer. Publishing requires it, and parties only discover multiplayer games that declare it. Report any remaining publishing requirements returned by the tool.
6. Give the game a trailer and its loop: publishing requires both. See [Trailer and its loop](#trailer-and-its-loop).
7. Publish with `publish_web_game` only when the user asks for the game to go public. Pass the `revision` from the push as `expectedRevision`. The release inherits the draft's label, so pass a `tag` here only to name that release something different.

### Settings-only or discovery task

- Use `list_web_games` before acting when the game ID is not already known.
- Use `update_web_game_settings` without pulling source when the request only changes metadata or media.
- Use `create_private_leaderboard` when the user wants a separate ranking for a tournament, class, or event. Create the board **before** sharing its link — a link naming a board that was never created silently plays the public leaderboard. Give the user the `board_url` it returns; the game code needs no change. Viewing and deleting boards happens in My Games → Settings → Private leaderboards.
- Use `connect_tiktok_analytics` when the user also ships the game as a TikTok mini game with tiktok-native-pack and wants its `Portals.track` events on the Analytics tab. It needs the TikTok app's `clientKey` and `clientSecret` in the game's `tiktok.config.json` and writes `portals.gameId` into `tiktok-native.config.json`; no game code changes. Afterwards tell the user to rebuild and upload the TikTok package and to add `https://portals.to` to the app's request domains in TikTok's Developer Portal. Analytics records only while the game is live on Portals.
- **Player support** (`multiplayer`, `maxPlayers`, `multiplayerMode`) is settable through `update_web_game_settings`. Portals uses the values live at the last publish, so tell the user a publish is needed for players to see a change (the exception is a game published before the declaration existed: declaring it puts it on the party row on save). **Matchmaking profiles** (managed lobbies) are not settable through the tool, and My Games does not expose a form for them yet — they are written through Portals' authenticated project-settings API. Say so plainly instead of pointing the user at a settings page that lacks the section.
- **Remixing** (`remixable`) is settable through `update_web_game_settings` by the owner only. On, any signed-in player can start their own project from the game's published release (paid games: only players who bought it). New games start on; games created before remixing existed start off unless the Portals team published them. It applies immediately, needs no republish, and does not re-run the listing review. Portals ThreeJS Engine games can't be remixed yet.
- **Latency-sensitive multiplayer** (region-based servers for fast-paced games instead of the default one worldwide US room) is not settable through `update_web_game_settings` — direct the user to the toggle on the game's settings page at portals.to/my-games. The `portals-multiplayer-and-voice` skill explains the routing.
- Use `list_playtest_recordings` and `get_playtest_recording` when the user asks how a playtest went or what caused lag in one. Only the person who started a recording can read it, so these work only when the MCP is signed in as that person. The `portals-playtest-recording` skill covers recording one and reading the results.
- Do not mutate source or settings when the user only asks to inspect or explain.

### Coin product workflow

When the user asks for Coin microtransactions, configure the draft catalog yourself as part of the build. Do not send them to My Games to duplicate ordinary setup:

1. Call `list_web_games` when the game ID is not already known, then `get_game_economy_catalog` before writing code or naming a SKU.
2. If the user did not specify every product field, form a small coherent proposal from the requested game design and report the SKU, pricing, kind, grant, and limit assumptions. A new SKU and its kind are permanent catalog identity choices, so confirm those two fields before the first upsert; price, copy, grant, limit, and icon can be revised later. The agent still performs the catalog writes after confirmation.
3. Call `update_game_economy_catalog` with `action: "upsert"` and the returned `draft_revision`. An upsert replaces every field, so preserve intended existing values and use the new revision for the next product. Use `retire` only when permanent withdrawal is explicitly intended.
4. Implement the game against those exact SKUs and build its shop display from `Portals.economy.getCatalog()` rather than hardcoding product prices.
5. Use `test_game_economy_purchase` to exercise success, cancellation, insufficient balance, retryable failure, consume, and refund/revocation handling in the simulated purchase sandbox. The tool creates a fresh operation ID per action, so verify consume idempotency separately in game code or automated tests by repeating the same gameplay event ID.

Catalog tools only change the owner's draft. Portals review and an explicit owner publication are still required before products reach players; never publish merely to finish setup.

## Authentication

Let the server reuse `PORTALS_ACCESS_KEY` or saved credentials first. Call `authenticate` only when the other tools report that authentication is required. Never print, copy, or commit access keys.

## Build rules

- Keep `_portals` SDK files platform-managed. Follow the reference for the limited local-development exception.
- Keep essential and interactive HUD elements out of the host-owned top-left reserve. The current trigger is 44×44 CSS pixels at the larger of 12px and the matching device safe-area inset. Use `padding-left: calc(max(12px, env(safe-area-inset-left)) + 56px)` for a top HUD or the equivalent `padding-top` expression for a left HUD. The playfield may remain full-bleed.
- Default to proposing or adding a lightweight `Portals.net` feature when it suits the game. Respect the user's explicit choice to omit multiplayer.
- Call `Portals.loading.done()` once the game's first screen has drawn (in the first `requestAnimationFrame` after rendering it, never at script start or when `Portals.ready()` resolves), so Portals shows the game at once instead of after a guessed hold. `Portals.loading.setProgress(0 to 1)` optionally fills the loading bar while assets load; a game that reports progress must also call `done()`. The `portals-sdk` skill has the details.
- Handle rejected SDK promises and unsigned-player states.
- Never use client-reported scores or peer messages for valuable entitlements.
- Keep runtime assets inside the pushed bundle and reference them with paths relative to `index.html`; published games cannot load arbitrary CDN assets.
- Remove `window.__PORTALS_DEV__` tokens before committing or pushing.

## Featured image

The featured image (`featuredImagePath` on `update_web_game_settings`) is the game's thumbnail on every play-page card, the Portals Picks hero, and the game's detail page. Every one of those crops it to fill the frame, so an image in the wrong shape loses content silently.

- **Make it 16:9 landscape, 1920×1080.** 1280×720 is the minimum; anything smaller looks soft in the hero. JPEG or WebP keeps it light. Portrait, square, or ultrawide images are cropped at the edges, not letterboxed.
- **Keep the subject in the center.** The hero shows it at 2:1 on tablets, which trims about 5% off the top and bottom, and the secondary Picks cards show it at 16:10, which trims about 5% off each side.
- **Leave the bottom third and the corners quiet.** The hero lays a dark gradient over roughly the lower 45% and puts the title, creator, and play button on top of it. Cards put player-count, friend, and rating badges in their corners. Do not put the title or other important detail there, and do not bake the game's title into the image, because Portals already renders it.
- **`generate_image` always returns a 1:1 square.** Prompt for a wide scene with the subject centered and empty margin above and below. Then crop the middle 16:9 band locally (1024×576 from the 1024px square) before passing the file. A real gameplay screenshot captured at 1920×1080 is usually sharper than a cropped generation.

## Trailer and its loop

Publishing requires a trailer and the loop for its current window, for a first publish and for every update of a live game; `publish_web_game` refuses with `TRAILER_REQUIRED` or `TRAILER_LOOP_REQUIRED` otherwise. The trailer is the one video in the gallery. Its loop is six muted seconds of it, plus a still of the first frame, which Play autoplays on the game's card; without one the card shows only the featured image.

1. **Add the trailer** with `update_web_game_settings` `galleryPaths`: an MP4 (H.264) or WebM of real play, up to 100 MB, at most one video. `galleryPaths` replaces the whole gallery, so pass the screenshots again with it. A new trailer has no loop.
2. **Add its loop** with `set_trailer_loop`. It cuts the window with ffmpeg on this machine, uploads the loop and still, and Portals checks and binds them as it does loops made in My Games. Pass `trailerPath` with the file you just uploaded to skip downloading it. If ffmpeg is missing, the tool returns the install command: tell the user rather than skipping the loop.
3. **Choose the window.** A new trailer's window starts at 0:00 and stays where it was last set unless you pass `start` in seconds, and many trailers open on a logo, title card, menu or fade. Look at the trailer first, for example as contact sheets of a frame every two seconds, 40 seconds a sheet, read left to right: `ffmpeg -i trailer.mp4 -vf "fps=1/2,scale=320:-2,tile=5x4" sheet-%d.jpg`. Start where the game is being played, with motion that reads at card size and without sound, and avoid text-heavy moments and cuts to black. Six seconds must fit, so Portals moves a later start back.
4. **Check it.** `list_web_games` reports `trailer_loop`: `state` is `ready` and `window` is the one you chose. A new trailer or a moved window needs `set_trailer_loop` again; calling it for a window that already has its loop changes nothing. Play shows the loop once the game is live and its listing approved (`shown_on_play`).

## Generated assets

Generated assets spend account credits and cannot be undone. Generate only when the user requested the asset or approved that part of the work.

1. Call `list_generated_assets` before paying to regenerate something reusable.
2. Save outputs inside the game directory with a push-compatible `outputPath`.
3. For 3D jobs, continue with `check_3d_model_task` until the file is actually saved; a task ID is not a completed model.
4. Use `list_voices` before speech generation when the voice is not specified.
5. Push the saved local asset with the rest of the game bundle.

## Finish safely

- Run the project's relevant local checks before pushing when they are available.
- Summarize the game ID, local directory, resulting revision, and editor/share/play URLs returned by the tools. `get_web_game_share_link` re-fetches the shareable draft link when it is needed outside a push.
- Distinguish a successful source push from publication. A push only updates the private draft; `publish_web_game` is what releases the build to players and lists the game.
- Treat publishing as an explicit user decision — never publish to finish a build task. It is capped at 10 per day, it replaces what live players get, and this MCP cannot unpublish. When `publish_web_game` returns a checklist of missing metadata, fill it with `update_web_game_settings` and report what changed before retrying.

## Tag a build

Both `push_web_game_source` and `publish_web_game` take an optional `tag`: a one-line label of 1–64 characters that Portals shows on the game's page at portals.to/my-games. Use it to make a build identifiable — `"wip-boss-fight"`, `"boss-fight-v2"`, `"1.4.0"`, a milestone name.

- Pass a tag when the user named one or asked for the build to be labelled. Never invent a label they did not ask for, and never guess a version number.
- **A push labels the draft.** The label describes the source now in the project, so a push without a tag clears the label the previous push left. Tag every push in a labelled series, or the label disappears on the next one.
- **A publish labels the released version, and inherits the draft's label when it passes no tag of its own.** So tagging the push is enough for the label to follow the build all the way to the live release; pass a tag on the publish only to name that release something different.
- The release label belongs to one version. A later publish does not keep it — it takes its own tag, or whatever the draft is carrying then.
- Report the `tag` the tool returns, not the one requested. It answers with what Portals actually stored, which is what a retried call already holds and what inheritance resolved to.
- A rejected tag fails the whole call with `INVALID_PAYLOAD` — nothing is pushed or released. Shorten a long or multi-line label, or drop it, and call again.
- A GitHub sync applied at portals.to/my-games replaces the whole source and clears the draft label, so a publish after one is unlabelled unless it passes its own tag.
- Nothing else consumes the label: it is developer-facing bookkeeping, never shown to players and never used for discovery or versioning.

## Threaded WASM imports

For an already-built browser export requiring SharedArrayBuffer (including a compatible
Unreal web export), set `"crossOriginIsolation": true` in root `portals.json`, preserve
other manifest fields, push the built directory, and test its hosted draft. Read the
threaded-WASM section in the bundled reference before claiming compatibility. This is
desktop Chromium Document Isolation Policy support, not general Unreal, Safari/Firefox,
or mobile support. No SDK API change is needed. Verify actual frame isolation, worker
shared memory, full game startup and the Portals bridge; never publish just to test it.
The hosting backend and CDN must both have this support deployed.

## Draft game changelogs

After a verified game update, use `list_web_game_changelog` to inspect existing entries and
`save_web_game_changelog_draft` to prepare concise player-facing notes. Include only changes
actually implemented and checked; omit internal infrastructure and security details. Use a
creator-provided version or a descriptive release name, never an invented version number.
Choose one stable `entryId` for a new draft with `expectedRevision: 0`, retain both for retries,
and use the returned revision for later edits. On `CHANGELOG_CHANGED`, read and reconcile.
The tool saves a private draft only; it cannot edit published entries. Give the creator the
returned review URL. They review and publish the entry in My Games → Changelog separately
from publishing the game. Never claim that saving a draft or releasing a game publishes notes.
