# How thousands of pigment sacs open and close on a shader ball

*A node-by-node walkthrough of Nodevember 2026 · Day 29 · Chromatic (v3 · Cuttlefish Skin Ball)*

The clip is a glossy ball on a seamless grey backdrop, covered in living cuttlefish skin. It starts pale, a fine
speckle of tiny dark dots over white. Dark red-brown bands, the "passing clouds" a cuttlefish flashes, sweep across it.
Then the bands break up into a mottled camouflage that spreads from the top of the ball down, and after a few seconds
the skin relaxes back to pale. A wet, clear outer layer sits over all of it, and a light behind the ball shows through
the skin's edges.

Every colour comes from **chromatophores**: elastic sacs of pigment that muscles pull open into wide discs or let
snap shut into tiny dots. There are three layers of them (yellow on top, orange-red, brown-black deepest) over a
white reflecting layer and a sheen of iridescent platelets. The whole skin is **one material**, `PA_CuttlefishSkin`,
under a second clear material, `PA_Epidermis`. It uses object coordinates and one time value. It has no keyframes, no
image textures and no simulation. The loop is 10 s (240 frames) and has no seam: both ends of the loop are in the still pale phase,
so the step from frame 240 back to frame 1 measures 0.000.

![Storyboard of eight frames: a pale speckled ball; the first dark diagonal bands; dark red-brown bands across the whole ball; bands still drifting; the bands breaking into blotches from the top; blotches settling; a full mottle of red-brown patches; the ball fading back to pale speckle](images/storyboard.jpg)

| File | What it is |
|---|---|
| [`cuttlefish-ball.mp4`](../cuttlefish-ball.mp4) | the clip: 1080 × 1080, 24 fps, 240 frames, one 10 s seamless loop; Cycles 128 samples, denoised |
| [`render.png`](../render.png) | frame 168 (full mottle) at 1080 × 1080 |
| [`render-072.png`](../render-072.png) | frame 72 (a passing cloud) at 1080 × 1080 |
| [`nodes/`](../nodes) | the node trees full size: `main.png` (the material `PA_CuttlefishSkin`), `sacs.png`, `display.png`, `chromatophore.png` (the helper groups), `epidermis.png` (`PA_Epidermis`) and `ball.png` (`PA_Ball_GN`) |
| [`post.md`](../post.md) | idea, build notes, caption and alt text |

The `.blend` and the Python script that builds it are not published. In the scene, the object **PA_Ball** carries
the Geometry Nodes tree `PA_Ball_GN` (a grooved ball: an inner skin and a clear shell over it). The skin's material
is `PA_CuttlefishSkin`; it calls three node groups, `PA_Sacs yellow`, `PA_Sacs red` and `PA_Sacs brown`, and each of
those calls `PA_Display` and `PA_Chromatophore`. The shell's material is `PA_Epidermis`. The backdrop is a separate
object, **PA_Cove** (tree `PA_Cove_GN`). Every node, label and number you need is in the screenshots and the text.
It was built in Blender 5.3.

---

## The one idea

> **A sac's size is decided at its own centre, and its pigment never changes.** Each sac looks up the body pattern
> (pale, clouds or mottle) at one point, its centre, and gets one radius from it. Its pigment is a fixed amount: a
> wide sac is pale, a shut sac is a tiny, dense dot.

This is what makes the skin read as real. If the material asked "is this pixel inside a dark band?" for every pixel,
a band edge would slice straight through the sacs, and the pattern would look painted on. Here a band is only a
crowd of sacs that have each decided to open. The edge of a band is ragged and made of whole discs, the way it is on
the animal.

Everything else is bookkeeping around that idea:

- **Which sacs are near this pixel?** A 3D Voronoi texture gives the nearest and second-nearest sac centre, once per
  layer (`PA_Sacs …`, section 3).
- **How open is each one?** `PA_Display` evaluates the body pattern at the sac's centre and its own moment in the
  loop: the drive, 0 shut to 1 wide open.
- **How dark is this pixel?** `PA_Chromatophore` turns the drive into a radius, a lobed outline and an absorbance
  that keeps the sac's total pigment constant.
- **What does the light do?** The pigment is a filter over a white, scattering skin (section 8), seen through a
  clear refracting shell (`PA_Epidermis`).

![Three 100 % crops of the ball: pale, every sac a tiny dense dot; a cloud band, where the brown sacs are opened wide into lobed discs; the mottle, with open sacs grouped into blotches and shut sacs between them](images/crops.png)

