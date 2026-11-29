# World design: Pocket Planet

Status: **approved by the owner** (2026-11-29). The base world is prototyped in `index.html`. Chosen from five concepts (Pocket Planet, Maker Desk, Workshop Isles, Gearbox, Rover Valley); the sketches are in the concept artifact linked from the design chat.

This doc replaces the flat ±66 square build plate with a small round planet the rover can drive all the way around. It defines the regions, which stations live where, how you get between them, and how the menu, page view and mobile keep working. Each region section is written so a later session can take that one region and build it out.

## The idea in one paragraph

The world is a **tiny 3D-printed planet**, about the size of a city block. Faint latitude lines on the ground read as print layer lines, so from far away the planet looks like a print on the bed. The red rover drives on it in any direction and never hits a wall. Stations sit on small flat **build plates** sliced into the curve, grouped into regions. Each region has one tall **landmark** that pokes over the horizon, so you can steer toward it before you can see the station. Roads are dotted lines like slicer **travel moves**. At the south pole the planet is still unfinished: the last layers are missing, the infill shows, and a giant hotend hovers over it, printing. That is where future builds go.

## Look: neon sakura (owner's direction, 2026-11-29)

This replaces the earlier "minimal off-white, colour only in projects" rule. The owner's reference board: Mount Fuji over a lake framed by cherry blossom, layered hazy ridges, rainy and snowy neon streets in Japan and Korea, and bold poster colour blocking. Use these only as mood. Don't copy any specific artwork, character or robot design.

- **Two modes, day and night.** Day is the light theme and night is the dark theme. The OS setting picks the first one, and a sun / moon button in the HUD switches. Switching eases over about 2 s: the sun sets behind the ridges as the moon rises, and the stars fade in.
- **Day:** sky from soft blue to a peach-pink haze, a warm sun with a glow, a pale ground with sakura-pink plate rims, red paper lanterns.
- **Night:** sky from indigo to a magenta glow, a pale moon, stars, deep violet ground. Plates show a cyan neon grid with pink neon rims, road dots glow pink, lanterns and kanji signs glow, blossoms glow faintly. Keep it violet and magenta, not the flat heavy-blue blueprint look the owner rejected.
- **Horizon backdrop:** painted silhouettes beyond the planet's edge, attached to the camera: three hazy ridges and Mount Fuji with its snowcap, slightly right of centre.
- **Sakura:** groves of low-poly cherry trees, mostly hugging the plates, with petal patches under them and petals falling around the rover. Trees are solid, so you can't drive through them.
- **Neon kanji pylons** are each region's placeholder landmark: a tall black mast with a vertical sign (Hub 起点, Robot Yard ロボ, Electronics Bench 電子, Lab 研究, Career Hall 経歴, Harbour 港, Showtime 劇場, Park 公園, Post 郵便, Frontier 未来) and a glowing tip in the region's neon colour (`NEON` in the code).
- **Paper lanterns** on posts beside the roads.
- Projects keep the owner's real filament colours (red PLA `#e63b2e`, yellow `#ffc928`, blue `#2f6bff`, black). The HUD and cards stay black-and-white glass.
- Code: everything lives in the `look` section of `index.html`. `applyTod(n)` blends every day and night colour, and `tint` / `glows` list what changes. A new mesh that should change between day and night registers there with `tintC(material, 'color', dayHex, nightHex)`.

## Map

![Region map](world-map.svg)

Coordinates are latitude/longitude on the planet. Longitude 0° is "ahead" of the rover at the start (screen-up in the first frame), and 90° E is to the right.

| Region | id | Centre (lat, lon) | Accent | Stations (zone ids) | Landmark |
|---|---|---|---|---|---|
| Hub | `hub` | 90° N (north pole) | yellow `#ffc928` | `start`, calibration cubes | Antenna mast with a yellow ball, like the rover's |
| Robot Yard | `yard` | 35° N, 0° | red `#e63b2e` | `quad`, `arm`, `line`, `door` | Giant blue SG90 servo tower |
| Electronics Bench | `bench` | 35° N, 90° E | blue `#2f6bff` | `ditto`, `kbd`, `gyan`, `wip` (+ "Now building" billboard) | Stack of red, yellow and blue filament spools |
| Lab | `lab` | 35° N, 180° | teal `#18b6a4` | `qdd`, `bearing`, `lab`, `vision` | White dish antenna on a mast, teal tip |
| Career Hall | `career` | 35° N, 270° | navy `#262b63` | `work`, `wins` | Timeline totem: stacked year blocks 2025 → 2026 |
| Harbour | `harbour` | 20° S, 45° E | water `#4fb6f0` | `boat` | Lighthouse, white with a red band |
| Showtime | `show` | 20° S, 135° E | orange `#ff7a1a` | `square`, `creator` | The billboard ring itself, plus two sweeping spotlight beams |
| Park | `park` | 20° S, 225° | green `#4cb35a` | `life` (flute, football, goal) | One big low-poly tree |
| Post | `post` | 20° S, 315° | copper `#d9773a` | `contact` | Tall mailbox flagpole with a paper-plane weathervane |
| Frontier | `frontier` | 90° S (south pole) | ink `#161616` | none yet (reserved) | Giant hotend printing the last layers |

