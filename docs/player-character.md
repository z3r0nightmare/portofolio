# Player character: BP-01

Status: **approved by the owner (2026-11-30)**, built in `index.html`. The concept turntable (v3) is the artifact linked from the design chat.

BP-01 replaces the red rover. It is a chonky, super-deformed mech: a model-kit figure in the owner's filament colours, built like the robots on his desk. It is an original design. The chibi-mecha genre (big helmet, faceplate, crest, pauldrons, skirt armour, thrusters) is the mood. No franchise character's exact parts or markings are copied: no V-fin at the classic narrow angle, no red chin with slit vents, no yellow vent slats on the chest, no franchise names or serials.

## Look

| | |
|---|---|
| Height | 3.7 units as modelled, placed at scale **0.9** → about 3.3 in the world (the rover was 2.9). Head ≈ 40% of the height. |
| Silhouette | Chunky: big helmet, wide chest, big pauldrons, short legs, big boots. Reads as a desk figure, not a tall robot. The whole head group is scaled to **0.8 in width** (`head.scale.x = .8`; helmet ≈ 1.33 wide, 1.24 tall), so it sits within the shoulder line instead of overhanging it. |
| Armour | Chamfered plates (extruded rectangles with a one-step bevel) with dark panel lines on their edges. |
| Helmet | Big white helmet (1.66 × 1.24 × 1.4 before the 0.8 width scale). Built by `helmetGeo()`: a subdivided box with **elliptical fillets**: 0.32 on the two upper side edges at the front, growing to 0.6 toward the back, and 0.64 deep along the back. The upper back corners curve away like a real head. **Egg-shaped dome:** from the top of the cheek exhausts upward, the helmet is stretched 1.3× in height and narrows along a superellipse (exponent 1.9). The width never drops below 25%, so the crown ends in a **flat top exactly as wide as the top exhaust**, which sits on it. The back half narrows in depth the same way; the front face stays flat (its outline follows the dome) so the brow, goggle and crest sit flush. The front face and bottom stay crisp. It has a short rear ridge and a **top exhaust**: a raised duct with a black grille of three slats facing forward and two exhaust stubs behind it. |
| Brow | **V-shaped blue brow** (a chevron, 0.14 thick, ±0.64 wide so it stays inside the dome outline): high at the outer corners and dipping to a point in the centre under the crest block. |
| Goggle | A **goggle-shaped black eye area** whose top edge follows the V of the brow (low in the centre, high at the outer corners). Underneath, two angular lobes come to a point over the nose where the mask starts. |
| Eyes | Two lenses at **75% size** with a black margin around them. Canvas texture: a cyan gradient from `#e6fdff` to `#1aa6d6`, horizontal scanlines and a soft white highlight. **Cute** (default): a big rounded angular lens whose **bottom rests on the goggle's lower edge**, like a lower eyelid. **Sharp**: the outline morphs (vertex lerp, 18/s) into a blade along the top (about 0.06 thick on screen), low on the inside and high on the outside, so it reads as a glare under the V brow. Sharp for 1.3 s every 5–9 s, and held while boosting, posing or scanning. Y-scale targets for the other moods, eased at 22/s: happy 0.55, wow 1.12, blink 0.08. |
| Mask | A white **faceplate** that puffs forward but stays sharp: custom faceted geometry, wide on top, with flat cheek planes that angle forward to a sharp centre ridge. The ridge peaks at the nose (0.32 proud of the helmet) and tapers to a short pointed chin. Panel lines run along the creases, with two angled grooves low on each cheek. |
| Cheeks | **Chunky cheek exhausts**: thick white blocks (0.4 wide, 0.74 deep) running from the helmet side forward almost to the mask edge. Vertically they run from just **below the goggle** (they stay clear of the eyes) down to the bottom of the face. Their front profile gives a **sharp jawline**: straight down to mid height, then a 0.4-wide band whose **inner and outer edges both slope parallel to the mask's angled side** (1.2 across per 1 down), hugging the faceplate. The helmet's lower sides taper in by 42% behind them, so no square corner shows. The **front vents** are the main feature: a black panel fills each cheek's whole front face, following the jaw outline with only a 0.035 white border. Seven thick grey slats run down the panel and step sideways along the slanted band. Smaller vents sit on the upper outer face (two slats) and the angled jaw facet (four slats). Behind each block sits a **round side exhaust** (grey ring, black recess, grey inner disc, black core), like the chibi reference. |
| Crest | **Trident**: two long yellow blades spread wide (about 57° from vertical) over a short **red** centre spike, on a red sensor block with a glowing yellow gem. |
| Torso | Blue chest with two raised chest plates and two black grille vents. **Yellow arcade button** as the chest core (glows). Yellow collar, red abdomen. |
| Shoulders | **Blue SG90 servos** as the shoulder joints, under big white pauldrons with a red (right) or blue (left) side strip. Decals: “BP-01” on the left pauldron, a yellow/black caution stripe on the right. |
| Arms | Black joint, white forearm, blue cuff, black fist. |
| Waist and legs | White waist with two front skirt plates (blue strip), side skirts and a back skirt. Black thigh joint, white shin with blue knee guard, red boot with a white toe cap, grey heel thruster. |
| Backpack | Grey thruster pack with two nozzles. **Maker tools** sheathed over the shoulders in place of sabres: a soldering iron (yellow grip, glowing tip) and a screwdriver (red hex grip). |

