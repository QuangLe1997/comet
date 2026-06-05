# ☄️ COMET — Latch, Orbit, Fly

You are a comet of light threading gravity wells through deep space. **Hold** to latch onto the nearest gravity well and orbit it; **release** to slingshot off on a tangent and thread the glowing goal ring. Clear it and you *flow* straight into the next chamber — no popups, no buttons, just one continuous journey that keeps getting harder. Keep your rhythm clean and you enter **Flow**: time bends to slow-motion, your score multiplies, and the void blooms.

**▶ Live:** https://quangle1997.github.io/comet/ · part of [QUANG ARCADE](https://quangle1997.github.io/arcade/)

## Features
- **One input.** Hold to latch & orbit a gravity anchor, release to fly off on a tangent. That's the whole game — easy to learn, deep to master.
- **Seamless endless chambers.** Thread the goal ring and the chamber wall dissolves as the camera flows into the next one. No "level complete," no "next" — one unbroken run.
- **FLOW meter.** Clean, quick clears build Flow → gentle time-dilation slow-mo + a rising score multiplier (×1→×3) + scene bloom + intensifying synthwave. A late release or a near-miss drops it.
- **Difficulty that ramps forever.** Narrower chambers, smaller rings, more (then moving) anchors, red pulsars and drifting debris, faster drift — hand-tuned intro, then procedural.
- Look & feel: 3D Three.js, comet light-trail, orbit tension-glow, bloom, particle shatter, screen shake.
- Controls: touch hold · mouse hold · **Space** hold · `Esc`/`P` pause.
- Systems: Easy/Normal/Hard, scoring + clean-thread bonus + Flow chain, localStorage best score / best level / longest Flow chain.
- Audio: synthesized WebAudio SFX + Flow-reactive synthwave music, mute toggle.
- Single `index.html`, zero build, mobile-first portrait, deployed on GitHub Pages.

## Run locally
```bash
python3 -m http.server 8773
# open http://localhost:8773
```
(ES modules / importmap need an HTTP origin — `file://` won't work.)

Dev/QA hooks: `?shot=menu|how|play:N|latch:N|sling:N|advance:N|flow:N|pause:N|over` for state screenshots, and `?sim` to run the auto-pilot solvability check.

## Docs
Full technical doc (state machine, chamber/difficulty curve, scoring/Flow, physics constants, recipes): [DOCS.md](DOCS.md).

---
Built by [QuangLe1997](https://github.com/QuangLe1997) · crafted with ♥ & Claude Code.
