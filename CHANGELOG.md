# Changelog

All notable changes to HTML Racing.

## [0.14.0] — 2026-12-07

### Added
- **Synthesized audio**, generated with WebAudio so the game stays a single HTML file:
  - Engine note rises in pitch and volume with speed, with an idle burble in the countdown.
  - Tyre screech builds with slip angle and drift, plus a low rumble when off the asphalt.
  - Ramp launch whoosh, landing thud (scaled by impact), and wall-hit thump.
  - Checkpoint chime, lap jingle, 3-2-1 countdown beeps, GO tone and a finish fanfare.
- **M** mutes/unmutes all sound; a `MUTED` indicator appears in the HUD while muted.

### Fixed
- Checkpoint detection now uses the active track's own width instead of the global 200-unit default, matching the 240/200/190/170 road widths.

## [0.13.0] — 2026-12-07

### Added
- **Per-track visual identity** for all four circuits.
  - Each track has its own sky/fog, grass, asphalt, barrier, rail and 2D canvas palette.
  - Speedway gains grandstands, Peanut and Serpentine get trees and rocks, and City Circuit gets lit buildings.
  - Themes apply to both the 3D scene and the 2D top-down view.

## [0.12.0] — 2026-12-06

### Changed
- **New track line-up** with four clearly different layouts instead of four rounded loops.
  - **Speedway** — wide, fast oval with long straights and two big jumps.
  - **Peanut** — two-lobed dumbbell with tight waists and sweeping lobes.
  - **Serpentine** — flowing three-lobed circuit with a concave kink and three smaller jumps.
  - **City Circuit** — tight rounded rectangle with flat sides and angular corners.
- Tracks now have individual road widths: 240 (Speedway), 200 (Peanut), 190 (Serpentine), 170 (City Circuit).
- Ramp positions and heights are tuned per layout.

### Notes
- Best times are stored per track ID; the new tracks start with fresh records.

## [0.11.1] — 2026-12-06

### Fixed
- The 3D chase camera no longer dips below the ramp surface while the car climbs quickly.
  - Upward camera motion now follows much faster, and the camera is clamped to stay a safe clearance above the ramp or ground beneath it.

## [0.11.0] — 2026-12-06

### Added
- **Ramps and jumps** on every track, with two launch ramps per lap.
  - 3D: solid wedge meshes with banded orange/gold surfaces, side walls, a lip face and white edge rails.
  - 2D: striped ramp bands with white edge rails and chevrons at the base.
  - The minimap marks ramp sections in orange.
- **Airborne physics.** The car rides up the ramp surface, launches off the lip and falls under gravity.
  - Reduced steering, grip and throttle while in the air; landing scrubs speed based on impact.
  - The HUD shows `AIR` while the car is off the ground.
- The chase camera rises smoothly with the car, and the car pitches up on ramps and through jumps.

### Changed
- Help guide now explains ramps, air control and landing.
- In-game changelog updated to 0.11.0.

## [0.10.0] — 2026-12-06

### Added
- **Minimap** in the bottom-left corner while racing or paused.
  - Track outline, your car, the start/finish line and the next checkpoint (gold).
- **Next-checkpoint arrow** in the 3D chase camera, shown when the next gate is off to the side.
- **3-2-1-GO countdown** at the start of every race.
  - The car and lap timer stay locked until `GO`; a short `GO!` flash follows.
  - Pausing during the countdown freezes it.
- **Saved best times** per track, stored in `localStorage`.
  - Best lap is shown next to each track in the menu and pause menu; the selected track's best lap and best total appear under the title.
  - Totals are kept separately for each lap count (1/3/5/7); the selected track's best lap and best total also appear under the menu title.
- **Lap count selector.** Press `L` in the menu to cycle through 1, 3, 5 and 7 laps.

### Changed
- Help dialog now covers the countdown, minimap, checkpoint arrow, saved times and lap selector.
- Menu and pause-menu footers now show the lap count and the new keys.

## [0.9.0] — 2026-12-03

### Added
- **Visual checkpoints.** Every checkpoint now has a gate with two posts, an overhead beam, and a painted line across the road.
  - The **next checkpoint** is highlighted in gold and pulses in 3D; in 2D it is a thick gold line with edge markers.
  - Other checkpoints are blue; the start/finish gate is white and the 2D checkered start line is kept.
  - Gates rebuild correctly when switching tracks.

