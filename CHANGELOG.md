# Changelog

All notable changes to HTML Racing.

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
