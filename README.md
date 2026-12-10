# Snag Maps - Pre-Home Inspection (The Snag Tag)

Visual home screening maps for buyers. Installable phone and computer app (PWA). Works offline after the first visit. All record data stays on the device. Same Snag Maps layout and looks as Beneath the Surface and Saudi Schools, with its own Sandstone colours.

Colours (Sandstone): paper #F8F6F1 (stone white), ink #2B2B2E (charcoal), accent #1F7A78 (teal), tag fill #6CC3BE, soft #DDF0EE. Fix tags stay green #4E7A5C, amber #C2872E, red #A3342C.

## Build 1 (pilot) - 2026-12-08
- Cover: six looks (See it, Walk it, Fix it, File it, Hand it on, Ask it). Ask it replaces the schools Talk it, because buyers ask the seller instead of running a toolbox talk.
- Your home: house plan with 18 zone tags in walk order (H01-H18) (19 from Build 3). H02 Roof & Gutters ready; the rest show "Soon".
- Free 5-Minute Blind Spot Check: the 10 approved checks from the original Pre-Home Inspection, one at a time, feedback and Snag Spot straight away, Back and Restart, result with links to zone maps.
- Map H02 Roof & Gutters: cut-away house with 17 spots, measure "where the rain goes" (downpipe 1.5 m (5 ft), ground fall 152 mm in 3 m (6 in in 10 ft), IRC R801.3 and R401.3 as a guide), rain log, 17 green, 12 amber, 12 red jobs, 8 seller questions and 6 papers to ask for, rules for South Africa, UK, US and everywhere else, 22 sources.
- Buyer view and HSE view (HSE adds why, rules and sources).
- Property report (2 pages): counts, not a score. Blind spot result included. Closes with: "These are the issues identified during your screening. Use them to guide further investigation and professional assessment before making your decision."
- Tested: 15 pages in both views, 55 function tests passed (blind spot, spots, add to file, grades, auto re-check, measure maths and conversions, fix ticks, ask flags, report counts, reload, backup and restore, unsafe text escaped, zone tags), offline service worker registers, all icons load, no errors, no em dashes.

## Build 2 - 2026-12-08
- Map H03 Outside Walls: 17 spots (cracks, window corners, lintels, extension joins, bulging walls, render, brick, DPC, air bricks, damp, streaks, timber, old paint, pipes, cement panels, fresh filler, paving gaps). Measure: crack width (BRE Digest 251 bands). Crack monitor log. Rules SA, UK, US, everywhere else. 16 sources.
- Map H04 Garden & Drainage: 16 spots (ground slope, DPC clearance, pooling, drains, downpipes, retaining and boundary walls, trees, roots, wood on soil, termite mud tubes, decks, septic tank, electric fence, sheds, outdoor power). Measure: ground below the damp-proof course (SANS 10400-H, 150 mm (5.9 in)). Rain log. 21 sources.
- Map H13 Loft & Roof Space: 17 spots (safe access, daylight, timbers, stains, underlay, insulation depth, damp insulation, vermiculite, eaves vents, fan ducts, water tank, water heater, cables, stored items, pests, woodworm, chimney). Measure: insulation depth (Energy Saving Trust 270 mm (10.6 in)). Loft look log. 20 sources.
- Reused checked facts from the Beneath the Surface maps where they matched; new facts each name their source (US EPA lead and vermiculite, Energy Saving Trust, SA Electrical Machinery Regulations 2011, US EPA septic).
- Tested: 42 pages in both views, 55 + 27 function tests passed (crack bands and inches, DPC and insulation results, logs, every pin opens its card, report counts across 4 zones, clearing one map keeps the others), no errors, no em dashes. Offline cache bumped to v2.

## Build 3 - 2026-12-10 (all zones)
- 15 new maps, so all 19 zones are ready: H01 Street & Approach, H05 Garage & Driveway, H06 Pool & Outdoor Water, H07 Front Door & Entrance, H08 Living Areas, H09 Kitchen, H10 Bathrooms, H11 Bedrooms, H12 Stairs & Landings, H14 Laundry & Utility, H15 Electrics, H16 Water & Hot Water, H17 Heating & Cooling, H18 Papers & History, and new H19 Area & Running Costs (added at her request: area, neighbours, services, official crime figures, rates, levies, bills, insurance, transfer costs, upkeep; ask and record only, no affordability advice).
- Each map: own drawing with 11-17 numbered spots, measure or check, log, fix jobs, ask questions and papers, rules (SA, UK, US, everywhere else), sources.
- Measures: pool fence 1.2 m (48 in) (US CPSC guidelines); entrance step riser 196 mm (7 3/4 in) and stair handrail 864-965 mm (34-38 in) (IRC R311.7/R312); humidity below 60% (US EPA); smoke alarm 3 m (10 ft) from the cooker (NFPA); hot water 49 C (120 F) (US CPSC); escape window sill 1118 mm (44 in) (IRC R310); electrical certificate age (SA 2 years at transfer, UK EICR 10 years); heater clearance 0.9 m (3 ft) (US Fire Administration). Yes/no checks for street, garage, laundry, water meter, papers and area.
- New sources include IRC R302.5.1, R308, R310, R311.7.2, US CPSC (pools, garage doors, scalds, generators), SA Property Practitioners Act s67 disclosure, SA National Building Regulations Act s4, SAPS crime statistics, police.uk, UK EPC.
- Home page: 19 zone tags (H19 on the street); report covers all 19 zones.
- Tested: 177 pages in both views with no overflow; 55 + 27 + 96 function tests passed (every pin on all 19 maps opens its card, every measure and check gives the right result, cost log saves, all source keys exist, no undefined text, no em dashes, no buy or walk-away advice). Offline cache bumped to v3.

## Files
- index.html - the whole app
- manifest.webmanifest - install as an app
- sw.js - offline
- icon.svg and PNG icons - Sandstone colours
