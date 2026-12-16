---
layout: default
title: Bandolero Dyno Hydraulics Parts List
---

# Bandolero Dyno Hydraulics BOM (Dynamic 70 cc @ 4:1, #40 chain, 10 gal + fan cooler)

Open-loop hydraulic dyno for the Bandolero Vanguard 570: Dynamic GP-F25-70-P-C pump, 15T/60T #40 chain (4:1), jackshaft and L150 jaw coupling, 10 gal tank, fan-cooled air-to-oil cooler on the return line to recover oil temperature between 60 second runs. Prices were read from product pages on Dec 13, 2026; shipping and tax are not included.

## Key numbers

| Metric | Value | Detail |
|---|---|---|
| Verified subtotal | $2,919.33 | Price seen on a fetched page, 11 sections |
| Optional extras | $682.40 | Alternate crank bore, 15 gal tank, 10 gal tank with 1-1/2 in ports |
| Rows not yet sourced | 12 | Spec given, no verified part |
| Max absorbed at 5,600 rpm, relief cap | 41.5 hp | 38.9 lb-ft crank at 2,750 psi |

> **Read before ordering.** At 4:1 the pump turns only 1,400 rpm at the 5,600 limiter, so overspeed is no longer tight. The trade is torque: the 2,750 psi safety relief caps crank torque at about 38.9 lb-ft, so the most the dyno can absorb is about 36.9 hp at 4,985 rpm and 41.5 hp at 5,600 rpm. The load valve (Hydro Custom RV42-16S-50) is out of stock at Bailey; the MROHub listing shows a sale price but no stock. The chosen 10 gal tank is an eBay listing whose baffle and other ports are not shown.

## Drawings and diagrams

Concept drawings and diagrams of the dyno as specified in this parts list. They are illustrations, not fabrication drawings.

### 1. Layout: side and top views

![Dyno layout, side view and top view, concept sketch not to scale](assets/diagrams/dyno-layout.svg)

Concept sketch, not to scale, of the Briggs 570 cc Vanguard V-twin driving the Dynamic GP-F25-70-P-C pump through the #40 chain (15T to 60T, 4:1), the jackshaft on two pillow blocks and the L150 jaw coupling. The pump sits in a cradle that pivots on the pump shaft axis, and its 1.0 ft torque arm presses on the CAS SBA-250L load cell; the 10 gal reservoir, AKG DCS16-12 fan cooler, load valve and hoses are shown alongside.

### 2. Hydraulic circuit and flow

![Hydraulic circuit and flow schematic](assets/diagrams/hydraulic-circuit.svg)

Flow runs from the 10 gal tank's 2 in suction port through the strainer and ball valve to the pump, then through the pressure line past the transducer and gauge to the RV42-16S-50 load valve, with the 2,750 psi safety relief in parallel. The return goes through the 25 micron filter and the AKG cooler, which has the 65 psi bypass check in parallel, and back to the tank through the diffuser. There is no unloading or dump valve.

### 3. Measurement and control signals

![Measurement and control signal diagram](assets/diagrams/signals-control.svg)

Inputs to David's own microcontroller (no AiM logger): the 0.5-4.5 V pressure transducer, RPM from a Hall sensor on the jackshaft or an ignition-primary tap through a 47-100 kOhm resistor and an optocoupler, the oil temperature thermistor, and the load cell. Outputs are the throttle servo, load valve control (set by hand, with the optional proportional relief upgrade), ignition cut and the cooler fan; the diagram also shows crank lb-ft = psi / 70.6 and hp = lb-ft x engine rpm / 5,252. Signal and interface types only.

### 4. Dyno run process

![Dyno run process flowchart](assets/diagrams/dyno-run-process.svg)

The run sequence: pre-checks (oil level, chain and guard, hoses, suction valve open), warm-up, set the load valve, throttle sweep or hold (60 s or less), logging, and cool-down before the next run. The safety panel shows overspeed (rev limit 5,600 rpm), which cuts ignition and closes the throttle and never dumps the load, the oil temperature limits (warn 65 C, shut down 75 C, hard limit 80 C), and the 2,750 psi safety relief.

## Contents

- Drawings and diagrams
- Design basis
- Max hp and chain rating
- Drive
- Jackshaft and coupling
- Pump and cradle
- Suction line
- Pressure and load valve
- Return and filtration
- Cooling
- Tank
- Fluid
- Instrumentation
- Safety
- Thermal
- Subtotals
- Amazon alternatives
- Not yet sourced
- Circuit order
- Safety notes
- Delivery by seller

## Design basis

| Item | Value |
|---|---|
| Pump | Dynamic GP-F25-70-P-C, 4.27 cu in, CW, 3,625 psi peak, about 2,300 to 2,600 psi continuous, 1,500 rpm rated, 2,500 rpm max |
| Ratio | 15T to 60T #40 = 4.000:1. Pump turns 1,000 rpm at 4,000 engine rpm, 1,400 rpm at 5,600 (under the 1,500 rated), and 1,750 rpm at 7,000. Overspeed trip about 5,700 engine rpm. |
| Flow | 18.5 gpm at 4,000 engine rpm and 25.9 gpm at 5,600 (theoretical). Parts are sized to 30 gpm or more. |
| Pressure | 70.6 psi per crank lb-ft. Real 34 lb-ft = 2,400 psi. Peak power 28.4 hp at 4,985 rpm (about 29.9 lb-ft) = 2,110 psi. Safety relief 2,750 psi. |
| Torque cap | 2,750 psi caps crank torque at about 38.9 lb-ft (accepted by David). At the 2,600 psi continuous rating the cap is 36.8 lb-ft. |
| Dropped target | The earlier 65.7 lb-ft / 50 hp at 4,000 rpm target is dropped. |
| Thermal basis | Runs last 60 s or less. At 36 hp max that is about 1,610 kJ per run. The 10 gal tank rises about 26 C per run; 15 gal about 17 C. See the thermal section. |
| Limits | Warn 65 C, shut down 75 C. The pump's oil temperature limit was not on the Surplus Center page. |

## Max hp absorbed and chain rating

Maximum absorbed power is set by the crank torque cap, which rises with rpm. The relief cap is 2,750 psi (38.9 lb-ft at the crank). The continuous-rating column uses 2,600 psi (36.8 lb-ft).

| Engine speed | Max hp at relief cap (2,750 psi) | Max hp at 2,600 psi continuous |
|---|---|---|
| 3,600 rpm | 26.7 hp | 25.2 hp |
| 4,000 rpm | 29.6 hp | 28.0 hp |
| 4,985 rpm | 36.9 hp | 34.9 hp |
| 5,600 rpm | 41.5 hp | 39.2 hp |

The engine itself is rated 28.4 hp at 4,985 rpm and makes about 34 lb-ft, so the dyno can hold the real engine at full load with margin. It cannot absorb 50 hp.

