# How one placement rule dives forever into a Romanesco

*A node-by-node walkthrough of Nodevember 2026 · Day 30 · Fractal (v3 · Romanesco)*

The clip is an endless dive into a Romanesco broccoli. The camera looks down into the head while it turns slowly and
grows; every bud swells until it fills the frame, and then you see it is a whole head of smaller buds. The loop is
7 s long (168 frames at 24 fps) and plays twice in the 14 s clip. The last frame of the loop leads straight back into
the first, because after 7 s every bud has become exactly where its parent was.

Nothing is simulated or keyframed, and there are no image textures or modelled meshes. The whole vegetable is **one
placement rule**, "bud n on a cone", used at every level. One head of that rule is copied nine times at nine scales,
and one number, t, slides the copies by one level every 7 s.

![Storyboard of eight frames, one every 0.9 s of the 7 s loop: lime-green spirals of cones inside spirals, turning and growing; each frame shows a different spiral centre swelling towards the camera, in a dark studio](images/storyboard.jpg)

| File | What it is |
|---|---|
| `romanesco.mp4` | the clip: 1080 × 1080, 24 fps, 336 frames (the 7 s loop played twice), Cycles 64 samples, denoised |
| `render.png` | frame 85 (half way through the loop) at 1080 × 1080 |
| `render-127.png` | frame 127, a spiral centre swelling toward the camera |
| `nodes/` | the node trees full size: `main.png` (`PA_Romanesco_GN`), `bud-spiral.png`, `head.png`, `shell.png`, `material.png`, `sky.png` |
| `post.md` | idea, build notes, caption and alt text |

The `.blend` and the Python script that builds it are not published. In the scene, the object **PA_Romanesco** carries
the Geometry Nodes tree `PA_Romanesco_GN`. It calls three node groups: `PA_BudSpiral` (the placement rule),
`PA_Head` (cover a core with buds) and `PA_Shell` (put one copy of the head at its level of the dive). Every node,
label and number you need is in the screenshots and the text. It was built in Blender 5.3.

---

## The one idea

> **Bud I of a head is the head again, smaller and turned.** Pick one bud of the spiral (here bud 100, "bud I").
> The map S that carries the whole head onto that bud is a similarity: scale by s = 0.213, turn by 79.3° about a
> fixed axis. Remove bud I from the head and call what is left a *shell*. Then shell m + 1 = S(shell m) sits exactly
> in the hole where bud I of shell m was, and the shells together are the infinite head.

Everything else is bookkeeping around that idea:

- **What is one shell?** A core cone with 127 buds on a golden-angle spiral (all buds but bud I). Each bud is itself
  a head of buds, 2 to 4 levels deep, and the smallest bud is a rounded cone (sections 1–3, `PA_BudSpiral`,
  `PA_Head`).
- **How much detail?** A bud gets more levels the bigger it is compared with its distance from the dive's centre
  (section 4). Small, far-off shells get the light 2-level version everywhere (section 5).
- **How does it move?** Shell m is drawn at S^(m − t) for m = −3 … 5. As t runs from 0 to 1, every shell slides into
  the place of the next bigger one. At t = 1 the picture is the t = 0 picture again (section 6, `PA_Shell`).

S has one point it does not move, the **fixed point c**. All shells spiral into it, and the camera looks straight at
it, down the turning axis, so the dive reads on screen as a zoom that spins about the frame's centre.

![One head seen from above. Small dark green buds crowd the apex in the middle; the spiral grows outward to large light green and yellow buds. One bud, upper right of centre, is red: bud I, where the next shell goes. A cross just above it marks the fixed point c](images/spiral-from-above.png)

The figure above was drawn outside Blender from the same formulas. Bud n sits at azimuth n × 137.5° and at distance
0.05 × 1.025ⁿ from the apex, so each bud is 2.5 % farther out than the one before. The colours are the detail bands
of section 4. The fixed point c is not on bud I but just above it, in the air.

