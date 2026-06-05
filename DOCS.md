# COMET — Technical Documentation

> Read this file to understand the **whole game** without reading the code.
> The game lives in `index.html` (single-file, zero-build). All balance numbers
> are centralized in **§14 `CONFIG`** (grep `const CONFIG`).
> 🔴 Sync rule: any change to features / chambers / difficulty / scoring updates
> this doc in the **same commit**. Outdated doc = bug.

---

## 0. FEATURE STATUS (read first)

| Feature | Status | Where (function / marker) |
|---|---|---|
| Core loop: latch-orbit → release-tangent → thread goal ring | ✅ | `press()`, `release()`, `stepPhysics()` |
| **Seamless auto-advance** (no popup, no Next button) | ✅ | `clearChamber()`, `ensureChambers()` — camera always follows comet; passing the ring only dissolves the barrier + ticks the counter |
| Vertical chained chambers (procedural) | ✅ | `genChamber()`, `chambers[]` |
| Gravity anchors (static + moving) | ✅ | `genChamber()`, `Anchor` pool, `updateAnchors()` |
| Goal ring (torus gate) | ✅ | `ring` per chamber, crossing test in `stepPhysics()` |
| Hazards: red pulsars + drifting debris | ✅ | `genChamber()`, `Hazard` pool, hit test in `stepPhysics()` |
| FLOW meter (build/decay) + slow-mo + score mult + bloom | ✅ | `updateFlow()`, `S.flow`, `S.timeScale`, bloom in `render()` |
| Difficulty ramp per chamber | ✅ | `genChamber()` reads ramps from `CONFIG` |
| Scoring + clean-thread bonus + flow multiplier | ✅ | `clearChamber()` |
| Light-trail, orbit tension glow, particles, shake | ✅ | `Trail` (InstancedMesh), `Parts` pool, `S.shake` |
| Audio: synth SFX + flow-reactive music | ✅ | `Audio`, `Music` |
| Haptics | ✅ | `haptic()` |
| localStorage records (best score / level / flow chain) | ✅ | `Save`, namespace `comet.*` |
| CDN-fail guard (Reload, no black screen) | ✅ | top-level `try/catch` around `import('three')` |
| Pooling + DPR cap + lowFX degrade | ✅ | pools + `MOBILE`/`lowFX` |
| QA hooks `?shot=` / `?sim` | ✅ | `applyShot()`, `runSim()` |

**Backlog / intentionally omitted:** PWA/service-worker (no offline need → avoids cache traps), online leaderboard.

---

## 1. Overview & Concept

### Market context (research 2026-06-05)
- **Genre hot:** one-button / one-input "flow" arcade (orbit-slingshot, momentum) is a perennial casual web/H5 niche — instantly graspable, endless, leaderboard-friendly. Endless + seamless-progression runners/flow games perform well on CrazyGames/Poki because there is no friction between attempts/levels.
- **Theme/style hot:** neon synthwave space remains evergreen for the arcade-neon family; "calm-but-tense flow" (à la *Orbit*, *ehide*, *Gravity*) is under-served in a polished 3D + bloom presentation.
- **Story/vibe:** "you are a comet of light threading gravity wells through deep space" — a clean, ownable fantasy; no IP risk.
- **Competitors:** classic orbit games nail the one-tap latch/release but feel flat (2D, no progression juice, hard level boundaries). **Gap:** make it 3D with bloom, give it a *seamless* chained-chamber journey (no level popups at all) and a **Flow** meta-layer (slow-mo + multiplier) that rewards staying in the zone.
- **Hook:** "A one-tap orbit-slingshot where the levels never stop — clear a chamber and you *flow* straight into the next, and the better your rhythm the more time bends to your will."