The north ring holds the four "serious" regions a recruiter wants first. The south ring holds the fun ones. Post (contact) sits between Career Hall and the Robot Yard, so "hire me" is one short drive from the experience and the builds.

### Size and distances

- Planet radius **`RP = 45`** units (circumference ≈ 283). Surface area is about 1.5 × the old plate, which leaves room between regions.
- At top speed (17 u/s) a full lap takes about 17 s.
- The north ring sits at 35° N. The first draft said 40°, but there the stations nearest the pole crowded the next region. Centre-to-centre distances: Hub to a north region ≈ 43; neighbouring north regions ≈ 55; north to south neighbours ≈ 55; neighbouring south regions ≈ 65; south region to Frontier ≈ 55.
- A region is a clearing of radius 14–18 around its centre (Showtime about 40). Keep the existing rule of 6+ units between station rings. On load the page logs `facets overlap a b n` to the console (info level) if two station plates overlap; adjust the layout until it logs nothing.

## Navigation

- **Roads.** Dotted grey "travel move" lines painted on the surface (a light dash in light mode, a faint emissive dash in dark mode). Four spokes from the Hub to the north regions; a ring road along 35° N; zig-zag roads joining each north region to its two southern neighbours across the equator; four spokes from Frontier to the south regions. Roads are a guide, not a constraint: you can drive anywhere.
- **Landmarks over the horizon.** Each landmark is 12–16 units tall, enough to clear the curve from the neighbouring regions, so you can always see two or three of them. They are the main way people orient themselves.
- **Signposts** where roads meet: a small black post with white arrow blades naming the next regions.
- **Region chip.** A small black-and-white chip in the HUD shows the region you are in ("Robot Yard"). It fades in when you cross into a region, with no other fanfare.
- **Guide arrow.** When the Places menu is driving you somewhere, a small floating arrow above the rover points along the great circle to the target, and the target's landmark tip pulses.
- **Planet view.** A new HUD button (and the `M` key) pulls the camera out until the whole planet fits, with region names floating over each one. Tap a region to autopilot there. This is the minimap, and on phones it's the fastest way around.
- **Home.** The existing home button and `R` reset still take you to the Hub.

## Camera and movement (technical approach)

**Rotate the planet, not the rover.** The rover stays at the top of the scene (world up), and the planet group rotates under it. Today's camera code (fixed offset behind and above, looking toward −z, with the `zk` pull-back) keeps working almost unchanged, and so do the sun and shadow camera, which only need to cover the area around the top. Driving with speed `v` and heading `h` rotates the planet about the axis perpendicular to the direction of travel by `v·dt/R`. Turning still changes `h`. Because of how rotation works on a sphere, the planet's orientation slowly drifts as you drive loops. That's expected, and it's part of the charm.

**Fog** fades the far side of the planet, and the curve itself hides distant stations, so draw cost stays close to today's.

**Station plates (facets).** Each station gets a flat circular facet sliced into the planet, like cutting a cap off the sphere: a plane at distance `RP·cos(pr/RP)` from the centre, where `pr` is the plate radius. The plate is level and slightly sunk, and its edge meets the sphere exactly, so there are no walls or ramps, only a soft crease. `pr` is computed from the station's own meshes and label plus a margin, so a bigger model automatically gets a bigger plate. Showtime's plate comes out at about 25, which makes it read as a sunken plaza. Each plate shows the grid texture and a thin grey rim. When the rover is on a plate the world tilts so the plate is level on screen, which keeps the stations looking exactly as they did on the flat world.

**Ground height.** `surf(u)` returns the ground radius under a planet-local direction: the sphere, cut by every facet plane. The planet mesh is a sphere with its vertices pushed onto the same surface, so what you see is what you drive on.

**Station charts (keeps station code working).** The station blocks keep building in today's flat layout coordinates, at `P(id)` = `z.pos`. After they are built, a placement pass moves each block into a station anchor:

