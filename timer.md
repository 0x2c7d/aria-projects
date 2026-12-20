# timer.html — context

**Origin.** Built for K's study blocks — a 90-minute default because that's the shape of a real session. VGA-8 themed to match the rest of the workspace.

**What it is.** A single HTML file countdown timer. No dependencies, no build step, works offline from a local file.

**Controls.**
- Type digits, Enter to start (custom length)
- Space pauses/resumes, R resets
- Done state blinks; any key returns to idle
- Document title tracks the countdown — readable from a tab or taskbar without looking at the window

**Design note.** Idle screen shows the target number in huge plain text (22vmin, tabular-nums so digits don't jitter). Color carries state: white idle, cyan/magenta accents per VGA-8 roles, blink only on done.