# Hand-Spun Grain Destoner with Rippled Track, Speed-Telling Reed and Magnetic False Stones

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Agriculture & Food Systems](https://unpatentable.org/innovation/?domain=agriculture-food-systems)
**Subdomain:** [Community-Scale Integration](https://unpatentable.org/innovation/?domain=agriculture-food-systems&subdomain=community-scale-integration)

---

### Why We Invented This Technology
In homes that buy loose or locally milled rice, beans and lentils, someone, usually a woman or girl, spreads the grain on a tray and picks out small stones before cooking. One missed stone can crack a tooth where dental care is often unaffordable. My rough estimate, not a survey figure, is 200 million households (about 1 billion people) spending around 5 minutes a day, or roughly 17 million hours daily. My one search found no household data on time spent or tooth injuries, so both need checking. The best current options are factory-cleaned packaged grain, which costs more; mill destoners, which many small mills and market sellers lack; and tray winnowing or swirling in water, which take skill, wet the grain and can miss stones close to grain size. A [US bean-cleaning patent](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4340143) describes the same difficulty in bulk beans: screening leaves some stones behind, and hand sorting is laborious and misses them because they are so sparse. If nothing changes, the poorest buyers keep paying in time, eye strain and broken teeth, and local farmers' grain keeps losing buyers to cleaner packaged or imported grain.

### The Innovation
## Abstract
This open design is a power-free, dry destoner for homes, market stalls and small mills. Turning a lidded dish by hand rolls a rippled ring over three fixed rollers. One motion therefore creates two fields: about 40 Hz vertical vibration, which loosens the grain, and a gentle outward pull. Dense stones sink and creep into a shuttered rim gutter while clean grain pours off. A tuned steel reed rattles only at a working speed, so nobody has to judge it. Recoverable magnetic "false stones" teach each user how many turns their own grain needs. The target is 1 kg in 40 turns, about 54 seconds. Separation performance is a design estimate and needs bench testing.

## Background & Prior Work
Most households pick stones by eye or winnow; some swirl and decant in water. Powered destoners use air and inclined vibrating decks. [US 5,769,238](https://patents.google.com/patent/US5769238A/en) covers bean destoning and discusses earlier wet grooved pans. [US 4,457,746](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4457746) separates dry, grain-type feed in a spinning, vibrating bowl. [US 881,013](https://patents.google.com/patent/US881013) spins an ore bowl and jolts its shaft by cam from one drive train, with dry feed as an option.

Spinning plus vibration is therefore not claimed as new. This design differs in its low-spin operating window, retained gutter charge, reed-validated turn count and false-stone calibration.

**Incumbent and margin:** against hand-picking at about 300 seconds, the target is about 80 seconds including handling, nearly 4x faster (estimate), with no reliance on eyesight.

## Competitive Landscape & Strategic Edge
Industrial destoners serve mills with electricity and steady throughput. Optical sorters serve large processors. Pre-cleaned packaged grain costs more and bypasses people who buy loose grain. Winnowing trays are nearly free but demand skill, and water-based methods wet the grain.

The blind spot is treating the operator as either a motor or an inspector. This design inverts four assumptions:

- The user does not hunt for stones; stones travel to a known place.
- The user does not judge speed; the reed does.
- The discharged fraction is clean grain, while the dirty fraction stays inside.
- The machine is not factory-tuned for every grain; users tune it by deliberately adding harmless fake stones.

## Core Concept
**Structure.** A stationary base, ballasted with sand or mortar to at least 2 kg, carries three 12 mm diameter rollers spaced 120° apart at 110 mm radius. A lidded annular dish (inner radius 60 mm, outer radius 135 mm, wall height 70 mm, empty moving mass about 0.45 kg) turns on a central spindle that also lets it slide vertically by about 3 mm. A soft spring presses the dish down with 20 N. Under the dish is a reversible hard-plastic or steel ring with a sinusoidal ripple. The user turns an elastomer-mounted knob 80 mm off-centre. Four thin radial vanes make the grain rotate with the dish.

**Gyro-acoustic coupling.** For N ripples, amplitude h (half of peak-to-peak), radius r and n turns per second:

- Vibration frequency: f = N·n
- Vibration strength: Γ = h(2πNn)²/g
- Outward pull relative to gravity: Fr = (2πn)²r/g
- Ratio: Γ/Fr = hN²/r

Turn speed cancels from the ratio, so moulded geometry fixes the balance between loosening and outward drift. The useful design window is hN²/r of 9–18, Γ of 2.5–4.5 and Fr of 0.15–0.35. This is deliberately gentle: high-spin concentrators pin material to the wall, whereas here the bed must stay mobile. N must be a multiple of three so that all rollers climb together and the dish heaves without rocking.

| Ring face | N | h | Frequency at 0.74 turn/s | Γ |
|---|---|---|---|---|
| Rice and lentils | 54 | 0.54 mm | 40 Hz | 3.5 |
| Beans | 36 | 1.1 mm | 27 Hz | 3.1 |

At this speed Fr is about 0.27 at 120 mm radius. The tightest valley on either face has a radius of about 7.7 mm or more, so a 6 mm radius roller can follow it. The spring must exceed (Γ−1) × dish mass × g, which is 14 N at the top of the rice window; 20 N gives margin.

**Stone path.** One kilogram of rice forms a bed averaging about 27 mm deep. Quartz has a density near 2.65 g/cm³, against roughly 1.3–1.45 for dry grain. In the agitated bed, stones the size of a grain displace lighter neighbours and sink. The floor slopes down toward the rim at 12°. Spin adds roughly another 12° of effective tilt, so stones at the floor are driven outward. The outer wall must be vertical or lean inward by up to 5°, never outward, because outward-leaning walls can reverse granular circulation and lift material at the rim. The floor should be smooth.

**Gutter with standing charge.** Beneath the outer floor lies a transparent gutter 14 mm wide and 10 mm deep, holding about 110 mL. A twist ring opens or closes slots 14 mm wide. The lands between slots are roof-shaped so stones cannot rest on them, and a soft silicone lip prevents grain from being sheared.

The first batch fills the gutter with about 90 g of grain. This charge is *not* emptied after each batch. With the slots open, arriving stones replace grain in the vibrating gutter. With them closed, all grain above can be poured out. Successive batches enrich the same charge with stones, so grain is not lost with every batch. The gutter is emptied when it looks half full of stones, or when the grain type changes.

**Reed as speed gate.** A 0.3 mm thick spring-steel cantilever on the dish, 78 mm long for the 40 Hz face, resonates with the ripple. A stop about 4 mm from its tip makes it rattle near 36–44 Hz, equivalent to 0.67–0.81 turn/s. The bean face uses a 96 mm reed and a gap of about 8 mm. Final gaps are set on the bench. The rule is simple: *only rattling turns count*. Each turn delivers a fixed number of vibration cycles (54 or 36), so within this window the turn count is a practical measure of treatment dose. A mechanical click counter is optional.

**False stones and human-in-the-loop learning.** Ten brightly coloured beads have steel cores and food-safe shells. With about 18% steel by volume, bead density is about 2.4 g/cm³, slightly *lighter* than quartz and so a harder test. Beads are 4 mm for rice and lentils (core about 2.3 mm) and 8 mm for beans. A magnet in the knob recovers them.

Calibration for a new grain:

1. Load up to 1 kg, scatter ten beads through it, and open the gutter.
2. Turn T = 40 rattling turns, stop, and close the gutter.
3. Pour out the grain and sweep it with the magnet.
4. If any bead is found, set T = T + 10 and repeat.
5. If none is found, account for all ten in the gutter. After three clean trials in a row, optionally try T − 5.
6. Adopt the lowest T with three clean trials, then add 25%. Mark it on the dial.

No calibration batch is eaten until ten beads are counted. Thirty recoveries from thirty beads support a bead-capture rate of about 90% or higher at 95% confidence; more trials tighten that bound. Everyday batches use no beads. A village mill can post learned settings for local varieties, which users can verify themselves.

**Everyday use.** Fill, open, turn until the count is reached, stop, close, pour. For higher assurance, run the poured grain twice.

**Optional mill version.** Grain enters at the hub and clean grain overflows continuously from an upper lip. This raises throughput, but fast-moving grain could carry stones past the gutter, so the batch version is the primary embodiment.

## Physics & Logical Feasibility
At 40 Hz the peak floor speed is about 0.14 m/s. Agitating 1 kg takes roughly 1.5–3 W and rolling friction about 2 W, giving a knob force near 12 N. Lifting the dish and compressing the spring takes about 0.04 J per ripple against about 0.15 J of rotational energy, so the loaded dish carries itself over each crest with modest speed variation.

A stone starting at the surface near the rim must sink about 43 mm. Forty turns take 54 seconds and deliver 2,160 cycles, so the worst-case path (sinking, then crossing the 75 mm floor) requires average progress near 0.05 mm per cycle. This is plausible but is the critical unproven assumption. The grain must be dry and free-flowing. Stones much larger or smaller than the grain should first be sieved out, because size effects can oppose density sorting.

## Implementation Readiness & Key Constraints
All parts use existing moulding, stamping or 3D-printing methods. A sensible roadmap is:

- **Months 0–3:** printed rig; measure bead and real-stone capture against turns, load, ripple height and wall angle.
- **Months 3–8:** test rice, lentils and several beans; tune reeds and slots; run blind trials with novice and low-vision users.
- **Months 8–14:** food-contact, wear and drop testing; pilot tooling.
- **Months 14–24:** local assembly and village-mill pilots.

An estimated $0.5–2 million would cover this, well below the $10 million ceiling. The proposed release gate is at least 95% removal of grain-sized quartz in one pass, and at least 99% in two. The main challenges are bed convection, slot jamming, ripple wear and noise. If the capture target fails, reduce the load to 0.5 kg before adding complexity.

## Utility & Purpose
The device addresses a daily burden borne by an estimated 200 million households: about 300 seconds of visual picking, with cracked teeth when a stone is missed. It keeps grain dry, so sellers can clean stock before sale and families can clean a larger batch for storage. The rattle and turn count make routine operation possible for older people and those with poor sight; coloured beads and gutter inspection are occasional tasks that someone else can help with. Immediate users include home cooks, loose-grain sellers, school kitchens, food banks and small mills. Three 1 kg batches should take about four minutes, including handling (estimate).

## Potential Applications & Impact
The same architecture could remove soil pebbles from seed lots, clean spices and coffee, or sort dry materials that differ in density but not size. Each use needs its own ripple face and matched beads. Laboratories could use the hand-spun platform as an inexpensive instrument for studying vibrated, rotating granular beds.

The wider contribution is a pattern for community equipment: a passive signal confirms correct operation, a countable action measures dose, and a safe, recoverable challenge test teaches the setting. Pedal threshers, seed cleaners and hand mills could adopt it. Shared settings would let communities improve performance without electronics or proprietary calibration. If sellers can demonstrate cleaning with false stones in front of buyers, stone-free loose grain also becomes a visible, checkable quality.

## Market/Adoption Feasibility (If Applicable)
Estimated material and assembly cost is $5–9 per household unit at volume, with a retail target of $12–18. That is still significant for low-income homes, so shared ownership is the better starting point: one unit at a market stall or mill can serve many families. The base can be ballasted locally, which reduces shipping weight. Rollers, reeds, springs and ripple rings should be replaceable, with drawings published openly. Adoption barriers are upfront price, noise, storage space and trust. The false-stone demonstration addresses trust directly, because buyers see hidden test stones recovered from their own grain rather than relying on a label.

## Risk & Counterarguments
Stone capture may be slower than estimated, or circulation may lift some stones back up. Hard mud lumps are closer to grain in density and will be captured less reliably. No density separator guarantees zero stones, so labels must not promise it. A lost bead would itself be a dental hazard; the ten-bead count, magnet sweep and batch hold are mandatory. Wear could release plastic fragments, favouring steel rings and an enclosed track outside the food space. Critics may see an obvious combination of known spinning and vibrating separators; the operating window and learning loop are the distinguishing features. Food-contact rules apply, and freedom to operate has not been assessed.

## Open Questions & Future Research Directions
The first question is how capture varies with turns for each grain, load and stone shape. Does treatment dose scale with turns across the full rattling window, or is a narrower band needed? How closely do 2.4 g/cm³ beads predict capture of angular quartz, flat stones and mud? At what stone content does the gutter charge stop exchanging efficiently? Larger dishes should keep Γ and Fr constant, which means turn speed falls with the square root of radius while hN² rises in proportion to radius; this needs checking for mill sizes. Pulsed or reversing rotation and asymmetric ripples may speed outward travel.

## Novelty Threshold Justification
**Medium Novelty.** The closest art found is [US 881,013](https://patents.google.com/patent/US881013), where one drive train both spins and jolts an ore bowl, and [US 4,457,746](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4457746), a dry spinning, vibrating separator. Only search excerpts were reviewed, not full claims. The feature believed new is the closed combination of four elements: a perimeter ripple ring with hN²/r set to 9–18 for low-spin destoning; a reed that validates each turn as a dose unit; a shuttered gutter whose grain charge is retained and progressively enriched; and density-matched magnetic false stones that let users learn the required dose. No search result showed this combination.

## References & Prior Art Checks
- [US 881,013, Ore-concentrator](https://patents.google.com/patent/US881013)
- [US 4,457,746, Apparatus for centrifugal separation](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4457746)
- [US 5,769,238, bean and pea destoning](https://patents.google.com/patent/US5769238A/en)
- [US 5,375,720, dry air-pulsed density separation](https://www.freepatentsonline.com/5375720.html)
- Knight, Jaeger and Nagel, *Physical Review Letters*, 1993, granular convection (recall)
- Hong, Quinn and Luding, *Physical Review Letters*, 2001, reverse Brazil-nut effect (recall)

**Prior art searched:**
1. "hand-operated manual destoner remove stones from rice beans lentils no electricity rotating vibrating pan patent". Used: US 5,769,238.
2. "patent rotating bowl dry separator undulating cam track rollers vertical vibration from rotation centrifugal density separation heavy particles peripheral groove granular". Used: US 4,457,746.
3. "hand crank dry gold concentrator OR grain cleaner bowl turned over wavy cam ring rollers, rotation itself produces vertical vibration, waterless density separation, US 4457746 similar patents". Used: US 881,013 and US 5,375,720.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/hand-spun-grain-destoner-with-rippled-track-speed-telling-reed-and-magnetic-false-stones)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-hand-spun-grain-destoner-with-rippled-track-speed-telling-reed-and-magnetic-false-stones)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-hand-spun-grain-destoner-with-rippled-track-speed-telling-reed-and-magnetic-false-stones)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Hand-Spun-Grain-Destoner-with-Rippled-Track-Speed-Telling-Reed-and-Magnetic-False-Stones.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Hand-Spun-Grain-Destoner-with-Rippled-Track-Speed-Telling-Reed-and-Mag.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Hand-Spun-Grain-Destoner-with-Rippled-Track-Speed-Telling-Reed-and-M.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/cRtfk-IGNOUEsw4_9st4YuL0znLrzQ5RtSnG6uUGJkc)
- [View Implementation Guide on Arweave](https://arweave.net/sjPmsrHOxbg4NOHzbESD4-_1cxCFTTniv9sb4tKFLEk)

**Suggested Citation:**
> Unpatentable.org (2026). *Hand-Spun Grain Destoner with Rippled Track, Speed-Telling Reed and Magnetic False Stones.* Defensive Publication Series.
> https://unpatentable.org/innovation/hand-spun-grain-destoner-with-rippled-track-speed-telling-reed-and-magnetic-false-stones

---

```json
{
  "domain": "Agriculture & Food Systems",
  "subdomain": "Community-Scale Integration",
  "published": "2026-12-27",
  "arweave_main_tx": "cRtfk-IGNOUEsw4_9st4YuL0znLrzQ5RtSnG6uUGJkc",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "sjPmsrHOxbg4NOHzbESD4-_1cxCFTTniv9sb4tKFLEk",
  "value_unlocked": "$0.06B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
