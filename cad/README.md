# CAD Models of the Parts

**Key takeaway:** `vendor/` holds the official 3D models of the main rover parts, downloaded from the makers on 2026-12-01. Import them into Onshape and design the decks around them. Three parts have no official model (wheels, webcam, USB hub), so sketch those from their measurements.

## Import into Onshape
1. Open your `rover` document. Click **+** (bottom left) → **Import…** and pick a file. STEP (`.step`) and IGES (`.igs`) both work.
2. Each file becomes its own Part Studio tab. Leave these alone: they're reference parts, not things you edit.
3. In your **Assembly** tab, use **Insert** to bring parts in. Then mate them to your deck (fastened mates on the mounting holes).
4. Check scale after import. Measure one part (right-click → Measure) against its datasheet. If a part comes in 1000× too big or too small, re-import it and set the units to mm.

## What's here
| File | Part | From |
|---|---|---|
| `slamtec-rplidar-a1m8.igs` | RPLIDAR A1 (A1M8) lidar, core unit | [Slamtec Support](https://www.slamtec.com/en/Support) |
| `pololu-25d-gearmotor-47to1-encoder.step` | 25D 47:1 gearmotor with encoder (#4865). From Pololu's zip; the file name covers 34:1 and 47:1 because they're the same size | [Pololu #4865 resources](https://www.pololu.com/product/4865/resources) |
| `pololu-25d-bracket.step` | 25D motor bracket (#2676) | [Pololu #2676 resources](https://www.pololu.com/product/2676/resources) |
| `pololu-drv8874-carrier.step` | DRV8874 motor driver carrier (#4035) | [Pololu #4035 resources](https://www.pololu.com/product/4035/resources) |
| `pololu-wheel-dimensions.pdf` | Dimension drawings for the 80×10 mm wheel (#3690). **No 3D model exists**, so model it from this | [Pololu #3690 resources](https://www.pololu.com/product/3690/resources) |
| `arduino-uno-q-simplified.step` | Arduino UNO Q, simplified model. Arduino publishes it for the UNO Q family (ABX00162); the 4GB ABX00173 shares the same board | [Arduino UNO Q docs](https://docs.arduino.cc/hardware/uno-q/) |
| `arduino-modulino-distance.step` | Modulino Distance (ABX00102) | [Modulino Distance docs](https://docs.arduino.cc/hardware/modulino-distance/) |
| `adafruit-4754-bno085.step` | BNO085 IMU (#4754) | [Adafruit_CAD_Parts](https://github.com/adafruit/Adafruit_CAD_Parts) (MIT license) |
| `adafruit-875-8xAA-holder.step` | 8×AA battery holder (#875) | [Adafruit_CAD_Parts](https://github.com/adafruit/Adafruit_CAD_Parts) (MIT license) |

## Not here: model these yourself
These are simple shapes, and a box with the right size and holes is all you need:
- **Wheels (#3690):** a cylinder, 80 mm across and 10 mm wide, from `pololu-wheel-dimensions.pdf`.
- **Logitech C270 webcam:** no official model. Community STEP files exist on [Printables](https://www.printables.com/model/174677-logitech-c270-webcam-cover-replacement-remix) (check the license). Measuring yours with calipers is more reliable.
- **Arduino USB-C hub and power bank:** measure them once they arrive, and model each as a box.
- **Screws, standoffs, inserts:** in Onshape, use **Insert → Standard content** to drop in M3 and M2.5 screws.

## Notes
- The vendor files are the makers' own downloads, kept here for personal design use. Before you share this repo publicly, check each vendor's terms; Adafruit's are MIT-licensed.
- Re-download if a vendor updates a model. Pololu's motor zip is dated 2019-02-08.
