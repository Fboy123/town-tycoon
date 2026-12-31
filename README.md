# Town Tycoon: Open World

> **HAR CHEEZ TOOTTI HAI — everything breaks.** Trees fall, lamps bend and go dark,
> hydrants spray, gas pumps explode, containers crack, houses and buildings take
> staged damage. Nothing in this town is only decoration. Walk away, and the town
> slowly repairs itself — so you can break it again.

Town Tycoon: Open World is an original open-world tycoon/action game for Android,
built with **Godot 4.3 (GDScript, GL Compatibility)** and designed to run smoothly
on mid-range phones (developed and phone-tested against the Poco X3 Pro / Adreno 640
class of hardware). Start with a supermarket, grow a business empire, explore a
living town and its districts, drive, fly, sail, race, and follow an original story.

All models, characters, vehicles, sounds, music and art in the current game are
**original and code-generated** (see [LICENSES.md](LICENSES.md) and
[CREDITS.md](CREDITS.md)). No third-party game assets, brands or recordings ship
in the APK.

## Highlights

- **Everything destructible** — 27+ categories with crack → lean → fallen stages,
  pooled debris, far-only auto-repair and save-serialised damage. Shops and mission
  buildings are protected so the game can never soft-lock.
- **Living open world** — city, Maple Town, Market Row, Downtown, Mirror Lake,
  Sunfall Beach, Amber Dunes desert, Pinewood Forest, Emerald Jungle, Frostpeak
  Pass snow, Greenfields, harbour, North Hills and the second town of Palmshore.
  Day/night cycle with clear sky, sun and moon (weather removed in v93 for performance).
- **Business tycoon** — supermarket and tailor shop, staff, customers, stock,
  suppliers, price wars, credit score, properties, safehouses, business upgrades
  and empire titles from Starter to Town Tycoon.
- **Story and missions** — three story acts with cutscene camera and dialogue
  choices, a bank heist, races, escort, demolition, rescue, mega-mart shift,
  harbour lease, side activities (taxi, ambulance, fire, vigilante), stunt jumps,
  hidden packages, ghost races and weekly challenges.
- **Vehicles** — 100 vehicle ids including 24 original sports cars and 24 original
  sports bikes, trucks, bus, boats, mini-submarine, helicopter, plane, train,
  metro and cable car. Per-class handling, suspension, surfaces, crash damage,
  realistic collision momentum, drifting with smoke/skid marks/screech, deep
  modification (engine/brake/suspension/armour/turbo) and customisation
  (colour/spoiler/tyres/neon/plate). Drivers and riders sit properly with hands
  on the wheel/handlebar/controls.
- **People** — detailed code-built player and NPCs with varied faces, hair, outfits
  and accessories, full animation, routines (home/work/shop/leisure), conversations,
  reactions, traffic with lane discipline and signals, and fair police pursuit
  (0–5 stars, roadblocks, spike strips, helicopter searchlight and rappel).
- **Phone in hand** — tap PHONE and the character raises a real 3D phone. Contacts,
  messages, calls, camera/selfie/gallery, map search and waypoint, taxi, bank,
  radio (5 original stations), stock market, TownWeb browser, ghosts, challenges
  and settings all work inside it, with notifications, ringtones and vibration.
- **Sound** — every sound is original and synthesised in code: distinct NPC, player
  and main-character voices, per-class engines and horns, drift screech that follows
  slip/speed/surface, footsteps by surface, weather, ambience, weapons and
  material collisions.
- **Godmode and diagnostics** — godmode panel (money, wanted, teleport, time,
  weather, vehicle spawn into free space) and an in-game diagnostic log that records
  lag spikes, glitches and crashes with position/version/quality, exportable from
  the pause menu so problems can be sent back and fixed from evidence.
- **Accessibility and controls** — text/button scale, colourblind palettes, high
  contrast, reduced shake/flash, one-handed layout, controls editor
  (move/resize/reset), English and Roman Hinglish UI, quality presets
  (Saver/Balanced/Sharp/Best) with dynamic resolution that recovers sharpness.

## Controls

