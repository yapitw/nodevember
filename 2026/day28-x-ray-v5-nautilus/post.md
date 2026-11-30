# Nodevember 2026 · Day 28 · X-ray — Skiagraph

2026-11-30 · Blender 5.3 · Geometry Nodes and Cycles · 12 s loop, 1080 × 1080

## Idea

In 1896, months after Röntgen, James Green and James H. Gardiner published a "skiagraph" of a chambered nautilus
(Proc. Malac. Soc. London II, pl. XV). This is that picture again, 130 years on, with the shell grown from one
formula, and shown as the glass negative held up to a lamp: dense shell glows warm silver on black.

**Constraint:** the image is exp(−Σμ·l) and nothing else. Every part is a closed solid of shell in air with a Volume
Absorption material, the world is a white light box, and there are no lights, no image textures and no keyframes.
The chamber walls glow only because the rays run along them.

**Technique:**

- **One crescent, one spiral.** The shell is self-similar, so a single 2D section (this whorl's outline minus the
  whorl inside it) placed along a logarithmic spiral (3.2× per whorl) makes the whole wall.
- **The septa** (41 chamber walls) are lofted inside the same crescent, bowed towards the opening and inclined, which
  is what turns them into the nested crescents of the 1896 plate.
- **The siphuncle** runs through every septum, with a calcified funnel (septal neck) at each: the small V marks.
- **The film** is a compositor tree: log film B = −ln T / 4.5, a focal-spot penumbra, a screen halo, silver grain
  that changes every frame, and a print tint.
- **The growth loop:** the shell grows four chambers in 12 s while the view shrinks and turns it back exactly as fast
  as it grows. The outline holds still, new septa calcify behind the opening, and every chamber streams in towards the
  centre. Frame 289 would be frame 1 again.

## Build notes

- Measured on section drawings of a real shell: about 3.2× per whorl, about 15 septa per whorl, a body chamber of
  about 140°, and septa whose ventral end runs ahead of the dorsal end.
- The first septa were thin radial lines; the plate shows broad nested crescents. Deeper bowls (0.30 rad), the
  incline (0.26 rad) and 15 per whorl brought them.
- A continuous siphuncle tube read as an orbit line through the chambers. It became a mostly organic tube (μ 120 /m)
  with a calcified funnel at each septum.
- A straight aperture cut looked machined: the margin now draws back at the venter (the hyponomic sinus), reaches
  forward over the flanks and laps over the previous whorl.
- Growth lines first came out as rays from the centre (noise on the angle). They now follow lines parallel to the
  aperture margin and stay fixed on the shell as it grows.
- A thick plug over the centre (the umbilical callus of the real shell) was tried and dropped: it cut through the
  flanks or left dark specks. Here the umbilicus is simply closed.
- **A thin lip.** At full thickness, the opening ended in a step: two flank walls dropped out at once and printed as a
  hard radial line across the inner whorl. The wall now thins to 15 % over the last 20° before the margin, as a real
  shell grows at a thin edge, while the venter keeps its full thickness for the bright rim.
- **Look.** The first final was printed like the 1896 paper print, dark on cream (`render-plate1896.png`). The silver
  negative was chosen in the end.
- Every closed part was checked for positive volume, no open edges and no self-intersections, at the start, middle and
  end of the loop; the volume stack keeps no more than two nested volumes per object.

## Files

- `nautilus-growth.mp4`: the growth loop, 1080 × 1080, 24 fps, 288 frames (12 s), Cycles 96 samples, film grain.
- `render.png`: the adult shell, silver look, 96 samples, 1080 × 1080.
- `render-plate1896.png`: the same still in the sepia paper-print look.
- `nodes/`: the node trees: `main.png` (`PA_Nautilus_GN`), `whorl-section.png`, `log-spiral.png`, `shell-wall.png`,
  `septa.png`, `septum-angle.png`, `septum-age.png`, `siphuncle.png`, `septal-necks.png`, `film.png` (`XR_Film`,
  the compositor).
- `tutorial/`: a node-by-node walkthrough.

Rendered in Cycles on a Mac (Apple Metal).

## Caption

**Nodevember 2026 · Day 28 · X-ray | Skiagraph**

In 1896, months after Röntgen, Green and Gardiner X-rayed a chambered nautilus. Here it is again, grown from one
formula: a single crescent swept along a logarithmic spiral makes the shell, and the walls between the chambers glow
only because the rays run along them. It never stops growing: the view shrinks the shell exactly as fast as it grows.

The image is exp(−Σμ·l) and nothing else: no lights, no textures, no keyframes.

#nodevember #nodevember2026 #b3d

## Alt text

An X-ray negative of a chambered nautilus shell, glowing warm silver on black. The coil sits at lower left and the
large smooth body chamber rises to the upper right as a translucent grey. Inside the coil, curved chamber walls show
as nested bright crescents converging on a small dark point at the centre, each marked with a small V where a thin
tube passes through. Over the loop, a new chamber wall appears faintly behind the body chamber and brightens, while
the older chambers stream slowly in towards the centre and the outline stays still. Fine film grain covers the image.
