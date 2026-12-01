# World design: Ring Road City

Status: **chosen by the owner** (2026-12-01) and built in `index.html`. It replaces the Pocket Planet (2026-11-29), which made people roam, get lost and end up back at the start. The owner picked Ring Road City from three main-road layouts: Neon Boulevard, Ring Road City and Highway Planet.

## The idea in one paragraph

A round neon city at night, or a clean pale city by day, with **one ring road** through it. Every project station lines the **inner side of the road in a fixed order**, so following the road shows the whole portfolio as chapters: **Gate → Projects → Wins + career → Creator + life → Contact**, then back to the Gate. A signboard at every boundary tells you where you are and what comes next. Inside the ring is **downtown**: skyscrapers with lit windows, kanji signs and ad screens, around a tall **central tower** you can always see. Side streets at each district boundary lead in past **ramen stalls** and vending machines. Outside the ring is a **sakura forest** out to the city edge. The camera always looks in across the road toward the centre, so the skyline frames every shot and you can't lose your bearings.

## Map

![City map](world-map.svg)

Angles are measured from 12 o'clock (the Gate). The road runs **left to right on screen**: hold right (D or →) and the camera turns with the ring, so one key takes you round the whole city.

| District | id | Stations, in road order | Sub-areas (each gets a signboard) |
|---|---|---|---|
| Gate | `gate` | `start` (calibration cubes, name label) | |
| Projects | `projects` | `quad`, `arm`, `line`, `door`, `ditto`, `kbd`, `gyan`, `wip` (+ "Now building" billboard), `boat`, `qdd`, `bearing`, `lab`, `vision` | Robots (quad …), Electronics (ditto …), Harbour (boat), Lab (qdd …) |
| Wins + career | `career` | `work` (experience boards), `wins` (podium) | |
| Creator + life | `life` | `square` (Build Square billboards), `creator` (@secr0ti phone), `life` (flute, football) | |
| Contact | `contact` | `contact` (mailbox) | |

## Layout rules (in code)

- `REGIONS` in `index.html` holds the districts in road order. `st` lists the zone ids in the order they line the road, and `sub` names the zones that start a sub-area. **To move a station, change its place in `st`.** Nothing else needs to change.
- Ring road radius `RR = 150`, road width 11, sidewalks 2 on each side. The city edge is `CITY = 285` and you can't walk past it.
- Stations are spaced automatically. Each station's plate radius comes from its own meshes and label, and the plate sits just inside the inner sidewalk. Neighbours get 4 units of gap, sub-areas 12 and districts 34, and the leftover angle is shared between the district gaps. The console warns if the stations no longer fit (`ring road too short`) and logs `plates overlap a b n` if two plates touch.
- Each station chart faces out of the city (+z toward the camera), so ground labels read correctly. Station code is unchanged: it still builds at `P(id)` in flat coordinates.
- Parts built more than 20 units from their station (the "Now building" billboard) get a satellite plate just inside their host's plate.
- The world is still the sphere-and-chart system from the planet, with `RP = 40000`. At that radius the city is flat. One facet, the city plane, covers it, so `surf()`, the colliders and the pilot code all keep working.

## Navigation

- **The camera looks inward.** It sits low and behind the pilot, toward the outside of the ring, looking at the centre. It slowly re-aligns while you move (not within 28 units of the centre), so the central tower stays ahead.
- **Signboards** stand on the inner sidewalk at every district and sub-area boundary, facing the road. Each shows `◀ previous`, then the next district or sub-area in big type with its kanji (入口 Gate, 工房 Projects, 経歴 Wins + career, 劇場 Creator + life, 郵便 Contact), and at district boundaries "▲ Downtown ▼ Sakura forest". District boards have a scrolling ticker. Their neon frame flashes, and at night they glow and throw a coloured streak across the wet road.
- **District chip** in the HUD: the district and sub-area ("Projects · Electronics"), or "Downtown" / "Sakura forest" when you leave the road.
- **Places menu:** grouped by district in road order. Tapping a district goes to its first station. The autopilot **follows the ring road** (it aims a little way along the road, taking the shorter direction) instead of cutting through downtown, and travels at about 2.3× walking speed while the target is far away.
- **Home** (the brand button) and `R` reset take you to the Gate.