| Action | Control |
|---|---|
| Move | Left joystick (push to edge to sprint) |
| Camera | Drag right side of screen; CAMERA button cycles views incl. first-person |
| Run / Jump / Crouch / Fight | On-screen buttons (contextual) |
| Drive / Board / Use | Context prompt button near vehicles, doors and services |
| Steering, pedals, handbrake, nitro, horn, lights | Driving cluster; steering scheme selectable in Settings |
| Phone | PHONE button — character holds the phone, apps open inside it |
| Menu | MENU hub (missions, dealer, customise, weapons, map, settings…) |
| Pause / log export | Pause button → Export log |
| Swim | STICK to move, DIVE / SURFACE / SPRINT buttons |
| Plane / helicopter | UP / DOWN / FORWARD + TURN, one-tap TAKE OFF / LAND assist |
| Parachute | Jump from height, joystick steers, flare to land |

Buttons only appear when relevant, can be moved/resized in the controls editor,
and reset to default at any time.

## Districts

Market Row · Downtown · Maple Town · South Hills · Mirror Lake · Sunfall Beach ·
Amber Dunes · Pinewood Forest · Emerald Jungle · Frostpeak Pass · Greenfields ·
Harbour · North Hills · Palmshore. District entry signs, minimap labels and
entry toasts keep you oriented; the phone map shows the full world with search
and waypoint routing.

## Install and saves

1. Download the APK from GitHub Releases → `latest`.
2. Install it **over the old app** — the signing key is fixed, so saves are kept.
3. A fresh install shows no Continue button until a real save exists.
4. Saves are written atomically with a backup; older saves migrate forward.

## Building

The repo ships zips at the root. GitHub Actions (`.github/workflows/build.yml`,
`barichello/godot-ci:4.3`) merges the asset zips with the current `vNN_code.zip`,
deletes all legacy model/music/art files (with asserts, so the APK stays
licence-clean), imports, exports the release APK and publishes it to Releases
`latest`. Local tests:

```
godot --headless --path . res://tests/run_tests.tscn
```

Exit code is the number of failed checks; the suite must be green before packaging.

## Version history

