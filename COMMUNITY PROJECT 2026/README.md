# COMMUNITY PROJECT 2026

## Solar-Powered Insect Trap for Arecanut and Coconut Farms

**Tanay V Shetty** · Mechanical Engineering · BME309P1  
Sahyadri College of Engineering & Management, Mangaluru · 20 December 2026

[Illustrated project report](Project-Report.pdf) · [Fusion archive](Final-Piece-of-Art.f3d) · [STEP assembly](Final-Piece-of-Art.step) · [Parts](Parts.md) · [Budget](Budget.md) · [Build and test](Build-and-test.md)

| Solar panel and collector | Cable routing and service box |
|:---:|:---:|
| [![Rear three-quarter view of the panel, rain canopy and transparent cup](03-Rear.png)](03-Rear.png) | [![Front three-quarter view showing both cable runs and the mast supports](01-Assembly.png)](01-Assembly.png) |

**Can a farmer check insect activity at a palm plot without running a mains cable to the trap?** This design puts a solar panel above a rain hood, a lamp between four clear vanes and a removable cup below a funnel. The cup lets the operator inspect a catch while the mast, light and wiring stay in place.

The intended setting is an arecanut or coconut farm in coastal Karnataka. Shade, rain and the time needed to empty a trap all affect whether it will be useful. The first prototype should measure those constraints alongside catches of target and non-target insects.

### Project status

| Item | Current result |
|---|---|
| Original Fusion document | **FINAL PIECE OF ART** |
| Assembly | 81 component instances · 132 solids · 80 as-built joints |
| Overall dimensions | 499 × 360 × 1,503 mm, including the weather cap |
| Fusion interference check | 0 overlapping pairs reported with coincident faces excluded |
| Estimated build cost | **₹5,379** for one unit with a 10% reserve. Scenario range ₹3,454–₹8,910. |
| Validation still needed | Physical fit, weather protection, runtime, selectivity and field performance |

### How it works

1. **Harvest and store energy.** The tilted panel feeds a charge controller and protected rechargeable cell. The orange cable shows the solar route down the mast.
2. **Run the lamp.** A proposed timer and LED driver supply the lamp under the canopy through the blue cable. The electrical parts in the model reserve space for hardware.
3. **Guide insects into the cup.** Insects approaching the light may strike one of four clear vanes and drop through the funnel’s 40 mm throat. The design includes a separate hook for an optional lure.
4. **Inspect the catch.** The transparent cup has ventilation holes and a screened drain provision. Remove the cup for counting and cleaning. Inspect the drain and refit the cup before the next run.

### Explore the assembly

Select a view to open the full-size PNG. All ten views use the exported Fusion geometry. Colours and transparency help distinguish the parts. The two images above show the complete trap head.

| Front | Panel from above |
|:---:|:---:|
| [![Front elevation with lamp and funnel aligned](02-Front.png)](02-Front.png) | [![Plan view showing panel and canopy footprints](04-Top.png)](04-Top.png) |
| **15° solar rack** | **Lamp hub and lure hook** |
| [![Panel carrier, tilt and braced mast connection](06-Panel.png)](06-Panel.png) | [![Four pinned channels and orange lure hook viewed from below](07-Lamp.png)](07-Lamp.png) |
| **Open controller** | **Collector underside** |
| [![Control box with cover and four screws hidden for clarity](08-Control-box.png)](08-Control-box.png) | [![Bottom view showing drop tube and drain position](09-Collector.png)](09-Collector.png) |
| **Full mast** | **Exploded collector** |
| <a href="05-Full-height.png"><img src="05-Full-height.png" height="400" alt="Complete 1503 mm assembly"></a> | <a href="10-Cup-exploded.png"><img src="10-Cup-exploded.png" height="400" alt="Funnel, spout, orange spacer, lid and cup separated along their common axis"></a> |

The small orange hook under the roof carries an optional lure. The larger orange ring under the funnel is the locking collar. The exploded image separates the parts for identification. The original assembly stays intact.

### Prototype budget

| Group | Base allowance |
|---|---:|
| Mast, structural supports and rack | ₹1,190 |
| Canopy, vanes, funnel and collector | ₹860 |
| Solar supply, storage, lamp and controls | ₹1,750 |
| Enclosure, cable routing and seals | ₹510 |
| Fabrication and consumables | ₹580 |
| 10% reserve | ₹489 |
| **One prototype** | **₹5,379** |

The [19-line cost breakdown](Budget.md) includes assumptions, price references and exclusions. **Check the panel and charger before purchase.** The example 6 V panels reach 11.2 V open circuit, above the example board’s 6 V input limit. These listings are independent price references.

### Working with the files

- Open the [F3D](Final-Piece-of-Art.f3d) in Autodesk Fusion to inspect the component tree, parameters and joints. Work from a copy for design changes.
- Use the [STEP](Final-Piece-of-Art.step) for other CAD tools. It preserves the assembled positions of all 132 solids. The native relationships remain in Fusion.
- Use the [component register](Parts.md) for sizes and quantities, or [Geometry.json](Geometry.json) for body extents in millimetres.
- Follow the [assembly guide, energy calculation and trial protocol](Build-and-test.md). The [report](Project-Report.pdf) includes a printable observation sheet.
- Verify the files against [SHA256SUMS.txt](SHA256SUMS.txt).

The [earlier models and alternatives](../College-Projects/Solar-Beetle-Trap) remain in their original folder. The final document was exported separately. Its STEP data matches Design A R5 after ignoring two export-time identifiers. This project records the selected design and its review.
