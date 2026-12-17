---
name: portals-playtest-recording
description: Record a playtest of a hosted Portals game's draft and read the results with list_playtest_recordings and get_playtest_recording, meaning each consenting participant's device, frame rate and lag spikes with the engine and game work that caused each, and their notes. Use when running or analysing a playtest, asking what caused lag, stutter or a freeze in a hosted game, the Record switch in the Portals controls, playtest consent, access or deletion, performance batches, spikes, spans and marks, or the Portals ThreeJS Engine's game.diagnostics API (mark, span, recording).
---

# Portals Playtest Recording

Portals can record a playtest of a hosted game's draft. For each participant who agrees, it records
their device, their frame rate, every lag spike with the work that caused it, and the notes they
send. The person who started the recording reads it with `list_playtest_recordings` and
`get_playtest_recording`.

## Record a playtest

The agent cannot start or stop a recording, answer for a participant, or send notes: people do
that in the room. When the user wants to record, tell them these steps.

1. Push the build with `push_web_game_source`. Recording happens in the game's **draft room**: the
   editor preview (`portals.to/editor/<gameId>`) or the draft link (`share_url` from the push, or
   `get_web_game_share_link`). A published game's page is not recorded.
2. Open the draft room signed in as the game's owner or a collaborator admin (the creator side).
   Open the **Portals controls** (the button at the top left of the game) and switch **Record** on.
   Draft-link holders and guests can be recorded but cannot start or stop it.
3. Everyone in the room sees that recording is on, whether or not they agree. Each participant is
   asked on a consent card that names who is recording, what is recorded, who can see it (only that
   person) and for how long (30 days after it stops), and answers **record me** or **don't record me**.
4. Participants who agreed can send notes with the note button in the Portals controls, up to 500
   characters each. Each note is stamped with the time, so it sits on the same timeline as the
   performance.
5. Switch Record off when the playtest ends. One recording runs per draft room at a time, and a
   recording stops by itself after 4 hours.

## What is recorded

Only participants who agreed are recorded. Declining records nothing about that participant, and
their game uploads nothing.

- **Device**: renderer (`webgpu` or `webgl`), GPU, browser, platform, CPU cores, memory, screen size
  and pixel ratio, refresh rate.
- **A performance batch about every 10 s**: frames shown and fps; the frame-to-frame interval at
  p50, p95, p99 and max; the engine's CPU and GPU time a frame; the share of the screen's resolution
  drawn; time the page was hidden (hidden frames are never spikes); the lag spikes, up to 20 a batch,
  worst first; the game's and engine's marks, up to 100; long tasks on the page's main thread, up to
  50; errors, up to 20; and the multiplayer round trip when Portals measures it.