### How to read the screenshots

- Each coloured frame is one section, numbered like the headings below (`1 · Time and place`). Inside the helper
  groups the sections are lettered (`a · The sac's own time`).
- Each section has its own picture. Wires that come in from another section enter through a **Group Input** socket
  named after what they carry (for example `skin point (m)`). Wires that leave go out through a **Group Output**.
  Two sockets keep the source node's name: `Geometry` is the Normal output of the Geometry node in section 1, and
  `Geometry 2` its Incoming output.
- Most of the material is plain Math nodes, so the important ones carry labels (`sac radius`, `drive`). The text
  quotes them in code style. Smooth steps are Map Range nodes set to **Smooth Step**; when From Min is larger than
  From Max the step runs downhill.
- **Distances are in skin metres.** The ball has radius 1 in object space, and one object unit is 0.02 m of skin,
  so the ball is a 4 cm patch of cuttlefish. The brown sacs are 0.95 mm apart, about 42 across the ball. A value of
  0.00055 is 0.55 mm.
- Times are in seconds, in a 10 s loop. Click any screenshot for full size.

---

## 0 · The map

![The material PA_CuttlefishSkin: eight frames: time and place, the view ray, three layers of sacs, white leucophores, iridophore sheen, sheen colour, under-skin colour, and the pigment over the white layer with the Principled BSDF](images/nodes-skin.png)

![Flow diagram: time and place feeds the view ray; the view ray feeds the three layers of sacs and the white leucophores; the leucophores feed the iridophore sheen; the sheen feeds the sheen colour; the white layer, the sheen amount and the sheen colour meet in the under-skin colour; the sacs and the under-skin colour meet in the pigment over the white](images/pipeline.png)

| # | Section | Nodes | Job |
|---|---|---|---|
| 1 | Time and place | 7 | the clock (frame / 24), the skin point in metres, the normal and view direction |
| 2 | Where the view ray crosses each layer | 9 | how far sideways the view ray drifts per depth of skin |
| 3 | Three layers of sacs | 30 | yellow, red and brown sacs, each looked up at its own depth → absorbance R, G, B |
| 4 | White leucophores | 11 | the white reflecting layer under the pigment |
| 5 | Iridophore sheen | 17 | tiny platelets that shift colour with the viewing angle |
| 6 | Sheen colour | 15 | a cosine palette from green through blue to pink |
| 7 | Under-skin colour | 19 | the sheen mixed over the white |
| 8 | Pigment over the white layer | 11 | the pigment as a filter (Coat Tint) over a scattering base; the shader |

The pattern runs on a 10 s loop. Every sac answers a little early or late, and the mottle reaches the top of the ball
0.32 s before the bottom:

![Two plots of the three display weights over the 10 s loop. Top, a sac at the top of the ball: pale until about 1 s, clouds from 2.1 to 4.9 s, mottle from 6.1 to 7.9 s, pale again from 8.9 s. Bottom, a sac at the bottom: the same, with the mottle and the return to pale 0.32 s later](images/display-weights.png)

At 0 s and at 10 s every sac is fully pale, so the loop closes without a jump.

---

## 1 · Time and place

![Section 1: a Value node with a driver labelled time (s) = frame / 24, a Value node labelled skin metres per ball unit set to 0.02, a Texture Coordinate node whose Object output minus (0, 0, 1) is multiplied into skin point (m), and a Geometry node](images/nodes-skin-1-time-and-place.png)

| Node | What it does |
|---|---|
| `time (s) = frame / 24` | a Value node with a driver `frame / 24`: the clock, in seconds |
| `skin metres per ball unit` | 0.02. Every distance in the material is in real skin metres, so this one number sets how big the skin is on the ball |
| `skin point (m)` | (Object − (0, 0, 1)) × 0.02. The ball's centre sits at z = 1, so this is the point relative to the centre, in metres |
| Geometry | `Normal` and `Incoming` (the direction back towards the camera), used by section 2 and by the sacs |

Why object coordinates? They stick to the mesh, and the ball does not move, so the pattern is the same in every
frame except for what time changes.

> **Try it:** set `skin metres per ball unit` to 0.03 (in `PA_Epidermis` too). The ball becomes a 6 cm patch of
> skin: about 63 brown sacs across instead of 42, and the shut brown dots shrink from about 3 px to 2 px across at
> 1080, so the pale phase reads as a fine pepper. The subsurface distance stays 5 mm of skin, because section 8
> divides by this same node. In a test render of frame 12 the ball also came out darker and greyer (mean
> brightness 86 → 74).

