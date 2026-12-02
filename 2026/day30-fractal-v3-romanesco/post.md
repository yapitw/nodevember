# Nodevember 2026 · Day 30 · Fractal: Romanesco Dive

2026-11-30 · Blender 5.3 · Geometry Nodes and Cycles · a 7 s seamless loop, played twice, 1080 × 1080

## Idea

An endless dive into a Romanesco broccoli. The camera looks down into the head while it turns and grows. Every bud
swells until it fills the frame, and then it turns out to be a whole head of smaller buds, forever.

**Constraint:** one placement rule, "bud n on a cone", is used at every level: azimuth n × 137.5°, and distance from
the apex and size both grow by 2.5 % per bud. No simulation, no keyframes, no image textures, no modelled meshes.

**Technique:**

- `PA_BudSpiral` places the buds and stores each one's orientation and size. `PA_Head` puts a copy of anything on
  every point, so feeding a head back in gives a head of heads. Four levels, ending in a rounded cone.
- Bud 100 of a head is the head again, 0.213 times the size and turned 79.3°. Leave that bud out and call the rest a
  shell. Nine shells, one at each power of that similarity, make the infinite head. They all spiral into its one
  fixed point, and the camera looks straight at that point.
- `t = fract(seconds / 7)` slides every shell into the place of the next bigger one, so the loop wraps by itself.
  The one exception is a detail switch at the restart, hidden by a 1.5 s dissolve.
- Each bud gets 2, 3 or 4 levels from its size ÷ its distance to the fixed point. Small, far shells get 2 levels
  everywhere. That is 1.9 million instances instead of about 19 million.
- The sun has to stay within about 28° of the dive's axis. Every bigger level turns 79° about it, and any light from
  further out gets shaded part of the time.

## Files

- `romanesco.mp4`: the clip, 1080 × 1080, 24 fps, the 7 s loop played twice (336 frames).
- `render.png`: frame 85, 1080 × 1080.
- `render-127.png`: frame 127, 1080 × 1080.
- `nodes/`: the node trees: `main.png` (`PA_Romanesco_GN`), `bud-spiral.png`, `head.png`, `shell.png`,
  `material.png` and `sky.png`.
- `tutorial/`: a node-by-node walkthrough.

Rendered in Cycles, 64 samples and denoised, on a second PC with an RTX 4060, at 79 s a frame.

## Caption

**Nodevember 2026 · Day 30 · Fractal | Romanesco Dive**

An endless dive into a Romanesco: every bud is a smaller head of buds, forever. One placement rule, "bud n on a
cone" at 137.5°, used at every level. Nine copies of one head at nine scales, and a single number slides them one
level deeper every 7 s.

No simulation, no keyframes, no image textures.

#nodevember #nodevember2026 #b3d

## Alt text

A macro view into a lime-green Romanesco broccoli in a dark studio. Spirals of pointed buds are made of smaller
spirals of buds; the view turns slowly and sinks in, and each spiral centre grows until it fills the frame and
shows the same pattern again.