| Version | Date | Highlights |
|---|---|---|
| v63 | 2026-12-30 | Crash/lag root-cause fixes, streaming, shaders, night headlights |
| v64 | 2026-12-30 | Water/rainy-road realism, foam, wet shore, terrain, overcast |
| v65 | 2026-12-30 | Real lamps, explorable houses, fight/gun polish, desert/jungle, boat/air fixes |
| v66 | 2026-12-30 | Mist/moon glitter, grass, foot-slide match, destructible props, code character, Snow Pass |
| v67 | 2026-12-30 | Dynamic-resolution anti-trap, heli/desert/outfit fixes, Day Report counters |
| v68 | 2026-12-30 | 10 free repos studied (equivalents built), character rebuild, Fx, skid-mark draw fix |
| v69 | 2026-12-30 | Log-driven streaming budget, 6 explorable houses, all buildings destructible, new boats/air, cameras, clouds, traffic lanes |
| v70 | 2026-12-30 | **All old 3D models removed** (APK ~198 MB → ~50 MB), Phase 1 feel, everything-destructible signature |
| v71 | 2026-12-30 | Phase 2 vehicles/physics: handling classes, surfaces, tyre sound, crash stages; x3 speed feature removed |
| v72 | 2026-12-30 | Phase 3 density: storefronts, stalls, parked cars, 7 interiors with services, weather life, 11 districts |
| v73 | 2026-12-30 | Phase 4 story Act II, heist/races/activities, phone contacts/messages, radio, empire |
| v74 | 2026-12-30 | Phase 5 graphics/sound: materials, neon, footsteps, ambience; legacy music replaced with original loops |
| v75 | 2026-12-30 | Phone-evidence fix: performance step-down, compact HUD, detailed minimap, visual fixes, save-clobber bug |
| v76 | 2026-12-30 | Phase 6 interiors depth, hotel/mall, living businesses, home customisation |
| v77 | 2026-12-31 | Phase 7 harbour + North Hills, Act III harbour lease, ferry, quarry, radio tower |
| v78 | 2026-12-31 | Phase 8 ghost races, share codes, weekly challenges, local leaderboards |
| v79 | 2026-12-31 | Phase 9 polish, accessibility, English/Hinglish localisation, tutorial |
| v80 | 2026-12-31 | Player/accessories, seated poses in every vehicle, vehicle detail, proper drifting |
| v81 | 2026-12-31 | Character/NPC detail, animation, new UI, godmode panel, diagnostic log system |
| v82 | 2026-12-31 | Graphics, NPC life routines, traffic and police AI fairness |
| v83 | 2026-12-31 | Original synthesised sound, mission film quality, licence purge clean (APK 28.3 MB), 24 sports cars + 24 sports bikes, 3D phone in hand, mega-mart mission, pet, customise, map, controls editor |
| v84 | 2026-12-31 | First-person, weapon wheel/mods, train/metro/cable car, underwater/submarine, stock market/internet, character switch, sports/cinema |
| v85 | 2026-12-31 | Jungle/desert/grass/trees systems, realistic vehicle collision, parachute, casino/nightclub, deep mods, Palmshore, storm, fire brigade |
| v86 | 2026-12-31 | Original distinct voices/engines/horns/drift sound (free audio-synthesis techniques), realistic cars/bikes detail and handling, full phone apps with taxi/selfie/gallery/notifications, realistic clouds with no ground/water shadow blobs, swimming buttons, controls/maps audit, grounding audit so tyres and feet never sink, professional README |
| v87 | 2026-12-31 | Max-realistic cars/bikes detail, materials, handling and interior customise; graphics/character/voice/animation depth; school/office interiors, festival seasons and city snow; harbour island (Coral Cay) with ferry; NPC relationships; grounding/perf audit fixes. No online multiplayer |
| v88 | 2026-12-31 | Full 3D vehicle/bike model rebuild: every car, bike, truck, bus and boat/aircraft sculpted with Blender 4.2.9 LTS (original designs, packed mesh data in data88/, +0 draws), realistic wheels/interiors/materials, damage/customise/seated pose preserved, screenshot-audited per class |
| v89 | 2026-12-31 | Blender buildings batch: 24 original building types (houses/shops/towers/bank/hospital/police/school/hotel/mall and more, packed data89/, 2 draws each) with facade detail, staged destruction (crack/hole/collapse, protected shops, far auto-repair); urgent phone-FPS fix: manual low quality now truly lowers cost (shadows/glow off, far/traffic/ped caps, distance+screen-size culling, LOD, streaming prefetch, dynamic-resolution anti-trap, measured draw/prim budgets); vehicle body bend/crumple per impact zone, detachable panels, fire/smoke stages, handling; police witness/report-delay/search tactics; minimal driving buttons (extras behind MORE), centre-screen text cleared; Blender train/track/road detail and 6 gun classes in hand. Original designs only, no online |
| v90 | 2026-12-31 | Car body redesign from reference inspiration (original designs only): Blender automotive loft for all car classes (low wide stance, wheel-arch cutouts + liners, tumblehome, tapered glasshouse with pillars, panel gaps, sculpted headlight/DRL + tail bar, grille/intakes, splitter/diffuser/spoiler, mirrors/handles/exhaust, clearcoat paint, hi/lo LOD, +0 draws); all bikes Blender-rebuilt (11 classes: sport/superbike/naked/cruiser/chopper/tourer/adventure/dirt/classic/scooter/drag, tank/fairing/frame/engine/forks/chain/exhaust/discs, grip-exact; v91 superbike addition: original metallic black + green aero superbike for supersport bikes - layered fairing with panel gaps/winglets/vents, ram-air nose, swept LED lamps, shorty exhaust, drilled twin discs, green calipers/shock/sprocket carrier, hi/lo LOD, no brand/badge/livery text); realistic Blender guns (6 classes + attachments) with ADS, recoil, muzzle/shell/tracer, spread, fire modes, reload, material impacts, wall occlusion; traffic no-overlap (length-aware queue/lane clearance, spawn free-space, separation), dusk/night asphalt no longer blue, centre text edge-minimal, market/night vehicle LOD. No online |

