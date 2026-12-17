---
name: portals-pose-tuner
description: Tune procedural animation live inside a Portals web game with the Pose Tuner dev tool — carry tables, grip offsets, recoil shares, forced pose inputs, and a 3D gizmo for bone rotations, bone positions and held-weapon placement, exported as a paste-ready diff or a boneAdjust map. Use when tuning aimWeapon numbers, weapon carry or ADS poses, boneAdjust maps, ragdoll or IK constants, or any hand-tuned animation table; when placing a gun, torch, tool, thrown item or any other held or pickable object in the character's hand; when a game needs createPoseTuner, _portals/dev/pose-tuner.js, attachBoneEditor, targets/fold, tuner.apply, tuner.dt, tuner.table, tuner.attachFreecam, or avatars.onAfterUpdate; and when wiring the tuner's built-in freecam and the no-pause-screen support a tuning session requires.
---

# Pose Tuner

A procedural pose is a pure function of *numbers* (carry tables, grip offsets, recoil shares) and *inputs* (pitch, kick, scoped). No authored clip can be "the" gun-holding animation, because the hold has to survive things a clip cannot know — camera pitch, strafe direction, recoil, scope state. Those numbers get found by running the game and changing them, so the Pose Tuner puts a panel in the running game that binds the live tables the frame loop already reads: a slider mutates the table in place and the very next frame shows it.

Read [references/pose-tuner.md](references/pose-tuner.md) for the full API, the panel reference, and the caveats. It pairs with `$portals-avatars` — bone editing targets a Portals avatar rig, and its export is the `boneAdjust` shape `avatar.animations.load` takes.

## It is a dev tool, not runtime

Portals stamps it into **drafts** at `_portals/dev/pose-tuner.js` (same origin, so the strict game CSP is satisfied) and strips the whole `_portals/dev/` prefix out of **published** bundles. So the import is gated and its rejection caught, or the published game throws on load:

```js
if (new URLSearchParams(location.search).has('poseTuner')) {
  try {
    const { createPoseTuner } = await import('./_portals/dev/pose-tuner.js');
    tuner = createPoseTuner({ title: 'My game', storageKey: 'my-game-tuner' });
  } catch { /* published build — no dev tools */ }
}
```

For local development, download the same bytes from `https://portals.to/portals-sdk/pose-tuner.js` into the project's `_portals/dev/` directory. Files under `_portals/` are managed by Portals and never upload, so the local copy cannot drift into the bundle.

## Wiring

Every touch point no-ops when `tuner` is undefined, so these lines can stay in the shipped source:

```js
tuner?.table('HEAVY_CARRY', HEAVY_CARRY);            // bind the live table, mutated in place
aimWeapon(avatar, tuner?.apply(inputs) ?? inputs);   // forced inputs override pitch/kick/scoped
const dt = tuner?.dt(rawDt) ?? rawDt;                // pause / single-step / slow-mo
```

`attachBoneEditor` adds a 3D gizmo for bone rotations, bone positions and held-weapon placement. Its per-frame pass writes bones, so it obeys the same ordering rule as `Ragdoll` and `aimWeapon` — it must run after the mixer tick or be silently overwritten. On Portals avatar SDK 0.42.0+ register it and the ordering is the SDK's promise:

```js
avatars.onAfterUpdate(() => tuner?.boneEditor?.update());
```

## Register every gun and pickable object as a target

Bones are only half of a hold. A weapon's look is its **mount transform** — where it sits in the hand and how it is angled — as much as the arm pose behind it, and the same is true of anything the character picks up: a torch, a tool, a thrown object, a carried crate. Those live in game tables, not on the skeleton, so the gizmo reaches them through `targets`. Register **every** weapon and pickable prop the game can hold; one left out is one whose numbers still have to be guessed by hand.

