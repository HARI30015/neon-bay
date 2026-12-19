# Neon Bay — Realistic Beachfront City Game

A browser-playable 3D open-world city game. No download or install
required to play — open the game link and press START PLAYING. Login is
optional: sign up / log in with email + password on the start screen to
save your cash, respect, completed jobs and profile forever to your
own Firebase account (Firestore); signed-out play is unchanged.

- Opening screen: animated halo ring background (breathing glow, rotating colours, film grain) behind the title and account card; it stops once the game starts. The ring is pre-rendered once and the 3D city no longer renders behind the opening screen, so opening is light. A small FPS counter (frame rate + graphics level, right edge) shows during play — toggle it in Settings.

## Play it

- Render (public link): https://neon-bay.onrender.com
- GitHub Pages: https://hari30015.github.io/neon-bay/

## Install it

On the game's start screen, use the INSTALL GAME button. If your browser
does not offer a one-tap install, use its menu instead:

- Android Chrome: menu → Install app
- iPhone / iPad Safari: Share → Add to Home Screen
- Desktop Chrome / Edge: address-bar install icon

Once installed, the game opens fullscreen from your home screen / app list.

## What is in this repo

- `index.html` — the whole game in one file (about 4.5 MB). It contains the
  city, 20 colonies, the train and stations, two airports, highways,
  buildings, interiors, landmarks, the supercar, the bike, people, jobs,
  camera views and install support. That is why there are no separate source
  folders: the game was built as a single-file web game.
- `.nojekyll` — intentionally empty. It is a marker file that tells GitHub
  Pages to serve these files as-is, without Jekyll processing.
- `README.md` — this file.

## How to play

Start screen shows only the title, the ACCOUNT card, START PLAYING and
INSTALL GAME — no instructions card. In the game, tap the small round
"?" HELP circle (top-right, under the Settings gear) to read the full
instructions; while driving a car, a small car-controls panel appears
by itself (W/S forward/reverse, A/D steer, Space handbrake, C camera,
E exit, R reset the car, H/N headlights, Z/X/F indicators, G/./, gearbox, Y horn) and disappears when you get out. A small round full-screen
circle (⛶, labelled FULL) sits top-right on the start screen and below
the "?" circle in the game — one tap hides the browser top bar and the
taskbar, tap again or Esc to come out, and the icon changes.

- WASD move · Shift run · Space jump
- Mouse — move to look around: the screen is attached to the mouse and turns exactly with it, same sensitivity up/down as left/right, no lag (no click, no drag, no pointer lock)
- E enter / exit the supercar or the bike · in the supercar: WASD drive, S foot brake (hold to reverse), Space handbrake — separate from the foot brake, locks the rear wheels
- E at a glowing building door — go inside · inside, E at the EXIT door — back out
- C changes camera angle — on foot: Follow · Front · Top · Side · Person's view; in the supercar: Chase · Close chase · Hood · Cockpit · Bumper · Cinematic · Orbit · Photo (default Chase) — Cockpit looks forward over the driver's shoulder, so you see the man in the red shirt, his hands on the steering wheel and the gear knob, the gear stick, the live dashboard, the indicator stalks, the console controls and the road ahead. In Photo the car freezes — move the mouse to orbit it, scroll to zoom, C to leave
- H headlights low / high / off (auto at night until first press) · N high beam · Z/X left/right indicator (blink, tick, auto-cancel) · F hazards · G automatic/manual gearbox, . shift up, , shift down (R, N, D1-D6; gear + RPM + km/h on the speedometer) · Y horn · Left Shift nitro boost (hold while driving — tank drains, refills when off; exhausts flare) · V look back (hold) · O open/close the doors · L next paint (gunmetal pearl, white, red, blue) · J swap the wheels (twin-spoke / five-spoke)
- M map · P profile · B backpack · top-right gear opens Settings
- On a phone, use the on-screen buttons.

## What is in the game

- A realistic beachfront city: modern apartment blocks, a tall white tower,
  a twisting blue-glass spire and a Parliament-style landmark.
- All 35 buildings are enterable, with furnished interiors.
- World Landmarks Park, north of the city: Eiffel Tower, Big Ben, Statue of
  Liberty, Sydney Opera House, Leaning Tower of Pisa, Colosseum, London Eye.