---

## 2 · Where the view ray crosses each layer

![Section 2: the dot product of Incoming and Normal, kept at 0.3 or more, the sideways part of Incoming, and a constant −0.000290 (an Add node) divided by the cosine, scaling the sideways part, labelled sideways drift per skin depth; added to the skin point to give white layer under this pixel](images/nodes-skin-2-where-the-view-ray-crosses-each-layer.png)

The pigment layers are not on the surface. They sit at different depths: yellow 0.08 mm down, red 0.18 mm, brown
0.28 mm, and the white layer 0.4 mm. Looking at the skin at an angle, your eye ray enters at one point and reaches
each layer a little further along. That small sideways shift is what makes real skin look deep instead of printed.

- `cos(view), kept off grazing`: Incoming · Normal, but at least 0.3 (about 73° from the normal). At the very edge
  of the ball the cosine goes to 0 and the drift would go to infinity.
- `sideways drift per skin depth`: the part of the view direction along the surface, I − N(I · N), times
  −0.0004 / 1.38 / cos. 0.0004 m is the depth of the white layer and 1.38 the skin's refractive index: the ray bends
  towards the normal as it enters, so it drifts less than it would in air. The constant −0.000290 sits on an
  Add node (constant + 0), a Divide by `cos(view), kept off grazing` follows, and a Scale applies it to the
  sideways vector.
- `white layer under this pixel`: skin point + the full drift. Each sac layer in section 3 adds only its own
  fraction of it (0.20, 0.45, 0.70).

### Trick · parallax without ray marching

One vector, scaled three times, gives three lookups at three depths. No ray is traced through the skin: each layer is
a flat sheet, so "where the ray crosses it" is a straight-line shift. Facing the camera the drift is 0 and the layers
line up; towards the silhouette the deeper brown slides out from under the yellow.

> **Try it:** change the −0.000290 on the Add node to −0.00145 (× 5). In the centre of the ball nothing changes (the drift there is 0).
> Towards the silhouette the layers come apart: the brown dots slide away from the red ones, and the edges of the
> blotches turn into two offset outlines. At ×1 the shift at the rim is at most about 0.7 of a brown sac spacing,
> enough to feel deep, not enough to read as a double image.

---

## 3 · Three layers of sacs

![Section 3: three group nodes, yellow sacs on the view ray, red sacs on the view ray and brown sacs on the view ray, each fed with its own layer point, the normal and the time; their Absorb outputs are multiplied by three numbers each and summed into absorbance R, absorbance G and absorbance B](images/nodes-skin-3-three-layers-of-sacs.png)

For each layer, `… layer under this pixel` is skin point + drift × depth, and the group `PA_Sacs <name>` returns one
number: how much pigment the sacs put on this point. That number is split into three colour channels by the
pigment's absorbance:

| Layer | Spacing | Shut / open radius (× spacing) | Ink | Absorbs R, G, B | Depth (× 0.4 mm) |
|---|---|---|---|---|---|
| yellow | 0.55 mm | 0.12 / 0.62 | 26 | 0.00, 0.22, 1.00 | 0.20 |
| red | 0.75 mm | 0.10 / 0.66 | 45 | 0.04, 0.80, 1.00 | 0.45 |
| brown | 0.95 mm | 0.10 / 0.74 | 95 | 0.55, 0.85, 1.05 | 0.70 |

Yellow takes only blue out, so it looks yellow. Red takes green and blue and leaves red. Brown takes some of
everything and most of the blue, so dense brown is a red-black. The sums are `absorbance R`, `absorbance G` and
`absorbance B`.