### Changed
- **Escape now pauses** during a race as well as resuming from the pause menu. `P` still works too.
- Menu and pause-menu text updated to `P/Esc pause` and `P/Esc pause/resume`.

## [0.8.0] — 2026-12-03

### Added
- **How to Play dialog.** Press `H` (or `?`) for controls, drifting tips and a race guide.
  - Scrollable panel, available from the menu, pause menu, finished screen, or mid-race.
  - `H` and `C` switch between help and changelog; `Esc` or `Enter` closes either.
  - Opening it mid-race pauses the physics and lap timer.
- Menu and pause-menu help text now lists the help key.

## [0.7.0] — 2026-12-03

### Added
- **Track barriers** around every circuit, rendered in both 3D and 2D.
  - 3D: white wall ribbons with a red top rail, casting/receiving shadows.
  - 2D: red/white barrier band around the asphalt.
  - Collision: the car is kept inside the track, bounces off the wall, scrubs speed on hard impacts, and can scrape along the barrier through corners.
- **In-game changelog screen.** Press `C` from the menu, pause menu, or mid-race.
  - `↑`/`↓` (or `W`/`S`) scroll, `PageUp`/`PageDown` jump, `Home`/`End` jump to the ends.
  - Close with `C`, `Esc`, or `Enter`.
  - Opening it mid-race pauses the physics.

### Changed
- Menu and pause-menu help text now lists the changelog key.

## [0.6.0] — 2026-12-03

### Added
- **PolyTrack-style drift physics.** The car now has a real slip angle: grip normally keeps it planted, but the rear can break loose for controlled oversteer.
  - **Handbrake / drift:** `Space` or `Shift`. Holds a slide while you keep the wheel turned.
  - **Brake-tap initiation:** tap `S`/`↓` while turning above ~120 speed for a lighter drift without the handbrake.
  - **Counter-steer to hold**, straighten the wheel (or slow right down) to grip back up.
  - **Drift exit boost:** hooking up out of a slide gives a small forward push.
  - Arcade self-align assist caps slides at ~43° so the car can't spin out.
- HUD **DRIFT** indicator while the car is actually sliding.
- Drift keys listed in the menu and pause menu.

### Changed
- Lateral grip now varies slightly with speed for a natural high-speed arcade slide.
- Off-track or slowing below the drift threshold cancels a drift.
- Existing steering limits and 120 Hz fixed timestep retained, so normal driving still feels gentle.

## [0.5.0] — 2026-12-03

### Added
- **2D / 3D toggle** (`V`). 3D uses Three.js/WebGL; 2D is the original top-down canvas view. Works from the menu, while racing, paused, and finished.
- **Pause menu** (`P` / `Esc`) with a live track list: `←`/`→` switches tracks, `Enter` starts the selected track, `R` restarts, `V` toggles view.
- **In-game 2D/3D badge** on the HUD.
- This changelog.

### Changed
- Steering is much gentler: `steerRate` 1.9 → 1.2 rad/s, plus a speed-based cap (`maxLateralAccel 480`), softer input easing (`steerResponse 6`), and a near-zero-speed steering gate.
- Top speed 560 → 520.
- Track width 150 → 200 for more room before going off-road.
- Smoothed the **Stadium** circuit (8 control points) so it is drivable at speed.

### Fixed
- Camera no longer whips sideways while steering — camera yaw is smoothed independently, keeping the car centred.
- 120 Hz fixed-timestep physics with render interpolation for smooth motion at any refresh rate.

## [0.4.0] — 2026-12-03

### Added
- 3D rendering with Three.js: sky/fog, sun + shadows, grass ground, road ribbon mesh, 3D car, chase camera.
- HUD moved to a separate 2D overlay canvas.

### Changed
- Car physics, lap/checkpoint logic, and track data reused from the 2D version.

## [0.3.0] — 2026-12-03

### Added
- Track selector: 4 tracks (Rounded Circuit, Oval, Stadium, Diamond).

### Fixed
- More forgiving checkpoint radius (0.62 → 0.85 × track width).

## [0.2.0] — 2026-12-02

### Added
- Lap timing (total, current, best), 3-lap race, speedometer, checkpoint HUD.
- Pause and restart (`P`, `R`).

## [0.1.0] — 2026-12-02

### Added
- Initial top-down HTML5 canvas racer: smooth spline circuit, arcade car physics, off-track penalty, keyboard controls.