### Palette

Owner's filament colours only, plus neutrals.

| Part | Day | Night |
|---|---|---|
| Armour | white `#f2f2ee` | same (lit by the moon) |
| Chest, knees, brow, cuffs, servos | blue `#2f6bff` | same |
| Abdomen, boots, crest block | red `#e63b2e` | same |
| Crest, collar, core, side hubs | yellow `#ffc928` | same, core and gem glow stronger |
| Joints, fists, eye slot | black `#161616` | same |
| Panel lines | `#1b1b20` at 55% | neon cyan `#6fe3ff` at 45% (matches the plate grid) |
| Eyes | cyan-white `#eafcff` with a cyan glow | plus a glow sprite and the existing visor spotlight (`head1`) |
| Thruster flames | yellow/orange | same, with an additive glow sprite |

Every colour that changes registers with `tintC()` and `glows` from the `look` section, so `applyTod()` blends it with the rest of the world.

## Rig

```
pilot (root; at the scene origin, rotation.y = V.h; scale 0.9)
└ hips (y 1.02; bob, squash on landing)
  ├ waist, skirts
  ├ legL / legR (hip pivot: rotation.x swing, .z spread)
  │  └ shin (knee pivot: rotation.x bend) → knee guard, boot, heel thruster
  └ torso (rotation.x lean, .y twist)
     ├ chest, core, collar
     ├ servoL / servoR → pauldron, arm (shoulder pivot: .x swing, .z raise)
     │                    └ forearm (elbow pivot: .x bend, .z wave)
     ├ head (yaw / pitch / tilt) → helmet, eye slot + face texture, mask, crest
     └ backpack → nozzles + flames, soldering iron, screwdriver
```

About 90 meshes plus panel-line `LineSegments`. All of it is three.js r128 primitives (`ExtrudeGeometry`, boxes, cylinders, cones, octahedra); there are no imports.

## Animations

All procedural in `step()`. Every pose eases toward its target, so blends are free.

| State | When | What moves |
|---|---|---|
| Idle | speed < 0.5 | Gentle bob, head looks around slowly. After 6 s it turns its head toward the nearest station. Blinks every 2–5 s. |
| Walk / run | ground, speed 0.5 → 13 | Leg swing and knee bend, opposite arm swing, torso twist, hip bob. Cadence from distance: one step per 1.5 units. Lean grows with speed. |
| Glide (boost) | boosting | Leans 0.38 rad forward, feet 0.25 above the ground, back leg trails, arms swept back, flames on, eyes narrow. |
| Jump | Space | Crouch for 0.06 s, legs tuck in the air, arms out, eyes go wide, small flames on take-off, squash (15%) on landing. |
| Wave | E | Right arm up, forearm waves for 1.4 s, eyes smile, three small hearts float up. |
| Scan | F | Head sweeps left to right, eyes brighten, a ring sweeps out over the ground. |
| Kick | running into the ball or a cube | The leading leg kicks forward over 0.35 s. |

