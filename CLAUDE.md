# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

弹道大师 ("Ballistic Master") — a single-page, physics-based artillery game. The player adjusts launch **angle** and **power** to hit targets across 8 levels while contending with wind, walls, and air drag. All UI text is Chinese (zh-CN).

The **entire application lives in `index.html`** (~1100 lines): HTML markup, one `<style>` block, and one inline `<script>`. There is no build system, package manager, framework, dependency, or test runner, and `README.md` is a stub.

## Running & "testing"

- **Run:** open `index.html` directly in a browser, or serve the folder statically (`python3 -m http.server 8000` → `http://localhost:8000/`). No install or build step.
- **Level-solvability verifier (the de-facto test suite):** `verifyAllLevels()` runs automatically on load (bottom of the script). For every level it brute-forces the angle/power grid to prove the level is winnable and logs the result to the **browser console**. After changing any physics constant or level definition, open the console and confirm each level still reports solvable.
  - Verify one level from the console: `verifyLevel(3)` (0-based) — read the returned array's `hit` / `minDist` fields.
  - Caveat: the verbose logging path (`verbose=true`, which `verifyAllLevels` uses) references an undefined `r.best.*` and throws a `TypeError` partway through the report — so the automatic startup log is currently truncated. Call `verifyLevel(idx, false)` and inspect the return value, or change those `r.best.*` reads to `r.*`, to get a clean pass/fail.

## Architecture (all within `index.html`)

**Single loop, fixed-timestep physics.** `gameLoop()` is `requestAnimationFrame`-driven, caps frame `dt` at 0.05s, and sub-steps physics at a fixed `PHYSICS_DT = 1/240` so gameplay is frame-rate independent. `render()` redraws once per frame; its draw order (sky → clouds → wind → obstacles → ground → cannon → targets → aim → trail → projectile → particles → floating text → shots) is intentional layering — reorder with care.

**One global `state` object** holds everything mutable (current level, projectile, particles, trail, remaining targets, obstacles, wind/drag, score, stars…). `loadLevel(idx)` fully resets per-level fields. `totalScore` and `starsCollected` **persist across levels**; `retryLevel()` reloads the level without clearing them, and a replay can only raise that level's star count (`Math.max`).

**Levels are data.** The `LEVELS` array is the source of truth for each stage: `{ name, shots, targets, wind, drag, obstacles, hint }`. `shots: 999` means effectively unlimited (the HUD shows ∞ whenever `shotsAllowed > 99`). To add or edit a level, modify this array and re-run the verifier.

**⚠️ Physics is duplicated and must be kept in sync.** The projectile integration — gravity + horizontal `wind` acceleration + optional quadratic `drag` (`DRAG_COEFF`), with launch `speed = lerp(200, 550, power/100)` — is implemented **twice** with identical math:
- `simulateStep()` — the live gameplay simulation the game loop runs.
- `verifyShotHitsTarget()` — the level-solvability verifier.

(A third copy, `simulateShot()`, is defined but currently unused/dead.) Any change to gravity, drag, wind, or the power→speed mapping must be applied to **both** `simulateStep` and `verifyShotHitsTarget`, or the verifier will validate levels against different physics than the player actually experiences.

**Target coordinate convention (non-obvious).** A target `{ x, y, r }` anchors `y` at the **base** of its pole; the hittable circle is centered at `(x, y - r)`, above the anchor. This `y - r` offset recurs in `drawTarget`, `checkCollisions`, scoring (`onProjectileHit`), and the verifier (`distanceToTarget`) — they must stay consistent. A ground-level target uses `y: GROUND_Y - r`; an elevated target uses a smaller `y`.

**Canvas coordinates:** origin top-left, **y increases downward**. `GROUND_Y = 520` is the floor; the cannon fires from near the left edge (`CANNON_X = 95`, `LAUNCH_Y`). Core tunables live in the "核心配置" constants block at the top of the script.

**Scoring** (`calcScore` / `calcStars`): hit bonus + accuracy (closeness to bullseye) + efficiency (reward for using less power) + a leftover-ammo bonus on level completion; star ratings (0–3) are score-threshold based, out of 24 total (8 levels × 3).

**Inline handlers must stay global.** `nextLevel()`, `retryLevel()`, and `startGame()` are invoked from `onclick=""` attributes in HTML strings injected into the overlay, so they must remain top-level global functions.
