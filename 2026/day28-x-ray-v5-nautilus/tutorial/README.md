# How a nautilus shell grows forever inside one X-ray
*A node-by-node walkthrough of Nodevember 2026 · Day 28 · X-ray*

In 1896, months after Röntgen, James Green and James H. Gardiner X-rayed a chambered nautilus. This piece makes that
radiograph again, from one formula. A single crescent swept along a logarithmic spiral gives the shell wall. Inside
it, 41 curved walls (septa) close off the chambers. Cycles sees all of it only as absorption: every part is a closed
solid with a Volume Absorption material, the world is a white light box, and each pixel is `T = exp(−Σ μ·l)`, the
fraction of rays that get through. A compositor tree turns T into a silver film negative: shell bright on black, like a glass plate held up to a lamp.

The video is a 12-second loop (288 frames at 24 fps). The shell grows four chambers. The view shrinks it exactly as
fast as it grows, so the outline holds still on the film while new septa calcify behind the opening and every chamber
streams in towards the centre. Frame 289 would be frame 1 again, so the loop has no seam. There are no keyframes, no
simulation, no modelled mesh and no image textures: the clock is Scene Time, and the geometry is Geometry Nodes.

![Storyboard: eight frames of the loop. A new septum is laid behind the body chamber at frame 1 and brightens by frame 49; another is laid at frame 73, 145 and 217, while the older chambers turn in towards the centre. The shell's outline stays in place.](images/storyboard.jpg)

| File | What it is |
|---|---|
| [`nautilus-growth.mp4`](../nautilus-growth.mp4) | the loop: 1080 × 1080, 288 frames, 24 fps, Cycles 96 samples, film grain in the compositor |
| [`render.png`](../render.png) | the hero still: the adult shell (Loop 0, Growth 1), 1080 × 1080, 96 samples |
| [`render-plate1896.png`](../render-plate1896.png) | the same still in the alternate `plate1896` look: a sepia paper print |
| [`nodes/`](../nodes) | full-size screenshots of the ten node trees |
| [`post.md`](../post.md) | idea, build notes, caption and alt text |

The `.blend` and the Python scripts that build it are not published. In the scene, two objects, `PA_Nautilus`
(Part 0: wall and septa) and `PA_Nautilus_siphuncle` (Part 1), carry the same Geometry Nodes tree `PA_Nautilus_GN`;
the compositor tree is `XR_Film`. Every node, label and number you need is in the screenshots and the text. It was
built in Blender 5.3.

---

## The one idea

> **A nautilus is the same shape at every size.** Each chamber is the previous one scaled by e^(b·24°) and turned
> by 24°. So one 2D outline, placed along a logarithmic spiral, draws the whole shell, and turning back and
> shrinking the view by the amount it grew shows the same picture again.

Everything else is bookkeeping around that idea:

- **What does a slice look like?** A crescent: this whorl's egg-shaped outline minus the whorl it wraps around
  (`PA_Whorl Section`).
- **Where is it?** At angle θ the shell's size is R(θ) = R0·e^(bθ), with b = ln 3.2 / 2π: one turn back, it is 1/3.2
  the size (`PA_Log Spiral`).
- **What makes the picture?** Path length. A septum seen side-on is 0.9 mm of shell. Seen edge-on, the ray runs
  along it for centimetres, so it prints bright. Nothing in the tree draws a line.
- **What moves?** One number, the `aperture angle`. Everything else is measured from it.

### How to read the screenshots

- Each coloured frame is a section of the tree. Its number (`1 ·`) or letter (`a ·`) matches a heading below.
- Each section also has a cut-out of its own. Wires coming from other sections enter through a Group Input socket
  named after the node they come from (`aperture angle`, `u: round the section`), and wires leaving exit through a
  Group Output socket.
- Nodes are named by their label in `code` style, the node type in plain text, as they appear in the screenshots.
- Lengths in the section are in units of R(θ), the distance of the venter (the outer rim) from the coiling axis at
  that angle. R0 = 0.10 m at the adult aperture, so the adult shell is about 16 cm across.
- Click any screenshot to open it at full size.

---

## 0 · The map

![The main tree PA_Nautilus_GN: seven frames. 1 · Clock at the top, 2 · Shell wall, 3 · Septa and 4 · Siphuncle and septal necks as group nodes, 5 · Materials joining four parts, 6 · Self-similar view and 7 · One part per object at the bottom.](images/nodes-main.png)

![Flow diagram: 1 · Clock feeds 2 · Shell wall, 3 · Septa and 4 · Siphuncle + necks, which use the helper groups Whorl Section and Log Spiral; their geometry goes through 5 · Materials, 6 · Self-similar view and 7 · One part per object to Cycles, which renders T, and the compositor XR_Film turns T into a print.](images/pipeline.png)

| # | Section | Nodes | Job |
|---|---|---|---|
| 1 | Clock: where the aperture is | 14 | the `aperture angle`, from the Growth slider (still) or the frame (loop) |
| 2 | Shell wall | 1 | `PA_Shell Wall`: one closed tube from the apex to the aperture |
| 3 | Septa | 1 | `PA_Septa`: the chamber walls |
| 4 | Siphuncle and septal necks | 8 | `PA_Siphuncle` and `PA_Septal Necks`: the tube through every septum |
| 5 | Materials: what absorbs how much | 9 | four Volume Absorption materials, a `part` number per face |
| 6 | Self-similar view | 9 | the loop's trick: scale back by e^(−b·grown), turn back by grown |
| 7 | One part per object | 3 | keep Part 0 or Part 1 (Cycles' volume stack) |

The helper groups are explained after section 7, the film after that.

---

## 1 · Clock: where the aperture is

![Section 1: Scene Time and the Growth and Loop sliders feed two Subtract/Multiply chains, still: from Growth and growing: from the frame, mixed by Loop into aperture angle; apex angle and mature follow.](images/nodes-main-1-clock-where-the-aperture-is.png)

The whole shell is described by one angle: where the aperture (the opening) is. The adult aperture sits at θ = 0.

| Node | What it does |
|---|---|
| `still: from Growth` | `0 − (1 − Growth) · 2π`. Growth 1 is the adult; Growth 0.6 stops the shell 0.4 turn earlier |
| `growing: from the frame` | `0 − (1 − (frame − 1) / 288) · 4 · 24°`. Frame 1 is 96° short of the adult; frame 289 would be the adult |
| `aperture angle` | Mix of the two by `Loop` (0 = still, 1 = loop) |
| `apex angle` | `aperture angle − 20.617`. The apex (the first, embryonic chamber) is 0.022 of the aperture's size; ln(1/0.022)/b = 20.617 rad, about 3.3 turns behind |
| `mature` | `1 − Loop`. A mature shell crowds its last two septa (`PA_Septum Angle`); a growing one doesn't |

Why does the apex move with the aperture? A real nautilus keeps its whole spiral, but its first whorls become too
small to matter. Moving the apex along keeps the shell at 3.3 turns, so the number of chambers stays constant and the
picture can repeat.

> **Try it:** set `Loop` to 0 and drag `Growth` to 0.6. The shell is smaller and has turned back 0.4 turn (the
> Try it yourself picture at the end, right). Its last two septa are no longer crowded: a young shell isn't mature.

---

## 2 · Shell wall

![Section 2: the shell wall group node, fed by aperture angle and apex angle.](images/nodes-main-2-shell-wall.png)

A call into `PA_Shell Wall` (explained below) with the two angles: one closed tube from the apex to the aperture.

---

## 3 · Septa

![Section 3: the septa group node, fed by aperture angle, apex angle and mature, Count 52.](images/nodes-main-3-septa.png)

A call into `PA_Septa`. It instances `Count` 52 septa and keeps only the ones laid down so far: 41 in the adult.

---

## 4 · Siphuncle and septal necks

![Section 4: the siphuncle group node with Start and End computed from apex angle and aperture angle, and the septal necks group node.](images/nodes-main-4-siphuncle-and-septal-necks.png)

Calls into `PA_Siphuncle` and `PA_Septal Necks`. The siphuncle runs from the first septum's centre,
`apex angle + 1.0 − 0.30 + 0.26 · 0.25`, to the last one's, `aperture angle − 140° − 0.30 − 0.26 · 0.75`. The
numbers are the first-septum offset (1.0 rad past the apex), the bowl depth (0.30 rad) and the incline (0.26 rad)
from `PA_Septa`, and the 140° body chamber.

---

## 5 · Materials: what absorbs how much

![Section 5: four Set Material nodes (slot: wall, slot: septa, slot: siphuncle, slot: septal necks), four Store Named Attribute nodes writing part, and a Join Geometry labelled nautilus.](images/nodes-main-5-materials-what-absorbs-how-much.png)

| Part | Material | μ (1/m) | Why |
|---|---|---|---|
| wall, septa | `XR_wall`, `XR_septa` | 400 | aragonite, the shell's mineral; set so that 1.2 mm of wall gives D = 0.48 |
| siphuncle | `XR_siphuncle` | 120 | the connecting ring is mostly organic: thin, faint |
| septal necks | `XR_necks` | 400 | the calcified funnels at each septum: the 1896 plate's small V marks |

Each material is a Volume Absorption node (colour black, density μ) into the Volume output, with no surface: the
mesh only says where the volume is. With colour black, Cycles attenuates a ray by e^(−μ·l) over a path of length l,
which is Beer–Lambert, the law real X-rays follow. A ray hits no light in the scene, only the white world behind the
shell, so what reaches the camera is exactly T.

A Store Named Attribute writes `part` on every face: 0 for wall and septa, 1 for siphuncle and necks (section 7).

---

## 6 · Self-similar view

![Section 6: grown (Loop only) multiplies the aperture angle by Loop; scale back e^(−b·grown) is an Exponent node; a Transform labelled pose turns by Turn − grown and scales by that factor.](images/nodes-main-6-self-similar-view.png)

| Node | What it does |
|---|---|
| `grown (Loop only)` | `aperture angle × Loop`: how far the aperture is from the adult's, in radians. Negative while growing |
| `scale back e^(−b·grown)` | `exp(−0.18512 · grown)` |
| `pose` | Transform: rotate about z by `Turn − grown`, scale by the factor, tilt about x by `Tilt` |

### Trick · the infinite zoom

Over the 288 frames the aperture moves 96° (four chambers). In that time the shell grows by e^(0.18512 · 1.676) =
1.36 times. The pose scales it by 1/1.36 and turns it back by 96°, which is exactly the map that takes the
shell four chambers further on back to where it was. So the outline never moves, and every septum slides one
place along the spiral every 72 frames.

For the loop to close, everything else must also repeat after four chambers:

- the spacing jitter of the septa repeats every 4 (section b of `PA_Septum Angle`);
- the growth lines on the wall repeat every 4 × 24° (section e of `PA_Shell Wall`);
- the adult's crowding of the last two septa is off while growing (`mature` 0).

Check: frame 1 against frame 289, both rendered with the grain off at 540², 16 samples: one pixel differs by more
than 0.05, which is sampling noise.

> **Try it:** set `Loop` to 1, then change only `Turn`. The whole loop turns; the growth still holds the outline in
> place, because the turn-back is added to Turn, not instead of it.

---

## 7 · One part per object

![Section 7: Named Attribute part compared with the Part input, then Separate Geometry labelled this object's part.](images/nodes-main-7-one-part-per-object.png)

The scene has two objects with the same modifier tree: `PA_Nautilus` with `Part` 0 and `PA_Nautilus_siphuncle`
with `Part` 1. Each keeps only its faces.

Why? The siphuncle and the septal necks cross every septum: closed solids that interpenetrate. Cycles keeps the
volumes a ray is inside on a small stack, and in a test on this X-ray rig (Blender 5.3) a third volume nested inside
one object was silently dropped. Putting the siphuncle and the necks in a second object keeps each object's overlaps
shallow. Check: a render with one object per material (four objects) differs from the two-object render in 1 pixel
by more than 0.05 in D, so two objects are enough.

---

## Inside `PA_Whorl Section`: the crescent

![The crescent section drawn from the code's numbers: this whorl's egg E1, the whorl inside it E0 dashed, the shell wall a thin band, septum loft lines running from the dorsal arc on E0 to the venter arc, and the siphuncle as a small circle at ρ 0.65.](images/section.png)

![PA_Whorl Section: five frames, a Outside or lumen, b Walk round the crescent, c This whorl's egg, d The previous whorl's egg, e Pick the arc.](images/nodes-section.png)

Inputs: `U` (0 … 1, the position round the outline) and `Lumen` (0: the outside of the wall, 1: its inside).
Outputs: `Section` (ρ, z) in units of R(θ), and `Outer Arc` (the fraction of U on the outer arc).

The egg: `ρ = c + a·cos φ`, `z = b·sin φ·(1 − 0.22·cos φ)`. With E1 = (c 0.515, a 0.485, b 0.37) this runs from
ρ 0.03 at the umbilicus (the centre of the coil, closed in this species) to ρ 1.0 at the venter, about 0.76 R wide. The
factor `1 − 0.22 cos φ` narrows the flanks towards the venter.

The whorl inside, E0, is the same egg scaled by 1/3.2, plus a 0.003 air gap. The section of the shell is E1 minus
E0: a crescent with two sharp horns where they cross. The lumen (the inside of the tube) is the same with the wall
thickness taken off: 0.012 on the outer arc (1.2 mm at the adult aperture) and 0.004 on the dorsal arc that lies on
the previous whorl.

### a · Outside or lumen

![Section a: six Multiply Add nodes, split, phi1, chi1, each mixing an outer and a lumen constant by Lumen.](images/nodes-section-1-outside-or-lumen.png)

The horn angles were found once in a short Python script (by bisection, where one egg leaves the other) and enter the
tree as constants. Each node here is `Lumen · (inner − outer) + outer`: `split` (0.789 outside, the share of the
outline on the outer arc, by arc length), `phi1` (2.951 rad: the horns on E1) and `chi1` (2.482: the horns on E0).

### b · Walk round the crescent

![Section b: U divided by split and rescaled into phi: outer arc, and the rest into chi: dorsal arc.](images/nodes-section-2-walk-round-the-crescent.png)

For U below `split`, `phi: outer arc` runs from −phi1 to +phi1: the lower horn, the venter, the upper horn. For the
rest, `chi: dorsal arc` runs back from +chi1 to −chi1 along E0. So U goes once round the closed crescent.

### c · This whorl's egg, d · The previous whorl's egg

![Section c: cosine and sine of phi give e1 ρ and e1 z.](images/nodes-section-3-this-whorl-s-egg.png)
![Section d: the same for chi on E0, giving e0 ρ and e0 z.](images/nodes-section-4-the-previous-whorl-s-egg.png)

The egg formula twice, once per arc: `e1 ρ`, `e1 z`, `e0 ρ`, `e0 z`.

### e · Pick the arc

![Section e: Less Than U split chooses between the two eggs with Mix nodes into section point (ρ, z).](images/nodes-section-5-pick-the-arc.png)

`U < split` picks E1, else E0: `section point (ρ, z)`.

## Inside `PA_Log Spiral`

![PA_Log Spiral: R0 · exp(b · (Theta − 0)), then Combine XYZ of R·ρ·cos θ, R·ρ·sin θ, R·z.](images/nodes-spiral.png)
![Plan of the venter's logarithmic spiral, with the septa every 24° and the 140° body chamber shaded.](images/spiral.png)

`R = 0.10 · e^(0.18512 · θ)`, then `Position = (R·ρ·cos θ, R·ρ·sin θ, R·z)`: the section is drawn in the radial
plane at θ, scaled by R. Every part of the shell (wall, septa, siphuncle, necks) is placed by this group, so they
all grow by the same law. It also outputs `R`, which the septa use for their thickness.

Why Set Position and not Curve to Mesh along a spiral curve? A log spiral's normal plane is tilted 10.5° off the
radial plane (the angle whose tangent is b). Placing the section by index in the radial plane keeps the formula
exact.

## Inside `PA_Shell Wall`

![PA_Shell Wall: six frames, a One closed tube, b The section, c The aperture margin, d A thin lip, e Growth lines, f Place on the spiral.](images/nodes-wall.png)

### a · One closed tube

![Section a: two Curve Circle nodes, rows: outside, then inside (6000 points) and round the section (160 points), into Curve to Mesh labelled tube; Index math gives u: round the section, lumen: 0 outside, 1 inside, and s: apex → aperture.](images/nodes-wall-1-one-closed-tube.png)

Curve to Mesh of two circles gives a torus: 6000 rows of 160 vertices, vertex index = row × 160 + column. The
tube's own positions are thrown away; only its topology matters. Each vertex is placed from its index:

| Label | Value |
|---|---|
| `u: round the section` | column / 160: where round the crescent |
| `lumen: 0 outside, 1 inside` | the first 3000 rows are the outside of the wall, the next 3000 the inside |
| `s: apex → aperture` | 0 → 1 along the outside rows, 1 → 0 back along the inside rows |

So one closed loop of rows runs out along the outer surface to the aperture, turns, and comes back along the inner
surface to the apex. The wall is one watertight solid with no caps and no seams, which is what a volume needs.

### b · The section

![Section b: one group node, section (PA_Whorl Section), with U and Lumen.](images/nodes-wall-2-the-section.png)

### c · The aperture margin

![Section c: q: −1 … 1, 0 at the venter, on the outer arc, and three weights sinus weight, flank weight and dorsal-lip weight, summed into margin angle; theta interpolates from Apex to the margin by s.](images/nodes-wall-3-the-aperture-margin.png)

A straight cut at θ = aperture looked machined. A real aperture margin is shaped:

| Weight | Shape | × | Meaning |
|---|---|---|---|
| `sinus weight` | cos²(q·π/2) on the outer arc, 1 at the venter | −0.22 rad | the hyponomic sinus: the margin draws back where the funnel sits |
| `flank weight` | sin(\|q\|·π) on the outer arc | +0.30 rad | the margin reaches forward over the flanks |
| `dorsal-lip weight` | sin(πqd) on the dorsal arc | +0.12 rad | the dorsal lip laps forward over the previous whorl |

`margin angle` is the aperture plus the three, per column; `theta` = Apex + (margin angle − Apex) · s. So each
column of the wall ends at its own angle.

### d · A thin lip

![Section d: behind the margin (margin angle − theta) into a Map Range smooth step 0 → 0.35, thin where: flanks and dorsal lip (1 − sinus weight), multiplied into lip: thin at the margin, which scales lumen into a second PA_Whorl Section call labelled section, thinned at the lip.](images/nodes-wall-4-a-thin-lip.png)

A shell grows at a thin edge and is thickened from inside behind it. Cut at full thickness, the wall ends in a
step: where the body chamber's flanks stop, two layers of 1.2 mm drop out at once (D falls by about 1), and over
the inner whorl that step prints as a hard radial line from the umbilicus.

So the wall thins towards the margin. `behind the margin` is `margin angle − theta`; a smooth step over 0.35 rad
(20°) turns it into 0 at the margin and 1 behind. `lip: thin at the margin` = 1 − thin · 0.850 · (1 − step), which
runs from 0.15 at the margin to 1. It multiplies `lumen`, and a second call of `PA_Whorl Section`, `section,
thinned at the lip`, uses that as its Lumen: Lumen 0.15 is a section 15 % of the way from the outside to the
lumen, a wall about 15 % as thick. The outer surface (Lumen 0) does not move.

`thin where: flanks and dorsal lip` is 1 − `sinus weight`: 0 at the venter, so the venter keeps its full
thickness. That is the rim the rays graze at the top of the body chamber; thinned too, the bright edge of the
aperture went soft.

![Two crops at frame 1: with a full-thickness lip a hard radial line crosses the inner whorl at the aperture; with the thin lip the same place is a soft gradient.](images/lip.png)

Because the thinning is measured from the margin, it moves with the aperture, and the growth loop still closes.

> **Try it:** set the Multiply with 0.850 to 0. The lip is full thickness again and the hard line comes back
> (above, left).

### e · Growth lines

![Section e: L: growth-line coordinate turned into an angle on a circle, Noise Texture labelled growth lines, a smooth step into dip depth, and the section point moved inwards into section, dipped.](images/nodes-wall-5-growth-lines.png)

A shell adds material at its margin, so its growth lines run parallel to the margin. `L: growth-line coordinate` is
`theta − (margin angle − aperture)`: constant along a line parallel to the margin, and fixed on the shell as it grows.

The noise is sampled on a circle whose circumference is 4 × 24° in L, so the pattern repeats every four chambers
and the loop closes. Noise scale 90, detail 3. A smooth step 0.42 → 0.72 of the noise gives `dip depth`, up to 10 %
of the wall (0.12 mm at the aperture), on the outside only. The section point moves that far towards the centre
of E1: `section, dipped`.

Why not noise on θ? Constant θ is a radial plane: the lines came out as rays from the centre of the coil.

### f · Place on the spiral

![Section f: place on the spiral (PA_Log Spiral) into Set Position, then Flip Faces labelled normals out.](images/nodes-wall-6-place-on-the-spiral.png)

`normals out`: the tube's winding comes out inside-out, which gives a negative volume, and Cycles then treats
everywhere outside the shell as inside it. Flip Faces fixes that. Every closed part in this piece was checked for
positive signed volume.

## Inside `PA_Septa`

![PA_Septa: five frames, a One grid per septum, b Loft venter → dorsum, c Bowl, incline, lobe, d Age: which exist, how thick, e Thicken along the spiral.](images/nodes-septa.png)

A septum is a wall closing off a chamber: a sheet spanning the lumen, bowed back like a saucer, with its outer edge
(the suture) cemented to the wall.

### a · One grid per septum

![Section a: Grid 97 × 25 instanced on a Mesh Line of Count points, kid stored as the index, Realize Instances labelled septum sheets, and Position gives v: horn → horn and w: dorsum → venter.](images/nodes-septa-1-one-grid-per-septum.png)

A 97 × 25 Grid per septum, `kid` = which septum (0 is the adult's last). The grid's x becomes
`v: horn → horn` (0.05 … 0.95: the very horns are left out, where the crescent is too thin) and y becomes
`w: dorsum → venter` (0.0075 … 0.9925: a hair off the walls, so the septum never touches them).

### b · Loft venter → dorsum

![Section b: venter arc and dorsal arc, two PA_Whorl Section calls, mixed by w into lofted point.](images/nodes-septa-2-loft-venter-dorsum.png)

For each v, a straight line from the dorsal arc (lying on the previous whorl) to the venter arc: the lines in the
section diagram. Why not scale the outline towards a centre point? A crescent isn't star-shaped: from any centre,
some rays cross the previous whorl, and the septum would cut through it. Lofting between the two arcs stays inside
(checked in Python on 7 761 sample points, none outside).

### c · Bowl, incline, lobe

![Section c: septum angle from PA_Septum Angle, sin πv, bowl, lobe, and theta built from them, then place on the spiral and Set Position labelled bowed sheets.](images/nodes-septa-3-bowl-incline-lobe.png)

`theta` = `septum angle` + w² · 0.26 − `lobe` · 0.09 − `bowl` · 0.30:

| Term | Formula | Radians | What it is |
|---|---|---|---|
| incline | w² | 0.26 | the ventral end runs ahead of the dorsal end |
| `lobe` | sin²(2πv) · w | 0.09 | the suture's lateral lobe, a wave on each flank |
| `bowl` | 4w(1 − w) · sin(πv)^0.7 | 0.30 | concave towards the aperture: deepest in the middle |

The bowl is what makes the picture. Seen from the side, each septum is a long curved sheet, and the X-ray runs
along it for a long way wherever the sheet is edge-on. That edge-on band is the bright crescent on the film (dark on the 1896 paper print, which is a positive).

![Two renders: as built, the septa are broad nested crescents; with the bowl multiplier set to 0 they collapse to thin bright lines.](images/bowl.png)

> **Try it:** in this section, set the Multiply after `bowl` (value 0.300) to 0. The septa become flat sheets seen
> almost edge-on: thin bright curves, and the plate's broad crescents are gone (above, right).

### d · Age: which exist, how thick

![Section d: septum age (PA_Septum Age) gives Age and Laid; Store Named Attribute thick = R · 0.009 · min(1, 4 sin πv) · Age; Separate Geometry labelled chambers laid down so far keeps septa past the apex and already laid.](images/nodes-septa-4-age-which-exist-how-thick.png)

`thick` = R · 0.009 · min(1, 4·`sin πv`) · Age: 0.9 mm at the adult aperture, thinner into the horns. A septum
exists only once it is laid (its angle is at least 140° plus the incline behind the aperture) and while it is more
than 1.0 rad from the apex. `PA_Septum Age` is explained below.

### e · Thicken along the spiral

![Section e: back along the spiral from Position, Extrude Mesh by thick, the flipped sheet joined to it, Merge by Distance, Flip Faces labelled normals out.](images/nodes-septa-5-thicken-along-the-spiral.png)

Each sheet is extruded into a solid and the original sheet, flipped, closes its back. In which direction?

### Trick · thicken along the spiral's own flow

Extruding along the sheet's normal made 1 526 self-intersecting face pairs: on the rim of the bowl the normal
points into the wall. Extruding back along θ at a fixed radius made 11 713 near the horns: going back, the shell
also shrinks, so the rim leaves the section. `back along the spiral` is the direction a point moves when the whole
shell is turned back *and* shrunk: −(b·P + e_θ ρR), normalised. That keeps every point at its place in the section,
so the septum slides along the inside of the wall and never into it: 0 overlaps.

## Inside `PA_Septum Angle`

![PA_Septum Angle: a Jitter (spacing jitter with jitter id), b Crowd the last two (crowding), c Angle on the shell (septum angle).](images/nodes-angle.png)

Septum K sits at `0 − 140° − 0.26 − K · 24° + crowding + jitter`: 140° is the body chamber (the living chamber,
130–145° in an adult *N. pompilius*), 0.26 the incline, 24° the spacing (15 a turn).

| Section | What it does |
|---|---|
| a · Jitter | `spacing jitter`, a Random Value of ±1 × 0.06 · 24°. Its id is `jitter id`: K itself for the adult, K mod 4 while growing, so the jitter repeats every four septa and the loop closes |
| b · Crowd the last two | an adult's last two chambers are shorter: every septum before the last moves forward 0.38 of a spacing, every one before the last two another 0.18, so the last chamber is 0.38 and the one before 0.18 of a spacing shorter. Times `Mature`, so off in the loop |
| c · Angle on the shell | the sum: `septum angle` |

The angle is fixed on the shell, measured from the adult aperture, not from the moving one. That is what makes the
septa stay put on the shell while the aperture moves on, instead of sliding with it.

## Inside `PA_Septum Age`

![PA_Septum Age: laid: how long ago, calcify (a smooth step over 0.7 of a spacing, at least Mature), fade at the apex (a smooth step over 0.8 of a spacing), multiplied into Age, at least 0.03.](images/nodes-age.png)

| Label | Value |
|---|---|
| `laid: how long ago` | aperture − 140° − 0.26 − septum angle: how far the aperture has moved since this septum was laid |
| `calcify` | smooth step from 0 to 0.7 of a spacing: a new septum starts as a film and is full thickness 50 frames later. A mature shell: 1 |
| `fade at the apex` | smooth step over the first 0.8 of a spacing past `FIRST`: the innermost septa thin out before they are dropped |
| Age | `calcify` × `fade at the apex`, at least 0.03 |

A septum appears and disappears at 3 % thickness, which the eye can't see, so nothing pops.

![Six crops of the loop, frames 1, 13, 25, 37, 49 and 61: the newest septum, behind the body chamber, is a faint line at frame 13, brighter by 25 and full by 49.](images/calcify.png)

## Inside `PA_Siphuncle` and `PA_Septal Necks`

![PA_Siphuncle: a A hollow tube (Curve to Mesh by index: s: start → end, j: round the tube, inner wall), b Thread it through the septa (theta, the section circle, place on the spiral).](images/nodes-siph.png)

The siphuncle is a tube through the middle of every septum; the animal uses it to pump liquid out of the chambers.
It is the same closed-torus-by-index trick as the wall: 900 rows out along the outer surface, 900 back along the
inner one, 20 round. Its radius is 0.016 R (1.6 mm at the adult aperture), the inner wall 40 % smaller, centred at
ρ 0.654: halfway between E1's and E0's venters in the lumen, computed once in the same script.

![PA_Septal Necks: a A funnel per septum (a small tube template per kid), b Shape it (septum centre, theta, funnel radius, placed funnels), c Only the septa laid so far.](images/nodes-necks.png)

Where it passes a septum, the siphuncle is wrapped in a short calcified funnel, the septal neck: 12 rings out and 12 back, 20 round,
one per `kid`. `septum centre` is the septum's deepest point (its angle + 0.26 · 0.25 − 0.30). The funnel reaches
back 0.10 rad (times Age), its `funnel radius` going from 2.55 to 1.25 siphuncle radii, plus 0.45 on the outer
layer. In the 1896 radiograph these are the small V marks on every septum; the connecting ring between them barely
shows, which is why its μ is 120 /m and not 400.

---

## The film: `XR_Film`

![XR_Film: five frames: 1 · Focal spot, 2 · Log film: B = D / 4.5, 3 · Screen halo, 4 · Silver grain, 5 · Print tint.](images/nodes-film.png)

![Three steps: T as Cycles renders it, dark grey shell on white; the log film value B printed as light = dense, light crescents on black; and the final film, warm silver on black with grain.](images/film.png)

Cycles renders T, a fraction between 0 and 1. The compositor turns it into what a film and a print would show.

### 1 · Focal spot

![Section 1: Render Layers labelled render: transmission T, a Blur labelled focal-spot penumbra, Separate Color giving T (red).](images/nodes-film-1-focal-spot.png)

An X-ray tube's focal spot isn't a point, so every edge has a penumbra. A Gaussian blur of 1.8 px (σ ≈ 0.6 px) on T,
before the log, softens the 1-pixel edge lines the way a real tube would.

### 2 · Log film: B = D / 4.5

![Section 2: T ≥ 1e-6, ln T, optical depth D, − d0, ÷ span 4.5, ≥ 0, film density B.](images/nodes-film-2-log-film-b-d-4-5.png)

Film responds to the log of the exposure. `optical depth D` = −ln T = Σ μ·l: the sum of what each ray went through.
`film density B` = D / 4.5, clamped to 0 … 1. So 1.2 mm of wall (D 0.48) gives B 0.11, and a septum seen edge-on
along 1 cm (D 4) gives B 0.9.

### 3 · Screen halo

![Section 3: Blur labelled screen halo, × halo 0.18, B + halo, gamma 0.85.](images/nodes-film-3-screen-halo.png)

Intensifying screens glow a little around dense areas: B plus 0.18 times B blurred by 3.6 px (`screen halo`), then
`gamma 0.85`. The halo is what gives the edge-on septa their soft glow.

### 4 · Silver grain

![Section 4: Image Coordinates and Scene Time into a White Noise Texture labelled silver grains, grain −0.5…0.5, grains clump, mid-tone weight, a Noise Texture labelled coating mottle, summed and clamped into film value + grain.](images/nodes-film-4-silver-grain.png)

| Node | What it does |
|---|---|
| `silver grains` | White Noise 4D: pixel x, y and the frame, so the grain is new every frame, as on film |
| `grain −0.5…0.5` | centred |
| `grains clump` | blur 1.8 px: single pixels clump into grains |
| `mid-tone weight` | 0.3 + 2.8·B(1 − B): grain shows most in the mid-tones, a trace on the clear black film |
| `coating mottle` | a Noise Texture at about 60 px, the uneven coating of an old plate |
| `film value + grain` | B + grain (σ about 0.05 in B) + mottle, clamped |

The grain is added to the film value before the tint, so it is grain in the print's silver, not noise laid over the
picture.

### 5 · Print tint

![Section 5: Color Ramp labelled film tint: silver.](images/nodes-film-5-print-tint.png)

A Color Ramp from B to colour: near-black (0.010, 0.009, 0.008) at B 0, through warm greys (0.25, 0.23, 0.21) at
0.4 and (0.80, 0.77, 0.72) at 0.8, to warm white (1.0, 0.98, 0.94) at B 1. Dense prints light, as on the film itself,
which is a negative: what you see is the plate held up to a lamp. The greys are slightly warm, the colour of old
silver. The alternate look `plate1896` flips it into a positive, dark on cream (0.93, 0.89, 0.76), like the 1896
paper print. Both are in the comparison below.

![Three images side by side: the 1896 radiograph of a nautilus by Green and Gardiner, this tree's render in the silver look, and the plate1896 look.](images/compare.png)

What the comparison shows: the nested crescents of the septa, the V marks of the septal necks, the fine dense rim
and the thin body chamber all come out of the physics. One thing differs. In the 1896 plate the centre is the
densest part: an umbilical callus, a thick plug of shell over the inner whorls. Here the umbilicus is simply closed
(ρ 0.03), and the septa converge on a small open point instead (dark on the film, light on the print).

---

## How it was rendered

| Setting | Value |
|---|---|
| Engine | Cycles, 96 samples, no denoising, seed animated per frame |
| Light paths | max bounces 0, transparent 1024; Volume Absorption, homogeneous, accurate intersection |
| World | uniform white emitter (the X-ray source), no lights in the scene |
| Camera | orthographic, straight down the coiling axis, framed on the shell × 1.1; the shell turned 90° (`Turn`) so the aperture faces up |
| Colour | view transform Standard: the film tree makes the look |
| Video | 288 frames on a Mac (Metal): about 6 s a frame, 29 minutes. A second PC with an RTX 4060 (OptiX) renders the same frames 3.4 s each and matched the Mac to 81 dB PSNR |
| Encode | x264, CRF 16, tune grain |

## Try it yourself

![Three renders: span 3 instead of 4.5, brighter and harsher; Tilt 0.6, the shell turned off the film plane so the body chamber reads as two overlapping greys; Loop 0 Growth 0.6, a smaller, younger shell turned back 0.4 turn.](images/tryit.png)

In your own build of the scene:

1. In `XR_Film`, set `÷ span 4.5` to 3. Everything prints brighter and the body chamber goes mid-grey (above, left).
2. Set `Tilt` to 0.6. The coiling axis tips off the film: one flank comes closer, the septa read as tilted ellipses
   and the two flanks of the body chamber as two greys (above, middle).
3. Set `Loop` to 0 and `Growth` to 0.6: a younger shell, smaller and turned back (above, right).
4. In `PA_Septa`, set the bowl multiplier (0.300, section c) to 0: flat septa, thin lines.
5. Change the look: in `XR_Film`, edit the `film tint: silver` ramp: a blue-black → white ramp gives a clinical film,
   and cream → near-black gives the sepia paper print (the `plate1896` look).
6. Rebuild from scratch: the shell is one crescent (`PA_Whorl Section`) and one spiral (`PA_Log Spiral`). Build those
   two, place a 160-column torus with them, and you already have the wall.

*Made with Blender 5.3 Geometry Nodes and Cycles for [Nodevember](https://nodevember.com) 2026, Day 28 · X-ray.*