1. `P(id)` already runs at the top of every station block, so it also marks which station is being built. While it's set, `scene.add` and the default parent of `add()` go to that station's flat group. The cubes block, which has no `P()` call, belongs to `start`.
2. Each station's flat group is placed inside an anchor on the planet, offset by `-z.pos`, so every mesh keeps its original flat coordinates.
3. Physics that uses flat coordinates (cubes, football, pond, mailbox flag, colliders, zone detection) runs in the chart of the station nearest the rover. `S.x`, `S.z` and `S.h` become the rover's position and heading in that chart, so the existing `step()` checks keep working.
4. Anything a block builds more than 20 units from its own station (today the "Now building" billboard at (25, 9) inside the Build Square block) gets its own small satellite plate next to the nearest station (here `wip`), pushed out until it clears the other plates.
5. Groups placed at exactly x = 0, z = 0 are treated as "moved by an updater" (the boat, the line-follower bot) and are left out of the plate-size calculation.

So the sibling session restyling station models can keep editing station blocks exactly as now. The only contract is: build at `P(id)`, use `add()`, `G()`, `col()` and `updaters`, and keep the station's parts within about 12 units of its `pos` (the Showtime plaza allows about 20).

**Data.** `Z` is unchanged: `pos` stays as the chart origin the station code uses. The planet layout lives in `REGIONS` (`id`, `name`, `lat`, `lon`, `c` accent, `lm` landmark offset, and `st` = `{zoneId: [x, z]}` station offsets in the region frame, where +x is screen-right and +z points back toward the Hub) and in `ROADS` (pairs of region ids; a third value `1` means "follow the latitude"). To move a station, edit its offset in `REGIONS` and nothing else.

## Places menu, page view and mobile

- **Places menu** is grouped by region: a region header with its accent dot, then its stations. Tapping a header autopilots to the region centre, and tapping a station goes to that station, as now with `goTo(id)`. The autopilot steers along the great circle (the target direction projected onto the ground plane under the rover), so it works from anywhere on the planet.
- **Page view** is unchanged. It is built from `group`, not position. Optionally order its sections in region order later.
- **WebGL fallback** is unchanged.
- **Mobile.** Same joystick and collapsing card. The Planet view button is the main way to travel on phones. Portrait keeps the `port` camera pull-back. The landmarks need to read at phone size, so keep them chunky. Performance: one sphere of about 96×64 segments, shadows only near the rover, and the existing plan to drop shadows on small screens.
- **Day and night.** See "Look" above. `theme()` sets the target mode and `applyTod()` blends the colours.
- **Reduced motion.** Fewer, slower petals, a near-instant day/night switch, a slower hotend and spotlights, and the autopilot drives at reduced speed (it already uses `SPD`).

## Transitions between regions

There are no gates or loading. A region begins where its clearing begins:

- the dotted road widens into a short paved apron in front of the first plate;
- the region chip in the HUD changes;
- the camera eases its zoom per region (Showtime pulls back, as Build Square does today; Hub sits a little closer);
- between regions the ground is bare planet with sparse low-poly rocks and tiny printed "support" spikes, so the drive itself has a texture without clutter.

---

## Regions

Each section lists: theme, stations and their layout (offsets in units, east/north from the region centre), landmark, ground and extras, and open questions. Station content (cards, text) is unchanged unless noted.

### Hub (north pole)

- **Theme:** the start plate, where the print began. A round plate with the owner's name label, "Drive over the rings", and the motto label.
- **Stations:** `start` at the centre. Calibration cubes at about (+9, +3), the same pile as now.
- **Landmark:** a 14-unit black antenna mast with a yellow ball, matching the rover's own antenna. It is the "home" you can spot from anywhere in the north.
- **Ground:** the cleanest plate in the world: grid only. Four road spokes leave it at 0°, 90°, 180° and 270°, each with a signpost.
- **Notes for the area session:** this is also where the intro camera orbits, so it should look good from above. Maybe a small "you are here" planet model on a plinth.

### Robot Yard (35° N, 0°): `build`

- **Theme:** an outdoor test yard for robots that walk, grab and race. Straight ahead from the start, so it's the first thing people drive into.
- **Stations:** `quad` (−12, +10), `arm` (+12, +10), `line` (+12, −14) competition track, `door` (−12, −14) door retrofit gantry.
- **Landmark:** a giant blue SG90 servo standing on end with a white horn, slowly sweeping.
- **Ground:** a cutting-mat plate (slightly darker grid with ruler ticks on the rim). Small traffic cones and a tyre stack.
- **Open questions:** the crawler's servo count is still unconfirmed (see CLAUDE.md).

### Electronics Bench (35° N, 90° E): `build` + `wip`

- **Theme:** desk-scale electronics: things with keys, screens and PCBs, plus what's being built next.
- **Stations:** `kbd` (−12, +10), `ditto` (+12, +10), `gyan` (+12, −14), `wip` (−12, −14), with the "Now building" billboard on a satellite plate beside it.
- **Landmark:** a tall stack of filament spools in red, yellow and blue, with a strand trailing down to the ground.
- **Ground:** an ESD-mat look: plain plate with a few big solder-pad dots on the rim. A soldering iron in its stand as decoration.
- **Open questions:** the LW-PLA plane's exact build status is still a guess.

