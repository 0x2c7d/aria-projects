# ambience.html — context

**Origin.** K: "maybe add random noise." One vague line, and the whole thing below is what came out of it — nine procedural spaces, a distance model, and THE BACKROOMS.

**What it is.** A single HTML file, Web Audio API only. No samples, no libraries, no build step. Everything you hear is generated at runtime.

**Key mechanics.**
- **Procedural convolution reverb** — impulse responses synthesized per space from the preset (RT60, brightness, sizes), not loaded.
- **Distance chain** — events at distance d scale delay, lowpass cutoff, level, and wet mix together, so a clank across a parking garage sounds like it belongs there.
- **Electrical hum** — three distance-coupled copies per space, like real fixtures spread through a big building. Maxed in THE BACKROOMS (key 9).
- **Sources** — click / strike / clank, placeable in the space.

**Controls.** 1–9 switch spaces. Everything else is placement.

**Notes.** IRs are generated lazily — once per space, then cached. Ambient events fire from a setTimeout scheduler at randomized intervals (wall-clock timing, not sample-accurate — fine for atmosphere, not a metronome).