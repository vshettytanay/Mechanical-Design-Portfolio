# Prototype budget

[Project overview](README.md) · [Parts and dimensions](Parts.md) · [Build notes](Build-and-test.md)

Allow **₹5,379 for one prototype** in a student workshop, including a 10% reserve. The low and high scenarios are ₹3,454 and ₹8,910. These are planning estimates in Indian rupees as of 20 December 2026. Local fabrication, panel selection and workshop access account for much of the spread.

The low case assumes shared tools and stock offcuts. The base case allows for a small workshop job. The high case allows for bought-in fabrication and costlier components. Figures are totals for the stated quantities. Two or more CAD bodies can belong to one purchase.

## Cost by group

| Group | Low | Base | High |
|---|---:|---:|---:|
| Frame | ₹770 | ₹1,190 | ₹1,910 |
| Capture | ₹520 | ₹860 | ₹1,480 |
| Power | ₹1,260 | ₹1,750 | ₹2,730 |
| Housing | ₹320 | ₹510 | ₹860 |
| Workshop | ₹270 | ₹580 | ₹1,120 |
| Subtotal | ₹3,140 | ₹4,890 | ₹8,100 |
| 10% reserve | ₹314 | ₹489 | ₹810 |
| **Total** | **₹3,454** | **₹5,379** | **₹8,910** |

## Bill of materials and labour

| ID | Item | Qty | CAD IDs | Low | Base | High |
|---|---|---:|---|---:|---:|---:|
| B01 | Galvanised mast and weather cap | 1 set | 1 | ₹240 | ₹350 | ₹500 |
| B02 | Upper and lower clamp sets | 2 sets | 2-4,6-8 | ₹140 | ₹220 | ₹360 |
| B03 | Rails, gussets and crown flange | 1 lot | 5,9-10,48-50 | ₹160 | ₹240 | ₹400 |
| B04 | Stepped funnel support | 1 | 11 | ₹100 | ₹170 | ₹290 |
| B05 | Solar rack and tilt supports | 1 set | 28-30,65-69 | ₹130 | ₹210 | ₹360 |
| B06 | Canopy and lamp support | 1 set | 17,51-56 | ₹150 | ₹240 | ₹400 |
| B07 | Clear polycarbonate vanes | 4 | 19,21,23,25 | ₹80 | ₹120 | ₹200 |
| B08 | Vane channels, pins and lure clip | 1 lot | 20,22,24,26-27,57-64 | ₹80 | ₹140 | ₹260 |
| B09 | Funnel, spout and collar | 1 set | 12-14 | ₹130 | ₹220 | ₹380 |
| B10 | Cup, lid and drain mesh | 1 set | 15-16 | ₹80 | ₹140 | ₹240 |
| B11 | PV module and junction outlet | 1 set | 31,72-73 | ₹500 | ₹700 | ₹1,100 |
| B12 | Protected battery and contacts | 1 set | 41,78 | ₹350 | ₹400 | ₹550 |
| B13 | Solar charge controller | 1 | 42 | ₹200 | ₹300 | ₹500 |
| B14 | LED cartridge, driver and timer | 1 set | 18,42 | ₹160 | ₹260 | ₹430 |
| B15 | Fuse, holder and battery leads | 1 set | 42,81 | ₹50 | ₹90 | ₹150 |
| B16 | Control enclosure and mount | 1 set | 32-40 | ₹160 | ₹260 | ₹440 |
| B17 | Cables, guides and seals | 1 lot | 43-47,70-71,74-77,79-80 | ₹160 | ₹250 | ₹420 |
| B18 | Cutting, forming and assembly | 1 job | — | ₹200 | ₹450 | ₹900 |
| B19 | Consumables and finish | 1 lot | — | ₹70 | ₹130 | ₹220 |

## What each line includes

- **B01** · Ø32 × 2 tube, 1,500 long. Match both clamp bores.
- **B02** · Include both M6 locking screws. Heads are modelled separately.
- **B03** · Two box sections, three webs and a roof plate.
- **B04** · Machine or print the 288 mm ring with its support tab.
- **B05** · Two cheeks, saddle, frame and four fasteners.
- **B06** · Formed roof, hub, flange and four through-fixings.
- **B07** · Four drilled blanks. Base allowance ₹30 each.
- **B08** · Four hangers, eight pins and one empty hook.
- **B09** · Allow for a formed cone, rim, tube, spacer and washer.
- **B10** · Clear cup, vent holes, fitted lid and mesh insert.
- **B11** · 5 W price class [A]. Confirm frame and cable exit.
- **B12** · Single-cell pack [B]. Check fitted length and lead exit.
- **B13** · Price class [C]. Match actual panel limits and pack.
- **B14** · Includes diffuser and driver. Select the spectrum by trial.
- **B15** · Protection and connections require electrical review.
- **B16** · Housing, cover, screws, both saddles, tray and seal allowance.
- **B17** · Two jacketed runs, internal leads, plugs, clips, gland and grommet.
- **B18** · Student workshop to outsourced fabrication. Labour only.
- **B19** · Edge treatment, corrosion protection and fastening supplies.

Materials and bought-in items are grouped separately from labour. B13–B15 divide the electronics placeholder in CAD ID 42 by function. The estimate excludes delivery, site works, a ground anchor, tools, instruments, travel, an optional species-specific lure and recurring service costs. Tax treatment varies by listing. Replace allowances with tax-inclusive local quotes before ordering.

## Reference prices

Prices below anchor the estimates for the panel, protected pack and charge board. The budget uses rounded allowances to cover component variation. Other rows are workshop assumptions without vendor quotes. The links are examples for costing only.

- **A** · [T.P. Solar 0605 at DSM Online](https://dsmonline.in/index.php/product/tp-solar-panel-0605-6v--5w-avom6) — ₹565 for a nominal 6 V, 5 W module. The listing gives 11.2 V open circuit.
- **B** · [DMEGC 1S pack at Lion Battery](https://lionbattery.in/shop/lithium-battery/li-on-nmc-battery-pack/1-cell-3-7v-li-ion-battery-pack-3-7v-4-2/dmegc-1s-3-7v-2600mah-1s1p-3c-lithium-ion-rechargeable-battery-pack/) — ₹313.56 before tax for 3.7 V, 2,600 mAh with a listed 2 A protection board. Check the complete pack size.
- **C** · [CN3065 module at ThinkRobotics](https://thinkrobotics.com/products/cn3065-18650-li-ion-mini-solar-charger-board-module) — ₹199.99 for a small charger with a 4.4–6 V input. A price reference only. Its input limit rules out direct connection to A or D.
- **D** · [ElectronicsComp EC-10476](https://www.electronicscomp.com/6v-5w-polycrystalline-solar-panel) — ₹899 before GST for a 5 W module. The listing gives 8.3 V at maximum power and 11.2 V open circuit.

**Compatibility check** · Both example panels have an open-circuit voltage above the example charger’s input range. Do not connect either directly to that board. Select a matched panel, charge controller and protected pack after reviewing the full data sheets, available enclosure space and charge limits.
