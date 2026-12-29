# Random-Tone Echo Caliper That Sizes Any Syringe and Checks Dextrose for Newborn Infusion

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Medical Devices](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=medical-devices)

---

### Why We Invented This Technology
Docket: open problem #12361 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
A syringe pump is only as accurate as its knowledge of the syringe bore. This open design measures that bore on every loaded syringe. Small ultrasonic elements send about 1,000 randomly spaced tones through the barrel. Each wall and the liquid rotate the tone phases, which is exactly the "binding" operation of hyperdimensional computing, so the syringe itself computes a hypervector. A resonator network factors it into wall and bore delays. Two independent bore estimates, one from geometry and one from the declared fluid's sound speed, must agree before infusion starts. Agreement calibrates any brand to an estimated ±0.75% flow error. Disagreement exposes a wrong dextrose strength. Estimated parts and assembly cost is US$172.

## Background & Prior Work
Commercial pumps look bore up by brand. [WO2014089008A2](https://patents.google.com/patent/WO2014089008A2/en) derives it from an outside measurement minus a typical wall. [EP0374618A1](https://patents.google.com/patent/EP0374618A1/en) times ultrasound across a peristaltic hose. Neither excerpt shows hypervector factoring or a two-route bore and fluid check. [AutoSyP](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5062807/) reports −2.3% ± 1.9% error at 3–60 mL/h.

**Incumbent and margin:** against the electronic syringe pump, this design should cut flow error about 2.7–6.7-fold and add a dextrose-strength check that standard pumps lack.

*Basis: typical electronic pumps miss their set rate by 2–5% (AutoSyP paper); this design's budget is ±0.75% (estimate); 2/0.75 = 2.7 and 5/0.75 = 6.7.*

Where no pump works, the practical alternative is a gravity drip, which has no closed-loop rate control.

## Competitive Landscape & Strategic Edge
Major pump makers (B. Braun, BD, Fresenius Kabi) rely on validated syringe lists, which tie hospitals to particular brands. Low-cost academic pumps simplify the drive but still need a known bore. The blind spot is treating syringe geometry as data to be stored rather than a quantity to be measured. A second blind spot is that pumps trust the label: a perfectly accurate pump will deliver 50% dextrose at the rate meant for 10%. One acoustic scan addresses both. The hardware suits low-cost production because the tone generator and mixers follow the architecture of inexpensive open-source network analyzers, not medical imaging electronics. Every part has a generic substitute, so local repair is realistic.

## Core Concept
**Layout.** A stepper gearmotor turns a 2 mm-lead screw that pushes the plunger through a two-way flange clip, which prevents siphoning. A magnetic strip encoder reads carriage position, and a load cell reads force. The barrel rests in a separate clamp and passes through two measuring stations. Station N sits 8 mm behind the nozzle shoulder. Station F slides on a rail, and the nurse places it just ahead of the stopper; the strip records its position. Each station holds two orthogonal pairs of hard anvils, whose gap (0.5 µm-resolution magnetic encoder) gives outside diameter. Beside each anvil sits a 5 MHz piezo element, 1 mm wide and 6 mm long, behind a 1.5 mm silicone pad wiped damp for coupling. There are eight elements in total.

**Cancelling squeeze.** Thin barrels flatten under load. For a 50 mL barrel, ring theory predicts about 57 µm of flattening from 0.5 N on one axis. Loading both axes equally cancels nearly all of it (coefficients 0.149 and 0.137), leaving about 5 µm. Area is therefore A = (π/4)·D₁·D₂, using both bore axes.

**The syringe as a hyperdimensional binder.** Draw K = 1,024 tones fₖ at random from 3–7 MHz and store the list. Send them one at a time (1 ms each) and record the complex echo with a mixer and a kilohertz-rate converter. A round-trip delay t multiplies tone k by

zₖ(t) = exp(−i2πfₖt)

This is fractional power encoding: delays add when vectors multiply elementwise (⊙). The echo is a bundle of bound products:

s = h ⊙ [r₁z(tₚ) + r₂z(tₚ)⊙z(t_w) + r₃z(tₚ)⊙z(t_w)⊙z(t_b) + …]

Here h is the instrument response, measured on a built-in reference pin, and tₚ, t_w and t_b are the pad, wall and bore delays. Random tone spacing prevents the false repeats that evenly spaced tones produce.

**Factoring algorithm.**
1. Unbind h by multiplying by its conjugate, then flatten the amplitude.
2. Build three codebooks at 50 ns steps: pad 2.5–3.5 µs (21 entries), wall 0.5–1.4 µs (19) and bore 5–40 µs (701).
3. Subtract templates for pad and wall reverberation.
4. Iterate a resonator network, for example ŵ ← g(W·Wᴴ(s ⊙ p̂* ⊙ b̂*)), with g normalizing each element to unit magnitude. Cycle through pad, wall and bore until stable. This uses 741 codevectors to search about 280,000 combinations.
5. Refine the three delays by Gauss–Newton phase fitting to about 1 ns, equivalent to 1.3 µm of wall or 0.75 µm of bore.
6. Restart from new initial vectors if the reconstructed vector's cosine similarity to s is below 0.9. Refuse the syringe after three failures. An adhesive label appears as an extra layer and prompts repositioning.

**Two routes to one bore.**
- *Route A (geometry):* D_A = OD − (t_w1 + t_w2)·c_wall/2, with polypropylene c_wall ≈ 2,600 m/s ±1.5%. The wall is a small fraction of the diameter, so the speed error is diluted.
- *Route B (fluid):* D_B = t_b·c_fluid(T)/2, where c_fluid comes from a table for the nurse's declared fluid, corrected by a barrel thermistor accurate to ±0.5 °C.

Estimated area errors are:

| Syringe | Bore | Route A | Route B | Fused |
|---|---|---|---|---|
| 1 mL | 4.7 mm | ±1.26% | ±0.5% | ±0.46% |
| 10 mL | 14.7 mm | ±0.46% | ±0.5% | ±0.34% |
| 50 mL | 26.7 mm | ±0.36% | ±0.5% | ±0.29% |

The routes are fused by inverse variance. Breast milk varies too much for Route B, so it uses Route A alone in syringes of 5 mL or larger (±0.51%).

**Closure interlock.** If |D_A − D_B|/D exceeds 0.6% (10 mL and larger) or 1.3% (1 mL), with interpolated limits between, infusion is blocked. Dextrose raises sound speed by roughly 3 m/s per g/100 mL (recalled approximation, to be tabulated). Loading D50 as D10 therefore shifts Route B by about 8%, an unmistakable alarm. D5 loaded as D10 shifts it about 1%, detectable in syringes of 10 mL and larger. Dilute antibiotics barely change sound speed, so their identity is **not** checked.

**Drive rule.** Bore is interpolated linearly between stations to capture mold taper. Carriage speed is

v = Q/A(x) + (dF/dt)/k

where k is the stopper and drive stiffness measured during priming to waste. Priming continues until force plateaus, removing backlash. A stored once-per-turn map corrects screw error to about ±7 µm. The pump refuses any combination below 1.7 mm/h. Thus 0.1 mL/h requires a syringe of 3 mL or smaller, while a 50 mL syringe at 60 mL/h moves at 107 mm/h.

**Watching during infusion.** Every minute the stations rescan. The load-time hypervector is rebound with z(Δt_b) to account for temperature, then compared with the new scan by one inner product. A sudden drop signals a bubble at the station, a shifted syringe or the stopper arriving at F. That arrival occurs at a known position, so it independently confirms that the stopper followed the drive.

## Physics & Logical Feasibility
Combining bore (0.46%), residual taper and ovality (0.3%), screw lead (0.2%) and stopper creep (0.4%) by root-sum-square gives ±0.71% for 1 mL, ±0.64% for 10 mL and ±0.74% for milk in 5 mL. All are estimates, averaged over one hour at the slowest speeds. Impedance mismatch gives usable echoes: about 0.37 at pad–wall and 0.20 at wall–liquid. The diametral ray is a stationary path; its constant phase offset is calibrated with three water-filled reference tubes.

At 100 kPa occlusion plus friction, a 50 mL syringe needs about 90 N, or under 3 mW of mechanical power. Allowing 1 W electrical, a 21.6 Wh pack at 90% efficiency runs 19 hours. Estimated weight is 1.1 kg. Hyperdimensional computing handles calibration and supervision; the screw still meters flow.

## Implementation Readiness & Key Constraints
All parts exist commercially. The proposed path, performed by an engineering team, is:
- **Months 0–6:** bench station; test at least ten syringe brands against pin-gauged bores.
- **Months 6–12:** integrated pump; gravimetric flow testing following IEC 60601-2-24 methods.
- **Months 12–24:** usability, electrical safety and environmental testing, plus supervised clinical evaluation.
- **Months 24–36:** regulatory filing and production transfer.

Estimated development cost is US$4–8 million, far below the ceiling.

The hardest tasks are repeatable dry coupling at 0.5 N, echo quality in 1 mL barrels and polypropylene sound speed across brands and temperatures. The first gate is simple: bore error must stay within the table above on unseen brands. If it fails for 1 mL syringes, a 10 MHz element is the first alternative.

## Utility & Purpose
Sick and preterm newborns may need only a few milliliters per hour, so small absolute errors matter. This pump lets a district hospital use whatever syringe is in the storeroom to deliver maintenance fluids, dextrose, antibiotics and slow milk feeds. Nurses load the syringe, slide station F, name the fluid and enter the rate. No brand menu exists to select wrongly. The strength check targets a serious mistake: hypertonic dextrose given at a dilute rate. Immediate beneficiaries are newborn units that now depend on gravity drips, burettes or hand pushes, and hospitals whose donated pumps sit idle for want of approved syringes.

## Potential Applications & Impact
The measuring station could be separated from the pump and used as a pharmacy checker, a retrofit gauge for existing pumps or an incoming-quality tool for syringe manufacturers. Laboratories could use it to make inexpensive syringe pumps traceable without weighing. Older children, obstetric magnesium infusions and veterinary care are plausible later uses, each needing its own validation.

More broadly, the design shows that a swept-tone measurement of a layered object already is a hyperdimensional vector, needing no artificial encoder. The same factoring could apply to pipe-wall inspection, tubing extrusion or layered packaging. If adopted widely, measured geometry could replace brand lists and weaken the commercial tie between pumps and disposables.

## Market/Adoption Feasibility (If Applicable)
Estimated unit cost at volumes of several thousand:

| Item | US$ |
|---|---|
| Tone board | 18 |
| Eight piezo elements | 16 |
| Encoders and strip | 34 |
| Controller and display | 14 |
| Motor, screw, rails | 24 |
| Load cell | 5 |
| Battery and charger | 16 |
| Housing and anvils | 20 |
| Assembly and test | 25 |
| **Total** | **172** |

A US$280 selling price leaves US$108 for overhead, warranty and distribution, below the US$300 ideal in the [UNICEF/NEST360 product profile](https://nest360.org/wp-content/uploads/2026/03/TPP-Final-Report_v1.2-1.pdf). Silicone pads are replaceable wear parts. Barriers are regulatory approval, procurement habits and technician training.

## Risk & Counterarguments
A skeptic may say conventional matched filtering could extract the same delays. That is partly true: accuracy comes from acoustics and mechanics, while hyperdimensional factoring offers compact search, graceful tolerance of lost tones and one-step supervision. Bubbles, dry pads or labels can block a scan, so the pump must refuse rather than guess. A narrow blind zone remains, because dextrose errors below roughly 3–4 g/100 mL (8 in 1 mL syringes) may pass. Staff must not treat a passed check as drug verification. Stopper sticking can still cause short pulses at 0.1 mL/h. Infusion pumps are regulated life-critical devices; independent occlusion, over-rate and power-loss alarms remain mandatory, and open plans must not be used clinically without certification.

## Open Questions & Future Research Directions
Priority questions are how much wall sound speed varies between brands, how bore tapers along real barrels and whether polycarbonate or glass syringes need separate codebooks. Sound-speed tables are needed for neonatal dextrose–electrolyte mixtures at 20–40 °C. Researchers should compare resonator factoring with matched filtering and sparse spectral estimation at equal tone counts, and determine how few tones suffice. Attenuation, which this design flattens away, might help distinguish milk or lipid from clear fluids. A future version could solve for wall speed directly when a trusted fluid is loaded, building an anonymous open record of syringe geometry by brand and batch.

## Novelty Threshold Justification
**Medium Novelty**, a cross-domain synthesis. The closest art is [EP0374618A1](https://patents.google.com/patent/EP0374618A1/en) (ultrasonic bore timing on pump hose) and [WO2014089008A2](https://patents.google.com/patent/WO2014089008A2/en) (syringe bore from outside size minus typical wall). Ultrasonic bore measurement alone is therefore not claimed as new. New relative to them, as far as the search excerpts show, are: random-tone transmission in which the barrel physically binds delay hypervectors, factored by a resonator network; closure between geometric and fluid-speed bores that both sets the flow constant and blocks wrong dextrose strength; and equal orthogonal loading that cancels barrel flattening. [Residue hypervector work](https://arxiv.org/pdf/2311.04872) supplies decoding theory, not this device. Full patent claims were not reviewed.

## References & Prior Art Checks
- [WO2014089008A2](https://patents.google.com/patent/WO2014089008A2/en), Syringe characterization
- [EP0374618A1](https://patents.google.com/patent/EP0374618A1/en), Infusion pump
- [US20120035535A1](https://patents.google.com/patent/US20120035535A1/en), ultrasonic tube sensing
- [US 12343500](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12343500), Ultrasonic infusion monitor
- [arXiv 2311.04872](https://arxiv.org/pdf/2311.04872), residue hypervectors
- [AutoSyP](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5062807/)
- [Screw-mechanism neonatal pump](https://pmc.ncbi.nlm.nih.gov/articles/PMC12449876/), 0.38% ± 1.62% error
- IEC 60601-2-24 (recalled)

**Prior art searched:** (three searches; excerpts only)
1. "syringe pump ultrasonic transducer measure syringe barrel inner diameter wall thickness time of flight calibrate flow rate any syringe patent": used WO2014089008A2, EP0374618A1, US20120035535A1, US 12343500.
2. "hyperdimensional computing fractional power encoding resonator network ultrasound echo delay stepped-frequency phasor hypervector thickness measurement": used arXiv 2311.04872; no result combined these fields.
3. "low-cost neonatal syringe pump any syringe brand price US$ flow accuracy low-resource hospitals gravity infusion error comparison commercial pump cost": used AutoSyP, PMC12449876, UNICEF/NEST360 profile.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/random-tone-echo-caliper-that-sizes-any-syringe-and-checks-dextrose-for-newborn-infusion)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-random-tone-echo-caliper-that-sizes-any-syringe-and-checks-dextrose-for-newborn-infusion)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-random-tone-echo-caliper-that-sizes-any-syringe-and-checks-dextrose-for-newborn-infusion)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Random-Tone-Echo-Caliper-That-Sizes-Any-Syringe-and-Checks-Dextrose-for-Newborn-Infusion.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Random-Tone-Echo-Caliper-That-Sizes-Any-Syringe-and-Checks-Dextrose-fo.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Random-Tone-Echo-Caliper-That-Sizes-Any-Syringe-and-Checks-Dextrose-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/krQzD2kpeuVRhMxGNHwoTStsvOVDBRWAr2wboELomVs)
- [View Implementation Guide on Arweave](https://arweave.net/q9sKLIK7r_3sCUCZzu_KvVfm7NlAw3FAJvuL_GV7_vI)

**Suggested Citation:**
> Unpatentable.org (2026). *Random-Tone Echo Caliper That Sizes Any Syringe and Checks Dextrose for Newborn Infusion.* Defensive Publication Series.
> https://unpatentable.org/innovation/random-tone-echo-caliper-that-sizes-any-syringe-and-checks-dextrose-for-newborn-infusion

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Medical Devices",
  "published": "2026-12-29",
  "arweave_main_tx": "krQzD2kpeuVRhMxGNHwoTStsvOVDBRWAr2wboELomVs",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "q9sKLIK7r_3sCUCZzu_KvVfm7NlAw3FAJvuL_GV7_vI",
  "value_unlocked": "$0.6B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