> **Try it:** set the three Multiply values after `brown sacs on the view ray` (0.55, 0.85, 1.05) to 0. The brown
> layer vanishes: the blotches turn orange-red and speckled (only yellow and red are left), and the ball gets much
> lighter (mean brightness 71 → 83 at frame 168). See the second picture in [Try it yourself](#try-it-yourself).

---

## 4 · White leucophores

![Section 4: a Noise Texture labelled leucophore field on the white layer point times 55, a Smooth Step from 0.50 to 0.66 labelled white (leucophores), and three Multiply-Add pairs giving white-layer colour R, G and B](images/nodes-skin-4-white-leucophores.png)

Under the pigment, a cuttlefish has leucophores: cells that scatter all colours equally, so they look white. Here
they are a Noise Texture (`leucophore field`, scale 55 per metre, so patches about 18 mm across, detail 3,
roughness 0.6), stepped between 0.50 and 0.66 into `white (leucophores)`. It mixes a grey-blue skin colour
(0.40, 0.45, 0.47) towards an off-white (0.86, 0.85, 0.80): `white-layer colour R`, `G` and `B`.

It is read at `white layer under this pixel`, the deepest point of the view ray.

> **Try it:** set the Smooth Step's From Min to 0.40. More of the skin turns white: the white patches grow, the
> grey-blue gaps shrink, and the pale phase gets brighter (frame 12: mean brightness 86 → 91).

---

## 5 · Iridophore sheen

![Section 5: a Voronoi Texture labelled iridophore platelets at scale 3571, a Layer Weight node, the hue sum labelled green → blue → pink at grazing angles, a Noise Texture labelled iridophore patches, and the product labelled iridescence amount](images/nodes-skin-5-iridophore-sheen.png)

Cuttlefish skin also has iridophores: stacks of thin platelets that reflect colour by interference, so the colour
changes with the angle you look from.

- `iridophore platelets`: a 3D Voronoi at scale 1 / 0.00028 (cells 0.28 mm across). Each cell's random colour
  gives the platelet its own small hue offset.
- `green → blue → pink at grazing angles`: hue = Facing × 0.55 + platelet × 0.22 + 0.38. Layer Weight's Facing is 0
  where the skin faces you and 1 at the silhouette, so the hue runs round the palette towards the edge.
- `iridophore patches`: a Noise Texture at 120 per metre (patches about 8 mm across). Iridophores grow in patches,
  not everywhere.
- `iridescence amount`: patches stepped between 0.42 and 0.62, × platelets stepped between 0.25 and 0.6, × (0.75 −
  0.5 × white). Less sheen where the leucophores are bright, because the white scatter drowns it.

> **Try it:** set the Map Range after `iridophore patches` to From Min 1.0, From Max 1.1. The noise never gets that
> high, so the amount is 0 everywhere: the blue and pink patches disappear and the centre of the ball turns a warmer
> white (blue channel 84 → 78 at frame 168).

---

## 6 · Sheen colour

![Section 6: three chains of Add (offset 0, 0.67, 0.33), Multiply by 6.283, Cosine, Multiply by 0.5 and Add 0.5, labelled sheen colour R, G and B](images/nodes-skin-6-sheen-colour.png)

`sheen colour R`, `G`, `B` is a cosine palette: cos(2π (hue + offset)) × 0.5 + 0.5, with offsets 0, 0.67 and 0.33 for
the three channels. As the hue climbs from 0.38 to about 1.15, the colour runs from green through blue to pink, a
fair copy of how thin-film colours move.

---

## 7 · Under-skin colour

![Section 7: per channel, the white-layer colour times one minus 0.55 times the iridescence amount, plus the sheen colour times 0.65 times the amount, combined into under-skin colour](images/nodes-skin-7-under-skin-colour.png)

Each channel is mixed: white-layer colour × (1 − 0.55 × amount) + sheen × 0.65 × amount. Where the amount is 0
you get the plain white layer; where it is 1 the white is half hidden under a strong sheen. The result is
`under-skin colour`.

---

## 8 · Pigment over the white layer

![Section 8: three Multiply by −2 and Exponent nodes combined into pigment over the white (coat tint), and a Principled BSDF with the under-skin colour as Base Color, Subsurface Weight 0.7, Subsurface Scale 0.005 divided by the skin metres (the Subsurface and Coat panels are folded), then the Material Output](images/nodes-skin-8-pigment-over-the-white-layer.png)

Real pigment sacs do not paint the skin; they **filter** light on its way to the white layer and on its way back
out. So the pigment goes into the Principled BSDF's coat, not its base colour:

| Input | Value | Why |
|---|---|---|
| Base Color | `under-skin colour` | the white and iridescent layer |
| Subsurface Weight | 0.7 | light enters the skin, wanders and comes out elsewhere: that softness and the glow at the backlit edges |
| Subsurface Radius | 0.8, 0.75, 0.7 | almost the same for every colour, so the scatter does not tint the skin |
| Subsurface Scale | 0.005 / `skin metres per ball unit` | 5 mm of skin, written in ball units (0.25) |
| Roughness | 0.6 | the white layer is matte; the gloss comes from the shell |
| Specular IOR Level | 0.2 | a weak reflection of its own |
| Coat Weight / Roughness | 1.0 / 0.22 | the coat is only there to carry the tint |
| Coat IOR | 1.0 | IOR 1 reflects nothing: the clear shell already makes the surface reflection |
| Coat Tint | `pigment over the white (coat tint)` | exp(−2 × absorbance) per channel |

### Trick · pigment in the coat keeps the sacs sharp

Subsurface scattering blurs whatever is in the base colour over its radius, here 5 mm, about five brown sacs. If the
pigment were in the base colour, every sac would melt into a smear. The Coat Tint is applied on top of the scattered
light, so the sacs stay crisp while the skin under them glows.

### Trick · exp(−2a)

Absorbance a means a fraction exp(−a) of the light gets through one crossing of the pigment. Light crosses the sacs
twice, in and back out, so the true filter is exp(−2a). Cycles applies the Coat Tint once at normal view (a tint
of 0.5 over a white base renders as 0.5), so the material puts both crossings into the tint itself. Inside
`PA_Sacs` the ink is halved (`Ink` = ink × 0.5), so a sac's full in-and-out absorbance is exactly the ink from the
table in section 3.

> **Try it:** change the three −2 Multiply values to −1. The sacs are only half as dense: the blotches turn rust
> orange and the ball gets a little lighter. Or set Subsurface Weight to 0: the skin turns a dull grey-blue, the glow
> along the bottom edge is gone, the groove shows as a dark line, and the frame drops from mean brightness 71 to 56.
> Both are in [Try it yourself](#try-it-yourself).

---

## Inside `PA_Sacs yellow` (and red, brown)

![The group PA_Sacs yellow: two frames, nearest sac (F1) and second-nearest sac (F2), each a Voronoi Texture feeding PA_Display and PA_Chromatophore; their absorbances are added](images/nodes-sacs.png)

The three groups are the same tree with different numbers (the table in section 3). Inputs: `Point` (this layer's
point under the pixel), `Normal`, `Time`. Output: `Absorb`.

### a · Nearest sac (F1)

![Section a: a Voronoi Texture labelled yellow F1 at scale 1 / 0.00055, randomness 0.8, on the point plus a seed offset; its Position minus the offset is sac centre (F1); its Color X is the sac's random number; the group nodes yellow display and yellow sac; an Add puts the sac's absorbance on top of no pigment yet, giving absorbance after F1](images/nodes-sacs-1-nearest-sac-f1.png)

- The Voronoi Texture (3D, F1, scale 1 / spacing, randomness 0.8) finds the nearest sac. Its point is offset by
  (seed, seed / 2, 0) (seeds 37, 23, 11) so the three layers do not line up; `sac centre (F1)` subtracts the offset
  again, so the centre is back in skin metres.
- The cell's Color X is a random number per sac (`Rand`): its timing lag, its outline, its strength.
- `yellow display` (`PA_Display`) gives the drive at the sac's centre. Its Pale, Cloud and Camo inputs are this
  layer's gains: brown 0.02 / 1.0 / 1.0, red 0.05 / 0.30 / 0.60, yellow 0.14 / 0.35 / 0.55. So in the pale phase the
  yellow sacs open a little and the brown stay shut, and the clouds are mostly brown.
- `yellow sac` (`PA_Chromatophore`) draws the sac.

### b · Second-nearest sac (F2)

![Section b: the same chain with a Voronoi set to F2](images/nodes-sacs-2-second-nearest-sac-f2.png)

The same chain for the second-nearest sac, added to `absorbance after F1` (section a starts
from `no pigment yet`, a 0) to give `absorbance after F2`, the group's output. Why? A fully open brown sac reaches 0.74 × 1.22 ≈ 0.9 of the
spacing from its centre, well past the half-way line to its neighbour. With F1 alone it would be cut off along the
Voronoi cell border, and open sacs would have straight edges. F2 lets the neighbour's disc spill over into this cell.

---

## Inside `PA_Display`

![The group PA_Display: four frames: the sac's own time, passing clouds, mottle, and which display](images/nodes-display.png)

Inputs: `Center` (the sac's centre), `Rand`, `Time`, and the layer's gains `Pale`, `Cloud`, `Camo`. Output:
`Drive`, from 0 (shut) to 1 (wide open).

### a · The sac's own time

![Section a: time plus (Rand − 0.5) × 0.14, wrapped into the 10 s loop with a Fraction node: sac's own time in the loop; and mottle time (top first), which subtracts (0.02 − z) × 8](images/nodes-display-1-the-sac-s-own-time.png)

- `sac's own time in the loop`: Time + (Rand − 0.5) × 0.14, wrapped to 0–10 s. Each sac answers its nerve up to
  0.07 s early or late, so a change ripples instead of switching like a light.
- `mottle time (top first)`: the same, minus (0.02 − z) × 8. At the top of the ball (z = +0.02 m) it is unchanged;
  at the bottom (z = −0.02 m) it is 0.32 s behind. The mottle washes down the ball.

### b · Passing clouds

![Section b: a Noise Texture labelled band warp, the band phase sum, a Cosine and a Smooth Step from −0.1 to 0.75 labelled passing cloud](images/nodes-display-2-passing-clouds.png)

`band phase` = (x + 0.35 z + (warp − 0.5) × 0.010 − time × 0.020) × 2π / 0.011. So:

- bands every 11 mm, tilted by the 0.35 z term,
- moving at 0.020 m/s (one ball radius a second),
- with their edges wobbled by up to 5 mm by `band warp` (a Noise Texture at 45 per metre).

Its cosine stepped between −0.1 and 0.75 is `passing cloud`: 1 in the middle of a band, 0 between.

### c · Mottle

![Section c: a Noise Texture labelled mottle on the centre times 100, and a Smooth Step from 0.44 to 0.60 labelled blotch](images/nodes-display-3-mottle.png)

`mottle`: a Noise Texture at 100 per metre (blotches about 1 cm), detail 3, roughness 0.55, stepped between 0.44 and
0.60 into `blotch`. The noise does not move: the blotches come and go, but they are always the same blotches,
which is how a cuttlefish's camouflage pattern behaves.

### d · Which display

![Section d: three Smooth Step windows on the sac's time and the mottle time, the products clouds weight, mottle weight and pale weight, and their weighted sum plus (Rand − 0.5) × 0.12, clamped, labelled drive](images/nodes-display-4-which-display.png)

| Weight | Formula | Meaning |
|---|---|---|
| `clouds weight` | step(time, 0.9 → 2.1) × (1 − step(mottle time, 4.9 → 6.1)) | clouds fade in around 1.5 s and hand over to the mottle around 5.4 s |
| `mottle weight` | step(mottle time, 4.9 → 6.1) × (1 − step(mottle time, 7.9 → 8.9)) | mottle from 5.4 s, relaxing around 8.3 s |
| `pale weight` | max(0, 1 − clouds − mottle) | whatever is left |

`drive` = pale × Pale + clouds × passing cloud × Cloud + mottle × blotch × Camo + (Rand − 0.5) × 0.12, clamped to
0–1. The last term gives every sac a slightly different size even when the whole skin is in one state.

> **Try it:** change the 0.020 Multiply in `band phase` to 0.040. The clouds sweep across twice as fast. The loop
> still has no seam: at the wrap every sac is in its pale weight, where the band phase does not matter.

---

## Inside `PA_Chromatophore`

![The group PA_Chromatophore: four frames: distance in the skin's plane, size and lobed outline, pigment conserved, and folds, granules and rim pile-up](images/nodes-chromatophore.png)

Inputs: `Point`, `Normal`, `Center`, `Rand`, `Drive`, `Spacing`, `Rmin`, `Rmax`, `Ink`. Output: `Absorb`.

### a · Distance in the skin's plane

![Section a: Point minus Center, with its component along the Normal removed, labelled offset along the skin; its length is distance to sac](images/nodes-chromatophore-1-distance-in-the-skin-s-plane.png)

`offset along the skin` = (Point − Center) minus its part along the normal. The Voronoi cells are 3D, so a sac's
centre can lie a little above or below the skin; measuring in the skin's plane makes every sac a flat disc lying on
the surface instead of a ball cut by it. `distance to sac` is its length.

### b · Size and lobed outline

![Section b: sac radius from Rmin, Rmax, Drive and Spacing; a Noise Texture labelled lobed rim on the offset direction; rim radius; and a Smooth Step labelled inside the sac](images/nodes-chromatophore-2-size-and-lobed-outline.png)

- `sac radius` = (Rmin + (Rmax − Rmin) × Drive) × Spacing. A shut brown sac has a radius of 0.095 mm, an open one
  0.70 mm.
- `lobed rim`: a Noise Texture on the *direction* of the offset (normalised, × 1.6, shifted by the sac's random
  number). It depends on the angle around the centre only, so it bends the outline into lobes. `rim radius` =
  radius × (0.78 + 0.44 × noise).
- `inside the sac`: a downhill step from the rim radius to 0.72 × it: 1 inside, a soft edge, 0 outside.

### c · Pigment conserved

![Section c: Rmin over Rmin plus (Rmax − Rmin) × Drive, raised to the power 2, labelled density = (contracted / now)², and a Smooth Step on the distance labelled dense core](images/nodes-chromatophore-3-pigment-conserved.png)

`density = (contracted / now)²` = (Rmin / (Rmin + (Rmax − Rmin) × Drive))². The sac's area grows with the radius
squared, so the density falls with it: density × radius² is the same at every drive. An open brown sac has
1 / 7.4² ≈ 1/55 of a shut sac's density, spread over 55 times the area. That is the whole difference between a
speckled pale skin and a dark cloud: the same pigment, spread out.

`dense core` is a downhill step from 0.35 of the sac radius to the centre: the knot of pigment in the middle.

### d · Folds, granules, rim pile-up

![Section d: Noise Textures labelled radial folds and pigment granules, a Smooth Step labelled pile-up at the wall, and the products and sums ending in absorbance](images/nodes-chromatophore-4-folds-granules-rim-pile-up.png)

On top of the flat density:

| Node | What it adds |
|---|---|
| `radial folds` | a Noise Texture on the offset direction × 9: streaks running out from the centre, the pleats of a stretched sac (× 0.75–1.25) |
| `pigment granules` | a Noise Texture at 9000 per metre (0.1 mm grain) (× 0.55–1.45) |
| `pile-up at the wall` | + up to 0.5 between 0.55 and 0.95 of the rim radius: pigment pushed against the stretched wall |
| `dense core` (from c) | + 0.6 × density near the centre |

`absorbance` = inside × (density × folds × (granules + pile-up) + core) × Ink × (0.85 + 0.3 × Rand).

> **Try it:** in section c, change the 2.000 exponent of `density = (contracted / now)²` to 0. Pigment is no longer conserved: an
> open sac is as dense as a shut one. The pale phase does not change (a shut sac has density 1 either way), but every
> cloud and blotch turns solid black.

---

## Appendix A · `PA_Epidermis`, the clear layer

![The material PA_Epidermis: two frames, wet surface relief and clear epidermis](images/nodes-epidermis.png)

### 1 · Wet surface relief

![Section 1: the skin point in metres, a Noise Texture labelled papillae at 900 per metre, a Noise Texture labelled fine wrinkles on (x × 2600, (y + z) × 1700), and a Bump node at strength 0.08](images/nodes-epidermis-1-wet-surface-relief.png)

The shell is a second copy of the ball, 0.04 units (0.8 mm of skin) further out than the skin. Its own
`skin point (m)` drives two Noise Textures:

- `papillae`: 900 per metre, small bumps about 1 mm across,
- `fine wrinkles`: x × 2600 and (y + z) × 1700, stretched one way, like the fine creases on real skin.

Height = papillae × 0.6 + wrinkles × 0.8 into a Bump node, strength 0.08, distance 0.00012 / 0.02 (0.12 mm of skin).

### 2 · Clear epidermis

![Section 2: a Principled BSDF with Transmission Weight 1 and IOR 1.38, a Transparent BSDF, a Light Path node and a Mix Shader labelled shadow rays pass](images/nodes-epidermis-2-clear-epidermis.png)

A Principled BSDF with Transmission Weight 1, IOR 1.38, Roughness 0.14: a clear, slightly soft refracting shell. It
gives the surface reflection and bends the view onto the skin under it.

### Trick · `shadow rays pass`

A Mix Shader uses Light Path's **Is Shadow Ray** to swap in a Transparent BSDF for shadow rays only. Without it the
shell would cast its own shadow onto the skin inside: lights could reach the skin only by a refracted (caustic)
path, which Cycles finds slowly and noisily. With it, camera rays still see the refraction, and the lights reach
the skin directly.

> **Try it:** connect the Principled BSDF straight to the Material Output. The skin sits in the shell's shadow: the
> frame drops from mean brightness 71 to 52, and the backlit glow along the bottom edge goes dark.

## Appendix B · `PA_Ball_GN`, the grooved ball

![The tree PA_Ball_GN: two frames, smooth groove and skin and clear layer](images/nodes-ball.png)

### 1 · Smooth groove

![Section 1: a UV Sphere with 384 segments and 640 rings, the Z of its position, and a Gaussian labelled groove: a smooth radial dip; one minus it is radius with the groove](images/nodes-ball-1-smooth-groove.png)

A UV Sphere (384 segments, 640 rings, radius 1). The groove is a dip in the radius, not a cut:
dip = exp(−((z − 0.177) / 0.022)²) × 0.03, and `radius with the groove` = 1 − dip. The sphere's rings run along the
groove, so the dip is smooth from ring to ring and the clear shell has no creases to magnify.

### 2 · Skin and clear layer

![Section 2: Set Position nodes labelled skin under the clear layer (radius minus 0.04) and clear epidermis (radius), each shaded smooth, moved up by 1 and turned 18° about X, given its material, and joined into skin + clear epidermis](images/nodes-ball-2-skin-and-clear-layer.png)

The same sphere is set to two radii: `skin under the clear layer` at radius − 0.04 with `PA_CuttlefishSkin`, and
`clear epidermis` at the full radius with `PA_Epidermis`. Pulling the skin in along the radius (not along the
normal) gives the skin the same groove profile, with no folded or crossing normals where the groove curves. Both
are lifted by 1 so the ball sits on the floor, and turned 18° about X so the groove runs at a slant. The turn tips
the sphere's pole to the upper front, facing the camera; at 640 rings it shows nothing, even at 100 %.

## Appendix C · Lights, camera, backdrop

| Item | Setting |
|---|---|
| Camera | 92 mm, at (0, −9.2, 2.35) looking at (0, 0, 1); depth of field focused at 9.0, f/5.6 |
| `PA_Key` | square area light 3.0 m at (−1.5, 1.0, 5.5), 60 W, cool (0.75, 0.82, 1.0): high and behind |
| `PA_Rim` | square area light 1.2 m at (2.4, 3.6, 4.2), 55 W, cool (0.7, 0.8, 1.0) |
| `PA_Back` | disc area light 1.6 m at (−0.8, 3.0, 2.4), 2500 W, warm (1.0, 0.96, 0.9), invisible to the camera |
| World | grey 0.18 at strength 0.9 |
| **PA_Cove** | a 40 m grid (200 × 200), curving up behind the ball: z = (max(y − 3, 0) / 6)² × 6; grey 0.18, roughness 0.6 |

### Trick · a back light linked to the ball only

`PA_Back` is strong enough to push light through the skin's edges. Aimed at the floor too, it would wash the
backdrop white. Its **Light Linking → Receivers** is the collection `PA_BackLit`, which holds only the ball, so the
floor never sees it. This is why the backdrop is its own object: light linking works per object.

---

## How it was rendered

Cycles, 128 samples with adaptive sampling, OpenImageDenoise, indirect light clamped at 10, AgX with the
Medium High Contrast look, 1080 × 1080. All 240 frames were rendered on a second PC with an RTX 4060 (OptiX,
Blender 5.3) at about 12.5 s a frame; a Mac (Apple Metal) takes about 21 s. The same frame from both machines
differs by a PSNR of 58.7 dB, the same image. A frame-by-frame scan of the finished loop has no jumps, and the step
from frame 240 back to frame 1 is 0.000.

## Try it yourself

In your own build of the scene:

![Six renders of frame 168: as built; with the brown layer off, orange-red and lighter; with the density exponent 0, solid black blotches; with the tint at −1, rust-orange blotches; with no subsurface, a dull grey-blue ball; without the shadow-ray bypass, darker with no glow at the bottom edge](images/try-it.png)

1. **Turn off a layer.** Set the Multiply values after `brown sacs on the view ray` to 0 (section 3): orange-red
   speckled blotches, a lighter ball. Turn off the yellow layer instead and the pale phase turns cooler and bluer
   (frame 12: blue in the centre 141 → 153), because yellow is the only layer opened a little when pale.
2. **Break the conservation.** Exponent 2 → 0 in `density = (contracted / now)²`: the pale phase is unchanged, but
   clouds and mottle become solid black stains.
3. **One crossing instead of two.** Coat Tint multiplies −2 → −1 (section 8): rust-orange blotches.
4. **No scattering.** Subsurface Weight 0.7 → 0: the skin turns dull and grey, the backlit glow is gone.
5. **Let the shell cast shadows.** Bypass `shadow rays pass` in `PA_Epidermis`: the whole ball darkens.
6. **Your own animal.** Change the three layers' absorbance in section 3 (a blue pigment absorbs R and G), the band
   spacing 0.011 and speed 0.020 in `band phase`, or the mottle scale 100. Then rebuild the material from scratch
   with only this text and the screenshots: one Voronoi, one display, one sac first, then the layers.

*Made with Blender 5.3 shader nodes and Geometry Nodes for [Nodevember](https://nodevember.com) 2026, Day 29 · Chromatic.*
