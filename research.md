# research

numbers marked "simulated" come from a quick computer test with perfect outlines. a real scan will be worse.

## ways to scan without a laser

| method | good | bad |
|---|---|---|
| **outlines (carving)** | simple math, runs on the pi, works on plain objects | can't see hollows |
| **photogrammetry** | detail and color | slow, needs a laptop, fails on plain or shiny objects |

doing outlines first, then photogrammetry with the same photos.

## why two camera heights

a camera looking down at a flat top can't tell a flat top from a low cone, because the outline is the same. simulated, with a flat cylinder 60mm tall:

| laps | 50mm wide | 100mm wide |
|---|---|---|
| 30° only | 12mm too tall | 21mm too tall |
| 15° only | 4mm too tall | 9mm too tall |
| level and 30° | 0mm | 2mm |

level alone isn't enough either, because it can't see dips in the top. the two together cover each other.

## why a marker ring

* the 28byj-48's gearbox isn't really 64 to 1. it's about 63.684, so a full turn is about 4076 half steps, not the 4096 most guides use. using 4096 overshoots by 1.8° every turn
* the ring fixes that and any slipping, since the code measures the angle from the photo
* it gives the real size too, because each square is exactly 16mm
* it works when i turn the plate by hand, so i can test without a motor

20 aruco markers (4x4_50, numbers 0 to 19), 16mm each, centered 71mm from the middle. simulated with the biggest object blocking the view, the camera could still read at least 5 of them in every shot, even at half resolution.

the code can't tell object from background where the ring is, so it should treat those pixels as "don't know" and never carve with them.

## camera

| | camera module 3 | camera module 2 |
|---|---|---|
| focus | motorized, set it in code | turn the lens by hand |
| closest focus | about 100mm | about 100mm |
| detail at 280mm | 0.08mm per pixel | 0.10mm per pixel |

* specs are from the [raspberry pi camera docs](https://www.raspberrypi.com/documentation/accessories/camera.html)
* half resolution is plenty for carving and much faster
* on the module 3, focus is set as 1 / distance in meters. 280mm is about 3.6
* take a new focus and brightness reading once, then lock both for the whole scan

## carving

* start with 1mm cubes: 120 x 120 x 120 is about 1.7 million, which numpy can handle
* for each photo, work out which pixel each cube lands on. if that pixel is background, delete the cube
* marching cubes turns what's left into a smooth surface to save as an stl
* go down to 0.5mm cubes once it works. that's 8 times more cubes

$$\text{cubes} = \left(\frac{120}{\text{size}}\right)^3$$

## software

| job | tool |
|---|---|
| camera | picamera2 |
| motor and button | gpiozero, which works on every pi including the 5 |
| markers and outlines | opencv |
| carving | numpy |
| smooth surface | scikit-image |
| screen | adafruit's rgb display library |

## photogrammetry on my laptop

* colmap's detailed step needs an nvidia graphics card, and my laptop doesn't have one. [colmap's faq](https://colmap.github.io/faq.html) says everything else works without it
* so: colmap to find the camera positions, then [openmvs](https://github.com/cdcseacave/openMVS) for the detail, which can run on a normal processor. it will be slow
* 8gb of memory is tight, so shrink the photos first
* hide the backdrop from colmap with masks, or it sees a background that never moves and thinks nothing is turning. keep the object and the plate
