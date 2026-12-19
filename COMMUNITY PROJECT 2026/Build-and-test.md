# Build and test guide

[Project](README.md) · [Dimensions and part IDs](Parts.md) · [Budget](Budget.md) · [Printable report](Project-Report.pdf)

## Design decisions

The upper rail supports the canopy and solar rack. Two gussets brace the rail at the mast. The short lower rail carries a stepped ring directly beneath the funnel flange. A four-arm hub connects the lamp cartridge and the four pinned vane channels under the roof. These connections can be inspected in the [underside view](07-Lamp.png).

A fixed lid separates the cup from the rest of the assembly. The drain screen in CAD marks the opening that needs mesh. Its appearance does not show the final mesh size. The larger orange collar is a spacer and washer on the spout. Only the small orange hook beside a vane is intended for a lure.

## Fit checks before fabrication

| Interface | Nominal calculation | Check on the prototype |
|---|---|---|
| Mast and clamp | 32.4 − 32 = 0.4 mm diametral clearance | Measure the coated tube and verify that both clamps hold without slipping. |
| Funnel and seat | (281.2 − 280) ÷ 2 = 0.6 mm radial allowance | Check the formed rim for ovality. Confirm that it bears on the step at every quadrant. |
| Vane and channel | 2.4 − 2 = 0.4 mm total slot clearance | Test one drilled blank, then verify both pins fit without cracking it. |
| Pin and vane | 4.4 − 4 = 0.4 mm diametral clearance | Check retention and free clearance throughout the channel. |
| Cup and fixed lid | 149 + 17 − 155 = 11 mm nominal axial overlap | Prototype a positive, repeatable closure. Check removal without twisting the drop tube. |

These nominal differences are design checks. Fabrication tolerances and outdoor expansion still need to be assigned. Fusion reported no interference pairs when coincident faces were excluded. That check cannot establish retention, strength, water resistance or assembly access.

## Suggested assembly sequence

1. **Make a trial joint.** Fit one clamp to an offcut of the actual Ø32 tube. Trial-fit one vane and pin pair and the collector closure before making repeated pieces.
2. **Set the structure.** Fixture the mast on a bench. Fit the two clamps, rails and gussets. Centre the lower cradle below the crown plate. Decide how the mast will be anchored after reviewing the site, soil and wind exposure.
3. **Fit the capture path.** Seat the rim, check the open throat, then fit the drop tube, collar stack and lid. Fit real mesh and confirm the cup can be removed independently. Use the [exploded view](10-Cup-exploded.png) to identify parts. The offsets are illustrative.
4. **Fit the roof and lamp.** Align the crown, hub, diffuser and channels. Pin the four clear vanes and check the hook clears the vane. Verify the funnel remains accessible.
5. **Check panel fit.** Compare the selected module’s dimensions, fixing method and junction box with the 15° rack. Adapt the bracket to the module manufacturer’s mounting points.
6. **Review the electrical assembly.** Have a qualified supervisor check component ratings, protection, wiring and thermal limits before energising anything. Check the enclosure fit with connectors and cable bends in place. Keep the service loop below the gland and check that clips support the jackets.
7. **Review the site.** Verify stability, service height, weather sealing and available sunlight before a supervised field trial. The 1,503 mm dimension describes the whole assembly. Exposed height depends on the eventual anchorage.

## Inside the controller

[Open-box view](08-Control-box.png) · [Routed cables](01-Assembly.png)

| Feature | Purpose | Decision still open |
|---|---|---|
| Orange jacket from the panel | Carries the solar input pair to the box | Actual panel voltage and controller limits |
| Left-hand cylindrical body | Reserves space for one protected cell | Pack dimensions, connector, capacity and mounting |
| Upper board and fuse envelope | Charging and protection provision | Charge profile, current, fuse rating and thermal protection |
| Lower board | Placeholder for timer and LED driver | Lamp spectrum, drive current, heat dissipation and schedule |
| Blue jacket to the roof | Carries the lamp output pair | Cable type, connector seal and strain relief |