Renold lists #40 single strand at 3,125 lb minimum tensile and 810 lb working load. The #40 hp table for a 15T sprocket gives about 2.2 hp at 4,000 rpm and roughly 1.4 hp at 5,600 rpm, so the chain still runs far above its catalog horsepower rating. Treat it as a consumable: lube it before each session and check stretch.

| Operating point | Crank torque | Pump pressure | Chain pull (15T, 2.405 in pitch dia) | % of 810 lb working load | % of 3,125 lb tensile |
|---|---|---|---|---|---|
| Peak power, 28.4 hp at 4,985 rpm | 29.9 lb-ft | 2,112 psi | 298 lb | 37% | 10% |
| Real engine, near peak torque | 34.0 lb-ft | 2,401 psi | 339 lb | 42% | 11% |
| Safety relief cap at 2,750 psi | 38.9 lb-ft | 2,750 psi | 389 lb | 48% | 12% |

Result: at the 38.9 lb-ft relief cap the chain pull is about 388 lb, 48% of the working load, so single #40 is comfortable and the #50 upgrade is not needed. The source file is https://www.renoldjeffrey.com/media/2395574/ansi-standard-roller-chain-renold-jeffrey.pdf.

_Row markers: **(option)** = optional/alternate row, excluded from the verified subtotal. **(flagged)** = the page highlights this row's stock/delivery cell (stock or delivery not confirmed, or a detail to verify)._

## 1. Drive (#40 chain, 15T to 60T, 4:1)

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Crank sprocket, 1 in bore | #40, 15T, Type B hub, 1 in finished bore | 40BS15 x 1 in (import) | [Power Motion & Industrial Supplies](https://pmisupplies.com/products/40b15fx1-import) | $9.44 | 1 | $9.44 | Price on page; stock and delivery not shown (flagged) | Pitch dia 2.405 in. Crank bore is UNVERIFIED (1 in vs 1-1/8 in), so measure the crank first. Use the key plus two set screws, and a Loctite on the screws. Pick this row or the 1-1/8 in row below, not both. |
| Crank sprocket, 1-1/8 in bore (alternate) (option) | #40, 15T, 1-1/8 in finished bore | Amcan H40B15 x 1-1/8 | [Locate Ball Bearings](https://www.locateballbearings.com/amcan-h40b15-x-1-1-8-sprocket/) | $14.95 | 1 | $14.95 (option) | Page shows Current Stock: 100; delivery not shown | Order this one instead of the 1 in row if the crank measures 1-1/8 in. |
| Jackshaft sprocket | #40, 60T, Type B hub, 1 in finished bore | 40BS60 x 1 in (import) | [Power Motion & Industrial Supplies](https://pmisupplies.com/products/40b60fx1-import) | $61.58 | 1 | $61.58 | Price on page; stock and delivery not shown (flagged) | Pitch dia 9.554 in, outside dia about 9.8 in. 60/15 = 4.000:1 exactly. Import grade; confirm the hub has a 1/4 in keyway for the jackshaft. The 60T sprocket is much larger than the old 34T, so the chain guard and mounts change. |
| #40 roller chain | 10 ft roll with connecting link; need about 106 links (53 in) | Red Boar #40 riveted roller chain, 10 ft | [Red Boar Chain & Fastener](https://redboarchain.com/products/40-riveted-roller-chain-10ft-roll-with-connecting-link) | $35.70 | 1 | $35.70 | Price on page; stock wording not shown (flagged) | Seller lists 820 lb max work load and 4,300 lb average tensile; Renold ANSI lists 810 and 3,125 min. Use the Renold numbers. 106 links on 15T/60T gives about 16.7 in centers. Buy one spare connecting link (not sourced). |
| Chain idler / tensioner | 16T idler for #40/41, 1/2 in ball bearing | Heavy duty idler/tensioner sprocket, 16T | [solidtoolshop.com](https://www.solidtoolshop.com/product/heavy-duty-idler-tensioner-sprockets-1-2-prec-ball-bearing-40-41-chain/) | $4.94 | 1 | $4.94 | Price on page; stock not shown (flagged) | Slack-side idler only. It carries slack tension, not drive load. Needs an adjustable fabricated bracket. |
| Chain guard, engine and jackshaft mounts, chain lube | Full steel guard over chain; sliding or slotted mount for tension; lube | Not yet sourced |  | n/a |  | n/a | Fabricate | Shop-built. Lube the chain before every session. The #50 upgrade is no longer needed: chain pull is about 48% of the #40 working load. |
| **Subtotal** |  |  |  |  |  | **$111.66** |  | Excludes $14.95 of options |

