# Portals Avatars

Source: [https://portals.to/documentation/web-games/guardian-avatars](https://portals.to/documentation/web-games/guardian-avatars) — the official Portals documentation, extended with SDK reference material. Version markers like (0.36.0) name the release a feature first shipped in; a game pinned below that version does not have it. The [changelog](https://portals.to/documentation/web-games/guardian-avatars-changelog) lists every release. Types: [portals.to/portals-sdk/guardians.d.ts](https://portals.to/portals-sdk/guardians.d.ts) — the source of truth for the API. Read it before writing code against a method not shown here.

The avatar is called the **Portals avatar**; **default avatar** describes its base body or fallback. Existing identifiers such as `PortalsGuardians`, `GuardianAvatar`, `guardiansSdk` and SDK download paths retain their spelling for compatibility with existing games.

The Portals avatar SDK renders the same avatars players wear across Portals — body types, skin/hair/eye colour, hair styles, the wearables system, retargeted locomotion clips, facial animation, and a first/third-person character controller with the Portals feel.

It is a Three.js library, not a standalone renderer: you own the scene, camera and render loop, and the SDK adds avatars to it. For sign-in, saved progress, leaderboards and host control, see [Portals SDK](https://portals.to/documentation/web-games/portals-sdk).

Portals stamps the SDK into every processed preview and published bundle. Include it exactly like the [Portals SDK](https://portals.to/documentation/web-games/portals-sdk):

```html
<script src="./_portals/sdk.js"></script>
<script src="./_portals/guardians-sdk.js"></script>
<script src="./game.js"></script>
```

That gives you the global `PortalsGuardians`. Wait for it the same way you wait for `Portals`:

```js
const { PortalsAvatars } = await PortalsGuardians.ready();
```

`ready()` is required — the global exists immediately but its exports are only populated once the module lands. Do not edit `_portals/guardians-sdk.js`; Portals manages that copy. Which SDK version it holds depends on how the game reaches Portals — see [Versions](#versions) for the rules, how to pin one, and how to develop against it locally.

### Importing it instead

The SDK is an ES module underneath — that is how it shares your game's Three.js instance instead of loading a second copy. If your game is already module-based, skip the loader and import it by name:

```html
<script type="module" src="./game.js"></script>
```

```js
import * as THREE from 'three';
import { PortalsAvatars } from '@portals/avatars';
```

Portals writes the import map that resolves `@portals/avatars`, `three`, `three/webgpu`, `three/tsl` and `three/addons/` when it processes the project; you only need to keep it if you are hand-authoring `index.html`:

```json
{
  "imports": {
    "three": "./_portals/vendor/three/three.module.js",
    "three/webgpu": "./_portals/vendor/three/three.webgpu.js",
    "three/tsl": "./_portals/vendor/three/three.tsl.js",
    "three/addons/": "./_portals/vendor/three/addons/",
    "@portals/avatars": "./_portals/guardians-sdk.module.js"
  }
}
```

Note the two files: `guardians-sdk.js` is the classic-script loader, `guardians-sdk.module.js` is the SDK. Mapping the bare specifier at the loader hands the game the wrong file. Both routes load the same module, so mixing them in one project is fine.

Only these Three.js addons are hosted: `controls/OrbitControls.js`, `controls/TransformControls.js`, `loaders/GLTFLoader.js`, `utils/BufferGeometryUtils.js`, `utils/SkeletonUtils.js`, and the bloom set — `postprocessing/EffectComposer.js`, `MaskPass.js`, `Pass.js`, `RenderPass.js`, `ShaderPass.js`, `UnrealBloomPass.js`, `shaders/CopyShader.js`, `shaders/LuminosityHighPassShader.js`. Importing any other `three/addons/*` path fails at runtime.

Types for editor autocomplete: [portals.to/portals-sdk/guardians.d.ts](https://portals.to/portals-sdk/guardians.d.ts).

## Versions

The avatar SDK is released in versions. Which version your game runs depends on how it reaches Portals:

- **Editor and AI builder.** The game is **frozen on the version it was first stamped with**: publishing again, or a newer platform release, never changes the avatar SDK under a working game.
- **Zip import, GitHub build, and pushes from the [editor plugin](https://portals.to/documentation/web-games/editor-plugins) — this plugin.** Each import replaces the whole bundle, so the SDK is stamped at the **current platform release** every time. An unpinned game can change SDK version on any push.

To control the version on every path, pin it in a `portals.json` at your project root:

```json
{ "guardiansSdk": "<version>" }
```

The pin wins everywhere — editor, AI builder, zip imports, GitHub builds and plugin pushes — so the version you developed against is the version that publishes. Pinning a version that was never released fails the publish with an error naming the current release. If you push or import a Portals avatar game, pin it.

The current release, and the Three.js version it is built against, are published at `https://portals.to/portals-sdk/guardians/current.json` as `{ "version": "…", "three": "…" }`. Read it instead of guessing a number; the [changelog](https://portals.to/documentation/web-games/guardian-avatars-changelog) lists what each version changed.

A few releases were cut on two parallel branches, so a higher number does not always contain a lower one: 0.23.0 (`createAvatarFromPlayer`) and 0.26.0 first meet in 0.27.0, and the two branches of 0.36.0 and 0.37.0 (swimming collision, ragdoll, weapon posing, shooter strafing, the shouldered scope, stuck rescue) first meet in 0.39.0. To use features marked with those versions, pin at least the merge release.

### Local development

Every released version is downloadable, so you can develop outside Portals against the exact build your game will run:

```
https://portals.to/portals-sdk/guardians/<version>/guardians-sdk.js
https://portals.to/portals-sdk/guardians/<version>/guardians-sdk.module.js
```

Locally you own the import map (Portals rewrites it to same-origin managed paths when it processes the project). Map `three` to a CDN build matching the SDK's Three.js release, and `@portals/avatars` to the versioned module URL:

```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.178.0/build/three.module.js",
    "three/webgpu": "https://cdn.jsdelivr.net/npm/three@0.178.0/build/three.webgpu.js",
    "three/tsl": "https://cdn.jsdelivr.net/npm/three@0.178.0/build/three.tsl.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.178.0/examples/jsm/",
    "@portals/avatars": "https://portals.to/portals-sdk/guardians/<version>/guardians-sdk.module.js"
  }
}
</script>
```

Then record the same version in `portals.json`. When you push the game to Portals, the known-CDN URLs are rewritten to the managed same-origin runtime and the pin keeps the SDK at the release you tested.

## Load the current Portals player

New accounts start with a white Portals tee, blue jeans and white sneakers. Each piece fits both body types. Players can change them individually, so load their saved look even on a first visit to your game. A guest uses the fallback you choose below.

From avatar SDK 0.65.0, `createAvatar()` and `createNPC()` use that same outfit by default. Replacing a piece and then removing its replacement restores the matching starter piece. You can still supply your own `basicSet`.

`Portals.player.get()` reads the player's active public username and the playable look saved on `/avatar`. `createAvatarFromPlayer()` turns that result into the exact Portals avatar configuration and wearables — or the selected full-avatar asset — in one call:

```js
await Portals.ready();
const { THREE, PortalsAvatars } = await PortalsGuardians.ready();

const avatars = new PortalsAvatars({ scene });
const player = await Portals.player.get();

nameLabel.textContent = player.username
  ? `@${player.username}`
  : player.displayName || "Guest";

let avatar = await avatars.createAvatarFromPlayer(player);
if (!avatar) {
  // Guests and hosts without a saved look get the game's ordinary fallback.
  avatar = await avatars.createAvatar({ bodyType: "female" });
}
```

The result is `null` for a guest, so keep a playable default. Both the profile read and asset load can reject; catch them at startup and use that same fallback rather than blocking the game.

The first signed-in profile is cached for the hosted-game load. If the player changes their look through the SDK picker described below, the picker resolves with a refreshed profile immediately. If they change it in another tab, reopen or reload the game.

After a player signs in, read the profile again — the lightweight object returned by `requestLogin()` does not include the playable avatar:

```js
await Portals.identity.requestLogin();
const signedInPlayer = await Portals.player.get();
const avatar = await avatars.createAvatarFromPlayer(signedInPlayer);
```

`player.avatarUrl` is the 2D public profile image — never pass it to a GLTF loader. The 3D `/avatar` look is `player.avatar`; letting `createAvatarFromPlayer()` load it also routes creator-hosted wearables through Portals' managed same-origin item proxy. See the publishable [`avatar-game` example](https://portals.to/dev/avatar-game/).

Multiplayer avatars: send the public `player.avatar` shape over `Portals.net`, not a private inventory response. Remote players can be rebuilt with `createAvatarFromPlayer({ ...identity, username, avatar })` — it reads only the `avatar` field.

### Let the player change their global avatar

Call `Portals.avatar.openPicker()` from a click or tap. Portals opens its trusted avatar interface over the game, signs the player in when needed, and resolves only after the global `/avatar` look is saved. The result is the refreshed player profile, ready to render:

```js
customizeButton.addEventListener("click", async () => {
  const player = await Portals.avatar.openPicker();

  if (avatar) avatars.removeAvatar(avatar);
  avatar = await avatars.createAvatarFromPlayer(player);
  controller = avatars.createController(avatar, {
    camera,
    domElement: renderer.domElement,
  });
});
```

Choosing **Done** changes the player's avatar across Portals, not just inside the current game. Until then the picker keeps a local draft; **Cancel** discards it. Catch rejection so cancelation, an unavailable host, or a failed save does not interrupt play.

The editor preview intentionally rejects `openPicker()` because it does not open account-wide interfaces. Keep the preview playable on rejection and verify the interaction in a published game host.

The game does not receive inventory, ownership records, account credentials, or a method that accepts wearable IDs. The Portals-owned picker only offers eligible items from the signed-in player's existing Shop inventory, and the save endpoint validates ownership, acquisition source, item type, slots, and compatibility again. A game cannot equip an arbitrary, unapproved, unowned, or sold item by posting a message or calling the SDK.

`player.avatar.wearables` is only a sanitized, render-ready snapshot of what is currently equipped. It is not the player's inventory, proof of ownership, or a marketplace API. The Portals avatar SDK's `wearables.equip()` changes an avatar object inside the game; it does not change the player's global Portals look. Marketplace listing, buying, selling, and inventory browsing are not exposed to games.

## Starter

`game.js`, loaded with a plain `<script src="./game.js">`:

```js
const { THREE, PortalsAvatars } = await PortalsGuardians.ready();

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(60, innerWidth / innerHeight, 0.1, 200);
const renderer = new THREE.WebGLRenderer({ antialias: true });
document.body.appendChild(renderer.domElement);

const avatars = new PortalsAvatars({ scene });

const avatar = await avatars.createAvatar({
  bodyType: 'female',
  skinColor: '#EAAB7F',
  hairColor: '#131110',
});

const controller = avatars.createController(avatar, {
  camera,
  domElement: renderer.domElement,
});

const clock = new THREE.Clock();
renderer.setAnimationLoop(() => {
  avatars.update(clock.getDelta());
  renderer.render(scene, camera);
});
```

`avatars.update(dt)` drives every avatar and controller — call it once per frame or nothing animates. It is also the mixer tick that rewrites every bone local from the clips, so anything that writes bones on top of them — procedural aiming, ragdoll blending, tooling like the [Pose Tuner](https://portals.to/documentation/web-games/pose-tuner) — must run after it or be silently overwritten. That includes the SDK's own bone writers, **`Ragdoll.update()`, `aimWeapon()`, `applyPose()`**: stepped before it, the corpse plays its death clip and the gun never points anywhere. Nothing errors; it just does not work.

From 0.42.0, register such code with `avatars.onAfterUpdate(cb)` (returns an unsubscribe function) and the ordering is the SDK's promise: `cb(dt)` runs after the mixer pass and after controller post-updates, in registration order. On older pinned versions, call it in your frame loop directly after `avatars.update(dt)`.

To find those numbers — carry tables, grip offsets, recoil shares, `boneAdjust` maps — without an edit-and-reload cycle, use `$portals-pose-tuner`: a draft-only panel that binds the live tables your frame loop reads and adds a 3D gizmo for bone and weapon placement.

Since 0.55.2, `createAvatar` prepares idle, walk, run and sprint before it resolves, so the first movement does not wait for a clip download. All walk and run directional clips are prepared too. Optional behaviours and face clips still load on demand; call `avatars.preloadAnimations()` to prepare those behind a loading screen. The default third-person camera frames the avatar on the left; `shoulderOffset: 0` centres it, and a positive offset frames it on the right.

## Three.js is shared, not bundled

The SDK does not ship its own copy of Three.js — it uses the same managed runtime, so the page has exactly one instance and objects the SDK creates work with your own scene graph, raycasters and materials.

Take `THREE` from the SDK rather than loading it yourself. From the classic script it comes out of `ready()`, as above. From a module you can import it directly, since the import map points at the same file:

```js
import * as THREE from 'three';
```

Loading a second copy from a CDN will not work — the game CSP admits no external script hosts — and would break instance checks even if it did.

## WebGPU

From 0.64.0, the avatar draws on three's WebGPU renderer as well as on `WebGLRenderer`. Import the renderer from `three/webgpu`, which Portals hosts beside `three`, and pass it to `PortalsAvatars`:

```js
import * as THREE from 'three';
import { WebGPURenderer } from 'three/webgpu';
import { PortalsAvatars } from '@portals/avatars';

const renderer = new WebGPURenderer({ antialias: true });
await renderer.init();
document.body.appendChild(renderer.domElement);

const avatars = new PortalsAvatars({ scene, renderer });
```

- **Pass `renderer` before the first avatar.** The eyes, merged parts, wearable particles and the shadows of double-sided wearables need node materials on this renderer, and the SDK loads them when it sees the renderer. Without `renderer`, those parts draw grey or not at all.
- **No WebGPU on the device?** `WebGPURenderer` falls back to WebGL 2 by itself, and the avatar looks the same.
- **From a classic script,** take the renderer with `const { WebGPURenderer } = await import('three/webgpu');` after `PortalsGuardians.ready()`. TSL is at `three/tsl`.
- **Keep one copy of three.js.** In a bundler build, leave `three`, `three/webgpu` and `three/tsl` external, as you do `three`. The SDK refuses a renderer from another copy.
- **It needs 0.64.0 or later.** An unpinned zip import, GitHub build or plugin push gets the current release. A game made in the editor, or one that pins an earlier `guardiansSdk`, needs `{ "guardiansSdk": "0.64.0" }` or later in `portals.json` (see [Versions](#versions)). Processing refuses a game that imports `three/webgpu` or `three/tsl` on an earlier release, and names the pin to set.

With a `WebGLRenderer`, or no `renderer`, nothing changes and nothing more loads.

## Assets load through Portals

Portals avatar models, wearables and animation clips live on the Portals CDN. Published games run under `connect-src 'self'` and cannot fetch from another host, so the SDK rewrites asset URLs onto managed same-origin paths that Portals serves for you (`/_portals/cdn/…`, `/_portals/media/…` and, for wearables stored elsewhere, `/_portals/item/…`). This is automatic — pass ordinary Portals URLs and they resolve. A hand-written `fetch()` or `GLTFLoader` call to a CDN URL is not rewritten, so the browser blocks it; let the SDK load the asset, or run the URL through `resolveAssetUrl` first.

Two consequences worth knowing:

- **Thumbnails need the same treatment.** `img-src` is `'self'` too, so run a wearable's `thumbnail` through `resolveAssetUrl` before putting it in an `<img>`:

  ```js
  import { resolveAssetUrl } from '@portals/avatars';
  img.src = resolveAssetUrl(def.thumbnail);
  ```

- **Arbitrary hosts need an item id.** A wearable whose GLB is hosted outside Portals can only be fetched through the item proxy (`/_portals/item/<id>`), which addresses it by inventory item id and serves the item's current catalog model. Equip it as a catalog item (with its `id`) rather than as a bare URL, and set the definition's `portalsItemId` to the real inventory item id: that is the id the proxy reads, while the definition's own `id` is yours to choose and means nothing to the proxy. A raw URL to an unmanaged host logs a warning and is returned unchanged, so the browser blocks it — that is the failure mode to look for when a wearable silently does not appear.

Assets you ship inside your own bundle are unaffected — relative, `blob:` and `data:` URLs pass through untouched.

## Appearance

```js
avatar.setSkinColor('tan');           // preset id or any CSS colour
avatar.setHairColor('#584435');
avatar.setEyeColor('green');
avatar.getHairStyles();               // [{ id, name }]
avatar.setHairStyle('Spiky_Bun');     // null / 'none' for bald
avatar.setFacialHair(null);           // remove
```

Colour setters return `this` and chain. `getHairStyles()` differs per body type — never hardcode the list. `avatar.configure({ … })` applies a whole `GuardianConfig` at once, and `avatar.getConfig()` reads it back — useful for persisting a look with the Portals SDK's save API.

## Wearables

```js
avatar.wearables.registerCatalog(myItems);      // WearableDef[]
await avatar.wearables.equip('basic-tshirt');   // catalog id
await avatar.wearables.equip({ id: 'hat-1', name: 'Cap', slot: 'hat', url: '…' });
await avatar.wearables.unequip('hat');          // by slot or id
avatar.wearables.getEquipped();
```

Equipping replaces whatever occupies the item's slots, hides the body meshes the slot covers, and re-binds skinned wearables to the avatar skeleton. Multi-slot items (dresses, full-body suits) declare every slot they occupy via `slots`. `urlFemale` is used automatically on a female Portals avatar.

Right-hand items get a carry pose and a use action inferred from the item name — an axe swings, a pistol shoots — or set `handItemType` explicitly. Listen for the action with `controller.onItemUse`.

### Animated wearables

Some back wearables — fish-tank backpacks, shoulder pets, rocket packs — carry an animation inside their GLB. From SDK 0.47.0, a back-category item marked animated plays the **first** clip embedded in its GLB, on loop, for as long as it is worn:

- **Items from a player's inventory need nothing.** Portals marks them, and `createAvatarFromPlayer` equips them animated.
- **A wearable your game ships itself** sets `animated: true` on its definition, and can pass `animations` alongside `object` when you load the GLB yourself. A GLB saved with `save_avatar_wearable` whose listing says `animated: true` is equipped the same way:

  ```js
  await avatar.wearables.equip({ id: 'jetpack', name: 'Jetpack', slot: 'back', url: './jetpack.glb', animated: true });
  ```

The animation runs from `avatars.update(dt)` and stops when the item comes off. It only moves nodes inside the wearable, so rig the moving part to its own small skeleton and attach it rigidly under a Portals avatar bone; it cannot pose the avatar. Games pinned below 0.47.0 show these items static.

### Wearables that follow the standard

From SDK 0.49.0, a wearable that follows the [Portals wearable standard](https://portals.to/documentation/web-games/wearable-standard) moves as its file describes, with no game code:

- **Clips play on cue.** Each clip is bound to a trigger (`always`, `equip`, a locomotion state such as `jump` or `run`, or `emote`), and the highest-priority matching clip plays.
- **Extra bones stay the wearable's own.** A cape chain or a tail hangs from the rig bone above it instead of collapsing onto the hips, so its clips move it.
- **Material animation plays per wearer.** Glow, colour and texture-scroll channels animate each player's own copy of the material.

The SDK reads the avatar's state from the body clip it plays. A game that animates the body itself reports it:

```js
avatar.setMotionState('jump');                 // while airborne
avatar.setMotionState('idle', { emote: true }); // during an emote the game plays itself
avatar.setMotionState(null);                   // back to reading the body clip
```

From SDK 0.50.0, capes, skirts, hair and tails swing on their spring chains and bend around the wearer's body. A game only chooses how much to spend on them:

```js
const avatars = new PortalsAvatars({ scene, dynamicsBudget: 512, reducedMotion: player.prefersReducedMotion });
avatars.setWind({ x: 0.3, y: 0, z: 0 });   // a breeze; 1 pushes as hard as a spring's gravity power of 1 pulls
controller.respawn({ position });          // re-seats springs, so nothing stretches
avatar.resetDynamics();                    // the same, after moving an avatar yourself
console.log(avatars.getDynamicsStats());   // joints simulated, and which avatars run full, reduced or off
```

From SDK 0.52.0, a spring with a `center` (VRM's centre space) moves with that node instead of lagging behind it, so a sheet or dress centred on the hips no longer streams out behind a running player; `ghost-sheet.glb` among the templates shows one.

From SDK 0.53.0, a wearable can hide the parts of the body it covers with `PORTALS_wearable.covers`. A costume, robe or pair of gloves then never shows the wearer through it, however the body moves inside it. `avatar.wearables.getCoveredRegions()` reports what is hidden. See [Covers](https://portals.to/documentation/web-games/wearable-standard#covers) in the standard.

From SDK 0.54.0, a wearable can be cloth (`PORTALS_wearable.cloth`): a coarse proxy mesh the SDK simulates against the body, driving the item's own meshes. It runs for the avatars the game controls and those nearest them, within `clothBudget` particles (default 2048). Past that, the item hangs on its springs. `getDynamicsStats()` counts cloth particles and the avatars running it. See [Cloth](https://portals.to/documentation/web-games/wearable-standard#cloth) in the standard.

From SDK 0.55.0, a hat can trim the hair under it instead of hiding it all. With `trimHair: true` (the Portals `trim_hair` flag, which a shop item carries on its model URL), only the hair that would poke through the item goes: the hair it sits over and the hair that falls out below it, a ponytail or the sides of a crop, stay. The SDK works this out when the item goes on, once for each hair style and item, with no cost per frame, and again when the hair style changes. A Portals item that trims also carries `no_hair` for runtimes that can only hide the hair whole, and `trimHair` wins where both are set. The `beanie.glb` template is a snug knit beanie to try it with.

From SDK 0.55.1, every wearable category can select show, trim or hide in the Shop item editor, including hooded tops and robes. Explicit trimming also works for full-body outfits occupying the hat slot; unmarked head-covering costumes still hide all hair by default.

From SDK 0.51.0, particle emitters and ribbon trails run too, from the same triggers, after springs, and under the same quality and reduced-motion settings; `getDynamicsStats()` also counts live particles and trail points. A host that loads wearables itself passes `effectTextures: wearableEffectTexturesOf(gltf)` and `springBones: wearableSpringBonesOf(gltf)` with the descriptor.

Springs run last in `avatars.update(dt)`, after every `onAfterUpdate` bone writer, so they follow ragdolls and aim poses. An avatar you update yourself runs them inside `update(dt)`; call `avatar.updateDynamics(dt)` after your own bone writes instead if you pose bones later.

`createAvatarFromPlayer()` loads a wearable's moving version when the saved look has one; older SDKs load its still version, which is always correct. If your game loads wearable GLBs itself, register the wearable loader plugins and pass the file's descriptor:

```js
import { registerWearableLoaderPlugins, wearableDescriptorOf } from '@portals/avatars';

const loader = registerWearableLoaderPlugins(new GLTFLoader());
const gltf = await loader.loadAsync(url);
avatar.wearables.equipLoaded({ def, scene: gltf.scene, animations: gltf.animations, descriptor: wearableDescriptorOf(gltf) });
```

## Animation

The Portals avatar models ship without clips; clips load from separate GLBs and are retargeted onto the Portals avatar rig automatically, including foreign Mixamo-rigged clips (UE5-mannequin-rigged ones too).

```js
await avatar.animations.load([
  { name: 'idle', url: './anims/locomotion.glb', clip: 'idle', loop: true },
  { name: 'wave', url: './anims/wave.glb', loop: false },
]);
avatar.animations.play('wave', { fade: 0.2 });
```

The character controller drives locomotion states itself. Return `true` from `controller.onBeforeAnimationUpdate` to take over for a frame.

Clips are **declared on every avatar and fetched per GLB, one per behaviour**, the first time something plays one; clips sharing a GLB load together. Standing locomotion is ready when `createAvatar` resolves (0.55.2, see [Starter](#starter)). Crouch, the ledge climb, pick-up, swimming, hand-item overlays, face clips and every opt-in set still download on first use — a game that never swims never downloads the swim clips. `avatars.preloadAnimations()` prepares them all behind a loading screen.

```js
avatar.animations.getNames();             // available — loaded OR declared
avatar.animations.isLoaded('crouchIdle'); // in memory right now
avatar.animations.play('dance');          // false if not loaded yet; starts the fetch
await avatar.animations.ensure('dance');  // explicit load
await avatars.preloadAnimations();        // everything
```

`play()` returns `false` until the bytes arrive and the current pose simply holds — **do not treat a `false` return as an error**. Poll `isLoaded()` or `await ensure()` if you need certainty.

A clip source can also carry `boneAdjust` — corrective Euler XYZ rotations (radians) per bone name, baked into that clip's keyframes when it is registered — to fix a source take that does not suit the rig. It is the map the Pose Tuner exports.

### Clip names

**Always declared** (on every avatar with the default clip set, played by the controller itself):

`idle` `walk` `run` `sprint` `jump` `fall` `land` `roll` `climbTop` `pickup` (for `controller.pickUpItem()`) `swimIdle` `swimFwd` (for `setSwimming()`)

Two 8-way directional sets, used when strafing. The controller picks by speed, so a slow sidestep is a walked one rather than a jog at half rate.

Walk pace — `walk` is forward:
`walkBack` `walkLeft` `walkRight` `walkFwdLeft` `walkFwdRight` `walkBackLeft` `walkBackRight`

Run pace — `run` is forward:
`runBack` `runLeft` `runRight` `runFwdLeft` `runFwdRight` `runBackLeft` `runBackRight`

The run band comes in two public styles (`RUN_STYLES`): `'run4'` (default — a natural forward run, ≈3.6 m/s world) and `'jog2'` (a relaxed ≈2.0 m/s forward jog over the same strafe band). Pick with `new PortalsAvatars({ runStyle: 'jog2' })` or switch live with `await avatars.setRunStyle('run4' | 'jog2')`; every other clip is unaffected. Sprinting always breaks strafing: while the sprint key is held and the character moves, the body turns into the direction of travel and plays the forward sprint — walk and run strafe normally.

Crouch, same idea — `crouchWalk` is forward:
`crouchIdle` `crouchWalk` `crouchBack` `crouchLeft` `crouchRight` `crouchFwdLeft` `crouchFwdRight` `crouchBackLeft` `crouchBackRight`

Right-hand item overlays, fetched when the avatar first holds something:
`carry` `meleeA` `meleeB` `comboA` `comboB` `comboFull` `shoot` `shoot2h` `throw`

**Opt-in groups** — `await avatar.animations.load(ANIMATION_SETS.<set>)`, one GLB each:

| Set | Names |
| --- | --- |
| `emote` | `dance` `celebrate` `cry` `talkGesture` `paper` `rock` `scissors` `holdTorch` |
| `sit` | `sitEnter` `sitIdle` `sitIdle2` `sitIdle3` `sitTalking` `sitNodding` `sitExit` `groundSitEnter` `groundSitIdle` `groundSitExit` `driving` |
| `interact` | `interact` `pickUpHigh` `pickUpLow` `pushEnter` `push` `pushExit` `repair` `drink` |
| `counter` | `counterEnter` `counterIdle` `counterShow` `counterGive` `counterAngry` `counterExit` |
| `unarmed` | `punchJab` `punchCross` `kick` `fightEnter` `fightExit` |
| `hit` | `hitHead` `hitChest` `hitStomach` `hitShoulderLeft` `hitShoulderRight` `death` `death2` |
| `sword` | `swordEnter` `swordIdle` `swordAttack` `swordAttackStanding` `swordExit` |
| `pistol` | `pistolIdle` `pistolAimUp` `pistolAimNeutral` `pistolAimDown` `pistolShoot` `pistolReload` |
| `spell` | `spellEnter` `spellIdle` `spellShoot` `spellExit` `spellDoubleEnter` `spellDoubleIdle` `spellDoubleShoot` `spellDoubleExit` |
| `swim` | `swimIdle` `swimFwd` (already declared by default; kept for older callers) |
| `crawl` | `crawlEnter` `crawlIdle` `crawlFwd` `crawlBack` `crawlLeft` `crawlRight` `crawlExit` |
| `climb` | `climbEnter` `climbIdle` `climbUp` `climbDown` `climbLeft` `climbRight` `climbExit` |
| `acrobatics` | `backflip` `dodgeLeft` `dodgeRight` |
| `locomotionExtra` | `sprintEnter` `sprintExit` `walkFormal` `turnLeft` `turnRight` `idleLookAround` `idleTired` |
| `lean` | `runLeanLeft` `runLeanRight` |
| `crouchTransitions` | `crouchEnter` `crouchExit` |
| `walkCarry` | `walkCarry` |
| `mantle` | `climbUp1m` `getOffWall` `stepUp` |
| `parkour` | `wallRunLeft` `wallRunRight` `wallRunJumpLeft` `wallRunJumpRight` `slideStart` `slide` `slideExit` `vault` `kipUp` `doubleJump` `runFlip` |
| `ninjaJump` | `ninjaJumpStart` `ninjaJumpDouble` `ninjaJumpAir` `ninjaJumpLand` |
| `turn180` | `turn180Left` `turn180Right` |
| `overhandThrow` | `overhandThrow` |
| `swordLight` | `swordLightA`…`swordLightD` + `…Rec` + `swordLightCombo` |
| `swordHeavy` | `swordHeavyA`…`swordHeavyD` + `…Rec` + `swordHeavyCombo` |
| `swordRegular` | `swordRegularA`…`swordRegularC` + `…Rec` + `swordRegularCombo` |
| `swordSpecial` | `swordAerialA` `swordAerialARec` `swordAerialB` `swordAerialCombo` `swordAerialIdle` `swordBlock` `swordDash` `swordGroundPound` `swordUppercut` |
| `meleeCombo` | `meleeChain` `meleeHook` `meleeHookRec` `meleeKnee` `meleeKneeRec` `meleeUppercut` |
| `bow` | `bowNotch` `bowAimUp` `bowAimNeutral` `bowAimDown` `bowShoot` `bowRapidShoot` |
| `shield` | `shieldIdle` `shieldBreak` `shieldDash` `shieldBash` `shieldSprint` |
| `launched` | `liftAir` `liftAirIdle` `liftAirHitLeft` `liftAirHitRight` `liftAirFall` `liftAirFalling` `liftAirImpact` `knockback` |
| `farm` | `plantSeed` `scatterSeeds` `water` `harvest` `pickFromTree` |
| `fish` | `fishCast` `fishWait` `fishHold` `fishReel` `fishReelFailed` |
| `gather` | `mine` `chopTree` `openChest` `bandage` `consume` |
| `idleExtra` | `idleFoldArms` `idleLantern` `idleNo` `idlePhone` `idleRail` `idleRailCall` `surprise` `yes` |
| `lay` | `idleToLay` `layToIdle` |
| `zombie` | `zombieSpawn` `zombieIdle` `zombieBite` `zombieScratch` + 8-way `zombieWalk*` and `zombieRun*` |
| `monster` | `monsterTransform` |

Two traps: `talkGesture` is the body gesture, `talking` is the **face** (`avatar.face.setTalking`); and `climbTop` (the ledge grab, always declared) is not `climbUp` (ladder climbing, in the `climb` set).

Faces are a separate layer:

```js
avatar.face.setEmotion('smile');   // neutral | smile | serious | frown
avatar.face.setTalking(true);      // drive from mic or dialogue state
avatar.face.setAutoBlink(true);    // on by default
```

`setEmotion` and `setTalking` also return early while their clip loads, then apply themselves when it lands.

## Controller

`createController` returns a character controller with WASD movement, sprint, jump, crouch and a first/third-person camera rig. Movement values are clamped to the ranges in `MOVEMENT_LIMITS`.

```js
controller.configureMovement({ walkSpeed: 2, runSpeed: 4, jumpHeight: 1.2 });
controller.toggleCameraMode();
controller.setEnabled(false);      // e.g. while a menu is open
```

Keys are read from the window, and only real text entry (`<input type=text>`, `<textarea>`, `contenteditable`, `<select>`) takes them away from the game — sliders, checkboxes and buttons do not, so a click on a UI control never leaves WASD dead. A focused widget still keeps the keys it natively owns (arrows for a slider, Space for a button); if your own UI keeps focus after a click, blur it on `pointerup`. Held keys are released on `blur` and whenever the page is hidden, so alt-tabbing away never leaves the character running.

**Gravity, stairs and step-downs** (0.26.0). Falling runs at `gravity` 12 m/s² capped at `maxFallSpeed` 12 m/s (both settable in `configureMovement`), and the default 1.6 m jump apex is derived from the gravity — raising it makes the character heavier without also shortening its jump. Drops up to `stepDown` (0.4 m) are walked down while staying grounded, which keeps a run down a staircase from playing the falling clip on every tread; anything deeper falls normally, once the ground loss outlasts `fallAnimDelay` (0.12 s of coyote time).

**Swimming** (0.26.0). A movement mode the GAME toggles at the water's edge — the SDK has no idea where a level's water is:

```js
controller.setSwimming(true, { surfaceY: waterY - 0.2 }); // entered water
controller.setSwimming(false);                            // back on land
```

While on, gravity is off and movement runs at `swimSpeed` (default 1.9 m/s, a `ControllerOptions` field and `configureMovement` key). Space swims up and C dives (programmatic: `setJumpHeld` / `setSwimVertical(-1..1)`); jumping, crouching, the ledge grab and `pickUpItem()` are suspended, while hand items keep working over the swim pose. The `swimFwd`/`swimIdle` clips drive themselves, cadence tracking real speed. `surfaceY` is an optional ceiling the ROOT may not rise above; the root is not at the feet in water — the clips hang the body off it flat and chest-high, so a surface swimmer wants about `waterY − 0.2`, and a full body-depth below that simply submerges it. Omit it for open water. The bottom (`getGroundHeight`) and walls (`resolveMovement`) keep working. Turning it off hands the body straight back to normal physics — sinking to the bottom underwater, falling above it — so toggle exactly at the boundary.

Since 0.36.0 the swimmer collides as that PRONE body rather than as the upright capsule: a horizontal capsule along the facing, `swimRadius` (0.35 m) with `swimReach` (0.55 m) either side of the root. It stops 0.9 m short of a wall head-on, 0.35 m from one it drifts into sideways, and settles a radius clear of the bed instead of half inside it. `SceneCollider` drives this through a `depenetrateSegment` hook it supplies automatically; a hand-rolled collider still gets the widened swept probe, and can implement the hook for the overlap recovery too.

**Touch (mobile).** On coarse-pointer devices the controller automatically adds on-screen touch controls: a virtual joystick (deflection sets the pace), drag-to-look with pinch-to-zoom (pinching fully in enters first person), and semi-transparent buttons — jump, sprint, crouch, camera, the emote wheel (0.57.0) and a fullscreen toggle wherever the browser offers the Fullscreen API (0.45.0; absent on iPhone Safari), plus use/throw while a hand item is held. Control it with the `touch` option (`'auto'` default, `true`/`false` to force, or a `TouchControlsOptions` object — e.g. `{ joystick: 'dynamic' }` spawns the stick under the thumb, `{ buttons: { crouch: false } }` drops a button). Restyle via the `.pa-touch*` CSS classes; `controller.touch.onTap` reports taps that weren't drags, for your own tap-to-interact raycasts. A game with its own mobile UI passes `touch: false` and drives the programmatic input API instead: `setMoveVector(x, y)` (analog, camera-relative), `setJumpHeld`, `setSprint`, `beginPrimaryAction`/`endPrimaryAction` (tap = strike, hold = melee combo), `setCrouch`, `throwItem`.

**Strafing.** By default the body turns to face where it is going, so A/D walk the character left and right rather than sidestepping. Pass `strafe` to hold the camera's heading and slide instead, playing the directional clips by direction of travel:

```js
avatars.createController(avatar, { domElement, camera, strafe: 'always' });
// 'off' (default) | 'always' | 'aim'
controller.setStrafe('aim');   // free until aimed
controller.setAiming(true);    // …which this turns on
```

`'aim'` engages by itself while a `gun` / `gun2h` right-hand item is equipped, so a shooter needs no extra wiring. First person always strafes whatever the mode. Without the directional clips loaded the facing still changes and the forward run clip plays, so this never breaks — it just looks less good.

**Shooter-grade strafing** (0.36.0). Four refinements on the above, all **off by default** so an existing game moving to a newer SDK animates unchanged:

```js
controller.setStrafeTuning({
  collapse: 'auto',            // 'off' | 'hip' | 'aim' | 'auto'
  diagonalTurn: Math.PI / 4,   // turn the body onto a forward diagonal
  sprintCap: true,             // keep the strafe lock while sprinting
  hysteresis: true,            // dead band on the walk/run boundary
});
```

`collapse: 'aim'` folds every diagonal onto the pure sidestep (a gunfight reads better as a clean shuffle, and the diagonal takes swing a held weapon across the body); `'hip'` sends the forward diagonals to the plain forward clip and the back ones to the sidestep; `'auto'` switches between them on `aiming`. Pair `'hip'`/`'auto'` with `diagonalTurn` or the body crabs — that turns the whole body to face its travel, and the live offset is on `controller.diagonalYaw`, which you hand to `aimWeapon` as `diagYaw` and replicate (the body yaw is no longer simply the camera's). `sprintCap` stops Shift dropping the strafe lock, capping off-axis directions at run pace instead. `hysteresis` replaces the single walk/run threshold with a 2.0 / 2.6 m/s dead band.

**Weapon posing** (0.36.0). Hand items give a gun its carry pose and `shoot` overlay; this is the stance on top — aimed grip, one-handed hip point, two-handed waist carry — plus the pitch bend, procedural recoil and barrel aim that no clip can do.

```js
await loadGunPoses(avatar);   // adsPose / hipPose / heavyPose / hipShoot
await avatar.wearables.equip({ ...gunDef, offset: GUARDIAN_PISTOL_GRIP });

// each frame, AFTER avatars.update(dt)
pose = applyPose(avatar, pose, wantedPose(weaponUp, aiming, twoHanded));
aimWeapon(avatar, { pose, lookYaw, pitch, diagYaw: controller.diagonalYaw, kick });
```

`GUARDIAN_PISTOL_GRIP` / `GUARDIAN_TUBE_GRIP` are solved offsets for a weapon authored barrel-down-`+Z`, sights-up, grip-toward-`−Y`; mark the barrel tip with an empty named `muzzle` and resolve it by name after equipping (equip attaches a clone, so a reference to the mesh you handed in points at nothing). `carryFor(slim)` picks `RAIL_CARRY` over `HEAVY_CARRY` for a thin weapon a wrapped arm would look like it was clutching air around. In multiplayer, run every remote body through the same functions from its replicated yaw/pitch/flags — the body is the only aim indicator a peer gets.

**Shouldering a scoped weapon** (0.37.0). `aimWeapon(avatar, { ..., scoped: aiming })` brings the waist carry up to the cheek over ~200 ms: `SCOPE_DEFAULTS` is a destination (hand target, elbow pole, shoulder lift, head follow, its own kick shares) that the existing two-bone solve walks to, and the barrel then tracks the LOOK rather than the torso's share of it. Override with `scope: { ...RAIL_CARRY, ...yours }` — spread a carry in, or the fields you omit fade toward zero. Same flag at both ends of the wire. If two callers pose ONE body in a frame (a killcam rewind plus the live loop), give each its own `driver` string or one advances the ease and the other does not; pass `dt` from a fixed-step loop.

**Where the shot comes from** (0.37.0). `muzzleWorld(avatar)` is the barrel tip for tracers and flashes. For a hitscan use `shotOrigin(avatar, { raycast: collider.raycast, crouching })` and trace TWICE: the camera trace says where the shot is going, a second trace from this origin says whether anything stops it (floor the aim point a stride past the origin, or a crosshair landing behind the barrel fires backwards). A third-person lens sees over cover the barrel is still behind — trace only from the camera and every wall is cover for the other guy. A barrel buried in geometry falls back to the chest, because a ray starting inside a wall meets none of its faces.

**Ragdoll** (0.36.0). A position-based solver on the skeleton, not a physics engine.

```js
const ragdoll = new Ragdoll(avatar, { ...collider.controllerOptions(), bounds: 40 });
controller.setBodyLocked(true);   // or the controller keeps walking the corpse
ragdoll.start({ ...shotKick({ from, point, head }), velocity: controller.velocity });
ragdoll.update(dt);               // in the loop, AFTER avatars.update(dt)
ragdoll.stop();                   // on respawn
```

Spread `controllerOptions()` whole — the extra keys are ignored, and `getGroundHeight`/`raycast` are what land a body on a rooftop and keep one thrown at a wall out of it. Leave `bounds` off for a map with a void. Keep a death clip playing underneath: it holds the bones the solver does not simulate (fingers, jaw, toes). `start()` returns `false` on a rig it cannot drive; tune via `RAGDOLL_DEFAULTS` keys passed as `tuning`.

**Restricting camera rotation** (0.26.0). `cameraLimits` bounds how far the camera can be turned — angles in radians:

```js
avatars.createController(avatar, {
  domElement, camera,
  cameraLimits: { minYaw: -0.6, maxYaw: 0.6, lockPitch: true },  // side-on stage
});
controller.setCameraLimits({ lockYaw: true, lockPitch: true });  // cutscene
controller.setCameraLimits({ minYaw: null, maxYaw: null });      // window off
```

Ranges (`minYaw`/`maxYaw`/`minPitch`/`maxPitch`) bound the camera however it moves, input and SDK camera writes alike; locks (`lockYaw`/`lockPitch`) stop only *input*, so the game can still place the camera for a rail or a scripted pan. `setCameraLimits` changes only the keys you pass, moves a camera already outside a new range to its nearest edge, and survives an avatar swap. Yaw uses `cameraRig.yaw`'s convention — 0 looks along −Z, increasing turns left; pass both ends (one alone means nothing on a circle) and `null` to clear. Movement is camera-relative and the body faces the camera while strafing or in first person, so a narrow yaw window also narrows where the character can walk and face. Custom control schemes should call `controller.cameraRig.applyLookDelta(yawRadians, pitchRadians)` instead of writing `yaw`/`pitch` — that is what gets them inversion, the locks and the limits.

### Ground and collision

Ground and collision are yours to supply — the defaults are a flat floor at `y = 0` and free movement. The quickest way to a level that behaves is `SceneCollider`, which reads collision off the meshes you register:

```js
const collider = new SceneCollider();
collider.add(ground).add(levelGeometry);   // level meshes only, never avatars

avatars.createController(avatar, {
  camera,
  domElement: renderer.domElement,
  ...collider.controllerOptions(),
});
```

It casts against real triangles, so ramps, cylinders and imported geometry work as they look. Call `collider.refresh()` after adding or removing meshes under a registered root, and keep the registered set to level geometry — never avatars or props; every ray is tested against all of it. Since 0.28.0 the collider builds a BVH per registered geometry (a one-time cost at `add()`, ~1 ms per ~1k triangles) and supplies a `depenetrate` hook: a capsule overlap pass, run after the vertical step, that pushes the body back out of walls. Every raycast goes through the BVH too. `capsule: false` in `SceneColliderOptions` turns both off if a huge scene makes the build hitch matter more than wall penetration. Since 0.34.0 the ground probe is capsule-aware: the controller passes its radius to `getGroundHeight`, and the collider answers with a centre ray plus four rim rays, so a landing that is only half on a ledge, a plank gap or a pillar's rim stands on it instead of falling through.

Avatars are solid to each other too (0.34.0, capsule-vs-capsule): every controller and NPC created through `PortalsAvatars` is pushed back out of any other avatar's capsule each frame — players cannot run through NPCs or each other. The push is horizontal only (landing on someone's head slides off) and hidden avatars are skipped. Opt a character out with `collideWithAvatars: false` (a spectator, a cutscene ghost); setups built outside the factory wire the obstacle set with `controller.setAvatarObstacles(() => avatarsIterable)`.

Wiring `raycast` also switches on **camera avoidance** (0.26.0, on by default): the third-person boom shortens when a wall comes between the character and the camera — snapping in, easing back out — and drops to first person when the character's back is against something and there is nothing left to frame, returning to third person once clear. Other avatars never block the view, because `SceneCollider` skips skinned meshes. Turn it off with `cameraCollision: false`, or tune it:

```js
avatars.createController(avatar, {
  camera, domElement: renderer.domElement,
  ...collider.controllerOptions(),
  cameraCollision: { minDistance: 0.7, firstPerson: true, probe: myCameraOnlyRaycast },
});
```

`controller.cameraRig.allowedOccluders` (0.34.0) is a set of objects allowed to hide the player — **empty by default, filled only by the game**: `allowedOccluders.add(mesh)` (or a group, covering its descendants) and that object may come between the character and the camera without the boom pulling in. The camera still refuses to sit *inside* a listed object, so keep it closed and consistently wound; everything not listed pulls the boom in as always.

If you already have physics, pass the four hooks yourself instead:

```js
avatars.createController(avatar, {
  camera,
  domElement: renderer.domElement,
  getGroundHeight: (x, z, y) => terrain.heightAt(x, z),
  resolveMovement: (current, proposed, radius) => world.slide(current, proposed, radius),
  raycast: (origin, direction, maxDistance) => world.raycast(origin, direction, maxDistance),
  checkClearance: (point, radius, height) => world.capsuleFree(point, radius, height),
});
```

`raycast` is what enables ledge grabbing: two rows of rays, one at each shoulder, sweep down across the character's reach, and a surface within 30° of horizontal is a ledge it pulls itself onto. The line between the two rows' hits is the edge it squares up to, so curved and chamfered edges work too.

Two rules keep it deliberate. Both shoulders have to find the ledge, so brushing past a wall never triggers a grab — the cost is that a ledge narrower than the character's shoulders cannot be grabbed at all. And the probe only runs while airborne: the player always jumps (or falls) into a climb, never walks into one. It goes live on the first airborne frame, so pressing jump right at a ledge catches it immediately rather than at the apex. Walls with no reachable top are never climbable, and without a `raycast` nothing is.

Since 0.36.0 the surface grabbed must also be the first thing in front of the character: anything more than 0.25 m taller standing between the two rejects the grab, so a wall is never climbed *through* to reach the roof behind it — including a wall taller than the probe band, or one modelled as a single quad with no top face for the downward rays to find. Lower obstacles (a kerb at the foot of the wall) still let the climb happen. `checkClearance` is the standing-room check at the ledge target, so make it a volume test rather than rays (`SceneCollider` runs a capsule overlap): a ray started inside a single-sided mesh sees nothing.

## NPCs

`createNPC(avatarOptions, npcOptions)` / `createNPCFromUrl(url, extra, npcOptions)` load the same Portals avatar as `createAvatar` (wearables, face, animations — all of it) wrapped in a code-driven `NPCController` instead of player input. The shared `avatars.update(dt)` drives them; nothing extra to call.

```js
const npc = await avatars.createNPCFromUrl(playerLookUrl, { position: { x: 4, y: 0, z: 2 } });
await npc.moveTo({ x: 0, z: 0 }, { run: true });  // promise resolves on arrival (false if superseded/stopped)
npc.follow(player.root, { distance: 2 });          // indefinite; walks when the gap opens, idles when close
npc.lookAt(player.root);                           // smooth idle turn; { instant: true } snaps
await npc.playAnimation('sitIdle');                // fetches the clip if needed
npc.stopAnimation();                               // hand a looping clip back to idle/locomotion
npc.hide(); npc.show();
avatars.removeNPC(npc);
```

Locomotion (idle/walk/run selection, stride matching) is automatic while moving. Gotchas: NPCs keep their spawn height unless you pass `getGroundHeight` (per NPC or SDK-wide via `PortalsAvatarsOptions.npcDefaults`); `playAnimation` of a looping clip owns the body until `stopAnimation()` — for gestures during movement use `npc.avatar.animations.playOverlay()`; NPCs collide with the player and each other by default (0.34.0) — `collideWithAvatars: false` for a walk-through ghost; everything else an avatar can do is on `npc.avatar`.

## Emotes

From SDK 0.57.0 every player has an emote wheel, and games need no code to offer it. `createAvatarFromPlayer()` loads the player's wheel into `avatar.emotes`; a guest, or an avatar you build yourself, gets the starter set every player has (wave, clap, shrug, dance, celebrate).

The character controller draws the default wheel. B opens it, a touch button opens it on phones, the slot numbers pick while it is open, and a pick plays on the player's avatar. Moving, jumping, crouching, using an item or leaving the ground cancels an emote. In first person the camera pulls back to third person for the emote and returns afterwards.

```js
const controller = avatars.createController(avatar, { camera, domElement: renderer.domElement });

controller.setEmotesEnabled(false);   // off during a round…
controller.setEmotesEnabled(true);    // …on again in your lobby
```

Pass `emotes: false` to `createController` for a game with no emotes at all. A game with its own emote UI keeps the rules and drops the wheel's key:

```js
const controller = avatars.createController(avatar, { camera, domElement, emotes: { key: null } });
myButton.onclick = () => controller.playEmote(0);   // by wheel slot, or by key
avatar.emotes.list();                               // the wheel: one entry (or null) per slot
```

The wheel opens over the middle of the game's view. Where the avatars are only part of the page, pass `emotes: { anchor: element }`: it opens centred over that element, moving only as far as keeps it wholly in view.

`avatar.emotes` plays on any avatar, including one the controller does not own — a remote player, or an NPC:

```js
await remoteAvatar.emotes.play(emoteDef);                 // an entry from that player's wheel
await remoteAvatar.emotes.play(emoteDef, { elapsed: 2 }); // one that started 2 s ago
remoteAvatar.emotes.stop();
remoteAvatar.emotes.on('end', (playback, reason) => { /* 'finished' | 'stopped' | 'replaced' */ });
```

### Emotes in multiplayer

From SDK 0.58.0 one call keeps every player's emotes in step over [`Portals.net`](https://portals.to/documentation/web-games/multiplayer-and-voice):

```js
await Portals.net.join();
const sync = syncEmotes({
  net: Portals.net,
  local: avatar,                          // the player's own avatar
  avatarFor: (id) => remoteAvatars.get(id), // your avatar for another player
});
// on leave: sync.dispose(); after rebuilding the player's avatar: sync.setLocal(newAvatar)
```

Each player's emotes play on their avatar for everyone else, and a looping one is announced again every few seconds so a player who joins mid-dance sees it. A player can only show emotes Portals vouched for when they joined — `player.emotes` on the roster — so a peer's message cannot make anyone appear to own an emote they do not have. Messages it sends carry `$portals: "portals:emote"`; your own message handler can ignore them.

An emote plays as a full-body layer over whatever the avatar is doing, so your own clips for a remote player do not have to stop for it to show. From SDK 0.62.0 an emote never takes the avatar below where it stands: the SDK measures how low the body reaches as your game posed it underneath the emote, shoes included, and lifts the emote's pose by as much as it would reach lower. It only ever lifts, so a jump in an emote still leaves the ground, and a knee or a hand that reaches the floor rests on it. Nothing to set up: the ground is wherever your game stood the avatar. One that declares `feet: "planted"` (every starter emote that moves the legs does) keeps each foot where it stood when it began, whatever idle it plays over. A file plays alike on either body: its keys turn each body's own joints the same way, and where its hands meet on the rig it was authored on, as in a clap, they meet on both. A wearable bound to the `emote` trigger of the [wearable standard](https://portals.to/documentation/web-games/wearable-standard) plays along. Emote files follow the [emote standard](https://portals.to/documentation/web-games/emote-standard); one that does not is skipped.

### Props and sound

From SDK 0.59.0 an emote can carry a prop — a flag, a microphone, a guitar — and a sound, and both play with no game code. The prop rides on its bone only while the emote plays. The sound starts with the emote's main clip: it loops with a looping emote and ends when the loop does, and a one-shot's plays through.

Every emote sound plays through `avatars.audio`. The SDK measures each sound on the player's device and plays it at the same loudness (-16 LUFS), so no file can be louder than another. Other players' sounds come from where they stand, at half the volume of the player's own, and only the nearest three are heard at once. The player's Portals setting (everyone's sounds, only their own, or none) and Portals voice chat, which ducks emote sounds while someone else talks, are followed for you. Your game sets the level:

```js
avatars.audio.setVolume(settings.sfxVolume);       // 0–1: your game's own volume control
avatars.audio.setRemoteVolume(0.3);                // others' emotes relative to the player's own
avatars.audio.setMuted(paused);                    // silent while paused; each sound resumes where its emote is
```

Emote sounds go silent on their own while the page is hidden, and come back where their emotes are when it shows again.

A game with its own mixer passes its context and master bus, so its mute and volume apply to emote sounds as well:

```js
const avatars = new PortalsAvatars({ scene, audio: { context: audioContext, destination: masterGain } });
```

`createController()` hears from its camera. A game that renders from another camera, or has no controller, sets the listener itself with `avatars.audio.setListener(camera)`.

Props share one budget across every avatar: the player's own first, then everyone else by distance. Past it, an avatar's emote plays without its prop. The default is 80,000 triangles in 64 draw calls, eight props at the standard's limit, or thirty-two small ones; set `emotePropBudget` to change it. `avatars.getEmoteStats()` shows what props and sounds cost in a frame.

## Many avatars

Every part of an avatar that follows its skeleton — the body, its wearables and anything hung on its bones with `attachToBone` — is drawn as one merged mesh, so a crowd costs a draw per avatar instead of eleven, in every pass including shadows. Nothing to call: it is on by default, and a part you hide, unequip, re-material or move on its bone draws on its own again that same frame and merges back once the avatar settles. If your game changes avatar parts after `avatars.update(dt)`, call `avatars.syncMergedDraws()` before rendering. Raycasts, `getParts()` and your own layers see every part exactly as before: a merged part is only culled from the cameras, never removed. Set `avatar.mergeDraws = false` to keep one avatar's parts separate, or pass `mergeDraws: false` to `PortalsAvatars` to turn it off. `avatars.getMergeStats()` shows what merged.

Avatars out of view are not drawn, and avatars far from the camera draw and animate only what can be seen from there, with nothing to call either: once you create a controller its camera decides, the player's own avatar stays in full, past 8 m an avatar leaves out its mouth interior and poses every other frame, past 24 m its eyes too and poses every fourth, and one out of view beyond 12 m poses every eighth frame. Every avatar keeps its shadow, and an avatar whose detail or `animationStride` you set yourself is left to you. To choose the levels yourself call `avatars.setDetailPolicy({ viewer: camera, ... })` (add `shadows: 'keep'` to keep shadows, `offscreen: 'throttle'` or `'pause'` for avatars out of view); to draw every avatar in full pass `detailPolicy: null` to `PortalsAvatars`.

## Cleanup

`avatars.dispose()` tears down every avatar and controller and releases their GPU resources. Call it when leaving a scene; individual avatars can go with `avatars.removeAvatar(avatar)`, which also disposes that avatar's controllers. `avatars.removeNPC(npc)` does the same for an NPC.

## Anti-patterns

| Do not | Instead |
| --- | --- |
| `import * as THREE from 'https://unpkg.com/three'` | bare `'three'` via the import map, or `THREE` from `ready()` |
| use the SDK synchronously after the script tag | `await PortalsGuardians.ready()` first |
| map `@portals/avatars` at `guardians-sdk.js` | map it at `guardians-sdk.module.js` |
| draw with a `WebGPURenderer` the SDK was not told about | `new PortalsAvatars({ scene, renderer })` before the first avatar, on 0.64.0 or later |
| `new GLTFLoader().load('https://addressables-cdn…')` | let the SDK load it, or `resolveAssetUrl` first |
| `equip({ id: 'x', url: 'https://mysite.com/hat.glb' })` for an inventory item | set `portalsItemId` to the real inventory item id on the definition |
| assume `play()` succeeding means the clip ran | check `isLoaded()` or `await ensure()` |
| forget `avatars.update(dt)` | call it once per frame |
| run `ragdoll.update()` / `aimWeapon()` before `avatars.update(dt)` | bone writers run AFTER the mixer tick, or in `avatars.onAfterUpdate()` |
| `avatar.root.parent = scene` | `PortalsAvatars` adds it for you |
| hardcode hair style ids | `avatar.getHairStyles()` |
| load `player.avatarUrl` as the game character | `Portals.player.get()` then `avatars.createAvatarFromPlayer(player)` |
| copy `/avatar` API calls or account tokens into game code | use the host-mediated `Portals.player.get()` contract |
| build a game-owned global inventory picker or send wearable ids to the host | call `Portals.avatar.openPicker()` from a player action |