- **Spikes**: a shown frame whose interval is at least 2.5 times the median of the last 2 s and at
  least 20 ms (each batch's `thresholds` say what applied). A spike carries its `spans`, the engine's
  and the game's work in that frame in ms, and its `marks`, the events in the 2 s before it.
- **Notes** the participant sends.

Nothing else is recorded: no voice, chat, video, screen, input or game state.
`categories.voice` is always false; Portals does not record voice.

**Which games.** The Portals ThreeJS Engine records and uploads the batches for every engine game,
with no game code needed. A game on another stack uploads no batches of its own, so its recordings
hold the participants and their notes, unless the game reports batches itself with
`Portals.playtest.report` from the Portals SDK, in the schema below.

## Consent, access and deletion

- **Every participant is asked**, and only their own answer counts. A game cannot answer for a
  player, and `game.diagnostics.recording` stays false for a player who declined.
- **A participant is one client, one browser tab.** A player with the game open in two tabs is two
  participants with the same name, each asked and recorded on its own.
- **Only the person who started a recording can read it**: not the game's owner unless they started
  it, not collaborators, not participants. These tools read with the access key the MCP server is
  signed in with, so it must be that person's own; with any other account the recording reads as not
  found.
- **Portals deletes a recording 30 days after it stops**, with everything in it. While it runs, its
  deletion date is 30 days after the 4-hour limit, and it moves to 30 days after the stop when it
  stops. A deleted recording is gone, and the tools refuse one that is past its date while its data
  is being removed.

## Mark and time game work with `game.diagnostics`

Engine games label their own work, so a spike says what the game was doing. On the game context,
beside `game.render` and `game.network`:

```ts
game.diagnostics.mark(name: string, detail?: string): void   // an event at this moment
game.diagnostics.span<T>(name: string, work: () => T): T     // time synchronous work in this frame; returns work's result
readonly game.diagnostics.recording: boolean                 // this session is recorded and this player agreed
```

```js
export default (game) => {
  game.onFrame(() => {
    // Recorded as game:ai.think in any spike it lands in.
    game.diagnostics.span('ai.think', () => updateEnemies())
  }, 'pre-simulation')

  function startWave(wave) {
    // Recorded as game:wave-start in the marks before a spike.
    game.diagnostics.mark('wave-start', `wave ${wave.number}`)
    // Build a costly detail only when it is recorded.
    if (game.diagnostics.recording) game.diagnostics.mark('wave-layout', describeLayout(wave))
  }
}
```

- The engine prefixes the game's names with `game:`, so `span('ai.think', …)` is recorded as
  `game:ai.think`. Names use lowercase letters, digits, `_`, `.`, `:` and `-`, and the recorded name,
  prefix included, is at most 64 characters: keep a game's own names to 59. `detail` is at most 200
  characters.
- An invalid name throws a clear error in development and is dropped in a hosted build.
- When nothing is recorded, `mark` and `span` cost a branch and no allocation, so leave them in
  shipped code. `span` always runs `work` and returns its result.
- `span` times synchronous work only. For work that runs across frames (a load, a fetch), mark its
  start and its end.
- Mark what explains a spike: a player joining, a level or wave starting, a large spawn, a door or a
  cutscene. Span the game's own expensive steps: AI, pathfinding, procedural generation, a heavy
  `onFrame` callback.

On a local development page, the launch parameter `playtestRecord=1` turns the recorder on without
Portals: `game.diagnostics.recording` is true and the batches are kept on the page instead of
uploaded, readable through the page's `portalsGame` test handle, for local tests and measurement.

## Read the results

1. `list_playtest_recordings { gameId }`: the recordings this account started on the game, newest
   first, with their state, start, stop, duration, participant count and `deletes_at`. Recordings
   past their deletion date are left out and counted in `expired_hidden`.
2. `get_playtest_recording { gameId, recordingId }`: the overview, summary first.
   - `recording`: state, who started it, start, stop, duration, `deletes_at`.
   - `timing`: which clock the times are on (below).
   - `participants`: each with its `key`, a `label`, a `headline`, `device`, `clock_offset_ms`,
     `performance` (fps, `interval_p95_ms`, `interval_p99_ms`, spikes, `hidden_ms`) and its
     `worst_spike`. A name two participants share is numbered in the order they agreed (`Ana #1`,
     `Ana #2`): usually one player in two tabs. Keep them apart when reporting.
   - `worst_spikes`: the worst across all participants, each with a one-line `cause` (its largest
     spans), its `spans` largest first, and its `marks` with `before_ms`.
   - `notes`: every note in time order, with who sent it.
3. `get_playtest_recording { gameId, recordingId, participant, afterSeq, limit }`: that participant's
   batches, verbatim, in `seq` order. `participant` is a `key` or `label` from the overview, or a
   display name when only one participant has it. The first page leads with the participant's five
   worst spikes.
   Pass `next_after_seq` as `afterSeq` until it is null; `limit` is 1–50 (default 20).
4. An answer holds about 40,000 characters. A batch page holds fewer batches than `limit` when they
   are large, and anything else that did not fit is listed under `omitted` with the call that reads
   it: `notesAfter` continues the notes.

Times come twice: `t` is the offset from the recording's start (`+mm:ss.s`) and `at_ms` is epoch
ms. Each participant's device stamps its own spikes, marks, batches and notes. Where Portals measured
that device's clock, `clock_offset_ms` is Portals' clock minus the device's, and every `t` and
`at_ms` the tools give is moved onto Portals' clock (device time plus `clock_offset_ms`), so
participants line up on one timeline. Where it is null, that participant's times are their device's
own clock, which can be off. The `timing` field says which applies. Verbatim batches always keep the
device's clock: add `clock_offset_ms` to compare their raw times with the rest.

### What caused the lag

- Start from the summary and `worst_spikes`. A spike's `interval_ms` is how long that frame took to
  show; its spans say where the time went, and its marks what had just happened.
- Report what the data shows: the spans and marks, the participant, their device and the time. Do
  not blame work a spike's spans do not contain.
- `cpu_ms` (the worker's work, split into `update_ms` and `render_ms`) close to `interval_ms` means
  the frame waited on the engine and game work. `gpu_ms` is that frame's own time on the graphics
  card, which does a frame's work during the next frame's interval: the card's share of a spike is
  the `gpu.frame` and `gpu.wait` spans it carries (from the frame before). When neither explains it,
  read the spike's `main.longtask` span and that batch's `longTasks` and `errors`.
- Compare participants. A spike on every participant at the same moment is shared work, such as an
  avatar built when a player joins; one participant's spikes alone point to their device. Two tabs
  of one player share a device, so they can slow each other.
- A spike with no spans had no labelled work: suggest `game.diagnostics.span` around the game's
  suspects, or marks for its events, then record again.
- A note near a spike says what the participant felt.

| Span | Work in that frame |
| --- | --- |
| `guardian.build` | building a Portals avatar, as when a player joins or changes what they wear |
| `guardian.merge` | merging avatars' parts into one batch to draw |
| `guardian.clip` | fitting an avatar's animations to its body, the first time that body appears |
| `guardian.load`, `guardian.release` | loading an avatar's files; removing one |
| `guardian.animate` | posing the avatars this frame |
| `pipeline.compile` | building render pipelines for materials drawn for the first time (`count` says how many) |
| `content.read` | reading the game's content, such as models and textures |
| `shadow.still` | redrawing the still shadow maps |
| `network.deliver` | delivering multiplayer messages to the game |
| `game.frame` | the game's own frame callbacks (`detail` is the phase) |
| `game.async` | the game's work after a Portals service or network answer (`detail` says which) |
| `physics.step` | stepping the physics world |
| `animation.update`, `lighting.update`, `scene.present` | the engine's animations, lights, and scene before the draw |
| `render.draw` | drawing the frame (handing it to the graphics card) |
| `worker.request`, `worker.reply` | messages between the game and the page (`detail` is the kind) |
| `worker.other` | worker time no other span covers (`detail` says what was in progress) |
| `gpu.frame` | the graphics card's own time on the frame before, when it ran a whole interval |
| `gpu.wait` | how late the card finished the frame before beyond its own work: it was busy first (another page or app, the browser's GPU process, earlier frames); WebGPU only |
| `gpu.upload` | textures or buffers copied to the card (`count`, bytes in `detail`; "frame before" when carried from it) |
| `gpu.pipeline` | pipelines made on the card's side (`background` in `detail` means the frame did not wait) |
| `main.longtask` | long tasks holding the page's or the game frame's main thread during the spike |
| `playtest.batch` | the recording's own work |
| `game:<name>` | the game's own spans and marks, from `game.diagnostics` |

### Errors

| Code | Meaning |
| --- | --- |
| `NOT_AUTHENTICATED`, `ACCESS_KEY_REFUSED` | Not signed in, or the key was refused: sign in with `authenticate` as the person who started the recording. |
| `PLAYTEST_RECORDING_NOT_FOUND` | It does not exist, someone else started it, or it was deleted. The API cannot say which. |
| `PLAYTEST_RECORDING_EXPIRED` | Past its deletion date; nothing is read from it. |
| `GAME_NOT_FOUND` | No such game for this account; find the `gameId` with `list_web_games`. |
| `PARTICIPANT_NOT_FOUND`, `PARTICIPANT_AMBIGUOUS` | Use a `key` or `label` from the error's `details.participants`. |
| `UNEXPECTED_RESPONSE` | Portals answered in a shape these tools do not read; update the plugin. |

## Batch schema v1

```ts
interface PlaytestBatch {
  v: 1
  seq: number                          // per participant per recording, from 0
  sentAt: number                       // epoch ms, the participant's clock
  window: { from: number; to: number } // epoch ms covered
  device?: { renderer: 'webgpu' | 'webgl'; gpu?: { vendor?: string; architecture?: string; device?: string;
      description?: string }; browser?: string; platform?: string; cores?: number; memoryGb?: number
    screen: { width: number; height: number; dpr: number }; refreshHz?: number }   // first batch, and on change
  frames: { count: number; fps: number
    intervalMs: { p50: number; p95: number; p99: number; max: number }   // frame to frame, as shown
    cpuMs?: { p50: number; p95: number; max: number }                   // the engine's work a frame
    gpuMs?: { p50: number; p95: number; max: number }
    renderShare?: { min: number; max: number }; hiddenMs?: number }
  spikes: Array<{ at: number; intervalMs: number; cpuMs?: number; updateMs?: number; renderMs?: number; gpuMs?: number
    spans: Array<{ name: string; ms: number; count?: number; detail?: string }>   // work in that frame
    marks: Array<{ name: string; at: number; detail?: string }> }>                 // events in the 2 s before
  marks: Array<{ name: string; at: number; detail?: string }>   // events in the window
  longTasks?: Array<{ at: number; ms: number }>                 // the page's main thread
  errors?: Array<{ at: number; message: string }>
  network?: { rttMs: { p50: number; p95: number; max: number }; samples: number }
  thresholds: { spikeMs: number; factor: number }               // what counted as a spike
}
```

A batch is at most 64 KB. Names are at most 64 characters of `[a-z0-9_.:-]`, a `detail` at most 200
characters, and an error message at most 300.
