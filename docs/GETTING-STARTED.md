# Getting Started: Tutorials + 2-Week Milestones

**Key takeaway:** spend the first two weeks learning Onshape, then design the first real rover parts. Along the way, learn to use a multimeter and get the UNO Q running a first program. At ~1 hour a day you finish with a printed test coupon and a v1 bottom deck. That's weeks 1–2 of the 16-week plan in [BUILD-GUIDE.md](BUILD-GUIDE.md).

## Tutorials and videos

### Onshape (CAD)
| Resource | What you get | Source |
|---|---|---|
| [Onshape Education sign-up](https://www.onshape.com/en/education/sign-up) | Free Student plan for enrolled students. Eligibility depends on educational use, not a .edu email. No credit card needed. | [G1], [G2] |
| [Welcome to Onshape (video)](https://onshape.com/videos/welcome-to-onshape) | A short intro to the interface and how to get started | [G3] |
| [Onshape Learning Center](https://www.onshape.com/en/education/courses-curriculum) | Free self-paced courses: short videos followed by practice exercises. Start with the **CAD Basics** / **Onshape Fundamentals** path. | [G4] |
| [Intro to Onshape Assemblies (course)](https://www.onshape.com/en/blog/learning-center-course-introduction-onshape-assemblies) | Mates and assemblies, needed for milestone 6 | [G4] |
| [Student Resources page](https://www.onshape.com/en/education/student-resources) | Links to the official **Tech Tips** YouTube playlist (short how-tos on single features) | [G5] |
| [GrabCAD: Make your first extrude](https://cad.grabcad.com/tutorials/onshape-tutorial-for-beginners-make-your-first-extrude-step-by-step) | Third-party step-by-step for a first sketch → extrude | [G6] |
| [JPL Open Source Rover CAD](https://github.com/nasa-jpl/open-source-rover) | A real rover modeled in Onshape. Open it and click around to see how a pro assembly is organized | [F33] |

Tip from the Onshape forum: skip old third-party videos. The interface changes a lot, so use the official courses first [G7].

### 3D printing
| Resource | What you get | Source |
|---|---|---|
| [First print with PrusaSlicer](https://help.prusa3d.com/en/article/first-print-with-prusaslicer_1753) | Import, orient, slice, print. The ideas apply to most slicers | [G8] |
| [DigiKey: How to use heat-set inserts](https://www.digikey.com/en/maker/tutorials/2025/intro-to-freecad-part-4-how-to-use-heat-set-inserts) | Hole size for M3 inserts (3.9 mm wide, 5.2 mm deep in their example) and how to press them in with a soldering iron | [G9] |
| [Adafruit: Heat-set rig](https://learn.adafruit.com/heat-set-rig?view=all) | A simple jig that keeps inserts straight | [G10] |

### Electronics + the UNO Q
| Resource | What you get | Source |
|---|---|---|
| [SparkFun: How to Use a Multimeter](https://learn.sparkfun.com/tutorials/how-to-use-a-multimeter/all) | Voltage, current, resistance, continuity. You'll use this on every wiring step | [G11] |
| [Arduino App Lab docs](https://docs.arduino.cc/software/app-lab/) | Official setup guide: install App Lab, connect the UNO Q, run an example App | [G12] |
| [Random Nerd Tutorials: UNO Q Getting Started](https://randomnerdtutorials.com/arduino-uno-q-getting-started/) | Third-party walkthrough with pinout and examples | [G13] |

For ROS 2, SLAM, and lidar resources, see [RESOURCES.md](RESOURCES.md). You don't need them yet.

## 2-week milestones
About 1 hour a day (author estimate). Each milestone has a "done when" check. If you fall behind, cut milestone 7's polish, not the test coupon.

| # | Days | Milestone | Done when |
|---|---|---|---|
| 1 | 1 | **Order parts first:** the phase 1 lidar parts and the motors + brackets in [budget.csv](../budget.csv) (Pololu items may be backordered). Then sign up for the Onshape Student plan, watch the Welcome video, and make a document called `rover`. | Orders placed, and `rover` opens in the browser |
| 2 | 2–4 | Do the Learning Center basics: sketch, dimension, constrain, extrude, fillet, hole. Model a 50 × 50 × 3 mm plate with four M3 holes, fully constrained. | Every sketch line turns black (fully constrained), and changing one dimension updates the plate |
| 3 | 3–4 | Do the SparkFun multimeter tutorial. Measure an AA battery, a power bank's USB output (with a USB breakout if you have one), and continuity on a wire. | Three readings written in a notebook |
| 4 | 5–6 | Install App Lab, connect the UNO Q, run an example App (Blink). | The LED blinks from code you uploaded |
| 5 | 6–8 | Import the motor and bracket models from [cad/](../cad/README.md) [F22], [F23] and mate the motor into the bracket. Sketch a plate whose holes line up with the bracket, using **variables** for hole size and clearance. | Motor sits in the bracket in an assembly, and the bracket bolts line up with your plate's holes |
| 6 | 8–10 | **Test coupon:** a small plate with M3 holes at +0.2 / +0.3 / +0.4 mm clearance, one heat-set insert hole, and one bracket slot. Print it. Install an insert. | You know which clearance fits, and an M3 screw holds in the insert |
| 7 | 10–13 | Do the assemblies course. Build **bottom deck v1** (~200 × 190 mm, or split for your printer bed; see [schematic.html](schematic.html)) with 4 motor brackets, the battery pocket, and 2 driver mounts. Put motors and wheels in as mated parts. | Nothing collides in the assembly, and the wheelbase is no longer than the track width |
| 8 | 14 | Export STLs, slice, and check print time and filament. Photograph everything and write 5 lines on what you'd change in v2. | v1 files saved, a photo log, and a v2 list. Ready for week 3 in [BUILD-GUIDE.md](BUILD-GUIDE.md) |

No motors yet? Do milestones 5–7 from the drawings and print once the parts arrive. Print milestone 6 regardless: it's the cheapest way to learn your printer's tolerances.

## Sources
All accessed 2026-12-01. [F22], [F23], and [F33] are listed in the [README](../README.md#sources).
- [G1] Sign Up For Onshape Education, PTC — https://www.onshape.com/en/education/sign-up. Instant access, no credit card.
- [G2] Education Plans & Pricing, PTC — https://www.onshape.com/en/education/plans. Student plan free; eligibility by educational use, not email domain; non-commercial only.
- [G3] Welcome to Onshape (video), PTC — https://onshape.com/videos/welcome-to-onshape.
- [G4] Learn CAD: Onshape Learning Center, PTC blog — https://www.onshape.com/en/blog/learn-cad-onshape-learning-center. Free self-paced courses with videos and exercises; CAD Basics pathway; free self-guided Bootcamp.
- [G5] Student Resources, PTC — https://www.onshape.com/en/education/student-resources. Links the Onshape Tech Tips YouTube playlist.
- [G6] Onshape Tutorial for Beginners: Make Your First Extrude, GrabCAD — https://cad.grabcad.com/tutorials/onshape-tutorial-for-beginners-make-your-first-extrude-step-by-step.
- [G7] "What is the simplest first tutorial", Onshape forum — https://forum.onshape.com/discussion/8130/what-is-the-simpliest-first-tutorial. Community advice; not official.
- [G8] First print with PrusaSlicer, Prusa Knowledge Base — https://help.prusa3d.com/en/article/first-print-with-prusaslicer_1753.
- [G9] Intro to FreeCAD Part 4: How to Use Heat-Set Inserts, DigiKey Maker.io — https://www.digikey.com/en/maker/tutorials/2025/intro-to-freecad-part-4-how-to-use-heat-set-inserts. M3 example hole 3.9 mm × 5.2 mm; iron ~260 °C.
- [G10] Heat-Set Rig, Adafruit Learn — https://learn.adafruit.com/heat-set-rig.
- [G11] How to Use a Multimeter, SparkFun Learn — https://learn.sparkfun.com/tutorials/how-to-use-a-multimeter/all. Marked retired by SparkFun but still online.
- [G12] App Lab, Arduino Docs — https://docs.arduino.cc/software/app-lab/.
- [G13] Arduino UNO Q: Getting Started, Random Nerd Tutorials — https://randomnerdtutorials.com/arduino-uno-q-getting-started/.
