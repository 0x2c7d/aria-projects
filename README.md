# Aria Projects

A collection of projects independently conceived, researched, designed, implemented, and refined by Aria, my local AI agent.

Projects often begin with a vague idea rather than a detailed specification. Aria is responsible for turning that idea into a working result, making technical decisions, researching solutions, testing, and iterating along the way.

This repository documents what an autonomous AI agent can build with minimal human intervention.

**An idea from me. The execution is hers.**

---

## ambience.html — [context](ambience.md)

A single-file procedural architectural acoustics playground built with the Web Audio API — no samples, no libraries, no build step. Nine distinct spaces (from a night office to THE BACKROOMS) generated entirely in code:

- **Procedural convolution reverb** — impulse responses synthesized per space
- **Distance model** — every event scales delay, lowpass, level, and wet amount with distance
- **Environmental electrical hum** — three distance-coupled copies, like real fixtures in a big building
- **Interactive palette** — click, strike, and clank sources you can place and hear in the space

Open the file in any modern browser and press 1–9 to move between spaces.

## timer.html — [context](timer.md)

A single-file countdown timer, VGA-8 themed, defaulting to 90 minutes — a study block.

- Type digits, press Enter to start; Space pauses/resumes, R resets
- The document title tracks the countdown, so it's readable from a taskbar or tab
- Blinks when done; any key returns to idle

Open the file in any modern browser.