## 2. Jackshaft and coupling

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Jackshaft | 1 in dia, 12 in, 1045 steel, keyed (1/4 in key) | Zoro Select ZSHKK-1000-12000-104SU | [eBay (zorotools)](https://www.ebay.com/itm/336836537966) | $45.49 | 1 | $45.49 | More than 10 available; delivery and shipping to Cary NC not verified (flagged) | eBay page shows $5.99 shipping and 2-4 days, but that was computed for a ZIP other than Cary. Keyway length on this stock shaft is not shown; confirm it reaches the sprocket and the coupling hub. |
| Jackshaft pillow blocks | Two, 1 in bore, set-screw lock | UCP205-16 pillow block | [PGN Bearings](https://pgnbearings.com/products/ucp205-16-pillow-block-ball-bearing-1-bore) | $8.02 | 2 | $16.04 | Page says 9,915 in stock; delivery not shown (flagged) | 2,428 lb dynamic, 5,100 rpm per page. Chain pull is about 388 lb at the relief cap, split between the two bearings. Jackshaft turns 1,000 rpm at 4,000 engine rpm. |
| Coupling hub, jackshaft side | Lovejoy-style L150, 1 in bore, 1/4 in keyway | L150 1 in jaw coupling hub | [Moro USA](https://www.morousa.com/product/l150-1-jaw-style-coupling-hub-1-4-keyway/) | $38.35 | 1 | $38.35 | Price on page; stock and delivery not shown (flagged) | Fits the 1 in jackshaft with a 1/4 in key. |
| Coupling hub, pump side | L150, 7/8 in bore, 1/4 in keyway to match the Dynamic shaft | L150 x 7/8 hub with keyway and set screw | [eBay (allworldbearings)](https://www.ebay.com/itm/176574601923) | $46.99 | 1 | $46.99 | 93 available; delivery not verified (flagged) | KEYWAY NOT STATED. Standard 7/8 in hubs carry a 3/16 in keyway, but the Dynamic shaft has a 1/4 in keyway. Ask the seller, or have the hub bored and broached to 1/4 in. |
| Coupling spider | Hytrel, L150, rated torque above 156 lb-ft with service factor | Lovejoy 68514411993 L150 Hytrel spider | [Voomi Supply](https://voomisupply.com/products/lovejoy-68514411993-flexible-coupling-spider-hytrel-l150) | $160.97 | 1 | $160.97 | In stock; page says ships same day if ordered by 12 pm | Page rating 3,708 in-lb (309 lb-ft). Pump-side torque at the 2,750 psi relief is about 156 lb-ft (1,869 in-lb), so the service factor is about 2.0. |
| **Subtotal** |  |  |  |  |  | **$307.84** |  |  |

## 3. Pump and cradle

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Hydraulic pump | Dynamic GP-F25-70-P-C, 4.27 cu in, clockwise, SAE B 2-bolt, SAE-20 in, SAE-16 out | Dynamic GP-F25-70-P-C | [Surplus Center](https://surpluscenter.com/4-27-cu-in-hydraulic-pump-dynamic-gp-f25-70-p-c/) | $313.15 | 1 | $313.15 | Current Stock: 12; delivery not shown (flagged) | 3,625 psi peak, 1,500 rpm rated, 2,500 rpm max, 25 micron filtration. 7/8 in shaft, 1.81 in long, 1/4 in keyway. ROTATION: CW is as seen from the shaft end. Confirm which way the jackshaft turns before ordering; the CCW part (P-A) is $313.15 with 2 in stock on Surplus Center. |
| Trunnion bearings | Two pillow blocks, 1-1/2 in bore, for the cradle pivot | UCP208-24 pillow block | [PGN Bearings](https://pgnbearings.com/products/ucp208-24-pillow-block-mounted-ball-bearing-1-1-12) | $14.75 | 2 | $29.50 | Page says in stock; delivery not verified (flagged) | Carried over from the first BOM. Needs 1-1/2 in trunnion stock (not sourced). |
| Cradle, torque arm, SAE B mounting plate | Steel; pivot on pump shaft axis; use a 1.0 ft arm | Not yet sourced |  | n/a |  | n/a | Fabricate | At 2,750 psi relief the pump torque is 156 lb-ft, so a 1.0 ft arm gives 156 lb on the load cell (62% of a 250 lb cell). A 0.75 ft arm would be 208 lb (83%). |
| Load-cell rod ends | Two rod ends, 3/8-24 UNF female thread | Not yet sourced |  | n/a |  | n/a | Needs a part number | CAS S-beam cell has 3/8-24 UNF holes. |
| **Subtotal** |  |  |  |  |  | **$342.65** |  |  |

## 4. Suction line (2 in)

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Suction strainer | 100 mesh, 2 in NPT, 30 gpm or more | Lenz internally mounted tank strainer, 2 NPT, 50 gpm | [Bailey Hydraulics](https://www.baileyhydraulics.com/Internally-Mounted-Tank-Strainers-2-NPT-Port-50-GPM/) | $48.05 | 1 | $48.05 | 39 in stock; Bailey ships M-F only | 50 gpm rating against about 26 gpm at the redline: plenty of margin. It only fits if the tank's suction port is 2 in; confirm the eBay tank's port thread. |
| Suction shutoff | 2 in full-port ball valve, 600 WOG | 2 in 600 WOG full-port ball valve 940178 | [Nassau National Cable](https://nassaunationalcable.com/products/2-nominal-in-600-wog-full-port-ball-valve-940178) | $89.54 | 1 | $89.54 | In stock; lead time 1 to 6 business days (flagged) | Forged brass, female NPT both ends. Never start with it closed. Lock or tag it open. |
| Suction hose | 2 in ID, non-collapsing, oil rated, about 4 ft | Alfagomma TR4XF-32 R4 suction hose, by the foot | [OneHydraulics](https://www.onehydraulics.com/products/tr4xf-32-by-the-foot-alfagomma-extra-flexible-r4-suction-x-flex-100r4-oil-return-hydraulic-hose-2-32-id-100psi) | $13.29 per ft | 4 | $53.16 | Houston stock 91; page says usually ships same day | 100 psi working, 400 burst, 2.44 in OD, 4 in bend radius. 2 in ID gives about 2.6 ft/s at 26 gpm. A 1-1/2 in line would be about 4.7 ft/s, borderline. |
| Hose barb at the valve | 2 in barb x 2 in NPT male | OneHydraulics 4404-32-32 | [OneHydraulics](https://www.onehydraulics.com/products/4404-32-32-onehydraulics-straight-steel-adapter-2-32-hose-barb-od-x-2-11-1-2-32-male-nptf) | $64.25 | 1 | $64.25 | Page says usually ships in 1-3 days (flagged) | Threads into the female ball valve. |
| Hose barb at the pump | 2 in barb x SAE-20 (1-5/8-12) male ORB | Tompkins 4604-32-20 | [Sadler Power Train](https://sadlerpowertrain.com/products/4604-32-20-tompkins-hose-barb-fitting-2.html) | $126.96 | 1 | $126.96 | Page says in stock; delivery not shown (flagged) | Pricey for what it is. Trausch Dynamics lists it at $147.13. Confirm the Dynamic port is straight-thread SAE-20 O-ring boss before ordering. |
| Tank nipple, hose clamps | 2 in NPT nipple tank to valve; four stainless clamps for 2.44 in hose OD | Not yet sourced |  | n/a |  | n/a | Needs part numbers | Hardware store items. Clamps must span 2-1/2 to 3-1/2 in. |
| **Subtotal** |  |  |  |  |  | **$381.96** |  |  |

## 5. Pressure line, safety relief, and load valve

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Pump outlet elbow | SAE-16 ORB male to JIC-16 male, 90 deg, 4,000 psi class | Tompkins male JIC to male O-ring boss 90, 1-5/16-12 (SKU 9077763) | [Bailey Hydraulics](https://www.baileyhydraulics.com/products/hoses-fittings-clamps/?page=21) | $15.78 | 1 | $15.78 | 5 in stock (listing page) (flagged) | Pressure rating is not stated on the listing. Confirm 4,000 psi or better. With 3/4 in hose the hose ends are JIC-12, so a JIC-16 to JIC-12 reducer is needed (not sourced), or ask the hose shop for -16 ends. |
| Pressure hose, 3/4 in | 3/4 in ID, 4-spiral, 4,000 psi working, two 3 ft lines | Continental SR12 SAE 100R12 hose, 3/4 in, per foot (6 ft) | [Process Hose and Equipment](https://processhose.com/3-4-in-goodyear-gr12-sr12-sae-100r12-856-r12-4000-psi-very-high-pressure-hydraulic-hose-bulk-hose-priced-per-foot-no-end-fittings.html) | $12.72 per ft | 6 | $76.32 | Page says within 2 to 3 business days; stock not shown (flagged) | Page title says 4,000 psi, bulk hose with no end fittings. Crimped ends need a local hydraulic shop. 3/4 in at 26 gpm is about 19 ft/s, so keep runs short. The 1 in hose from the previous version is no longer needed. |
| Safety relief valve | Fixed at 2,750 psi, 30 gpm or more, 3,000 psi class | FluiDyne balanced piston relief, 60 gpm, 1500-3000 psi, SAE-12 (SKU 450210) | [Bailey Hydraulics](https://www.baileyhydraulics.com/products/hydraulic-valves/relief/?page=2) | $340.10 | 1 | $340.10 | 10 in stock; Bailey ships M-F only | Adjusts 1,500 to 3,000 psi, so 2,750 is in range. Set on the bench and lock it. Feed it straight from the pump, with nothing that can block it. The 3/4 NPT version (SKU 450208, $278.30, 7 in stock) is $61.80 cheaper. |
| Load valve | Adjustable, 30 gpm or more, low floor, 3,000 psi class | Hydro Custom RV42-16S-50, SAE-16, 725-5000 psi, 42 gpm | [MROHub Direct](https://www.mrohubdirect.com/product/in-line-pressure-relief-valves-sae-16-port-size-42-gpm-max-5000-psi-max-popular11979) | $53.16 | 1 | $53.16 | Stock not shown on page; Bailey lists the same valve as out of stock (flagged) | FLOOR 725 psi, which is about 10.3 lb-ft at the crank (725 / 70.6). That is well below the engine's real 34 lb-ft (2,400 psi), so it can hold the engine anywhere from light load up. Sale price; the page shows $132.91 as the original. Bailey's price was $136.90 and it was out of stock, so confirm MROHub has it. The FluiDyne 60 gpm valve (1,500 psi floor, 21 lb-ft) is the fallback. |
| Pressure tees, manifold, -12 and -16 fittings | Tee for transducer, gauge, safety relief and load valve; 4,000 psi class | Not yet sourced |  | n/a |  | n/a | Needs part numbers | Not found as one verified kit. Valve ports (SAE-12 and SAE-16) and hose ends (JIC-12) need adapters. |
| Proportional relief and PWM driver (upgrade) | Proportional pressure relief, 30 gpm or more, 3,000 psi or better, with a PWM driver | Not yet sourced |  | n/a |  | n/a | Needs part numbers | Replaces the manual load valve for automated sweeps. |
| **Subtotal** |  |  |  |  |  | **$485.36** |  |  |

## 6. Return line and filtration

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Return filter | 25 micron, 30 gpm or more, bypass, indicator port | Lenz spin-on filter, 25 micron, 1-1/4 NPTF, 55 gpm, 150 psi, 15 psi bypass | [Bailey Hydraulics](https://www.baileyhydraulics.com/Spin-On-Filters-25-Mircon-55-Max-GPM-1-1-4-NPTF-Port) | $67.29 | 1 | $67.29 | 26 in stock; Bailey ships M-F only | Back to the earlier, cheaper filter now that flow is about 26 gpm. 55 gpm rating gives about 2x margin. Low-pressure return use only. |
| Return hose | 1-1/2 in ID, oil rated, about 5 ft | Alfagomma TR4XF-24 R4 hose (240 units = 5 ft) | [OneHydraulics](https://www.onehydraulics.com/products/tr4xf-24-by-quarter-inch-alfagomma-extra-flexible-r4-suction-x-flex-100r4-oil-return-hydraulic-hose-1-1-2-24-id-150psi) | $0.23 per 1/4 in | 240 | $55.20 | Page says usually ships same day | 150 psi working. Oversized for 26 gpm (about 4.7 ft/s), which keeps back pressure low. A 1 in return would be about 10.6 ft/s. |
| Return hose barbs | 1.5 in barb x 1-1/2 NPT male, two | OneHydraulics 4404-24-24 | [OneHydraulics](https://www.onehydraulics.com/products/4404-24-24-onehydraulics-straight-steel-adapter-1-5-24-hose-barb-od-x-1-1-2-11-1-2-24-male-nptf) | $21.98 | 2 | $43.96 | Page says usually ships in 1-3 days (flagged) | Check the return port size on the chosen tank; it may need a reducer (not sourced). |
| Return diffuser, relief outlet hoses, adapters | Diffuser below oil level; hoses from both valves to the filter | Not yet sourced |  | n/a |  | n/a | Fabricate / needs part numbers | Diffuser: capped pipe with drilled side holes. Still recommended: 26 gpm through a 10 gal tank is about 2.6 turns a minute. |
| **Subtotal** |  |  |  |  |  | **$166.45** |  |  |

## 7. Cooling (fan-cooled air-to-oil, recovers heat between 60 s runs)

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Air-to-oil cooler with 12 V fan | Air-to-oil, 12 V DC fan, 30 gpm or more flow rating, about 3 to 5 kW rejection, in the return line after the filter | AKG DCS16-12 oil cooler with 12 V DC fan (AKG item 1102291400) | [SpeedShopDepot](https://speedshopdepot.com/product/50-gpm-akg-dcs16-12-oil-cooler-w-12-volt-dc-fan-904684/) | $33.34 | 1 | $33.34 | Page says 9 in stock; delivery not shown (flagged) | Page: 50 gpm, SAE-16 ports, 252 psi max, 12 V DC fan at 10 A, pulls air through. Heat removed 17,058 BTU/hr (5.0 kW), but only at a 50 F (28 C) entering temperature difference between oil and air. No internal bypass. Sale price; the page shows $111.15 as the original. Aluminum. Still fine at 26 gpm. |
| Bypass check valve | In-line check, 65 psi crack (25 to 65 psi wanted), in parallel with the cooler | Anchor CS#20-1-65 inline check valve, SAE-20 ports | [OneHydraulics](https://www.onehydraulics.com/products/cs-20-1-65) | $139.99 | 1 | $139.99 | Page says usually ships within 5 days (flagged) | 65 psi crack, 50 gpm, 5,000 psi. Cold oil or a blocked cooler then bypasses the cooler instead of over-pressuring it (cooler limit 252 psi). Oversized but fine at 26 gpm. |
| Cooler hoses, tees, SAE-16 and SAE-20 adapters, fan wiring and fuse | Branch off the return after the filter, through the cooler, then to the tank; check valve across the branch | Not yet sourced |  | n/a |  | n/a | Needs part numbers | Fan draws 10 A at 12 V. Wire it through a fuse and a relay or switch; David builds the electronics. |
| **Subtotal** |  |  |  |  |  | **$173.33** |  |  |

## 8. Tank

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| 10 gal reservoir with 2 in suction (chosen) | 10 gal steel, 2 in suction port | 10 Gallon 14 Gauge Welded Steel Hydraulic Fluid Reservoir Tank W/ 2 Inch Suction | [eBay (zonegood)](https://www.ebay.com/itm/237057194464) | $289.70 | 1 | $289.70 | More than 10 available; delivery varies, not verified (flagged) | The listing title and short description say 2 in suction port with a brass fitting. Baffle, breather, other port sizes and gauge are NOT shown, so confirm them with the seller. 26 gpm through 10 gal is about 2.6 turnovers a minute. Chosen because it is 10 gal with a 2 in suction port, at $99 less than the 15 gal. |
| 15 gal reservoir (alternate) (option) | Steel, baffled, 2 in NPT suction, 1-1/4 in NPT return, breather, magnetic drain, level/temp gauge | Buyers SMR15S side mount reservoir, 15 gal | [TryBeepBeep](https://trybeepbeep.com/products/buyers-products-side-mount-smr15s-steel-hydraulic-reservoir-15-gallon-powder-coated-hrpo-steel-internally-baffled-welded-rear-brackets-2-in-npt-suction-return-1-1-4-in-npt-return-port) | $388.60 | 1 | $388.60 (option) | Price on page; free shipping; stock and delivery not shown (flagged) | Better documented (baffle, gauge included) and rises only about 17 C per run instead of about 26 C. Costs $98.90 more. |
| 10 gal reservoir, 1-1/2 in ports (alternate) (option) | 10 gal, 1-1/2 in suction port | Surplus Center 9-8103-10, 12 gauge steel | [Surplus Center](https://surpluscenter.com/10-gallon-hydraulic-reservoir-tank/) | $278.85 | 1 | $278.85 (option) | Current Stock: 81; ships from Lincoln NE (flagged) | Baffle, breather, drain. Ports 1-1/2, 1 and 3/4 in NPT. Its 1-1/2 in suction port gives about 4.7 ft/s at 26 gpm, borderline, and would need 1-1/2 in suction parts. |
| Tank stand | Tank bottom above pump inlet (flooded suction) | Not yet sourced |  | n/a |  | n/a | Fabricate | Shop-built steel frame. |
| **Subtotal** |  |  |  |  |  | **$289.70** |  | Excludes $667.45 of options |

## 9. Fluid

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Hydraulic oil | ISO 46 AW, about 15 gal | Shell Tellus S2 MX 46, 5 gal pail | [Ave Petroleum](https://avepetroleum.com/product/show/shell-tellus-s2-mx-46-1-5-gal-pail) | $110.80 | 3 | $332.40 | In stock; page says ships in 1-2 business days (flagged) | Three pails is 15 gal: 10 gal tank, cooler, filter, hoses and a top-off. Buy a fourth pail if you choose the 15 gal tank. The Dynamic page did not list an oil temperature limit. |
| **Subtotal** |  |  |  |  |  | **$332.40** |  |  |

## 10. Instrumentation

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Pressure transducer | 0-5,000 psi, ratiometric, 5 V | DATAQ 2000500-5000H, 0.5-4.5 V, 1/4-18 NPT | [DATAQ](https://www.dataq.com/products/accessories/pressure-sensor/2000361-hs-5000.html) | $68.00 | 1 | $68.00 | Delivery unverified (flagged) | Output 0.5-4.5 V on 5 V. No burst rating shown on the page. |
| Mechanical gauge | Glycerin filled, 0-5,000 psi | Dynamic CF1P-350A, 2.5 in, 1/4 NPT bottom | [Bailey Hydraulics](https://www.baileyhydraulics.com/Glycerine-Filled-Pressure-Gauges-0-5000-PSI-Range/) | $18.93 | 1 | $18.93 | 104 in stock (earlier check) | Run it through a snubber. |
| Gauge snubbers | One for gauge, one for transducer | Dynamic PDD-4 snubber, 10,000 psi | [Bailey Hydraulics](https://www.baileyhydraulics.com/Gauge-Snubber_2/) | $20.81 | 2 | $41.62 | 67 in stock (earlier check) (flagged) | Page title says 1/4 NPT but the spec line says 1/2 NPT. Confirm before ordering. |
| Oil temperature sensor | Thermistor or RTD, at the tank or pump inlet | ACI A/10K-E1-PO-8-CHP, 10 kohm thermistor, 1/2 NPT | [Blackhawk Supply](https://blackhawksupply.com/products/aci-a-10k-e1-po-8-chp) | $53.99 | 1 | $53.99 | Available to purchase; delivery unverified (flagged) | 10K NTC, signal is resistance. Needs a port or weld bung on the tank, or a tee in the suction line. |
| Torque load cell | S-beam, 250 lb, strain gauge | CAS SBA-250L S-beam load cell, 3 mV/V | [San Diego Scale](https://sandiegoscale.com/products/cas-sba-250l-s-beam-load-cell-environmentally-sealed-class-iii-ntep-250-lb) | $145.44 | 1 | $145.44 | In stock; delivery unverified (flagged) | 150% safe overload. With a 1.0 ft arm: 156 lb at the 2,750 psi relief (62%). |
| RPM pickup and flow meter | Hall sensor on the jackshaft or a sprocket tooth; optional flow meter 30 gpm or more | Not yet sourced |  | n/a |  | n/a | Signal type only | Hall (digital pulse) on jackshaft or sprocket teeth; or an opto tap on ignition primary. Flow follows from pump speed times displacement, so a flow meter is optional. |
| **Subtotal** |  |  |  |  |  | **$327.98** |  |  |

## 11. Safety

| Item | Spec required | Part | Seller (link) | Price | Qty | Line total | Stock and delivery | Notes |
|---|---|---|---|---|---|---|---|---|
| Safety relief valve | See section 5 | Counted in section 5 |  | n/a |  | n/a | See section 5 | Fixed at 2,750 psi. |
| Hose whip guards, coupling and chain shield | Restraint on every pressure hose; steel shield over chain and coupling | Not yet sourced |  | n/a |  | n/a | Fabricate or source later | A thrown chain is a hazard; the guard must contain it. |
| Overspeed cutoff and throttle closer | Cuts ignition and closes throttle | Not yet sourced |  | n/a |  | n/a | Your electronics | At 4:1 the pump turns 1,400 rpm at the 5,600 limiter and 1,500 rpm (rated) at 6,000 engine rpm. Trip near 5,700 engine rpm. Do not dump the load. |

## Thermal: 60 second runs

A run of 60 s at 36 hp adds about 1,610 kJ. The oil holds roughly 62 kJ per degree C for 10 gal (about 95 kJ per degree C for 15 gal). Sweeps of about 4 to 10 s at 300 to 600 rpm/s add only a few degrees C. The tank and oil cool only slowly on their own, so the fan cooler has to take the heat out between runs.

| Case | Rise per run | After run 1 | After run 2 | After run 3 |
|---|---|---|---|---|
| 10 gal (chosen), start 25 C, no cooling between runs | 26 C | 51 C | 77 C (past 75 C shutdown) | not reached |
| 15 gal, start 25 C, no cooling between runs (reference) | 17 C | 42 C | 59 C | 76 C (past 75 C shutdown) |

Back-to-back runs need the cooler because each run adds its own rise. Without cooling, the 10 gal tank passes the 75 C shutdown on the second run, and the 15 gal tank on the third. With the cooler, the goal is to get back to the start temperature in about 5 to 10 minutes.

Cooler check: the AKG rating of 17,058 BTU/hr (5.0 kW) is at a 50 F (28 C) difference between oil and air. After a run the 10 gal oil is about 26 C above its start, so at 25 C ambient the difference is about 26 C and the cooler moves roughly 4.6 kW at first, less as the oil cools. The smaller tank runs hotter, which helps the cooler. Removing 1,610 kJ then takes on the order of 8 to 12 minutes, near the 5 to 10 minute goal but slower on a hot day. This is my estimate; the rating is the seller's figure and I did not find AKG's own curve.

Limits: warn at 65 C, shut down at 75 C. The Dynamic pump's oil temperature limit was not on the Surplus Center page.

## Subtotals

| Subsystem | Verified subtotal | Options |
|---|---|---|
| 1. Drive (#40 chain, 15T to 60T, 4:1) | $111.66 | $14.95 |
| 2. Jackshaft and coupling | $307.84 |  |
| 3. Pump and cradle | $342.65 |  |
| 4. Suction line (2 in) | $381.96 |  |
| 5. Pressure line, safety relief, and load valve | $485.36 |  |
| 6. Return line and filtration | $166.45 |  |
| 7. Cooling (fan-cooled air-to-oil, recovers heat between 60 s runs) | $173.33 |  |
| 8. Tank | $289.70 | $667.45 |
| 9. Fluid | $332.40 |  |
| 10. Instrumentation | $327.98 |  |
| 11. Safety | $0.00 |  |
| **Total (price verified)** | **$2,919.33** | **$682.40** |

Fabrication, crimped hose ends, fittings and the not-yet-sourced rows will add to this. Several prices are on pages that did not show stock.

## Amazon alternatives

Every BOM line was checked against amazon.com listings. Each linked option was opened on its Amazon page for specs, and prices are the amazon.com search prices. Delivery to Cary NC is not shown: the search results say availability not shown, and the product pages my fetch tool loaded priced in GBP and quoted UK delivery, so no Prime or 3-day claim is made. Nothing was added to a cart.

| BOM line | Current part | Amazon option | Current line | Amazon line | Rating vs requirement | Amazon notes | Delivery shown | Verdict |
|---|---|---|---|---|---|---|---|---|
| Crank sprocket, 1 in bore | PMI 40BS15 x 1 in | [Saelno #40 15T Type B, 1 in bore, 40B15-1](https://www.amazon.com/dp/B0DG54QMGQ) | $9.44 | $15.99 | Stated: 15T, 1 in bore, 1/4 x 1/8 keyway, 1045 steel, HRC38-42 teeth. 4.5 stars (56). | Matches spec. | Not shown | Use Amazon |
| Crank sprocket, 1-1/8 in bore (alternate) (option) | Amcan H40B15 x 1-1/8 | [Saelno #40 15T Type B, 1-1/8 in bore](https://www.amazon.com/dp/B0HC3VWKD9) | $14.95 | $15.99 | Stated: 15T, 1-1/8 in bore, 1/4 x 1/8 keyway, 1045 steel. | Option row, not in subtotals. | Not shown | Use Amazon |
| Jackshaft sprocket 60T | PMI 40BS60 x 1 in | [#40 60T Type B, 1 in bore, 40BS60-1](https://www.amazon.com/dp/B0DKPCTLFN) | $61.58 | $56.55 | Stated: 1 in bore, 1/4 x 1/8 keyway, 1045 steel, 9.84 in OD, 2 set screws. Generic brand. | Keyway now confirmed on the page. | Not shown | Use Amazon |
| #40 roller chain | Red Boar #40, 10 ft | [PGN #40NP nickel-plated chain, 10 ft, 239 links](https://www.amazon.com/dp/B089XF7NL7) | $35.70 | $27.90 | Seller states 3,924 lbf working load vs about 388 lb pull (Renold lists 810 lb working). 4.5 stars (108). | Seller figure is high for #40; the Renold figure is the one to trust. | Not shown | Use Amazon |
| Chain idler | 16T idler, solidtoolshop | [SUKATC 16T idler, 1/2 in bore, for 40/41/420 chain](https://www.amazon.com/dp/B0FNM7TGCJ) | $4.94 | $15.99 | Stated: 16T, 1/2 in bore, sealed bearing. | Costs more than the current part. | Not shown | Use Amazon |
| Jackshaft | Zoro 1 in x 12 in 1045 keyed | [Keyed C1018 cold drawn 1 in shaft, 12 to 36 in lengths](https://www.amazon.com/dp/B0DVQGYF5D) | $45.49 | $27.07 | Stated: 1 in dia, 1/4 x 1/8 keyway, C1018. About 3x torque margin at 156 lb-ft. | Price is the search result price; confirm it is the 12 in variant. C1018 is softer than 1045. | Not shown | Use Amazon |
| Jackshaft pillow blocks (2) | PGN UCP205-16 x 2 | [SACKORANGE 2-pack UCP205-16, 1 in bore](https://www.amazon.com/dp/B0BTNCY4DC) | $16.04 | $15.59 | Stated: UC205-16, 1 in bore, cast iron base, self-aligning. | One 2-pack covers both. | Not shown | Use Amazon |
| Coupling hub, jackshaft side, 1 in | Moro L150 1 in hub | [Lovejoy L150 jaw coupling hub, 1 in bore](https://www.amazon.com/dp/B003HIWPZK) | $38.35 | $107.20 | Stated: Lovejoy, 1 in bore, 1/4 x 1/8 keyway, jaw coupling. | Genuine Lovejoy, but $68.85 more. A cheaper 1 in hub was in search results but not page-verified. | Not shown | Use Amazon |
| Coupling hub, pump side, 7/8 in | eBay L150 x 7/8 hub | None found | $46.99 | n/a | Amazon L150 hubs found: 1 in and 1-1/4 in bores, none 7/8 in with 1/4 in keyway. | Keep current. | Not shown | No suitable option |
| Coupling spider | Lovejoy 68514411993 Hytrel | [Gaddis L150H Hytrel spider, fits Lovejoy/TB Woods L-jaw](https://www.amazon.com/dp/B0C4QZYQ5N) | $160.97 | $68.20 | Stated: Hytrel, L150. No torque rating on the page. | Cannot confirm the torque rating above 156 lb-ft. Save $92.77 only if you accept that. | Not shown | Conditional |
| Hydraulic pump | Dynamic GP-F25-70-P-C | None found | $313.15 | n/a | Amazon gear pumps found were 2.74 in3 or smaller, none 4.27 in3 SAE B. | Keep current. | Not shown | No suitable option |
| Trunnion bearings (2) | PGN UCP208-24 x 2 | [SACKORANGE 2-pack UCP208-24, 1-1/2 in bore](https://www.amazon.com/dp/B0C4TC8T3F) | $29.50 | $24.79 | Stated: UCP208-24, 1-1/2 in bore, cast iron base, self-aligning. | One 2-pack covers both. | Not shown | Use Amazon |
| Suction strainer | Lenz, Bailey Hydraulics | [Lenz/Bailey 49 series tank strainer, 2 in NPT, 100 micron](https://www.amazon.com/dp/B07DWR24ZC) | $48.05 | $46.64 | Stated: 50 gpm, 2 in NPT, 100 micron, internally mounted. 1 review. | Same Bailey part as the current line. | Not shown | Use Amazon |
| Suction shutoff, 2 in | Nassau 600 WOG ball valve | [WiseWater 2 in brass full-port ball valve](https://www.amazon.com/dp/B0BL3GX2S1) | $89.54 | $63.99 | Stated: 600 WOG, 600 psi, 2 in FNPT, full port. 4.9 stars (77). | Female NPT both ends, so it threads onto the 2 in NPT barb. | Not shown | Use Amazon |
| Suction hose, 2 in, 4 ft | Alfagomma TR4XF-32 | None found | $53.16 | n/a | Amazon 2 in hoses found were PVC or water hose, not oil-rated suction hose. | Keep current. | Not shown | No suitable option |
| Hose barb at the valve | OneHydraulics 4404-32-32 | [Happyreise 2-pack stainless 2 in barb x 2 in NPT](https://www.amazon.com/dp/B0H9XNTC1F) | $64.25 | $23.99 | Stated: 2 in barb, 2 in NPT, stainless. No pressure rating, fine on a suction line. | Low-pressure line only. Second barb is a spare. | Not shown | Use Amazon |
| Hose barb at the pump | Tompkins 4604-32-20 | None found | $126.96 | n/a | No 2 in barb x SAE-20 ORB on Amazon. Adapter stacks found were not rated for this. | Keep current. | Not shown | No suitable option |
| Pump outlet elbow | Tompkins 9077763 | [1 in JIC x #16 ORB 90 elbow](https://www.amazon.com/dp/B09WB2NCKK) | $15.78 | n/a | Page states 3,500 psi max, under the 4,000 psi requirement. | Keep current. | Not shown | No suitable option |
| Pressure hose, 3/4 in, 6 ft | Continental SR12 R12, per foot | [SERABETTO 50 ft 3/4 in, 4-layer, 4,930 psi, 20 fittings](https://www.amazon.com/dp/B0F542F8V1) | $76.32 | $199.99 | Stated: 4,930 psi, 3/4 in. 3.5 stars (35). Cheaper VEVOR listing is 3,120 psi, rejected. KOUTIANWU 5,800 psi is $299.99. | Meets pressure but sold as 50 ft with uncrimped JIC/NPTF fittings, $123.67 more. | Not shown | Conditional |
| Safety relief valve, 2,750 psi | FluiDyne 450210 | None found | $340.10 | n/a | Amazon relief valves found: 3,000 psi class at 20 to 30 gpm, or 5,000 psi but 12 gpm. | Keep current. | Not shown | No suitable option |
| Load valve | Hydro Custom RV42-16S-50 | None found | $53.16 | n/a | No 30 gpm adjustable valve rated 4,000 psi or better. | Keep current. | Not shown | No suitable option |
| Return filter | Lenz spin-on, Bailey | [Buyers HFA22525 filter assembly](https://www.amazon.com/dp/B01CMM8IB6) | $67.29 | $47.99 | Stated: 25 micron, 50 gpm, 150 psi, 25 psi bypass, 1-1/4 NPT. 5.0 stars (13). | Meets spec. Return line sees under 65 psi. | Not shown | Use Amazon |
| Return hose, 1-1/2 in, 5 ft | Alfagomma TR4XF-24 | None found | $55.20 | n/a | Amazon 1-1/2 in hoses found were PVC, not oil-rated. | Keep current. | Not shown | No suitable option |
| Return hose barbs (2) | OneHydraulics 4404-24-24 x 2 | [Happyreise 2-pack stainless 1-1/2 in barb x 1-1/2 in NPT](https://www.amazon.com/dp/B0H9WHV9F2) | $43.96 | $17.09 | Stated: 1-1/2 in barb, 1-1/2 in NPT, stainless. No pressure rating, return line only. | One 2-pack covers both. | Not shown | Use Amazon |
| Fan cooler | AKG DCS16-12 | [ArbDicco AH1470T-CA, 12 V air-cooled oil cooler](https://www.amazon.com/dp/B0FDK8MZ3Y) | $33.34 | $405.00 | Stated: 200 L/min (53 gpm), 18,000 kcal/h (about 21 kW), 290 psi, 12 V 120 W, RC1-1/4 BSPT. 3.4 stars (3). The 100 L/min AH1012T is only 26 gpm, rejected. | Meets flow and heat, but $371.66 more, 3 reviews, BSPT ports need adapters. | Not shown | Conditional |
| Bypass check valve, 65 psi | Anchor CS#20-1-65 | None found | $139.99 | n/a | Amazon check valves crack at 1 to 5 psi, or are 3,000 psi class. | Keep current. A 5 psi crack would not push oil through the cooler. | Not shown | No suitable option |
| 10 gal tank | eBay 10 gal, 2 in suction | [VEVOR 10 gal hydraulic tank](https://www.amazon.com/dp/B0C7CM9SVR) | $289.70 | $109.90 | Stated: 10 gal, 2 in NPT inlet (fill), 1-1/2 in NPT outlet, 3/4 in NPT outlet. 4.3 stars (56). | No 2 in suction port. Works only with a 1-1/2 in suction line, strainer, valve and hose. Saves $179.80. | Not shown | Conditional |
| Hydraulic oil, 15 gal | Shell Tellus S2 MX 46 x 3 | [CAM2 Promax AW 46, 5 gal pail x 3](https://www.amazon.com/dp/B0DNKHM761) | $332.40 | $218.97 | Title and bullets: AW, ISO VG 46. 4.7 stars (225). The viscosity field on the page reads 32 cSt, which does not match. | Check the data sheet before filling. | Not shown | Use Amazon |
| Pressure transducer, 0-5,000 psi | DATAQ 2000500-5000H | None found | $68.00 | n/a | Amazon transducers found were 3,000 psi or lower. | Keep current. | Not shown | No suitable option |
| Mechanical gauge, 0-5,000 psi | Dynamic CF1P-350A | [SENCTRL 5,000 psi glycerin gauge, 2.5 in, 1/4 NPT](https://www.amazon.com/dp/B0BCHPCDKD) | $18.93 | $9.99 | Stated: 0-5,000 psi, glycerin filled, 304 stainless case, 1/4 NPT bottom. 4.7 stars (374). | Meets spec. | Not shown | Use Amazon |
| Gauge snubbers (2) | Dynamic PDD-4 x 2 | [Winters SSN brass snubber, 10,000 psi, 1/4 NPT M x F, x 2](https://www.amazon.com/dp/B0087VG8KA) | $41.62 | $24.58 | Stated: 10,000 psi, sintered stainless element. 4.2 stars (7). Price is 2 x $12.29. | Meets spec. | Not shown | Use Amazon |
| Oil temperature sensor | ACI A/10K-E1-PO-8-CHP | None found | $53.99 | n/a | Amazon probes found were epoxy tips with no 1/2 NPT or pressure rating. | Keep current. | Not shown | No suitable option |
| Torque load cell, 250 lb | CAS SBA-250L | S-beam cells found at $354 to $418 | $145.44 | n/a | Meets the range, but costs about 2.4x to 2.9x the current cell. | Keep current. | Not shown | Keep current |

| Scenario | Total | Versus current $2,919.33 |
|---|---|---|
| Current BOM (priced lines) | $2,919.33 |  |
| Amazon where suitable (Use Amazon lines only, even if pricier) | $2,716.57 | $-202.76 |
| Plus the Conditional lines (spider, pressure hose, cooler, tank) | $2,939.33 | $20.00 |
| **Cheapest mix (Amazon only where it costs less)** | **$2,357.55** | **$-561.78** |

Not covered by Amazon: pump, pump-side hub, suction and return hose, pump-side barb, pump elbow, relief valve, load valve, bypass check, transducer, temperature sensor. Load cell stays on price. Unpriced rows (fabrication, fittings, sensors to be named) are in neither total.

## Not yet sourced

- Crank shaft size: 1 in or 1-1/8 in. Measure it before choosing a sprocket row.
- 60T sprocket keyway: confirm 1/4 in on the 1 in bore
- L150 7/8 in hub with a 1/4 in keyway (verified hub keyway not stated)
- Confirm the eBay 10 gal tank: baffle, breather, port sizes, return port
- Cooler hoses, tees, and SAE-16 and SAE-20 adapters for the cooler branch and bypass check valve
- Fan wiring, fuse, and relay or switch (10 A at 12 V)
- Tank return reducer, tank-to-valve 2 in nipple, four suction hose clamps
- Pressure tees or manifold, -12 and -16 adapters and reducer, crimped hose ends
- Return diffuser, relief outlet hoses and adapters
- Chain guard (sized for the 9.8 in 60T sprocket), jackshaft mounts, engine and idler brackets, cradle, torque arm, SAE B plate, tank stand (all fabricated)
- Spare connecting link, chain lube
- Load-cell rod ends (3/8-24 UNF), trunnion shaft stock
- Hose whip guards, chain and coupling shield
- Proportional relief valve and PWM driver (upgrade)
- Spare filter element and filter gauge

## Circuit order

Nodes:

- **10 gal tank**: 2 in suction port
- **Strainer and ball valve**: 100 mesh, 2 in, open before start
- **Dynamic 70 cc pump**: 1,000 rpm at 4,000 engine rpm, 18.5 gpm
- **Pressure tee**: Transducer, gauge with snubber
- **Safety relief**: 2,750 psi, fixed
- **Load valve**: Sets pump torque, floor 725 psi
- **Return filter**: 25 micron, 55 gpm, bypass
- **Air-to-oil cooler**: 12 V fan, 10 A; 65 psi bypass check
- **Return diffuser**: Below oil level

Flow:

- 10 gal tank -> Strainer and ball valve
- Strainer and ball valve -> Dynamic 70 cc pump (Flooded inlet)
- Dynamic 70 cc pump -> Pressure tee (SAE-16 to hose)
- Pressure tee -> Safety relief
- Pressure tee -> Load valve
- Safety relief -> Return filter (Overflow) [dashed]
- Load valve -> Return filter
- Return filter -> Air-to-oil cooler
- Air-to-oil cooler -> Return diffuser
- Return diffuser -> 10 gal tank

## Safety notes

- A thrown chain is a hazard. Fully enclose the chain and coupling, and lube the chain before every session.
- Check chain stretch before each session and replace the chain when it is worn; it runs far above its catalog horsepower rating.
- Overspeed response is to cut ignition and close the throttle. Never dump the load.
- Plumb the safety relief straight off the pump, ahead of any valve that can block flow.
- Never start the pump with the suction ball valve closed. Lock or tag it open.
- Set the safety relief on the bench to 2,750 psi and lock it.
- Warn at 65 C, shut down at 75 C. Turn the cooler fan on before the first run and leave it on between runs.
- Pressure above the pump's 2,300 to 2,600 psi continuous range, up to 2,750, is for short runs only.

## Delivery by seller

| Seller | Items | What the pages say about delivery |
|---|---|---|
| Bailey Hydraulics (Knoxville TN) | Strainer, safety relief, return filter, JIC elbow, gauges | Ships Monday to Friday only; 95% of in-stock orders ship within 48 hours. No delivery date shown. RV42 load valve out of stock. |
| MROHub Direct | Load valve RV42-16S-50 | Stock and delivery not shown. |
| Surplus Center (Lincoln NE) | Pump | Current stock 12. No delivery estimate seen. |
| Voomi Supply | Coupling spider | Ships same day if ordered by 12 pm. |
| OneHydraulics (Houston) | Suction hose, return hose, barbs, bypass check valve | Hose usually ships same day; barbs 1-3 days; check valve usually ships within 5 days. |
| Process Hose and Equipment | 3/4 in pressure hose | Within 2 to 3 business days (ship timing, not arrival). |
| SpeedShopDepot | AKG fan cooler | 9 in stock. No delivery estimate seen. |
| Ave Petroleum | Oil, three pails | Ships in 1-2 business days. |
| Nassau National Cable | 2 in ball valve | In stock; lead time 1 to 6 business days. |
| Sadler Power Train | Pump-side hose barb | In stock; no delivery estimate. |
| Power Motion, Red Boar, Locate Ball Bearings, solidtoolshop, Moro | Sprockets, chain, idler, L150 hub | Prices only; no delivery estimate seen. |
| eBay sellers, TryBeepBeep, PGN, San Diego Scale, DATAQ, Blackhawk | Tank, shaft and hub, bearings, load cell, sensors, alternate tank | No delivery estimate seen. TryBeepBeep lists free shipping. |
