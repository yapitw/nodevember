# Nodevember 2026 · Day 06 · Vault

Date: 2026-11-06

## Idea
- Reading of the prompt (literal / lateral / personal): literal, the high vault of Rouen Cathedral's nave, detailed after a photo looking straight up (rose window end at the top) plus Wikimedia Commons photos of the same nave from other angles.
- One-sentence concept: lying on the floor of an endless Rouen nave, head towards the west end, looking up: four storeys of stone climb into a quadripartite vault that runs on to the rose window.
- Constraint I'm stating in the caption: 100 % Geometry Nodes, no keyframes, no simulation, no image textures; one wall bay built once and instanced on both sides of every bay.
- Technique to learn or show off: four-storey elevation as one Mesh Boolean (slab minus stepped orders of equilateral lancets), roll mouldings as curves along each arris; moulded rib sections as multi-spline profiles for Curve to Mesh; one cell parametrisation for ashlar courses in herringbone.
- Output: 1:1 2160² colour still; loop at 1080², one bay per 10 s at 30 fps, in Cycles and in EEVEE.

## Build log
- Reference facts: four storeys (arcade on compound piers, a false tribune opening into the tall aisle without a floor, a triforium of small lancets, a deep clerestory with an inner passage and rail); vaulting shafts in bundles from floor to springing, ringed at every storey; quadripartite vault with no ridge rib, rosette bosses, heavy transverse arches.
- The reference photo has the vanishing point at the top: the camera is pitched about 60° and rolled 180° (head towards the far end). 14 mm let the near pier capitals fill the corners; 26 mm frames walls and vault like the reference.
- Mesh Boolean (Exact) with overlapping cutters joined into one mesh left half-cylinders standing in the nave; link each cutter into the multi-input and turn on Self Intersection.
- Clerestory glass set at the outer face of a 1.6 m wall is invisible from the floor (the reveal hides it at 75° elevation); the glass moved inwards, and the roof was narrowed to the walls' outer faces because it was shading the windows.
- The vault first read as brick: larger stones (0.78 m), 8 mm joints, a light mortar bed, less tone variance, large water-stain noise; walls cooler grey.
- Capitals are smooth bells whose rims curl out into n leaves (cos(nθ)³ plus a little noise). Every course is split at its cell ridge, because a course that ran across the ridge had a kink and the stone on it stood proud. Every course has at least 2 stones, because one-point courses next to the bosses had no tangent and their stones lay at random angles.
- Palette: walls 0.50 grey, vault cells (0.88, 0.72, 0.46), ribs a paler ochre; fill and sun near-white so the walls stay grey; AgX High Contrast.
- Mouldings, in several passes against the reference ("pipes, not carving"): arch rolls sit only on the arch, sunk into the arris, and spring from a capital on an engaged colonnette; the arcade has no loose jamb colonnettes; vaulting shafts are sunk into a stepped pilaster; string courses are stepped corbels, not a fillet plus a free roll; trim grime (AO) up to 0.7 so the hollows go dark.
- The wall between the arcade and the tribune is flat: the lancet cutter's circle intersection is clipped at its springing before joining the jamb box, so it no longer carves an inverted arch into the spandrel, and the tribune sill sits at 12.2 m. Checked by 18 horizontal ray casts across the band.
- The vaulting pilaster is one closed cross-section (broad partial central roll, smaller side rolls, beads, concave hollows and fine fillets) extruded as solid stone, with one shared capital instead of pipe collars. Rib sections are one closed, stepped polygon with a rounded soffit, hollowed shoulders and small beads, and the half-arch frames face the nave on both sides.
- Fine 5–6 mm joints at about 0.62 m intervals and subtle per-block tones break up the extruded look: shaft coursing follows height, arch and rib joints follow curve length, all in the shader.
- Lower compound pier: one eight-lobed drum, a continuous bell and a chamfered octagonal abacus replace sixteen round shafts with separate capitals. Manifold booleans join the capital and the main service, because the Exact solver produced overlapping faces at the junction. The result is one closed surface with no non-manifold edges.
- Composition and light: an on-axis symmetric camera (pitched 42°, 22 mm) was tried and not kept, because the shading of a one-sided light is not mirrored. The original three-quarter view stayed. The chosen light is a sun from the far side through the clerestory (30° elevation, warm), a lowered floor fill, and clerestory fills dropped to 35 so the vault stays darker under side sun.
- The final colour loop (Cycles, 256 samples) was split between a Mac (Metal) and an RTX 4060 (OptiX) through Flamenco: 133 and 167 frames. Metal against OptiX on frame 1 differs by 0.26 mean RGB. All 300 frame steps lie between 3.66 and 4.11 mean RGB (median 3.79) and the loop seam 300 → 1 is 3.66, so the seam is no different from any other step.
- The EEVEE version needs baked light probes, matched light and an "endless nave" bake, with a crossfade over the last second to close the loop; see the tutorial.

## Files
- [x] masonry_direction_v1.png (2160² raking still)
- [x] masonry_direction_detail_v1.png (native-resolution upper-vault detail)
- [x] masonry_detail_square.png (square crop of the upper-vault detail)
- [x] clay/loop_masonry_v4.mp4 (10 s white-model loop)
- [x] color/loop.mp4 (coloured 10 s loop, Cycles)
- [x] eevee/loop.mp4 (the same walk in EEVEE, looking 10° higher)
- [x] render.png (poster: frame 1, final light, 1080²)
- [x] tutorial/README.md (node-by-node walkthrough, concept figures, storyboard and node pictures in tutorial/images)

## Caption
Nodevember 2026 · Day 06: Vault

You lie on the floor of the nave of Rouen Cathedral and look up and along it. The camera drifts one bay in 10 seconds and the loop never shows a seam.

Rules: 100% Geometry Nodes, no keyframes, no simulation, no image textures

Made with Blender Geometry Nodes.

#nodevember #nodevember2026 #GeometryNodes #b3d

## Alt text
- A view from the floor of a Gothic nave, looking up and along it: four storeys of pale grey stone with pointed windows climb into a ribbed vault whose cells are laid with ochre stones, with a carved boss in every bay. Sun falls in patches through the clerestory, and a rose window glows far down the nave.

## Posting
- [ ] Mastodon (mention @Nodevember@graphics.social)
- [ ] Bluesky (@nodevember.bsky.social)
- [ ] X (@Nodevember)
- [ ] Instagram (@nodevemberio)
- [ ] Blender Artists (tag: nodevember)
- [ ] Posted