## Districts

### Gate (12 o'clock)
- `start` plate with the name label, "Walk into the rings" and the calibration cubes. You spawn here facing the centre.
- **Ideas for its area session:** a neon torii-style arch over the road, the 入口 kanji in lights, a "you are here" city map board.

### Projects (about 1 to 6 o'clock)
- Four sub-areas: Robots (crawler, agri arm, competition bots, door retrofit), Electronics (Ditto, keyboard, Gyanbox, In the making with the "Now building" billboard), Harbour (airboat pond), Lab (QDD, bearing twin, simulation lab, vision).
- **Ideas:** a small canal under a bridge for the Harbour, sub-area colours on the sidewalk, workshop shutters with neon on the inner buildings.

### Wins + career
- Experience boards (2025 → 2026) and the wins podium.
- **Ideas:** a trophy-shop facade, a timeline painted along the sidewalk.

### Creator + life
- Build Square (the largest plate, about 25 radius; the camera pulls back there), the @secr0ti phone, then the park with the flute and the football goal.
- **Ideas:** a live-stage canopy over Build Square, cherry trees around the park plate.

### Contact (about 11 o'clock)
- The mailbox, just before the road returns to the Gate.
- **Ideas:** a post-office kiosk, a "Say hi" neon sign.

## Downtown, side streets and forest

- **Side streets:** at every district boundary a 10-wide street runs into downtown, and a 4-wide path runs out into the forest. Each street has three ramen stalls (noren curtain ラーメン, red lanterns, stools, rising steam) and a glowing vending machine. Zebra crossings mark where they meet the ring.
- **Downtown towers:** one merged mesh with tiled window textures. By day the glass is pale blue; at night random windows light up warm white, cyan, pink or violet. Towers get taller toward the centre, and the ones near the road stay low (6–15) so they don't wall off the view. Taller towers carry vertical kanji signs (ラーメン, 電脳, 24H, 回路, 歯車, ネオン, 工房, 秋葉, 書店, カラオケ), ad screens (SERVO SALE, PLA 1.75, BUILD · PRINT · REPEAT, MECH WORKS, NIGHT MARKET, LEARN BUILD) and red blinking beacons. All of the ad copy is invented: no real brands.
- **Central tower:** a tapered tower about 150 tall at the centre, with rotating cyan and pink neon rings, 中央塔 signs and a yellow beacon on top. It's the city's compass.
- **Street lamps** along the outer sidewalk, kept low so they don't block the camera, cast warm pools of light on the road at night.
- **Sakura forest** fills the ring from just outside the road to the city edge (about 460 trees, 260 on phones), with petal patches and falling petals.

## Look: day and night

- **Two modes.** Day is the light theme and night is the dark theme. The OS picks the first one and the sun / moon HUD button switches. `applyTod(n)` blends every colour over about 2 s, and `tint` / `glows` list what changes. Register a new mesh with `tintC(material, 'color', dayHex, nightHex)`.
- **Day stays clean:** pale towers with blue glass, a pale ground, white plates with pink rims, signs dimmed.
- **Night is bright neon, not just dark:** lit windows, glowing signs and screens, a glossy wet road with coloured streaks, a cyan grid and pink rims on the plates, lamp pools, glowing blossoms, a violet hemisphere light, and **bloom** (UnrealBloomPass from the three r128 examples, desktop only, off by day).
- The sky gradient, stars, moon, sun and the Mount Fuji backdrop are still there. With the lower camera they show only above the skyline.
- Projects keep the owner's real filament colours. The HUD and cards stay black-and-white glass.

## Mobile and fallbacks

- Same joystick and buttons from the player session. Portrait pulls the camera back. Phones get fewer trees and no bloom.
- Page view and the WebGL fallback are unchanged; they're built from `group`, not position.

## Open questions

- Long trips are still 10–15 s even at autopilot speed. A tram from Contact back to the Gate (or across downtown) could help.
- Per-district polish is listed under each district above.