The jacket colours identify two routes. They do not specify polarity. This is a packaging model. Use the chosen components’ data sheets for an electrical schematic. The [cost references](Budget.md#reference-prices) include incompatible panel and charger examples to illustrate why the nominal voltage alone is insufficient.

## Energy estimate for a first trial

The panel and cell have geometric envelopes in CAD. Their electrical ratings below are assumptions for checking a possible four-hour run. Replace all inputs with measurements before quoting runtime.

| Quantity | Calculation | Result |
|---|---|---:|
| Nominal battery energy | 3.7 V × 2.6 Ah | 9.62 Wh |
| Assumed usable share | 9.62 Wh × 80% | 7.70 Wh |
| Lamp demand at battery | 1 W × 4 h ÷ 0.80 driver efficiency | 5.00 Wh |
| Control electronics | Assumed 0.020 W × 24 h | 0.48 Wh |
| Total daily demand | 5.00 + 0.48 | 5.48 Wh |
| Available energy after one cycle from full | 7.696 − 5.48 | 2.22 Wh |
| Illustrative daily solar yield | 5 W × 3 equivalent full-sun hours × 0.60 net factor | 9.00 Wh |
| Break-even solar exposure | 5.48 ÷ (5 × 0.60) | 1.83 full-sun hours |

Three equivalent full-sun hours are a scenario, not a local weather measurement. Actual energy stored is limited by charging current, shade, cell state and temperature. One equivalent full-sun hour would supply only 3 Wh in this scenario, leaving a 2.48 Wh daily shortfall. Twice the lighting duration would need 10.48 Wh including controls, beyond the assumed usable cell energy. Start with a timed run and log charge recovery under the canopy.

## Validation plan

These checks are proposed. No experimental results have been entered.

| Stage | What to measure | Proposed decision |
|---|---|---|
| Fit and service | Time five cup removal cycles. Inspect for slipping, cracks and loose fasteners. | Resolve any looseness or damage before outdoor use. |
| Drainage | With electrical parts removed, test clean water flow through the funnel and screen. Inspect the box and cable entries separately. | Investigate pooling, leakage or a blocked screen. This check gives no IP rating. |
| Retention | Pass inert test pieces of relevant sizes down the vanes. Check the throat, vent holes, lid and drain. | Revise the mesh or geometry where pieces jam or escape. |
| Electrical bench trial | On a reviewed assembly, log voltage, input energy, lamp time, temperature and recharge on successive days. | Confirm the proposed four-hour run and recovery within manufacturer limits before deployment. |
| Field comparison | Record catches, operating hours, weather, shade, servicing time and faults in paired sessions. | Review target catch per operating hour together with non-target catch and downtime. |

### Proposed field method

Agree on the target species and handling procedure with an agricultural adviser and the farm owner. Begin with two matched locations and identical traps, one lamp on and one lamp off. Keep both lure hooks empty, run them over the same time window and swap lamp assignments between locations on successive nights. Record which physical unit was at each position. The budget covers one unit. A paired trial requires a second unit. If only one is available, alternate the lamp condition on comparable nights and report the weather confound.

Separate confirmed targets, non-targets and unknowns. Count each category per valid trap-hour and keep failed runs visible. An unobserved or failed session is missing data. Enter zero only for an observed count of zero. Stop and review the approach if non-target catches cause concern. Do not infer crop protection or yield gains from catch counts alone.

[ICAR–CCARI extension folder 91](https://ccari.res.in/Extension%20Folder%20No.91.pdf) describes pheromone trapping for red palm weevil and rhinoceros beetle in coconut. Its methods provide context for the optional hook. The LED, funnel geometry and use in arecanut require separate evaluation.

## Maintenance during trials

- **Before each run** inspect the mesh, vents, lid, clips, gland, panel and mast. Check for cable damage and moisture.
- **After each run** record the catch, follow the approved handling procedure, clean the removable parts and refit the cup.
- **After rain or high wind** suspend operation if moisture, movement or damage is visible. Have the unit inspected before reuse.
- **At review** compare service time, availability, energy collected and catch selectivity. Revise the largest measured problem first.
