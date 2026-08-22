# roti-round-up-game
The Roti Round-Up

A rapid-tap arcade game: flip each roti before it burns. Start with two pans, and more join the stove as your score climbs — pure fun, no deeper agenda.

Features
Tap-to-flip mechanic: two good flips finishes a roti, a burn ring shows exactly how much time is left before it scorches
Escalating difficulty — up to 6 pans join at score milestones, and the burn timer tightens as the board fills up
Three lives, streak-based scoring bonus that resets on any burn
Lightweight synthesized sound effects (flip, done, burn) via the Web Audio API — no external audio files — with a mute toggle
High score saved locally per device
Warm stovetop visual direction — flickering flame gradients, roti browning in real time via live color interpolation — distinct from the botanical-dark palette used across the rest of this build series, on purpose
Installation

No installation needed. It's a single HTML file with no build step and no dependencies beyond one Google Font loaded via CDN.

Download roti-roundup.html
Open it in any modern browser, or host it on any static host (Netlify, Vercel, GitHub Pages)
Usage

Open the file and hit Start Cooking. Tap a pan once its roti starts browning to flip it; tap again once it's flipped to finish it and score. Let the ring fill all the way and it burns — tap the charred pan to clear it before it can cook again. Three burns ends the run.

How difficulty scales

Score thresholds add a new pan (starting at 2, capping at 6). As pans stack up, the per-side cook duration shortens slightly (down to a floor of 60% of the base time), so later pans are both more numerous and faster-cooking than the ones you started with.

Data & privacy

Only the high score is saved, locally to this device. No account, no server, no analytics.

Roadmap
Difficulty-tuned "endless" vs. a timed 2-minute mode
A second dish (e.g. dosa) as an alternate skin with its own timing feel
Shareable score card for the WhatsApp group
Author

Built by Soundarya as part of an ongoing series of single-file creative tools — alongside Kolam Weaver, Rasam vs. Salsa, The Book Vault, the Vibe Coding Starter Kit, Guadalajara By Newcomer, and The Nine-Hour Overlap.

License

MIT