![Shell positions on a log-polar plot. Each shell is one dot on a spiral; going inward, each step scales by 0.213 and turns 79.3°. Shells −3 to 2 are green, shells 3 to 5 grey](images/shells-log-spiral.png)

### How to read the screenshots

- Each coloured frame is one section, numbered like the headings below (`1 · Smallest bud`). Inside
  `PA_BudSpiral` the frames are lettered (`a · Where bud n sits`).
- Each section has its own picture. Wires that come in from another section enter through a **Group Input** socket
  named after what they carry (for example `core + apex buds`). Wires that leave go out through a **Group Output**.
- The important nodes carry labels, and the text quotes them in code style. A labelled Add node with one number in
  it, such as `Q = 1.025: growth per bud`, is a constant. Long labels are cut short on narrow nodes (`Q = 1.025: growth…`); the text
  quotes them in full.
- Lengths are in units of one core cone's height (the core is 1 tall). Angles inside Math nodes are in radians.
  Click any screenshot for full size.

---

## 0 · The map

![The main tree PA_Romanesco_GN: six frames. Top row: smallest bud, core and apex buds. Middle row: heads of heads (four PA_Head nodes in a line), how much detail each bud gets. Bottom row: full shell and light shell, the dive (nine PA_Shell nodes joined)](images/nodes-main.png)

![Flow diagram: the smallest bud feeds the core section and the heads of heads; the core feeds the heads of heads; heads of heads and the detail split feed the two shells; the two shells feed the dive](images/pipeline.png)

| # | Section | Nodes | Job |
|---|---|---|---|
| 1 | Smallest bud | 4 | the last level: a rounded cone the size of a whole head |
| 2 | Core and apex buds | 11 | the core cone of every head, plus 48 tiny buds at its tip |
| 3 | Heads of heads | 6 | heads 1, 2, 3 and 4 levels deep |
| 4 | How much detail each bud gets | 14 | the shell's 127 buds, split into three bands |
| 5 | Full shell and light shell | 10 | one shell at full detail, one at 2 levels everywhere |
| 6 | The dive | 13 | nine copies at S^(m − t), and the clock t |

The core (section 2) also goes straight into both shells, which the diagram leaves out to stay readable.

---

## Inside `PA_BudSpiral`: the placement rule

Everything in the vegetable is placed by this one group. It makes one point per bud and stores two attributes on
it: `rot`, the bud's orientation, and `hs`, its size. Every Instance on Points in the file reads those two.

![PA_BudSpiral: three frames. a, where bud n sits; b, which way it points and how big it is; c, leave a gap for the next shell](images/nodes-spiral.png)

| Input | Meaning |
|---|---|
| `First` | number of the first bud (0, or −48 for the apex buds) |
| `Count` | how many buds (128 for a head) |
| `Skip` | a bud to leave out (100, bud I, for the shells; −100000, meaning none, otherwise) |

### a · Where bud n sits

![Section a: Index plus First gives bud number n; distance from the apex = D0 × Q to the power n; azimuth = n × golden angle; cos and sin of the azimuth; point on the cone](images/nodes-spiral-1-where-bud-n-sits.png)

| Node | What it does |
|---|---|
| `bud number n` | Index + `First` |
| `distance from the apex` | `D0 = 0.05: bud 0's distance` × `Q = 1.025: growth per bud` ^ n, measured along the cone's surface |
| `azimuth: n × golden angle` | n × 2.400 rad (137.5°) |
| `point on the cone` | (cos φ · d · sin 32°, sin φ · d · sin 32°, 1 − d · cos 32°): the cone's half-angle at the tip is 32° and its tip is at height 1 |

Why a power of n and not a fixed step? Because then every bud is the same shape as its neighbours, only 2.5 %
bigger. A geometric spiral has no scale of its own, which is what lets one bud stand in for the whole head.

The spiral of a 128-bud head runs from d = 0.05 to d = 1.15, which is 98 % of the cone's slant (1.18), so the
outermost buds sit at the rim.

