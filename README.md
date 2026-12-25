# Formula world

Real-time ray tracing of shapes given by formulas. No triangles, no meshes, no stored models.

![A mirrored lattice, drawn from one formula](lattice.png)

## How it works

**A shape is one formula** `f(x, y, z)`: positive outside, negative inside, zero on the surface. The lattice above is
`|sin x · cos y + sin y · cos z + sin z · cos x| − 0.35`, scaled and cut by a sphere.

**Every operation carries bounds.** `add`, `mul`, `length`, `sine` and the rest work on ranges, not numbers. For a piece of a ray they
return the range of `f` over that piece and the range of its slope along the ray.

**The search.** At the start of a piece `f` is known, and so is its steepest possible descent over the piece. The surface cannot be nearer
than `f / descent`, so the ray jumps exactly that far and asks again.

- The bounds show the piece is empty: jump over all of it and double the next one.
- Near the surface the jumps shrink and the ray converges to it, always from outside and only forwards. The first entry found is the nearest.
- Only a graze thinner than about 0.00001 of a unit can be missed. The shapes are 2–3 units across.

**One search for everything.** The floor and the sun are formulas too. The same function answers every question:

| Ray | Found | Result |
|---|---|---|
| from the eye | the nearest thing | what the pixel shows |
| from a mirror or lacquer | the nearest thing | reflection; a highlight is the sun, found |
| from paint towards the sun | the sun | lit |
| from paint towards the sun | anything else | shadow |

**Normals** come from the same formula, asked for its slope along three axes.

**Ray width.** A ray is a cone. A curved mirror widens it by as much as the surface bends under it, and the floor returns the mean colour of
exactly the area covered. Two rays per pixel, four where the first two found different things.

**Skipping.** Every shape sits in a ball, and balls are grouped. A ray that misses a ball asks nothing inside it.

**What is approximated:** light from the sky and from neighbouring shapes, and the colour deep inside mirrors, where too much falls into one ray
to make anything out.

## Files

- `world.tr`: the whole source, in Tres
- `world.exe`: Windows x64, computes on the GPU through Vulkan

Keys: `1`–`5` one shape, `6` five shapes, `7` a hundred, `M` mirror or paint, mouse turns, wheel zooms, space stops, `Esc` closes.

Tres is my own programming language. Its compiler is closed for now.