- Two dark gunmetal grey metallic 3D supercars you can drive: one parked beside the
  hero's start point (nose towards the beach), one on the forecourt of the
  hero's home. Both have a hexagonal grille, a fixed carbon rear wing, slim
  white LED headlights, black wheels, and a detailed interior with a live
  digital dashboard. No "63" badge. The supercar body now uses real model
  geometry (window.CAR_DATA): profile-fitted mirrors and door handles,
  refitted cabin, wheels with brake discs, spokes and calipers, an active
  rear wing that rises with speed and under braking, and wheel spin matched
  to the 0.37 m wheel radius.
- Traffic is back — and varied: 10 cars drive the city roads in both
  directions, cycling through three generic types — a plain 4-door sedan,
  a muscle car and a low-poly drifter — each in its own plain colours,
  with steering front wheels, spinning wheels and headlights at night.
  No police cars.
- Pedestrians are more varied too: men and women, different heights
  (including children), more clothes colours and hairstyles, dresses,
  shoulder bags and backpacks — same walkers, paths and speeds.
- A blue bike, rideable on the beachfront.
- The hero's own separate home, east of the city, marked HOME in gold on the
  map: a modern two-storey white house with a cantilevered warm-lit glass
  upper box, dark grey tower, huge glass doors and red outdoor sofas, with the
  dark gunmetal grey supercar parked outside it — press E to drive it.
- Map and profile are separate: a cyan MAP button opens only the total city
  map, an amber PROFILE button opens only the profile panel (with FULL PROFILE
  and BACKPACK). Settings (top-right gear): Sound, Camera, Graphics and City
  Time speed.
- Three jobs, cash and respect, wanted stars, day-night cycle.
- Day / Night switch (Settings → Day / Night): Day is the default —
  bright midday (12:30), blue sky, lamps, lit windows and headlights
  off. Night returns to the 18:25 dusk look with lamps and lit windows.
- High-end graphics: a real sun disc with glow and haze in the sky,
  sharper textures throughout (MAXANISO), 2048px shadows, bump-mapped
  512px paving, asphalt, sand and ocean (with animated ripples), and
  fuller palm fronds.
- Ultra graphics mode (Settings → Graphics → Ultra): HDR glow on
  lamps, neon, car LEDs and windows at night, sky reflections on
  glass, sea and paint, and a film look. Falls back to High by
  itself if the device can't do it.
- Unity graphics port: GLSL shader water with moving waves, sun
  glitter, shoreline foam and clear-to-deep colour, real glass on
  buildings, the spire and the supercar, a procedural sky with sun
  and moon, lit windows and warm lamp lights at night, and PBR
  materials throughout.
- Email + password login (Firebase, project neon-bay-b8572): an
  account card on the start screen with Sign Up, Log In and Log
  Out. When signed in, cash, respect, completed jobs and profile
  auto-save to Firestore users/{uid} and load back on the next
  sign-in. Login is never forced; the game still plays without it.
- Performance pass — less lag: resolution is capped, Balanced is
  the new default graphics level (1024 shadows, medium water),
  Smooth is cheapest and High is the old full look, and if the
  frame rate stays low the game lowers the resolution and then
  steps one graphics level down by itself, with a small message.
- Unity zip 2 look: detailed tall towers with recessed dark-blue
  glass, floor slabs, mullions, railed balconies, parapets and roof
  plant; leafy forked-trunk street trees; a smooth lofted dark gunmetal grey
  supercar body with carved wheel arches, glass canopy and
  twin-spoke wheels; and more detailed pedestrians.
- World expansion: 20 colonies named after USA streets, grouped by
  city — Los Angeles (Sunset Boulevard, Hollywood Boulevard, Melrose
  Avenue, Rodeo Drive), New York (Fifth Avenue, Broadway, Wall
  Street), New Orleans (Bourbon Street, Canal Street), San Francisco
  (Lombard Street, Market Street), Las Vegas (Fremont Street, Las
  Vegas Boulevard), plus Ocean Drive, Michigan Avenue, Beale Street,
  Route 66, Peachtree Street, Boylston Street and Pennsylvania Avenue
  — each with its own street pattern, building style, sign and map
  label. A 2.2 km railway loop with 7 named stations and a 4-car
  train that stops at all of them; two airports (Neon Bay Intl and
  West Field), each with a runway, terminal, control tower and parked
  planes; four highways with dividers and exit signs; and working
  red / amber / green traffic signals at 8 junctions that traffic
  obeys.
- Ocean Drive main street rebuilt as a divided boulevard: a curved
  grass median with palms, two carriageways, a wide stone sidewalk,
  zebra crossings at every cross street plus 3 mid-block crossings,
  and 7 different buildings along it — low beach shops with signs
  and awnings, six-storey brick flats with balconies, a tall
  curved-corner glass tower with set-back tiers, a stepped art-deco
  hotel, an angled-bay block with a sloped roof, white balcony flats
  with a pergola roof, and a slim spire tower on a podium — all
  with working doors.