| v91 | 2026-12-31 | Character/NPC Blender batch (original characters only, no copied likeness/brand): 212 Blender part variants (6 body types, 3 face shapes per sex, 6 hairstyles, beards, tee/hoodie/shirt + stripe/raglan, plain/jeans/cargo/shorts, sneaker/runner/boot, cap/vest/apron/tie role extras) with anatomy/face/hands/cloth detail, palette-slot recolour from existing params so save/customise/outfit/roles preserved, hi/lo LOD (player hi, NPC lo on low quality), same pivot rig/animation; expression/blink/talk application, crowd tick throttling by quality/distance, hand-contact IK fix (aim/drive/bike), head-hidden/char-switch/outfit bug fixes; superbike addition (see v90 row). No online |
| v92 | 2026-12-31 | Performance overhaul from Poco X3 Pro + RMX5070 phone logs: hard draw/prim/node budgets with escalating shed, honest device quality caps, vehicle/NPC alive caps + far LOD shells, spawn queue (god/thug/civ staggered, pool/recycle), script-tick stagger/spatial budgets, frame-pacing/FPS-lock governor (30/60/90/120 target, adapt before drop, p95 diag); touch/ram no longer blackens paint (scorch only explosion/wreck); superbike rebuilt v2 + patrol cruiser + muscle fastback + hypersport + 6 new original bikes (Fighter 1100, Highlander ADV, Twinpulse Concept, Duskline Low Cruiser, Quadtrail ATV, Saber 750) — all original Blender designs, reference files inspected for detail level only, nothing copied/imported. No online |
| v93 | 2026-12-31 | Weather removed completely (rain/snow/fog/storm/wind/heat, settings/UI/NPC reactions/umbrellas/wet roads; day/night sun/moon clear sky only, old saves migrate); FPS-first drastic optimisation: hard budgets draws 110/150/220/300 + prims/nodes caps, shorter camera/cull ranges, traffic/NPC/parked/god caps cut, far LOD shells, spawn/tick budgets, traffic CPU far-skip, FX/particle/omni/glow/shadow cuts, dynres + FPS-lock governor defending selected 30/60/90/120 target (adapt before drop). Phone FPS is the proof, no lag-free guarantee. No online |
| v94 | 2027-01-01 | Visibility restored + invisible optimisation: near-protect 40m (characters/vehicles/buildings never hidden near), generous cull/far ranges with hysteresis anti pop-in, caps downgrade detail only never hide, fewer NPCs with copy-paste shared NPC/vehicle/building models + shared texture/material/atlas reuse (tint/scale/accessory variety, limited unique models/textures loaded), limited preload/pools/velocity prefetch, FPS-lock 30/60/90/120 adapt far/dynres only. Weather stays removed. Phone FPS/look is the proof, no lag-free guarantee. No online |
| v95 | 2027-01-01 | CODE-ONLY rebuild: all shipped model bins (data88-92), PNG textures/icons/art and OGG/WAV audio removed; vehicles/bikes/guns/buildings/characters/animals/props/train are pure GDScript code geometry, textures/materials/shaders and all sound/music/voices are code-generated/synthesised (only .gdshader code ships). Single FULL graphics preset - quality/FPS/dynres/shadow options removed from UI, internal invisible scaling only defending 120 target. Weather stays removed, gameplay/map/missions/save/controls preserved. Phone FPS/look is the proof, no lag-free guarantee. No online |

Earlier versions (v4–v62) built the supermarket tycoon, open city, vehicles,
animals, weather and story foundations; their detailed history is preserved in
git history.

## Licence and credits

Current shipped content is original/code-generated. Remaining third-party items
are the Godot engine (MIT) and a sea shader (MIT); free audio-synthesis and
technique references are documented in [REPOS.md](REPOS.md). Vehicle (v88/v90), building, train/road/gun (v89/v90) and character (v91) models are authored with Blender 4.2.9 LTS as a build-time tool only (original designs, no downloaded models); full notices in
[LICENSES.md](LICENSES.md) and [CREDITS.md](CREDITS.md). Techniques were learned
from references; no other game's assets, names, map, vehicles or recordings are
used. This README is updated and pushed with every version.
