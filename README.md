# pirouette: my raspberry pi 3d scanner

put something on the plate, press a button, and it spins while a camera takes photos of every side. then it turns the photos into a 3d model and shows it on a little screen.

no laser, just a camera and math.

![side view](images/side.svg)

a pirouette is a spin in place, and it has pi in it.

## how it works

![how it works](images/how_it_works.svg)

1. the plate turns 10° and the camera takes a photo, 36 times
2. i move the camera up and it does 36 more
3. the code finds the object's outline in every photo
4. it starts with a solid block of tiny cubes and deletes every cube that falls outside an outline
5. what's left is the object

![carving](images/carving.svg)

**what it can't do:** outlines never show hollows, so a mug comes out filled in. shiny, clear and very thin things will scan badly too. version 2 helps with hollows by using the photos themselves, not only the outlines.

## the design

![top view](images/top.svg)

| thing | number |
|---|---|
| biggest object | 100mm wide, 100mm tall |
| plate | 170mm across |
| camera distance | 280mm from the middle of the object |
| camera heights | level with the middle of the object, and 30° up |
| photos | 36 per lap, 2 laps |

two choices that matter most:

* **two camera heights.** with only the 30° view, flat tops grow a fake peak, up to about 20mm on a big object. a level lap cuts it off
* **a marker ring on the plate.** the code reads the squares in each photo to see exactly where the plate is, so a motor that's slightly off doesn't ruin the scan

the math behind these is in [research.md](research.md). parts, sizes and wiring are in [parts.md](parts.md).

## the plan

each step ends with something i can see working, so i never have to debug everything at once.

### 1. check the parts
- [ ] write down which pi, camera and motor i have in [parts.md](parts.md)
- [ ] take one photo with the pi camera
- [ ] make the motor turn one full circle
- [ ] show one picture on the screen

**done when:** all three work separately.

### 2. cardboard scanner
- [ ] print [marker_ring.svg](marker_ring.svg) at 100% and glue it to a cardboard disc
- [ ] tape the camera in place, 280mm away
- [ ] turn the disc by hand and take 36 photos at each height
- [ ] write the code: find the markers, cut out the object, carve, save an stl

**done when:** a box i measured comes out within 3mm. no cad before this, because it tells me if the sizes are right.

### 3. cad and printing
- [ ] small test piece for the motor shaft, until it fits
- [ ] plate and base
- [ ] camera arm and backdrop
- [ ] holder for the screen and button

**done when:** the plate spins without wobbling and the camera arm doesn't move when i tap the table.

### 4. scan by itself
- [ ] turn, wait for the wobble to stop, take a photo, repeat
- [ ] lock the focus, brightness and white balance so all the photos match
- [ ] scan the same box again

**done when:** one command gives me an stl, and the box is within 2mm.

### 5. screen and button
- [ ] button starts a scan
- [ ] screen shows progress and tells me when to move the camera up
- [ ] screen shows the finished model turning

**done when:** i can scan something without touching a keyboard.

### 6. version 2: detail and color
- [ ] send the same photos to my laptop and run colmap and openmvs
- [ ] compare that model with the carved one

**done when:** i have a colored model of something with detail in it.

## status

planning. nothing is built or tested yet. **next up: step 1.**