### Trick · the golden angle

137.5° is 360° divided by the golden ratio squared. It is the most irrational turn there is: no two buds ever line
up in a spoke, so the buds fill the cone evenly at every size. The eye picks out the spirals you see on a real
Romanesco (counts of 5, 8, 13, 21 …) without them being built in anywhere.

### b · Which way it points, how big it is

![Section b: two Multiplies by 0.551 build the bud axis with z = 0.694; Normalize; bud size = distance × 0.36; sink the base a little along the axis; Axes to Rotation with x toward the rim; store rot and hs](images/nodes-spiral-2-which-way-it-points-how-big-it-is.png)

| Node | What it does |
|---|---|
| `bud axis` | the cone's surface normal, mixed 35 % toward the head's own axis: (0.551 cos φ, 0.551 sin φ, 0.694), normalized. 0.551 = cos 32° × 0.65 and 0.694 = sin 32° × 0.65 + 0.35 |
| `bud size` | 0.36 × the distance from the apex: a bud is a fixed fraction of how far out it sits |
| `sink the base a little` | moves the point 0.3 × the bud size down the bud's axis, so its base is buried in the cone, not perched on it |
| `bud axis, x toward the rim` | Axes to Rotation: z along the bud axis, x toward the outside of the head |

Why tilt toward the head's axis? Buds that grow straight out of the surface splay open like a pine cone. Real
florets lean up, toward the head's tip; 35 % gives the tight, conical look.

### c · Leave a gap for the next shell

![Section c: Delete Geometry labelled 'bud I is the next shell', selection n equal to Skip](images/nodes-spiral-3-leave-a-gap-for-the-next-shell.png)

The shells call the group with `Skip` = 100. The point of bud 100 is deleted, and the next, smaller shell fills the
hole.

> **Try it:** in section 4, set `Skip` on `every bud but bud I` to 0. The gap moves to bud 0 at the tip, while the
> next shell is still placed on bud 100. You get a full-size bud and a whole shell overlapping at bud 100, and a
> missing bud at the apex.

---

## Inside `PA_Head`

![PA_Head: a PA_BudSpiral of buds 0 to N−1, an Instance on Points placing the Bud input on every point with rotation rot and scale hs, joined with the Core input](images/nodes-head.png)

`PA_Head` takes any geometry as `Bud` and puts a copy on every one of the 128 spiral points, rotated by `rot` and
scaled by `hs`, then joins the `Core`. Fed with the smallest bud, it makes a one-level head; fed with that head, a
two-level head; and so on.

---

## 1 · Smallest bud

![Section 1: Mesh Cone 'smallest bud' with 12 vertices and 3 side segments; Subdivision Surface level 1; Set Shade Smooth; Set Material](images/nodes-main-1-smallest-bud.png)

The recursion has to stop somewhere. At the last level a bud is drawn as one rounded cone: 12 sides, 3 side
segments, radius 0.737 and height 1.12, smoothed once by Subdivision Surface. That is 1.18 × the core's radius
(0.625) and 1.12 × its height, because a head is wider and taller than its bare core: its buds stick out. At the
smallest size the eye cannot tell the cone from a head, so it stands in for one.

## 2 · Core and apex buds

![Section 2: core cone with 24 vertices; Set Shade Smooth; Set Material. PA_BudSpiral 'buds −48 … −1' feeds 'the tiniest buds at the apex', which instances the smallest bud; Realize Instances; Store Named Attribute 'tip' = 1; Join 'core + apex buds'](images/nodes-main-2-core-and-apex-buds.png)

Every head has a core: a cone of height 1 and radius 0.625 (tan 32°), 24 sides, with its tip at height 1.

The spiral could stop at bud 0, but then the top of every head would show a bare, smooth tip. Instead the same rule
runs on inward: `buds −48 … −1` calls `PA_BudSpiral` with `First` = −48, which puts 48 more buds between d = 0.015
and d = 0.049. They are always tiny, so they get the smallest bud, never a head.

