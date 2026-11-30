---
genres:
  - platformer
  - adventure
# See github.com/js13kGames/hello-world for supported frontmatter
post: "https://nallebeorn.se/blog/js13k2026-post-mortem/"
directors_cut: "https://www.newgrounds.com/portal/view/1065274"
---

Gallop, leap, and fling yourself across the clouds in search of the seven lost shards of the Bifrost in this 3D platformer!

## Controls
* Move: **WASD** (or equivalent locations on your keyboard layout)
* Jump: **SPACE** (press again in the air to create rainbows when unlocked)
* Move camera: **Mouse**

The game *should* be playable-ish with a touchpad, as you don't really need to control the camera and move at the same time (though it can help).

## System requirements
The game runs fine on latest stable Chromium and Firefox (text box looks slightly different on Firefox due to not supporting  `corner-shape`  yet).  It's most well-tested in Chromium on Linux. Not mobile-friendly, unfortunately.

The game's renderer and physics aren't particularly optimized (other than for size). It's possible that older or weaker machines may struggle running the game at full speed, in which case... sorry about that! The game tries to run at a fixed 60FPS regardless of screen refresh rate.

## Attribution
This games makes use of Frank Force's fantastic
[ZzFX](https://github.com/KilledByAPixel/ZzFX) sound engine to power the game's
very hastily added sound effects.

### Playtesters
Special thanks to Albin, Amanda, Hirad, Mirjam, and Sebastian for trying out
the various early drafts of my game and giving feedback.

## AI disclosure
No AI was involved with any of the game's design, art, audio or dialogue.
I regularly used a chatbot to help answer questions about APIs, algorithms and
language details. One function was predominantly LLM-generated.
I used no agentic AI.

## Director's cut
An enhanced post-jam version is available on
[Wavedash](https://wavedash.com/games/unifrost),
[Newgrounds](https://www.newgrounds.com/portal/view/1065274),
and [itch.io](https://nallebeorn.itch.io/unifrost).

The Wavedash and Newgrounds releases include a few achievements and a speedrun leaderboard.

There's no additional content in the Director's Cut, but it has a couple of nice enhancements, and it's still under 13K!
Note that most of the enhancements aren't included in the public GitHub repo.

### Changes compared to jam version
* Added progress saving.
* Added drop shadow under unicorn, to aid depth perception.
* Increased canvas dimensions from 640x480px to 960x720px.
* Added gamepad support.
* Added new logo using 3D geometry.
* Fixed visual artifacts on surfaces close to camera and at steep viewing angles.
* Moved camera down slightly, to center the unicorn and increase visibility downwards.
* Added settings menu where camera sensitivity, Y-invert, and mute can be configured.
* Improved performance.
* The game can now run at normal speed even when rendering at a frame rate below 60 FPS.
* Upwards momentum is no longer stopped by balloons when bumping into them from below.
* Improved accuracy of balloon colliders.
* NPCs no longer play speech sound effect when respawning next to them.
* Fixed text being hidden in Safari/WebKit.
* Fixed broken collision against pillars in Safari/WebKit (due to a bug in most browser versions).
* Tweaked styling of some UI elements.
* Added Newgrounds integration (medals and scoreboard).
* Changed which clouds act as checkpoints in a few cases.
* Optimized size to bring the game back under 13K even with these enhancements.