```js
tuner.attachBoneEditor({
  /* … */
  targets: [
    { id: 'rifleMount', label: 'rifle', mode: 'translate',
      getObject: () => heldWeapon?.model,
      fold: (obj, poseId) => { MOUNTS[poseId].pos.copy(obj.position); } },
    { id: 'rifleAngle', label: 'rifle angle', mode: 'rotate',
      getObject: () => heldWeapon?.model,
      fold: (obj, poseId) => { MOUNTS[poseId].rot.copy(obj.rotation); } },
    { id: 'torch', label: 'torch', mode: 'translate',
      getObject: () => props.torch,
      fold: (obj, poseId) => { PROP_MOUNTS.torch[poseId].copy(obj.position); } },
  ],
});
```

Four rules that make targets behave:

- **`getObject()` is called fresh each time — return the current object, never a captured reference.** Held items get swapped, re-parented and destroyed; a stale handle picks a weapon that is no longer in the hand. Returning `undefined` when nothing is held is fine, the target just is not pickable.
- **`fold` writes the game's table, it does not keep the drag.** The tuner deliberately lets the game re-apply that table on the next frame — the same trick the bones use, and what keeps a drag stable instead of fighting the pose code. A `fold` that mutates the object and writes nothing back snaps to nothing.
- **A target declares one `mode`.** To move *and* rotate the same object, register two entries against the same `getObject`, as above.
- **Bind the table it folds into with `tuner.table()` too.** Sliders bound that way refresh after every fold, so the gizmo and the numbers stay one view of one value — and the drag lands in `Copy changes` with everything else.

`fold` receives `(object, poseId, mode)`, and `poseId` is the panel's selected pose, so one target covers the hip mount, the ADS mount and every other pose as long as it folds into a per-pose table the game reads by that same pose. A table the game keys by its own live state (a two-handed weapon is always in its heavy stance) must resolve that key itself and ignore `poseId` — see the reference.

## Two things the game MUST add while the tuner is on

Both follow from the panel being a DOM overlay: reaching for a slider means leaving pointer lock, and the default behaviour of a normal third-person game turns that into a dead session.

**1. Suppress every pause screen.** A game that pauses on pointer-lock exit, window blur, or Escape covers the viewport and stops the loop the moment you touch the panel — which is the exact frame you were trying to judge. While the tuner exists, keep rendering and skip the overlay entirely. Do not treat a click back onto the canvas as "resume" either; in edit mode that click is a bone pick, and under the freecam a right-drag looks — both are what `tuner.capturing` reports.

```js
function shouldPause() {
  if (tuner) return false;                 // tuning: never pause, never overlay
  return !document.pointerLockElement;
}
if (!tuner?.capturing) resumeFromPause();  // canvas click — a pick, not a resume
```

**2. Wire the built-in freecam.** A pose is judged from angles gameplay never gives you — down the barrel, from the side, behind the shoulder, under the chin. Do not build a fly camera: `tuner.attachFreecam` adds one (WASD flies, Q/E sink/rise, right-drag looks, wheel scales speed, on its own clock so it keeps flying while the game is paused), toggled from the panel's Camera section. The game's part is to stand its own movement down in `onToggle`, so WASD flies instead of walking the character out of the pose, and to call `update()` last in the frame, after every game-side camera write:

```js
const freecam = tuner.attachFreecam({
  THREE, camera, domElement: renderer.domElement,
  onToggle: (on) => controller.setEnabled(!on),
});
freecam.update(); // right before renderer.render(...)
```

The freecam owns right-drag and the wheel while it flies; the bone editor's optional `orbit` callbacks only run while it is off.

## Rules

- The panel is a tuning surface, never a data format. What it produces is a paste-ready diff for the committed source; the committed source stays the source of truth.
- Export diffs are measured against what the code held at bind time, so a persisted edit from an earlier session still reads as changed — nothing tuned can silently fail to make it back.
- Bone rotations export as `boneAdjust` and paste straight into clip registration. Bone **positions** do not — `boneAdjust` cannot bake them, so apply them at runtime.
- The gizmo needs `three/addons/controls/TransformControls.js`, part of the managed Three.js runtime (hosted previews and the managed import map). Without it the editor falls back to sliders, and a failed import says so only in a `console.warn`.
- Bones a later procedural pass rewrites (an IK'd arm, an aim-bent spine) show that pass, not the edit. Tune those through their tables instead.