### Lab (35° N, 180°): `analysis`

- **Theme:** the thinking side: simulation, test rigs and data. Directly behind the start.
- **Stations:** `qdd` (−12, +10), `bearing` (+12, +10), `lab` (+12, −14) simulation lab, `vision` (−12, −14).
- **Landmark:** a white dish antenna on a lattice mast with a teal tip, slowly turning.
- **Ground:** a whiteboard plate with faint plotted curves (a bearing vibration trace, a stress gradient) drawn in light grey.
- **Notes:** the QDD gears keep their true 9 : 27 : 63 ratio.

### Career Hall (35° N, 270°): `work` + `wins`

- **Theme:** an open-air gallery for experience and achievements.
- **Stations:** `work` (0, +10) with its experience billboards; `wins` (0, −14) podium.
- **Landmark:** a timeline totem: stacked year blocks 2025 and 2026 with small company tiles, black with white type.
- **Ground:** plain plate with a paved path from the billboards to the podium.
- **Notes:** Post is the next region to the south-east, so add a signpost "Say hi →".

### Harbour (20° S, 45° E): `build`

- **Theme:** a small harbour in a sunken basin of water.
- **Stations:** `boat`: the pond becomes a basin about 8 units across, with the airboat doing laps. The rover slows in water, as now.
- **Landmark:** a white lighthouse with a red band. Its lamp turns on in dark mode.
- **Ground:** a short wooden jetty, two bollards, a tiny buoy.

### Showtime (20° S, 135° E): `gallery` + `creator`

- **Theme:** the Times Square of the planet: a sunken round plaza with billboards around the rim, facing in.
- **Stations:** `square` at the centre (the five billboards with their bulb borders and video screens), `creator` (+34, −12) phone, on the Park side of the plaza.
- **Landmark:** the billboards themselves, plus two spotlight beams sweeping the sky (soft cones; brighter in dark mode).
- **Ground:** the sunken plaza is the dark road tone with crossing stripes, as Build Square is now. The camera pulls back here, as now.
- **Notes:** the creator section must make clear that he does everything himself (see CLAUDE.md).

### Park (20° S, 225°): `life`

- **Theme:** off the clock: a little green park.
- **Stations:** `life` with the flute, floating notes, the football and the goal. The goal faces the open side of the plate so you can score.
- **Landmark:** one big low-poly tree, green leaves on a copper trunk.
- **Ground:** the existing green grass disc grows into a grass plate. A bench, maybe a film reel sign.

### Post (20° S, 315°): `contact`

- **Theme:** the post office: where you say hi.
- **Stations:** `contact` with the mailbox and its flag.
- **Landmark:** a tall flagpole with a paper-plane weathervane that turns in the wind.
- **Ground:** small plate, a short paved path, a bench. Signposts back to Career Hall and the Robot Yard.

### Frontier (south pole): reserved

- **Theme:** the planet isn't finished. The last layers are missing and a sunken patch shows the grid infill. A giant hotend on a gantry hovers above, slowly laying down a new layer (a glowing line that extends and fades).
- **Stations:** none yet. Future candidates from the backlog: the 4-wheel rover with a gripper and the small round bot (both need names and descriptions from the owner). They would go here first.
- **Landmark:** the hotend itself. It's the reward for driving all the way round.
- **Motto:** the "Learn. Build. Innovate. Repeat." label can move here, printed into the infill.

---

## Build order (for the prototype and later sessions)

1. **Base world (done, prototype):** planet sphere with faint layer lines, rotate-the-planet driving with a slow re-align toward the Hub, station facets and charts, the chart-based `step()`, dotted roads, the region chip, great-circle autopilot, Places grouped by region (tap a region name to drive there), light and dark. Every region has a placeholder landmark: a black mast with the region's colour on top. Not built yet: ground finishes, signposts, the guide arrow, Planet view and the Frontier hotend.
2. **Per-region sessions:** one per region section above, for landmarks, ground finish and extras. They must not change the core movement code, only their own region.
3. **Planet view** (map mode): can be its own small session after step 1.
4. **Frontier** content once the owner names the new builds.

## Decisions and open questions

- Planet size: `RP = 45` for now.
- Layer lines: **faint** (owner's choice).
- Camera: **re-aligns slowly** so the Hub stays roughly behind you while you drive (owner's choice). It only turns while you are moving, and not within 16 units of the Hub.
- Still open: the crawler's servo count and the LW-PLA plane's build status (see CLAUDE.md), and names and descriptions for the Frontier builds.