Eye states (lens scale on its top-edge pivot): `open` (big and cute, the default), `sharp` (thin slit; every 5–9 s, and during boost, pose and scan), `blink`, `happy` (wave), `wow` (jump).

## Abilities and tuning

Speeds are in world units per second (17 was the rover's top speed).

| Ability | Input | Numbers |
|---|---|---|
| **Run** | move | Top speed **13**, scaled by stick tilt. Accel 38 u/s², stops at 30 u/s² with no input (no brake key). Turns to face the input direction at **14 rad/s**, so it never drives like a car. In the Harbour basin it wades at 6. |
| **Boost** | hold Shift | Top speed **24**, accel 60. Energy 1.0 drains 0.45/s (about 2.2 s), refills 0.3/s after a 0.5 s pause, needs 0.15 to start. Over the Harbour water it skims at 14 with spray. Cubes and the ball get the bigger hit for free (their code reads `S.v`). A small HUD bar shows energy. |
| **Jump** | Space | Take-off speed 10, gravity 28 → about 1.8 units high and 0.7 s in the air. Holding boost in the air lowers gravity to 18 (about 2.8 high, costs energy). 0.1 s coyote time. Colliders still apply in the air. Landing within 2.6 of the calibration cubes is a **stomp** that wakes them. |
| **Wave** | E | 1.4 s emote. Sets `pilot.waveAt = t` so station code can react later (for example, the crawler or Ditto waving back). Doesn't stop movement. |
| **Scanner visor** | F | Scans for 4 s, then 6 s cooldown. A ring sweeps out to 22 units. Every station within 24 units shows a floating tag with its title and its first stat (from `Z`). A `SCAN` list (`{chart, x, z, text}`) lets region sessions add hidden notes that only show while scanning. |
| **Kick** | automatic | Within 2.6 of the ball or a cube, moving toward it faster than 2: plays the kick animation and sound. The physics stays in the ball and cube code. |
| **Footprints** | automatic | Alternating left/right boot prints (offset 0.3) at each step, fading over 6 s. Day: soft grey-pink. Night: faint neon pink. While gliding it leaves a yellow (day) or cyan neon (night) print-line dash every 0.6 units. No prints in water: small splashes instead. Pool of 48 prints (24 on low-end), one `InstancedMesh`. |

Autopilot (`goTo`, the Places menu, home, region headers) keeps working. It now sets a desired screen heading and speed instead of throttle and steering. If it gets stuck, it sidesteps 90° for 0.6 s (no more reversing). It never boosts or jumps.

## Controls

Movement is **relative to the screen**: up means up on screen. Because the world slowly re-aligns so the Hub stays behind you, "up" works like "away from the Hub", which is how a map reads.

| | Keyboard | Touch | Gamepad |
|---|---|---|---|
| Move | WASD / arrows | left joystick (analogue) | left stick |
| Boost | hold Shift | hold **Boost** button | hold RT or B |
| Jump | Space | **Jump** button (big) | A |
| Wave | E | **Wave** button | X |
| Scan | F | **Scan** button | Y |
| Home | R / logo | logo | Start |
| Sound | N / speaker button | speaker button | Back |

- Space used to be the brake. The mech stops when you let go, so Space becomes jump.
- Touch buttons sit bottom-right in an arc: Jump 64 px, the others 48 px. They move up with the joystick when the card is open on phones.
- The gamepad is read with `navigator.getGamepads()` each frame, with a dead zone of 0.15. Any input cancels autopilot, as now.
- The intro card's key hints are updated to match.

## Camera

The current 3/4 follow camera stays. Additions:
- **Boost:** FOV 38 → 44 and the camera pulls back 8%, with more look-ahead (about 0.4 × speed, capped at 9).
- **Jump:** the camera follows 30% of the jump height, so the planet doesn't bounce.
- **Landing a boosted jump:** a 0.15 s shake of 0.12 units (not with reduced motion).
- **Scan:** no camera change. Tags are HTML overlays projected from the world.
- Showtime pull-back, the portrait pull-back and the card shift are unchanged.

## Sound

Owner's choice: **on after the first click**. The audio context starts in the Start driving click (or the first keypress or tap). The speaker button and the N key mute it, and the choice is remembered in `localStorage` (wrapped in try/catch).

Everything is synthesised with WebAudio; there are no audio files.

| Sound | Recipe |
|---|---|
| Footstep | 40 ms low noise thump through a lowpass, pitch jitter ±10%, quieter when walking |
| Boost | looping bandpassed noise plus a low saw, gain follows boost, a short ignition "fwoom" |
| Jump / land | sine sweep 300 → 700 Hz / low thump |
| Wave | two quick beeps (C6, E6) |
| Scan | sine sweep 400 → 1600 Hz with a soft shimmer |
| Kick | click plus a thump |
| Splash | highpassed noise burst |

Master volume 0.35. A single shared noise buffer; at most 6 voices at once.

## Low-end phones

A `LOW` flag turns on when the width is under 700 px, or `navigator.deviceMemory` ≤ 4, or `hardwareConcurrency` ≤ 4:
- no panel-line `LineSegments` (the biggest saving), and no grille slats or cheek vent lines;
- 24 footprints instead of 48;
- the mech casts shadows but does not receive them;
- sounds are the same (they cost almost nothing).

Target: 60 fps on a mid-range phone and no change in draw cost on desktop compared with the rover plus the sakura world.

## Code plan

- Replace `/* ---------- rover ---------- */` with `/* ---------- pilot ---------- */`. Keep `S`, `V`, `resetCar()` (renamed `resetPilot()`, keeping the old name as an alias) and `head1` / `lensM`, which `look` tints.
- Extend `/* input */` (keys, joystick vector, touch buttons, gamepad) and the movement part of `step()`. Leave `xform()`, `moveAlong()`, `surf()`, the colliders, zones, cubes and ball physics alone, apart from the stomp and kick hooks.
- New HUD: the touch buttons, the boost bar and the speaker button. All black-and-white glass, like the rest of the HUD.
- Don't touch the station blocks (the station-models branch) or region content.

## Open questions

- **Name:** "BP-01" is the decal. Does the owner want a nickname on the intro card?
- **Station reactions to Wave:** these belong to the station-models session (hook: `pilot.waveAt`).
- **Hidden scan notes:** what each region reveals is up to the region sessions (hook: `SCAN`).

## Verified (2026-12-01)

Tested in the built-in browser against `python -m http.server 8765`, using an untracked copy of the page with a debug hook (not shipped):

- **Stomp:** landing next to the calibration cubes wakes the pile (14 / 14 knocked).
- **Kick:** running at the football plays the kick and sends the ball flying (8.6 units). Running into the cube pile plays the kick and knocks the cubes. The goal blocks an approach from the net side, as expected.
- **Gamepad** (simulated with `navigator.getGamepads`): left stick runs at 13 with a working 0.15 dead zone; A jumps; RT and B boost to 24; X waves; Y scans; Back toggles mute; Start drives home. Presses are edge-detected once per frame, so a tap shorter than one frame can be missed (normal for polled pads).
- **Sound:** no `AudioContext` exists before a user gesture; it starts on the Start click (state `running`). The speaker button and N toggle mute (gain 0 / 0.35, label and `aria-pressed` update), and the choice persists in `localStorage` (`bp01-mute`). All eight sounds play without errors. With nothing stored, sound is on after the first click (the owner's choice).
- `node --check` passes on the extracted script, and the console shows no errors.