### Trick · darken the apex

The apex of every head faces the camera and sees the most sky, so it read as a pale dot at the centre of every
spiral. The apex buds are realized and tagged with a `tip` attribute of 1. The material reads it and multiplies the
colour by 0.5 there (see the appendix).

## 3 · Heads of heads

![Section 3: four PA_Head nodes in a row, level 1 to level 4, each fed with the previous one as Bud and 'core + apex buds' as Core; levels 1 and 2 are realized into one mesh](images/nodes-main-3-heads-of-heads.png)

| Node | Bud input | What comes out |
|---|---|---|
| `level 1` | the smallest bud | a head of 128 smallest buds, realized: `level 1: one mesh` |
| `level 2` | level 1 | a head of 128 level-1 heads, realized: `level 2: one mesh` |
| `level 3` | level 2 | 128 instances of the level-2 mesh on a core |
| `level 4` | level 3 | 128 level-3 heads: 16 384 level-2 meshes |

Why realize the first two levels and not the rest? Realizing turns level 2 into one ordinary mesh that every
instance shares, so Cycles stores it once. Going one level further would copy that mesh 128 times into memory.
Levels 3 and 4 stay instances, which cost a transform each.

## 4 · How much detail each bud gets

![Section 4: Position minus the fixed point (0.044, 0.356, 0.532), Length; attribute hs divided by it gives 'size ÷ distance to the centre'; 'every bud but bud I' (PA_BudSpiral with Skip 100); 'split at 0.2' and 'split at 0.5' Separate Geometry nodes; three reroutes, buds that get 2, 3 and 4 levels](images/nodes-main-4-how-much-detail-each-bud-gets.png)

A shell has 127 buds, and a 4-level head for each would be 2.1 million instances per shell. Most of them would be
far off to the side or hidden behind the next shell out. So each bud gets a detail level from one ratio:

`size ÷ distance to the centre` = bud size `hs` ÷ its distance from the fixed point c = (0.044, 0.356, 0.532).

| Band | Ratio | Buds | Each bud is |
|---|---|---|---|
| `buds that get 2 levels` | ≤ 0.2 | 65 | a level-2 mesh |
| `buds that get 3 levels` | 0.2 – 0.5 | 43 | a level-3 head |
| `buds that get 4 levels` | > 0.5 | 19 | a level-4 head |

Why this ratio? The camera looks at c, so the buds near c are in the middle of the frame and big there; buds far
from c are near the edge or behind the next shell out. Size over distance is also unchanged by S: scale a bud and its
distance to c by the same s and the ratio stays the same, so each shell's bands match those of the shell before it.
`split at 0.2` and `split at 0.5` are two Separate Geometry nodes: the first sends small buds out through
Inverted, and the second divides the rest.

> **Try it:** set the thresholds of `ratio > 0.2` and `ratio > 0.5` to 0.12 and 0.3. 46 buds instead of 19 now get
> 4 levels, and the count goes from 1.9 million to 4.6 million instances. When the bands were tuned, a denser
> setting like this made no visible difference: the extra levels land on buds a few pixels across.

## 5 · Full shell and light shell

![Section 5: four Instance on Points nodes: 2 levels, 3 levels, 4 levels from the three bands, and '2 levels on every bud' from all buds; Join 'full shell' and 'light shell'; two Transform Geometry nodes move each shell so the fixed point is at the origin](images/nodes-main-5-full-shell-and-light-shell.png)

The **full shell** is the core plus the three bands, each instanced with its head. The **light shell** puts the
level-2 mesh on all 127 buds. That is 127 instances instead of 319 359.

Both end in a Transform Geometry that moves the shell by −c, so the fixed point sits at the world origin. The
groups in section 6 then only need to rotate and scale about the origin, and c stays still on screen.

## 6 · The dive

