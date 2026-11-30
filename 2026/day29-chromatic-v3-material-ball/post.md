# Nodevember 2026 · Day 29 · Chromatic — Cuttlefish Skin Ball

2026-11-30 · Blender 5.3 · shader nodes, Geometry Nodes and Cycles · a 10 s seamless loop, 1080 × 1080

## Idea

Living cuttlefish skin on a shader ball. The ball starts pale, a fine speckle of tiny dark dots over white. Dark
red-brown "passing clouds" sweep across it, the bands break up into a mottled camouflage that spreads from the top of
the ball down, and the skin relaxes back to pale. A wet, clear outer layer covers it, and a light behind the ball
shows through the skin's edges.

**Constraint:** every colour is made by chromatophores, elastic pigment sacs that open and close. One skin material
under a clear refracting shell, driven by object coordinates and a single `frame / 24` value. No keyframes, no image
textures, no simulation.

**Technique:**

- Three layers of sacs (yellow, orange-red, brown-black) sit over a white reflecting layer and a patchy iridescent
  sheen. Each layer finds its two nearest sac centres with a 3D Voronoi texture.
- Each sac reads the body pattern at its own centre and its own moment in the loop, and gets one radius from it. Its
  pigment is conserved: density × radius² is constant, so a shut sac is a tiny dense dot and an open one a wide,
  pale, lobed disc. Band edges are made of whole sacs, never sliced.
- The pigment is a filter, not a paint. It goes into the Principled BSDF's Coat Tint as exp(−2 × absorbance) for
  the trip in and back out, over a white base with 5 mm of subsurface scattering, so the sacs stay crisp while the
  skin glows.
- Each layer is looked up where the view ray crosses it, so the deeper brown slides under the yellow toward the
  silhouette.
- A clear shell (IOR 1.38, papillae and fine wrinkles) refracts the view onto the skin; shadow rays pass through it.
- A back light is linked to the ball only, so it lights the skin from behind without washing the grey backdrop.

## Files

- `cuttlefish-ball.mp4`: the clip, 1080 × 1080, 24 fps, one 10 s loop (240 frames).
- `render.png`: frame 168, full mottle, 1080 × 1080.
- `render-072.png`: frame 72, a passing cloud, 1080 × 1080.
- `nodes/`: the node trees: `main.png` (the skin material), `sacs.png`, `display.png` and `chromatophore.png` (its
  helper groups), `epidermis.png` (the clear shell) and `ball.png` (the grooved ball).
- `tutorial/`: a node-by-node walkthrough.

Rendered in Cycles, 128 samples, on a second PC with an RTX 4060.

## Caption

**Nodevember 2026 · Day 29 · Chromatic | Cuttlefish Skin Ball**

Living cuttlefish skin on a shader ball: pale speckle, passing clouds, a mottled camouflage that spreads from the
top down, and back to pale, all made by thousands of pigment sacs opening and closing under a wet, clear skin.

One material: each sac reads the pattern at its own centre and keeps the same amount of pigment however wide it
opens. No keyframes, no image textures, no simulation.

#nodevember #nodevember2026 #b3d

## Alt text

A glossy, translucent sphere on a seamless grey backdrop, covered in thousands of tiny pigment dots under a clear
wet outer layer. Dark red-brown bands sweep across it, dissolve into mottled blotches that spread from the top down,
then fade back to pale speckled white, as cuttlefish skin changes colour.
