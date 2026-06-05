# COMET — Test Report (QA Evidence)

- **Test date:** 2026-06-05
- **Build:** single-file `index.html` (zero-build, Three.js r0.169), served via local http on :8799
- **Harness:** headless Chrome (puppeteer-core) with SwiftShader GL flags — `D:\game-ai\.qa-harness\comet.mjs`
- **Viewports:** desktop 1280×800 (portrait mobile-frame, letterboxed) · mobile 390×844 (DPR 2)
- **Console errors:** **0** (across smoke, all, interact, and sim runs)

## A. Solvability sim (`?sim` auto-pilot, real physics) — §15.5

A greedy auto-pilot plays the **real** physics. Per-chamber clearability (8 independent attempts/band) and a continuous endless run from L1:

```
continuous reach (L1→): 15, 14, 15, 15      (greedy bot; humans aim releases & go further)
per-chamber clear-rate:
L 1: 8/8   L 3: 8/8   L 5: 8/8   L 8: 8/8   L12: 8/8   L13: 8/8
L14: 7/8   L15: 8/8   L16: 8/8   L20: 7/8   L26: 6/8   L32: 6/8
L40: 8/8   L50: 7/8   L60: 6/8
bands OK (>=60%): 15/15   ✅
```
**Verdict:** every band is clearable (≥60% by a *dumb* bot ⇒ comfortably solvable by a human). The bot capping near L15 in continuous play is the greedy policy's momentum-chaining limit, not a level flaw (each of L13–L16 is individually clearable). Healthy curve: easy onboarding, high skill ceiling.

## B. Real-input interaction (`interact`, fires real PointerEvent / Space / clicks)

```
boot → menu ✅ | Play → first-run How overlay ✅ | Got it → playing L1 ✅
hold Space → orbit engaged on anchored chambers ✅ | release ✅
pause ✅ | resume ✅ | ran ~2.5s → advanced to LEVEL 2, score 166 ✅
forced game-over → gameover overlay ✅ | reload → best persisted (166) ✅
```

## C. State / screenshot matrix

| ID | Category | What | Viewport | Shot | Result |
|----|----------|------|----------|------|--------|
| T01 | UI | Menu + difficulty pills + records | desktop | [01-menu-d.jpg](screenshots/01-menu-d.jpg) | ✅ PASS |
| T02 | UI | How-to-play (onboarding) | desktop | [02-how-d.jpg](screenshots/02-how-d.jpg) | ✅ PASS |
| T03 | Level | Chamber 1 (free-pass intro, light-trail) | desktop | [03-play1-d.jpg](screenshots/03-play1-d.jpg) | ✅ PASS |
| T04 | Core | **Latched orbit** + tension glow | desktop | [04-latch2-d.jpg](screenshots/04-latch2-d.jpg) | ✅ PASS |
| T05 | Core | **Mid-slingshot** (post-release, trail) | desktop | [05-sling3-d.jpg](screenshots/05-sling3-d.jpg) | ✅ PASS |
| T06 | Core | **Seamless transition** into next chamber (barrier dissolving, no popup) | desktop | [06-advance-d.jpg](screenshots/06-advance-d.jpg) | ✅ PASS |
| T07 | Level+Hazard | Late chamber (L12): multi-anchor + red pulsar | desktop | [07-play12-d.jpg](screenshots/07-play12-d.jpg) | ✅ PASS |
| T08 | Flow | **High-Flow slow-mo** (FLOW STATE, bloom, ×2.9) | desktop | [08-flow-d.jpg](screenshots/08-flow-d.jpg) | ✅ PASS |
| T09 | UI | Pause (settings toggles, HUD hidden) | desktop | [09-pause-d.jpg](screenshots/09-pause-d.jpg) | ✅ PASS |
| T10 | UI | Game over (reason + score + stats) | desktop | [10-over-d.jpg](screenshots/10-over-d.jpg) | ✅ PASS |
| T20 | Responsive | Menu (records persisted) | mobile | [20-menu-m.jpg](screenshots/20-menu-m.jpg) | ✅ PASS |
| T21 | Core | Gameplay + light-trail | mobile | [21-play2-m.jpg](screenshots/21-play2-m.jpg) | ✅ PASS |
| T22 | Core | Latched orbit | mobile | [22-latch3-m.jpg](screenshots/22-latch3-m.jpg) | ✅ PASS |
| T23 | Core | Seamless transition | mobile | [23-advance-m.jpg](screenshots/23-advance-m.jpg) | ✅ PASS |
| T24 | Flow | High-Flow slow-mo | mobile | [24-flow-m.jpg](screenshots/24-flow-m.jpg) | ✅ PASS |
| T25 | Level+Hazard | Late chamber (L12) | mobile | [25-play12-m.jpg](screenshots/25-play12-m.jpg) | ✅ PASS |
| T26 | UI | Game over | mobile | [26-over-m.jpg](screenshots/26-over-m.jpg) | ✅ PASS |

## D. UI / layout / color audit (per QA habit — not just "it renders")
- No overlapping/clipped text; titles/hints fit the portrait frame on both viewports.
- Overlays (menu/how/pause/gameover) hide the HUD (`.overlay-open`) — no chrome bleed-through.
- Color: cohesive ice-blue (`#8de1ff`) accent; comfortable contrast; goal rings (hollow) clearly distinct from anchor wells (filled + ring); hazards telegraphed red.
- Comet light-trail visible on both desktop and mobile; bloom is tasteful (not blown out).
- Mobile-frame letterboxes cleanly on desktop; full-bleed on mobile, safe-area padding respected.

## Summary
- **Test cases:** 17 screenshots + sim (15 bands) + interaction script · **PASS:** all · **FAIL:** 0
- **Coverage:** menu/how/HUD/pause/gameover · chamber 1→12 + late · latch-orbit · slingshot · **seamless auto-advance** · hazards (pulsar) · **Flow slow-mo** · scoring/chain · localStorage persist · mobile + desktop
- **Console errors:** 0
- **DOCS.md matches code:** ✅ (§14 CONFIG values, chamber/difficulty curve, scoring/Flow verified against the running build)

## ✅ VERDICT: **PASS — GAME DONE**