![Section 6: Scene Time seconds × 0.143 ('seconds ÷ 7'), Fraction ('t: 0 → 1 every 7 s'); nine PA_Shell nodes, shell −3 to shell 5, each with its m; full shell into shells −3 to 2, light shell into 3 to 5; Join 'all shells'](images/nodes-main-6-the-dive.png)

`t: 0 → 1 every 7 s` is the fractional part of seconds ÷ 7. Each `PA_Shell` node gets a shell, its number m, and t.

![PA_Shell: m − t; times 1.385 into 'turn (m − t) × angle' about the axis (−0.299, 0.420, 0.857); 's = 0.213: shrink per level' to the power m − t; 'place the shell' Transform Geometry with that rotation and a uniform scale](images/nodes-shell.png)

Inside `PA_Shell`, u = m − t. The shell is turned by u × 1.385 rad (79.3°) about the axis (−0.299, 0.420, 0.857)
and scaled by 0.213^u. At t = 0 shell m sits at S^m; at t = 1 it sits at S^(m−1), where shell m − 1 was. Because
`Fraction` wraps t from 1 back to 0, every shell jumps back one place, and the picture is the same before and after.

| Shell | Scale at t = 0 | Input |
|---|---|---|
| −3 | 104 | full |
| −2 | 22.1 | full |
| −1 | 4.70 | full |
| 0 | 1 | full: its core is about one frame wide |
| 1 | 0.213 | full |
| 2 | 0.045 | full |
| 3 | 0.0096 | light: about 10 px |
| 4 | 0.0020 | light |
| 5 | 0.0004 | light: under a pixel |

Nine shells cover the view. Shell −3 is 104 times shell 0: its buds surround and tower over the camera, which sits
1.4 units from c, so anything bigger only adds what is already out of frame. Shell 5 is under a pixel.

### Trick · the numbers come from bud I

The constants in `PA_Shell` and in section 5 are not tuned by eye; they all come from bud I's pose. Bud 100 has
size s = 0.36 × 0.05 × 1.025¹⁰⁰ = 0.2126 and rotation R. S(x) = b + s R x maps the head onto bud I, with b bud I's
base. Its turn is R's angle about R's axis, 79.3° about (−0.299, 0.420, 0.857), and its fixed point solves
c = b + s R c, so c = (I − s R)⁻¹ b. If you change the rule (Q, K, the golden angle, bud I), these numbers have to be
worked out again, or the shells will no longer sit in their gaps.

> **Try it:** change `seconds ÷ 7` from 0.143 to 0.286. The dive runs twice as fast, a level every 3.5 s, and still
> loops, because `Fraction` keeps t in 0 … 1.

> **Try it:** plug `full shell, centred` into shell 3 instead of `light shell, centred`. That adds 319 232
> instances, and the detail switch at the restart moves one level deeper, where the shell is about 10 px instead of
> 48 px (see the render notes below). On an 8 GB GPU, check that it still renders.

---

## Appendix A · Material

![PA_Romanesco: Ambient Occlusion 'crevices' (only local, 4 samples) into a Color Ramp 'deep green → lime tips'; Attribute 'apex buds' (tip) as factor of a Multiply Mix 'apex a shade darker' with grey 0.5; Principled BSDF 'waxy floret'](images/nodes-mat.png)

| Node | Settings | Why |
|---|---|---|
| `crevices` | Ambient Occlusion, only local, distance 0.04, 4 samples | the gaps between buds are darker than their tips; AO measures that directly |
| `deep green → lime tips` | 0.15 → (0.05, 0.16, 0.01), 0.6 → (0.26, 0.48, 0.04), 0.95 → (0.34, 0.56, 0.06) | deep green in the gaps, lime on top; the top colour is only a shade lighter, or every apex shines white |
| `apex buds` · `apex a shade darker` | attribute `tip`, Multiply by 0.5 | see section 2 |
| `waxy floret` | roughness 0.42; subsurface 0.35, radius (0.9, 1.0, 0.25), scale 0.004; sheen 0.35, roughness 0.4 | a waxy vegetable: light glows a little through the bud edges, and the sheen gives the bloom |