- PROFILE and MAP panels are hidden by default when the game starts —
  tap MAP / PROFILE (or press M / P) to open one, tap again or its
  HIDE button to close it. Trees and palms are kept out of the
  camera's view, so no tree blocks the street in front of the player.
- Real trees with leaves and branches, wind and wind sound: street trees, colony trees and palms are built from real parts — trunks forking into visible branches, crowns of hundreds of individual leaf blades in varied greens, and palm fronds of separate drooping leaflets. A breeze sways the crowns, and when a heavy gust crosses a tree its loose leaves lift off the crown, swirl and drift in the air close to that tree only, then settle back under it; in calm air the leaves stay on the tree. You hear the rushing wind when a heavy gust crosses (quiet in a light breeze, louder in a gust).
- Different tree types: tall pines (straight orange-brown trunks, dark bark at the base, visible roots, bare lower branches, tiered dark-green needle clusters), broadleaf oaks (thick trunks, heavy spreading branches, wide bright-green crowns) and dense forest clusters of mixed trees — planted beside the roads and on the Ocean Drive median divider, in the Landmarks Park, at the city edges and in the home garden, alongside the existing palms and street trees.
- Four different lands + high graphics: the world now stretches beyond the city — Mirage Desert to the west (sand dunes, cacti, adobe buildings), Snowpeak Mountains to the north (white snow, rocky peaks, snow pines, a frozen lake), Emerald Forest to the east (a dense forest of tall leafy trees), and Palm Lagoon Island to the south in the sea (sand island, turquoise lagoon pool, palm grove, beach huts, reached by a sand causeway from the beach). Each land has its own road in, its own name on the map and in the location bar, and the player can walk or drive to all of them. Graphics are higher across the whole world: 16 drifting clouds that brighten in daylight, a bigger sun glow, and fog pushed further out so the far lands read through the haze.
- Unity racing-car Phase 1 port — arcade-realistic driving feel + 6 car cameras: the supercar now has an engine torque curve (pulls hardest mid-gear, fades at the redline), a 5-speed automatic gearbox with reverse / neutral / drive and a short gear-shift blip, speed-sensitive steering (full lock at parking speeds, much less at top speed), Ackermann front-wheel steering, downforce that plants the car as speed rises, suspension bob and body roll that steadies at speed, and handbrake drifting — hold Space through a corner and the tail steps out while the nose points in, with tyre smoke and skid marks left on the road. Engine pitch follows the gearbox RPM and the wind rises with road speed. The car itself gained the exploded-view detail: a visible chassis frame, the engine block under the rear glass, twin centre exhausts, suspension arms + springs at each wheel, body panel shut lines, and reverse lights that brighten while actually moving backwards. Cameras (C cycles, Settings too): Chase, Close chase, Hood, Cockpit (the f4d31621 driver view, unchanged), Cinematic (automatic side / front / rear / drone cuts while driving), and Free orbit (move the mouse to orbit the parked car, no click). The view widens from 65 to 78 FOV as speed rises, switches blend smoothly instead of snapping, and the camera still never clips through buildings. R resets the car to its parking spot if flipped or stuck; H forces the headlights on (they come on at night by themselves). Phase 1 only — no nitro, no damage, no police/traffic AI, no customization, no new missions.
- Best-of-3 Unity port (2026-12-14): the three Unity C# code sets (VehicleManager, Hypercar set, Supercar set) were compared part by part and the best of each was translated into the web game. Physics: the real torque curve from the Supercar set (350 Nm idle, 650 mid-low, 800 peak mid-range, 760 near redline, 600 at redline), traction control (torque cut on wheel slip), ABS (brakes pulse instead of locking, steering stays live), anti-roll bars (less body roll in corners), speed-sensitive steering (32° slow, 6° at 220 km/h), engine braking and aero drag when coasting. Nitro: hold Left Shift while driving for a 1.4× boost with a draining/refilling tank, nitro bar on the HUD, exhaust flames, wider FOV and extra shake. Cameras: per-mode base FOV (Chase 65, Close 66, Hood 72, Cockpit 75, Bumper 80, Cinematic 55, Orbit 55, Photo 45), speed shake, drift lean (the chase camera follows the direction of travel), V look-back (hold), and Photo mode as the 8th camera (car freezes, mouse orbits, scroll zooms). Interior: steering wheel now turns 540° lock-to-lock, analogue RPM needle on the digital cluster, RPM bar + nitro bar + TCS/ABS lights on the speedometer, doors open/close on O. Customization: L cycles four paints (gunmetal pearl, white, red, blue), J swaps twin-spoke / five-spoke wheels. V no longer cycles the camera — C does that. The car body itself is unchanged (the model rebuild stays paused). No auto-drive; Space handbrake stays silent.
- Premium hypercar (2026-12-12): the two drivable supercars are now premium luxury hypercars like the neon-beachfront reference image — low wide lofted body in dark gunmetal clearcoat (0x23262b), carbon-fibre splitter, diffuser, side skirts and roof, deep front bumper intakes with canards, bonnet and rear-deck vents, wheel-arch lips, gold nose badge, glass canopy with a visible interior (seats, steering wheel, dashboard, gear selector, driver), active rear wing, black multi-spoke alloy wheels with polished rim lips, brake discs and big red calipers, suspension arms, slim LED headlight strips, full-width red tail bar, four amber indicators plus mirror repeaters, reverse and brake lights, stacked quad exhausts at the rear corners, mirrors, door shut lines and big side air intakes. Keyboard only, you drive: W/Up accelerate, S/Down brake then reverse, A/D steer, Space handbrake (always silent), H headlights low/high/off, N high beam, Z/X indicators (1.5 Hz blink, soft tick, auto-cancel after the turn), F hazards, G automatic/manual 6-speed gearbox with . / , shifting through R, N, D1-D6 (gear, RPM and km/h on the HUD), Y horn, R reset, E get out, C cycles 7 cameras (Chase, Close chase, Hood, Cockpit, Bumper, Cinematic, Free orbit) with FOV widening 65 to 80 with speed. No auto-drive. Traffic cars unchanged.
- Supercar outlook, like the reference photo (2026-12-07): the two drivable supercars are now dark gunmetal grey metallic with a clearcoat (0x23262b), black multi-spoke wheels, a darker tinted glass canopy, brighter slim white LED headlight strips and bigger black side air intakes — the low, sleek McLaren-style look from the photo. Same body, size, speed and driving feel; traffic cars keep their own colours. You drive it yourself with the keys: W accelerate, S brake/reverse, A/D steer, Space handbrake, E enter/exit, C camera, R reset, H headlights — no auto-drive.
- Distinct brake sound, separate foot brake and handbrake, and an inside-car view: S is the foot brake with its own squeal that screeches harder at speed, Space is a separate handbrake that locks the rear wheels, fully silent. A new Inside camera view (C cycles to it) looks forward over the driver's shoulder — the man in the red shirt, his hands on the steering wheel and the gear knob, the gear stick and the road ahead are all visible.
- Complete driver view: in the Inside view the glass canopy and roof hide themselves so nothing stands between you and the cabin — steering wheel with indicator and wiper stalks, gear stick with the glowing knob, live digital dashboard with speed and rev bar, centre nav screen, air vents, climate knobs and red engine-start button on the console, pedals, rear-view mirror and a warm dome light, plus the driver holding the wheel and the gear. The canopy comes back the moment you pick another view or get out.
- Real tyre-screech brake sound, reverse beeper kept: the foot brake (S) now plays a real tyre-screech recording — "Car - Tyre Screech" by vinish.dev, 1.87 s, louder when braking hard at speed, softer when gentle, looping while the brake is held. Reversing still beeps instead: while the car is actually moving backwards you hear a beep-beep-beep (950 Hz, like a reversing truck), and it stops the moment you stop reversing.
- Handbrake is now fully silent: pressing Space (handbrake) while driving makes no sound at all — no beeper, no screech, no ratchet click on pull or release. The foot brake (S) still plays the real tyre-screech recording, and reversing still beeps while the car is actually moving backwards.
- Driver view corrected (camera moved, not more items added): the old Inside camera sat dead behind the driver, so his torso hid the steering wheel, the dashboard cluster and the nav screen — the camera now sits left, back and high and looks at the dash, so the chrome steering wheel (with its yellow 12-o'clock marker), the bigger gear knob with its glowing red cap and cyan gate ring, the live speed/rev cluster, the nav screen, the controls and the driver are all in frame at once, with a warm cabin light in the Inside view.
- Glossy veined 3D leaves: every leaf is now a curved, pointed-oval leaf with a glossy light-to-dark green gradient, a visible pale vein down the middle and a slight shine — on the tree crowns, the palm leaflets and the leaves flying in the wind.

## Sound credit

Brake sound: "Car - Tyre Screech" by vinish.dev (https://vinish.dev/free-sound-effects), CC BY 4.0.
