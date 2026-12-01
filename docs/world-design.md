# World design: Road Planet

Status: **owner's direction** (2026-12-01) and built in `index.html`. The owner wanted a round planet you walk forward across on one straight road, with bullet trains passing overhead and flying cars in the sky. This replaces:
- the Ring Road City (a misread of "round");
- the original Pocket Planet, where there was no road, so people roamed and got lost.

## The idea in one paragraph

A small neon planet with **one straight main road round its equator**. You walk **forward, up the screen**, and the road curves away over the horizon ahead, so stations, gantries and skyscrapers rise into view as you go. Every project lines the road in a fixed order, alternating left and right: **Gate → Projects (Robots, Electronics, Harbour, Lab) → Wins + career → Creator + life → Contact**. Keep walking and you come back to the Gate. Overhead **gantries** say what's ahead. A **maglev** runs above the road with bullet trains on it, a second sky train crosses on a tilted orbit, and **flying cars** stream past in sky lanes. Skyscrapers, ramen stalls and side streets line the road, and past the city there's sakura forest toward the poles. Mount Fuji, the sun and the moon sit on the horizon ahead.

## Layout (in code)

- `REGIONS` lists the districts in road order. `st` is the order the zones line the road, and `sub` names the zones that start a sub-area (each gets its own gantry). **To move a station, change its place in `st`.**
- Road coordinates: `s` is the distance along the road (forward = up the screen), and `w` is the sideways offset (+ = right). `roadU(s, w)` gives the planet-local point, `roadF(s, w)` the frame (+y up, +z back down the road, toward the camera, +x right), and `onRoad(obj, s, w, lift, yaw)` places an object.
- Stations alternate sides at `w = ±(7.6 + plate radius)`. Spacing is automatic:
  - at least 8 between neighbours;
  - 4 between plates on the same side;
  - 16 extra gap before a sub-area and 34 before a district.
- **The planet's size comes from the layout:** `RP = road length / 2π` (about 90 today, a 568-unit road), so the road wraps round exactly once. Adding a station makes the planet a little bigger.
- Station plates are flat facets sliced into the sphere, as before. Their radius comes from the station's own meshes and label. Station code is unchanged: it still builds at `P(id)` in flat coordinates. Parts built more than 20 units away get a satellite plate beside their host.
- The console logs `plates overlap a b n` if two plates touch.

## Navigation

- **Camera:** low, behind the pilot, looking up the road. It re-aligns slowly so the road ahead always points straight up the screen, so holding Up (W / ↑) walks the whole planet. The planet's curve gives a real horizon with sky above it.
- **Gantries** over the road at every district and sub-area boundary. Each shows "▲ next" in big type with its kanji (入口 Gate, 工房 Projects, 経歴 Wins + career, 劇場 Creator + life, 郵便 Contact) and "▼ behind: previous". District gantries also show "◀ City · Ramen street ▶" and a scrolling ticker. Their neon frame flashes, and at night they glow and throw a coloured streak down the wet road.
- **District chip:** the district and sub-area, or "Neon city" / "Sakura forest" off the road.
- **Places menu:** grouped by district. The autopilot walks along the main road the shorter way (aiming a little way up or down it) instead of cutting across the city, and travels at about 2.3× walking speed when the target is far away.

## Off the road

- **Side streets** branch left and right at every district gantry, each with a zebra crossing, three ramen stalls (ラーメン noren, red lanterns, stools, steam) and a vending machine.
- **Skyscrapers** form one merged mesh. Low shops sit next to the road and towers get taller further out, with tiled windows: pale blue glass by day, random warm, cyan, pink or violet lit windows at night. The taller ones carry vertical kanji signs, ad screens and blinking beacons. All copy is invented, with no real brands.
- **Street lamps** alternate along both sidewalks, with warm pools of light at night.
- **Sakura forest** past the city toward the poles (about 520 trees, 280 on phones).

## Trains and flying cars

- **Maglev:** a beam 16 above the road on portal frames (the gantries plus extra frames wherever both sides are clear of plates), with a cyan underglow. Two bullet trains run on it in opposite directions: pink (6 cars) and yellow (5 cars), about 17–19 s per lap.
- **Sky train:** a cyan 5-car train on an orbit tilted about 24° off the road, 34 above the ground, crossing over the road twice per lap.
- **Flying cars:** 30 (18 on phones) in six sky lanes tilted slightly off the road's plane, at 16–32 above the ground, in convoys. They have white headlights, red tail lights and coloured neon underglow.

## Look: day and night

- Day is the light theme and night is the dark theme. The OS picks the first one and the sun / moon button switches. `applyTod(n)` blends everything over about 2 s, with `tint` / `glows`. Register new meshes with `tintC(material, 'color', dayHex, nightHex)`.
- **Day stays clean:** pale towers, blue glass, a pale ground, a grey road, dimmed signs, Fuji and the sun ahead.
- **Night is bright neon:** lit windows, glowing signs, screens and lanterns, a glossy wet road with coloured streaks, a cyan grid and pink rims on the plates, glowing blossoms, the moon and stars, and **bloom** on desktop.
- Projects keep the owner's real filament colours. The HUD and cards stay black-and-white glass.

## Mobile and fallbacks

- Same joystick and buttons from the player session, and portrait pulls the camera back. Phones get a lighter planet mesh, fewer trees and cars, and no bloom.
- Page view and the WebGL fallback are unchanged.

## Ideas for per-district sessions

- **Gate:** a neon torii over the road, the name in lights.
- **Projects:** a canal under a bridge at the Harbour, workshop shutters with neon.
- **Wins + career:** a trophy-shop facade.
- **Creator + life:** a stage canopy over Build Square, cherry trees around the park.
- **Contact:** a post-office kiosk, a "Say hi" sign.
- **Everywhere:** a train station platform under the maglev at the Gate ("fast travel by train").