The AO node's default of 16 rays cost about 60 % of the render time. 4 rays changed the image by less than 1 level
in 255 and made each frame 2.5 × faster.

## Appendix B · Light

![PA_Sky: Texture Coordinate 'ray direction', Dot Product 'cos(angle to the opening)', Map Range 'sky only through the opening' with smootherstep, Background 'sky'](images/nodes-world.png)

In an endless head, light can only come in along the axis of the dive: every bigger level turns 79° about it and
casts its shadow in a different direction. A shadow-ray scan from the fixed point found every direction within 36°
of the view axis clear at every turn. Outside that, some outer shell blocks the sun during part of every 7 s loop,
and the frame darkens and then pops back at the restart.

- **Sun:** 24° from the view axis, strength 4, warm white (1, 0.98, 0.95), angle 10° for soft shadow edges.
- **Sky:** almost black (0.02, 0.02, 0.025). It only shines from inside a 34° cone round the view axis (the
  `sky only through the opening` Map Range fades it from 34° to 22°): what the outer heads leave of the sky.

---

## How it was rendered

- Cycles, 64 samples, adaptive threshold 0.02, OpenImageDenoise. Bounces 4 total, 2 diffuse, 2 glossy,
  2 transmission. Random-walk subsurface: Christensen-Burley smeared buds this small and brightened the frame by 30 %.
- AgX, Medium High Contrast look, exposure −0.6. Depth of field: 50 mm lens, focus on c at 1.4, f/1.4.
- 1.9 million instances. 79 s a frame on a second PC with an RTX 4060 (OptiX); 168 frames, about 3.7 hours.
  The 7 s loop is played twice.
- **The restart.** The light/full switch belongs to each shell's number, not to its size. When t wraps, the shell
  at scale 0.045 changes from light (shell 3) to full (shell 2), a patch about 40 px wide at the centre. Making
  shells 3 and 4 full too (2.55 million instances) made the GPU fail with a CUDA error every time. So the frames
  around the restart (168 and 1–35) were rendered a second time with shell 2 light as well, which continues frame
  167 exactly, and cross-faded back to the full version over 1.5 s.

## Try it yourself

In your own build of the scene:

1. **Spokes instead of spirals.** In `PA_BudSpiral` › a, change the azimuth multiplier from 2.400 to 2.513 rad
   (144°, 2/5 of a turn). The buds line up in 5 straight rows with gaps between them. The shells won't fit any
   more (see "the numbers come from bud I"), so look at shell 0 alone.
2. **An open head.** In `PA_BudSpiral` › b, change the bud axis's z from `0.694` to `0.53` and both `0.551` to
   `0.848` (the plain surface normal, no lean). The buds stand straight out of the cone and the head opens up like
   a pine cone. Bud I turns too, so again look at shell 0 alone.
3. **Fewer levels.** Feed `light shell, centred` into all nine `PA_Shell` nodes. The instance count falls from
   1.9 million to about 1 100, and the big buds in the middle of the frame lose their finest florets. This shows
   what levels 3 and 4 buy.
4. **Light from the side.** Rotate `PA_Sun` until it is about 50° from the view axis. For part of every loop an
   outer shell turns into the sun's path and the frame darkens, then it jumps back to bright at the restart. That
   is why the sun stays within about 28° (appendix B).
5. **Find the pale dots.** In the material, set `apex a shade darker`'s B colour to white. A light dot appears at
   the centre of every spiral.
6. **Rebuild from scratch.** Make `PA_BudSpiral` first, check it with one Instance on Points of a small cone, then
   build `PA_Head`, the four levels, and finally one `PA_Shell`. Work out s, the axis, the angle and c from bud I
   (the formula is in section 6), and only then add the other shells.

*Made with Blender 5.3 Geometry Nodes for [Nodevember](https://nodevember.com) 2026, Day 30 · Fractal.*