### Concept
- **Genre:** 3D one-input slingshot / momentum "flow" arcade, endless, seamlessly chained chambers.
- **Core loop (1 sentence):** *"Hold to latch onto the nearest gravity anchor and orbit it, release to fling off on a tangent and thread the goal ring — clear it and you flow straight into the next, harder chamber, forever."*
- **Win / Lose:** No win (endless, score chase). **Lose** = crash into a wall / the top barrier (missed the ring) / a hazard, or drift into the void (fall back below your progress).
- **Fantasy:** being a streak of light in perfect, effortless motion — momentum, timing, "the zone."
- **2D or 3D + why:** **3D (Three.js)** — depth, bloom, a light-trail comet and glowing gravity wells make the motion feel premium; the orbit reads beautifully in 3D.
- **Layout (mobile #1):** **A — Mobile-frame** (portrait column ≤480px, centered + letterboxed on desktop, no responsive breakpoints). The gameplay *is* a vertical column, so portrait is the native shape.

## 2. Tech stack
- Render: **Three.js r0.169** via importmap CDN (zero-build). Postprocessing: `UnrealBloomPass` (weak: strength 0.55, threshold 0.80).
- Gameplay plane: **XY plane** (z≈0), **head-on camera looking down −Z** (avoids the tail-camera control-inversion trap: screen-right = world +X, screen-up = world +Y).
- No external libs beyond Three + Google Fonts. Storage: `localStorage`. Audio: WebAudio synth (no files).

## 3. Lifecycle / State machine
`mode ∈ menu → playing → (paused) → dying → gameover → menu/playing`

- **menu:** title + difficulty pills + best stats. (`toMenu()`)
- **playing:** the continuous run. Fixed-step physics with an accumulator; `S.timeScale` (flow slow-mo) scales the step. (`startGame()`, `loop()`)
- **paused:** physics frozen, scene still renders. Manual pause is one of only two things that breaks Flow. (`pauseGame()`/`resumeGame()`)
- **dying:** ~1.0s crash sequence — shatter particles + screen shake + desaturate, then → gameover. (`crash()`)
- **gameover:** end-of-run panel (hero score + level reached + flow chain + retry). (`gameOver()`)

> ⭐ **There is no "level complete" state and no Next button.** Clearing a chamber (`clearChamber()`) never changes `mode`; it only dissolves the cleared chamber's barrier, ticks the LEVEL counter, bumps difficulty and Flow, and lets the camera keep flowing upward into the already-generated next chamber (~0.4s dissolve). The run is one unbroken journey.

## 4. Gameplay & rules
- **Field:** an infinite vertical column of width `W` (per chamber), centered at x=0, scrolling upward. Each chamber is a Y-span of height `CH_H`.
- **Comet:** always moving at the current `S.speed`. Two states:
  - **Free flight:** travels in a straight line (velocity magnitude held at `S.speed`).
  - **Latched/orbiting:** while the input is held, orbits the latched anchor at a fixed radius (the distance at the moment of latching, clamped to `[ORBIT_MIN_R, ORBIT_MAX_R]`), at constant linear speed `S.speed` (so angular speed ω = speed/r). Orbit direction continues the comet's prior heading (sign of cross(radius, velocity)).
- **Latch (press):** grabs the **nearest anchor within `LATCH_RANGE`**. Release (lift) → velocity becomes the orbit tangent → fly off.
- **Goal ring:** a torus at the top of each chamber. The chamber top is a thin **barrier line** whose only gap is the ring. When the comet crosses the chamber-top Y moving upward:
  - within `ringR` of the ring center → **clear** (seamless advance);
  - outside the ring → **crash** into the barrier (game over).
- **Crash / death:**
  - side wall: `|x| ≥ W/2`;
  - top barrier: cross top Y outside the ring;
  - hazard: within lethal radius of a pulsar or debris;
  - void: fall to `y < chamber.bottomY − VOID_DROP` (you regressed out the bottom).
  - Walls + barrier + hazards **telegraph** (glow red) as the comet approaches.

---

## 5. CHAMBER / LEVEL STRUCTURE ⭐

### 5.1 Level model
- ✅ **Endless + ramp**, expressed as discrete **chambers** chained vertically. Chamber index `L` (1-based) = the LEVEL counter. Chambers 1–5 are hand-authored intro/tutorial; 6+ are procedural from the difficulty curve.

### 5.2 Where chambers are defined
- `genChamber(L, entryX)` builds chamber `L`, given the x where the comet enters (= the previous chamber's ring x). It returns `{ L, bottomY, topY, W, ring:{x,r}, anchors:[], hazards:[] }` and binds pooled meshes.
- `INTRO[]` holds explicit overrides for L=1..5 (ring x, anchor layout, hints). For L≥6 everything is computed from `CONFIG` ramps.
- An anchor entry: `{ x, y, mx, my, amp, freq, phase }` (mx/my = motion axis; amp=0 → static).
- A chamber is **playable by construction**: the primary anchor is placed on a smooth arc between the entry point and the ring, at a latch-able distance, so a single orbit-and-release threads the ring. Extra anchors/hazards are layered on for higher L. Verified by the auto-pilot in `?sim` (see §15.5).

### 5.3 Intro chambers (hand-authored)
| L | Ring | Anchors | Hazards | Teaches (hint) |
|---|------|---------|---------|----------------|
| 1 | centered, large | none | none | "You're a comet — you're already moving" (free pass, feel the flow) |
| 2 | offset right | 1 static (left) | none | "HOLD to latch & orbit · RELEASE to fly off" |
| 3 | offset left | 1 static (right) | none | "Release when the tangent points at the ring" |
| 4 | offset | 2 static | none | "Chain anchors to steer" |
| 5 | offset, smaller | 2 static | none | "Keep your Flow up" |

### 5.4 Procedural curve (L ≥ 6)
Per chamber, from `CONFIG`:
- width `W = max(W_MIN, W_BASE − (L−1)·W_RAMP)`
- ring radius `ringR = max(RING_MIN, RING_BASE − (L−1)·RING_RAMP)`
- anchors `n = min(ANCHOR_MAX, 1 + floor(L/4))`
- moving anchors begin at `L ≥ MOVE_FROM` (amplitude grows with L) — **the primary anchor always stays static** so a reliable solution exists; only extra anchors drift
- pulsars: 1 from `L ≥ PULSAR_FROM`, 2 from `L ≥ PULSAR2_FROM`
- debris: 1 from `L ≥ DEBRIS_FROM`
- base speed `S.speed = min(SPEED_MAX, SPEED_BASE·diffMul + (L−1)·SPEED_RAMP)`

### 5.5 Progression & milestones
- LEVEL counter = chamber index, ticks up the instant a ring is threaded.
- Biome tint (background hue / fog) drifts every `BIOME_EVERY` chambers for a sense of travel.

---

## 6. DIFFICULTY STRUCTURE ⭐

### 6.1 Modes (a starting multiplier on speed + how fast the ramp bites)
| Mode | speed ×mult | ring start | width start | hazards |
|---|---|---|---|---|
| Easy | 0.85 | +0.4 bigger | +1.5 wider | start later (+4 L) |
| Normal | 1.0 | baseline | baseline | baseline |
| Hard | 1.15 | −0.2 smaller | −1.0 narrower | start earlier (−3 L) |

Modes set `S.diffMul`, `S.ringBias`, `S.wBias`, `S.hazBias` (see `DIFF` in CONFIG).

### 6.2 In-run ramp
Everything in §5.4 is a function of `L`, so difficulty climbs continuously: chambers narrow, rings shrink, anchors multiply then move, hazards appear, base speed rises. **Desired curve:** chambers 1–5 effortless (teach), 6–15 a gentle climb, 16–30 demanding (moving anchors + hazards + tight rings), 30+ expert. Speed caps at `SPEED_MAX` so reaction time (not raw math) becomes the true ceiling.

### 6.3 To tune difficulty → see §15.2.

---

## 7. SCORING ⭐

### 7.1 Sources
| Action | Base | Multiplier | Full formula |
|---|---|---|---|
| Clear a chamber | `CLEAR_BASE` | `×(1 + L·CLEAR_LVL) × flowMult` | `round(CLEAR_BASE · (1+L·CLEAR_LVL) · flowMult)` |
| Clean thread (center-ish) | `THREAD_BONUS` | `×accuracy × flowMult` | `round(THREAD_BONUS · (1 − d/ringR) · flowMult)` where `d` = distance from ring center |

### 7.2 Flow multiplier
- `flowMult = 1 + (flow/FLOW_MAX)·(FLOWMULT_MAX − 1)` → ranges **×1 → ×3**.
- Shown live in the HUD next to the Flow bar.

### 7.3 FLOW meter (signature hook)
- `flow ∈ [0, FLOW_MAX]`. Clearing a chamber: `flow += FLOW_GAIN`. Free flight decays it: `flow -= FLOW_DECAY·dt` → **dawdling / late release drops Flow.**
- **Clean clear** (thread distance < `ringR·CLEAN_THRESH`, no wall-graze since last clear, cleared under `DAWDLE_T`s): keeps the **flow chain** going (`S.chain++`).
- **Miss** (a wall/hazard *near-graze*, or a sloppy/slow clear): `flow −= FLOW_GRAZE_DROP` and the chain resets to 0 — non-fatal, the run continues. (A *crash* ends the run.)
- **Flow state:** at `flow ≥ FLOW_HI` → `S.timeScale` eases to `DILATION` (gentle slow-mo), bloom intensifies, a screen tint + music layer kick in. This is the high-Flow slow-mo "zone."

### 7.4 Records (localStorage `comet.*`)
- `comet.bestScore`, `comet.bestLevel` (highest chamber reached), `comet.bestChain` (longest clean Flow chain). Shown on menu + game-over.

### 7.5 To change scoring → see §15.3.

## 8. Economy
None (pure score chase).

## 9. Hazards / objects
| id | look | effect | appears |
|---|---|---|---|
| anchor | glowing well + ring | latch target (orbit) | every chamber |
| moving anchor | anchor that bobs/drifts | harder latch target | `L ≥ MOVE_FROM` |
| pulsar | red emissive orb, pulsing | lethal within `PULSAR_R` | `L ≥ PULSAR_FROM` |
| debris | small grey rock drifting across | lethal within `DEBRIS_R` | `L ≥ DEBRIS_FROM` |
| goal ring | accent torus at chamber top | the gate to clear | every chamber |

## 10. Audio
- SFX: `latch` (rising tone), `whoosh` (release; pitch rises with consecutive latches / chain), `chime` (ring threaded), `clear`, `flow` (entering flow state), `graze` (near-miss), `crash`, `over`.
- Music: layered synthwave pad + arpeggio scheduled via WebAudio; **intensity (extra arp layer + brightness) scales with Flow**; tempo nudges with level. Mute toggle + per-channel Settings (music/sfx/haptic).

## 11. Controls
- **One input:** press-and-hold = latch nearest anchor & orbit; release = fly off on the tangent.
- **Desktop:** mouse hold / **Space** hold. Esc/`P` = pause.
- **Mobile:** touch hold anywhere on the play area. Haptic pulse on latch/clear/crash. Anti tap-leak: overlays disable pointer-events when hidden.

## 12. State object `S` (key fields)
```
mode, diff, diffMul, ringBias, wBias, hazBias,
score, level(=chamber L), best*, 
comet:{x,y}, vel:{x,y}, speed, holding, latched(anchor|null), orbitR, orbitDir, orbitAng,
chambers[], cur (index of chamber the comet is in), maxY,
flow, flowState, chain, timeScale, shake, biomeHue,
prevY (for ring-crossing), grazedThisChamber, chamberEnterT
```

## 13. localStorage keys
| key | meaning |
|---|---|
| `comet.bestScore` | best score |
| `comet.bestLevel` | highest chamber (level) reached |
| `comet.bestChain` | longest clean Flow chain |
| `comet.muted` | master mute |
| `comet.music`/`comet.sfx`/`comet.haptic` | settings toggles |
| `comet.onboarded` | first-run How-to-Play shown |
| `comet.diff` | last difficulty chosen |

---

## 14. BALANCE NUMBERS (single source of truth) ⭐
All gameplay numbers live in `const CONFIG = {…}` near the top of the module in `index.html` (grep `const CONFIG`). Summary of the locked values:

```javascript
const CONFIG = {
  // comet & motion
  COMET_R: 0.42, SPEED_BASE: 7.0, SPEED_MAX: 12.5, SPEED_RAMP: 0.085,
  // latch / orbit  (latch range == max orbit radius → no inward snap on grab)
  LATCH_RANGE: 5.0, ORBIT_MIN_R: 1.0, ORBIT_MAX_R: 5.0,
  // chamber geometry  (rings/anchors biased to the central band so orbits fit inside the walls)
  CH_H: 16, W_BASE: 12, W_MIN: 7, W_RAMP: 0.17,
  RING_BASE: 2.3, RING_MIN: 1.15, RING_RAMP: 0.042, RING_TUBE: 0.07,
  WALL_DANGER: 1.0,          // x-distance from wall that telegraphs + counts as a graze
  VOID_DROP: 11,             // fall this far below the chamber floor → void death
  // anchors / hazards
  ANCHOR_R: 0.55, ANCHOR_MAX: 4, MOVE_FROM: 8,
  PULSAR_R: 0.85, PULSAR_FROM: 10, PULSAR2_FROM: 18,
  DEBRIS_R: 0.5, DEBRIS_FROM: 14, DEBRIS_SPEED: 2.2,
  // flow
  FLOW_MAX: 100, FLOW_GAIN: 26, FLOW_DECAY: 3.5, FLOW_HI: 70,
  FLOW_GRAZE_DROP: 28, DILATION: 0.82, FLOWMULT_MAX: 3,
  // scoring
  CLEAR_BASE: 100, CLEAR_LVL: 0.06, THREAD_BONUS: 60, CLEAN_THRESH: 0.7, DAWDLE_T: 7,
  // presentation
  BIOME_EVERY: 6, TRAIL_LEN: 24, PART_MAX: 220,
  // difficulty modes
  DIFF: {
    easy:   { mul:0.85, ring:+0.4, w:+1.5, haz:+4 },
    normal: { mul:1.00, ring:0.0,  w:0.0,  haz:0  },
    hard:   { mul:1.15, ring:-0.2, w:-1.0, haz:-3 },
  },
};
```

---

## 15. HOW-TO recipes ⭐

### 15.1 Add / change an intro chamber
1. Edit the `INTRO` array (L=1..5 overrides) in `index.html`.
2. Each entry: `{ ringX, ringR?, anchors:[{x,y,...}], hint }` (y is relative to chamber bottom).
3. Update **§5.3** table here. Re-run `?sim` (§15.5) to confirm clearable. Commit with DOCS.

### 15.2 Tune difficulty
1. Change ramp constants in **§14 CONFIG** (`W_*`, `RING_*`, `SPEED_*`, `*_FROM`, `DIFF`).
2. Update **§5.4 / §6** tables to match.
3. Run `?sim` and check the auto-pilot clear-rate curve; play each mode.
4. Commit with DOCS.

### 15.3 Change scoring
1. Edit `CLEAR_BASE / CLEAR_LVL / THREAD_BONUS / FLOWMULT_MAX` in §14.
2. Update **§7** formulas/tables.
3. Verify HUD + records. Commit with DOCS.

### 15.4 Add a hazard / power
1. Add to `genChamber()` + a pool + a hit test in `stepPhysics()`.
2. Update **§0 feature table** + **§9**.
3. Commit with DOCS.

### 15.5 Verify chambers are solvable (`?sim`)
- Open `index.html?sim` (or `?sim=80`): an auto-pilot plays N chambers with a greedy latch/release heuristic using the **real physics**, and writes a clear-rate table to `#simOut` + `document.title`. Use it to confirm the curve stays clearable after any balance change (target: bot clears the large majority across L=1..60; humans do better with planning).

---

## 16. Changelog
- **2026-06-05** (initial): COMET created — orbit-slingshot, seamless chained chambers, Flow meter + slow-mo, hazards, full juice/audio, QA hooks.

> **Last updated:** 2026-06-05 · branch `main`
