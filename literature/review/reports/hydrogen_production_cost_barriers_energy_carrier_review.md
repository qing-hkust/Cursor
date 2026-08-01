# Literature review: Cost of hydrogen as an energy carrier and barriers to widespread use

**Focus:** Plant-gate and system-level **levelized cost of hydrogen** ($`\mathrm{LCOH}`$) across grey / blue / green pathways; what limits H₂ as a widely used **energy carrier** (not only as today’s chemical feedstock).

**Scope note:** Most current H₂ (~100 Mt/y class) is consumed in refining and ammonia/methanol—not as a general energy carrier. This note emphasizes production economics plus the storage, transport, infrastructure, efficiency, and demand-side barriers that block a broader “hydrogen economy.”

**Generated:** 2026-08-01  
**Method:** OpenAlex + Semantic Scholar + Unpaywall metadata; full-text reading of open reports/papers (IRENA 2020; Nature Energy 2024; *Science* net-zero review; Nature Communications infrastructure/mismatch studies; Abdin et al. energy-vector review). Exa MCP was rate-limited; Firecrawl CLI was not authenticated in this environment.

---

## Executive summary

| Pathway | Typical near-term plant-gate cost (illustrative) | Dominant cost drivers | Climate / credibility caveat |
|---------|--------------------------------------------------|------------------------|------------------------------|
| **Grey** (SMR / coal gasification, no CCS) | ~**USD 1–2.5/kg** in calm gas markets; much higher in 2022 gas spike (~4.8–7.8) | Natural gas / coal price | High CO₂; still >99% of dedicated production |
| **Blue** (fossil + CCS) | Often ~**USD 1.5–3.5/kg** (gas-price dependent); IRENA: green still **2–3×** blue on average (2020) | Gas price, capture rate, CCS cost & CO₂ transport/storage | Lifecycle GHG contested when methane leakage is included (Howarth & Jacobson 2021; Bauer et al.) |
| **Green** (renewable electrolysis) | Often ~**USD 3–9/kg** recently; best sites lower; IRENA: **2.2–5.2** (2020) with path to **<USD 2/kg** and eventually **<USD 1/kg** under aggressive scale-up | **Electricity price**, electrolyser CAPEX, utilization (FLH), WACC, stack lifetime | Additionality / temporal correlation rules can raise cost (Brandt et al., *Nat. Energy* 2024) |

**What limits widespread use as an energy carrier (not feedstock):**

1. **Production cost gap** — green H₂ is still typically several USD/kg above grey; electricity is the largest green cost share; electrolyser CAPEX and financing matter when renewables are cheap.
2. **Low volumetric energy density** — compression, liquefaction, or chemical carriers (NH₃, LOHC, synfuels) add large energy and capital costs; tube-trailer/pipeline adders can erase cheap remote production.
3. **Poor power-to-power round-trip** — commercial P2G2P often **~30%**; regenerative FC systems ~**40–50%** (Davis et al., *Science* 2018) → batteries win for short duration; H₂ competes mainly for **seasonal / hard-to-electrify** niches.
4. **Chicken-and-egg infrastructure** — pipelines, storage, offtake, and electrolyser manufacturing must scale together; Europe modeling shows network + storage buildout and blue lock-in risks (Kountouris *et al.*, Nat. Commun. 2024).
5. **Materials, durability, and critical minerals** (Ir, Pt for PEM; manufacturing scale for alkaline) constrain GW-scale electrolyser cost curves (IRENA; ACS Energy Lett. industrial AWE needs; *Chem. Rev.* PEM 2025).
6. **End-use fit** — consensus is shifting **away** from light-duty vehicles and building heat toward industry (steel, chemicals), shipping/aviation fuels, and long-duration storage (Staffell; Davis; Rosenow-type heating critiques).

---

## 1. Problem framing: H₂ as energy carrier

### 1.1 Roles

Hydrogen is an **energy carrier / vector**, not a primary energy source: it must be manufactured. Literature distinguishes:

| Role | Examples | Competes with |
|------|----------|---------------|
| **Chemical feedstock** (today’s market) | NH₃ fertilizer, methanol, refining hydrotreating | Grey H₂ from SMR |
| **Industrial reductant / heat** | H₂-DRI steel, high-T process heat | Coal, natural gas, direct electrification |
| **Transport fuel / e-fuel intermediate** | Fuel cells; NH₃ / methanol / synfuels for ships & aviation | Batteries, biofuels, direct e-fuels |
| **Long-duration / seasonal storage** | Power → H₂ → power or heat | Pumped hydro, CAES, long-duration batteries, thermal storage |

Staffell *et al.* (*Energy Environ. Sci.* 2019) frame H₂ and fuel cells as options for **heat, power, and transport** decarbonization after decades of “just around the corner” rhetoric. [DOI 10.1039/c8ee01157e](https://doi.org/10.1039/c8ee01157e)

Davis *et al.* (*Science* 2018) place H₂ among options for **difficult-to-decarbonize** services: aviation/long-haul freight, structural materials, and firm power under high VRE. [DOI 10.1126/science.aas9793](https://doi.org/10.1126/science.aas9793)

Abdin *et al.* (*Renew. Sustain. Energy Rev.* 2020) stress that H₂ has excellent **gravimetric** energy density (~120–142 MJ/kg LHV/HHV) but poor **volumetric** density (~11–13 MJ/m³ as gas), which dominates storage/transport economics. [DOI 10.1016/j.rser.2019.109620](https://doi.org/10.1016/j.rser.2019.109620)

### 1.2 System boundary for “cost”

“Cost of hydrogen” is ambiguous without a boundary:

1. **Plant-gate $`\mathrm{LCOH}`$** — production only (common IRENA / techno-economic papers).
2. **Delivered cost** — + compression / liquefaction / pipelines / shipping / carriers (often decisive for trade; Galimova *et al.*, *Appl. Energy* 2023).
3. **Service cost** — $/useful-kWh at the end use (fuel cell vehicle-km, steel tonne, seasonal MWh), which embeds conversion losses.

This review reports plant-gate ranges carefully and flags when transport or round-trip efficiency dominates.

---

## 2. Production cost taxonomy

### 2.1 Color / technology labels (operational)

| Label | Process | Carbon intensity (qualitative) |
|-------|---------|--------------------------------|
| Grey | Steam methane reforming (SMR) or coal gasification, no CCS | High |
| Blue | Fossil reforming / gasification + CCS | Lower CO₂ at stack; methane leakage & capture rate matter |
| Green | Water electrolysis with renewable (or certified low-carbon) electricity | Near-zero at point of production if power is clean |
| Pink / yellow / turquoise, etc. | Nuclear electrolysis; grid mix; methane pyrolysis | Definition-dependent; treat carefully |

Today, dedicated production is still overwhelmingly fossil; low-carbon share remains **≪1%** of dedicated output in recent IEA-based summaries (see Wikipedia hydrogen-economy synthesis citing IEA 2023).

### 2.2 Definition of $`\mathrm{LCOH}`$

A standard annualized form (as in Brandt *et al.*, *Nat. Energy* 2024) is:

$$
\mathrm{LCOH} = \frac{\sum_i \left(C_{\mathrm{CAPEX},i} + C_{\mathrm{OPEX},i}\right)}{\sum_i m_{\mathrm{H_2},i}}
$$

For electrolysis, dominant terms are:

- **Electricity** — specific consumption often ~**45–55 kWh/kg** today (~65% LHV efficiency ≈ 51 kWh/kg in IRENA 2020 reference case; target ~44 kWh/kg / 76% LHV).
- **Electrolyser CAPEX** amortized over lifetime and full-load hours (FLH).
- **Stack replacement**, balance-of-plant, water treatment, compression to plant outlet pressure.
- **WACC / risk premium** — IRENA’s “average” case uses **10%** WACC vs **6%** in the “best” case.

**Rule of thumb:** At ~50 kWh/kg, each **USD 20/MWh** of electricity contributes about **USD 1/kg** to $`\mathrm{LCOH}`$ before CAPEX—hence IRENA’s insistence that **cheap renewables are necessary but not sufficient**.

### 2.3 Reported cost ranges (cite assumptions)

**Agency / review ranges (2020–2022 vintage, USD/kg H₂):**

| Source | Grey | Blue | Green | Notes |
|--------|------|------|-------|-------|
| IEA (via secondary compilation) | 1.0–2.5 (2021); 4.8–7.8 (2022 spike) | 1.5–3.0 (2021); 5.3–8.6 (2022) | 4.0–9.0 (2021); 3.0–4.3 (2022); 2030 **<1.5**, 2050 **<1.0** (good solar) | Gas-price sensitivity extreme in 2022 |
| IRENA (2020 green cost report) | — | Green still **2–3×** blue on average | **2.2–5.2** (2020); path to **<2** within ~decade; **<1** before 2040 under aggressive scale + cheap power | Electrolyser **USD 650–1000/kW** (2020) → **130–307/kW** at 1–5 TW |
| UK gov. / ETC / others (compiled) | ~1.2–2.4 | ~1.5–3.5 | Broad **~2.5–9** depending on grid vs curtailed RES | High variance by electricity contract |

**IRENA (2020) reference “today average vs best” assumptions:**

| Parameter | Average | Best |
|-----------|---------|------|
| Electrolyser investment | USD **770**/kW | USD **130**/kW |
| Efficiency (LHV) | **65%** | **76%** |
| Electricity | USD **53**/MWh | USD **20**/MWh |
| Full-load hours | **3200** (onshore wind) | **4200** |
| WACC | **10%** | **6%** |

Combined electricity + CAPEX + efficiency + lifetime improvements can cut green $`\mathrm{LCOH}`$ by up to ~**80%** long-term; learning rates for electrolysers/fuel cells estimated ~**16–21%** per doubling (vs ~36% historical for PV). Source: [IRENA, *Green Hydrogen Cost Reduction* (2020)](https://www.irena.org/publications/2020/Dec/Green-hydrogen-cost-reduction).

**Policy cost targets:** US DOE Hydrogen Shot aims for **USD 1/kg** clean H₂ within a decade; several national strategies target ~**USD 1.5–3.3/kg** by 2030. These are **aspirational**, not observed market prices.

---

## 3. Cost by pathway (synthesis)

### 3.1 Alkaline / PEM / SOEC electrolysis (green)

| Tech | Maturity | CAPEX / materials notes | Cost & ops message |
|------|----------|-------------------------|--------------------|
| **Alkaline (AWE)** | Commercial, large stacks | Lower materials criticality than PEM; industrial cost-down via scale & automation | Brauns & Turek (*ACS Energy Lett.* 2023): industrial R&D needs for **affordable** green H₂—durability, dynamic operation, cheap electrodes. [DOI 10.1021/acsenergylett.2c02897](https://doi.org/10.1021/acsenergylett.2c02897) |
| **PEM** | Commercial, flexible | Ir/Pt loadings; BoP large share of system cost | Krishnan *et al.* (*IJHE* 2023): present/future **stack** costs; IRENA: ~1000× 1 MW units/y can cut stack cost ~**50%**. Gigawatt cell-level review: Badgett *et al.*, *Chem. Rev.* 2025. [DOI 10.1021/acs.chemrev.3c00904](https://doi.org/10.1021/acs.chemrev.3c00904) |
| **SOEC** | Emerging | High T, high electrical efficiency; heat integration | Pathway papers (e.g. *EES* 2023 SOEC cost-effective green H₂) emphasize waste-heat coupling |
| **AEM** | Early | Aims for PEM dynamics without scarce Ir | Still lab-to-pilot |

Terlouw *et al.* (*Energy Environ. Sci.* 2022) quantify **techno-economic and environmental** performance of large-scale electrolysis (island / export-hub context): costs and burdens depend strongly on renewable mix, capacity factor, and system design. [DOI 10.1039/d2ee01023b](https://doi.org/10.1039/d2ee01023b)

**Sensitivity hierarchy (green $`\mathrm{LCOH}`$):**

1. Electricity price / PPA structure  
2. Utilization (FLH) vs CAPEX trade-off  
3. Stack lifetime & replacement  
4. WACC / offtake certainty  
5. Efficiency (moves the electricity term)

Brandt *et al.* (*Nat. Energy* 2024) show EU **additionality / temporal correlation** rules for renewable H₂ can raise on-site supply cost; allowing broader grid power purchase can cut cost by roughly **0.55–1.62 €₂₀₂₃/kg** in many locations—but may worsen emission intensity if the grid is dirty. [DOI 10.1038/s41560-024-01511-z](https://doi.org/10.1038/s41560-024-01511-z)

### 3.2 SMR ± CCS (grey / blue)

- Grey remains the **cost floor** in most markets when gas is cheap.
- Blue adds capture CAPEX/OPEX and often **more** natural gas use for capture energy → cost premium over grey, still usually below green (IRENA 2020).
- **Climate accounting is a barrier to blue’s social license:**
  - Howarth & Jacobson (*Energy Sci. Eng.* 2021): with default **3.5%** upstream methane leakage and 20-year GWP, blue’s GHG can be only **9–12%** below grey and **worse than burning gas/coal for heat**. [DOI 10.1002/ese3.956](https://doi.org/10.1002/ese3.956)
  - Bauer *et al.* (*Sustainable Energy Fuels* / related): climate impacts of blue H₂ depend critically on methane leakage and capture rates (cited in Terlouw 2024 mismatch paper).

Ueckerdt *et al.* (*Joule* 2024), “On the cost competitiveness of blue and green hydrogen,” is a key recent comparison of when green undercuts blue as renewables and electrolysers cheapen. [DOI 10.1016/j.joule.2023.12.004](https://doi.org/10.1016/j.joule.2023.12.004)

### 3.3 Geographic arbitrage vs transport penalty

Galimova *et al.* (*Appl. Energy* 2023): even if Chile/Morocco produce cheaper e-H₂ than Germany/Finland, **shipping or pipeline delivery** made imports **~34–100% more expensive** in early-2020s cases and still **~39–70%** more expensive in 2050 projections for Germany. Conclusion: e-H₂ may often be **produced near demand** (or converted to denser carriers before trade). [DOI 10.1016/j.apenergy.2023.121369](https://doi.org/10.1016/j.apenergy.2023.121369)

---

## 4. Beyond plant-gate: carrier system costs

### 4.1 Compression, liquefaction, trucks, pipelines

From Abdin *et al.* (compiled industrial logistics figures):

| Mode | Indicative adder | Comment |
|------|------------------|---------|
| Tube trailer ~100 km (excl. compression) | ~**€0.6/kg** | Small volumes |
| Tube trailer + compression | up to ~**€2.2/kg** | Can dominate green cost savings |
| Pipeline (large volume) | ~**€0.19–0.26/kg** at multi-bcm scale | Needs dedicated H₂-compatible pipes |

Physical challenges: **hydrogen embrittlement**, leakage, and limited blending fractions in natural-gas grids (technical/regulatory review: [DOI 10.1016/j.ijhydene.2022.10.254](https://doi.org/10.1016/j.ijhydene.2022.10.254); OSTI PDF available).

Liquefaction (~20 K) is energy-intensive; liquid-H₂ shipping competes with **ammonia** and **LOHC** for long-distance trade (MacFarlane *et al.*, *Joule* 2020 ammonia roadmap). [DOI 10.1016/j.joule.2020.04.004](https://doi.org/10.1016/j.joule.2020.04.004)

### 4.2 Chemical carriers

| Carrier | Pros | Cons |
|---------|------|------|
| **Ammonia** | Existing trade fleet; easy liquefaction | Toxicity; synthesis & cracking energy; PEM FC poisoning by NH₃ traces |
| **LOHC** | Liquid handling like fuels | Dehydrogenation heat; CAPEX; round-trip losses |
| **Synthetic CH₄ / methanol / e-fuels** | Drop-in logistics | Needs carbon source; extra conversion losses |

### 4.3 Round-trip efficiency vs alternatives

Davis *et al.*: commercial power-to-gas-to-power **>~30%** round-trip; regenerative PEM systems **~40–50%**. That is far below Li-ion batteries for diurnal storage, so H₂’s storage niche is **weekly–seasonal** and **chemical** end uses—not general grid shifting.

Implication: widespread use **as a generic electricity store** is structurally limited; widespread use **as a molecule for industry and long-haul fuels** is the more credible scale pathway.

---

## 5. Barriers to widespread use (mechanism map)

| Barrier class | Mechanism | Who feels it | Mitigation discussed in literature |
|---------------|-----------|--------------|-------------------------------------|
| **Production cost gap** | Green $`\mathrm{LCOH}`$ > grey; electricity + CAPEX + WACC | Producers, offtakers | Cheap RES PPAs; electrolyser learning; carbon pricing on grey |
| **Utilization vs renewables** | Low FLH raises CAPEX/kg; high FLH needs firm power or oversized RES + storage | Project developers | Hybrid PV–wind; limited grid firmed power under certification rules |
| **Certification / policy design** | Strict temporal correlation raises cost; loose rules raise emissions | EU producers (Brandt 2024) | Transitional rules; location-specific grid EI |
| **Blue GHG controversy** | Methane leakage + incomplete capture | Policymakers, ESG finance | Strict MRV; high capture rates; prefer green where RES abundant |
| **Volumetric density / logistics** | Compression/liquefaction/carriers add $/kg and losses | Exporters, hubs | Local production; NH₃ for trade; pipelines at scale |
| **Infrastructure chicken-egg** | No pipes/storage without demand; no demand without supply | System planners | Industrial clusters/ports first (IEA recommendation pattern); EU network planning (Nat. Commun. 2024) |
| **Blue lock-in** | Early SMR-CCS assets delay green scale-up | Long-term climate policy | Cap blue role as transition; accelerate electrolyser GW (Kountouris *et al.*: self-sufficient green Europe needs ~**518 GW** electrolysis by 2050, ~+3% yearly cost) |
| **Materials & manufacturing** | Ir scarcity (PEM); factory scale; recent electrolyser price **increases** in some markets | OEMs | Low-Ir PEM; AWE scale-up; standardization (IRENA) |
| **End-use inefficiency / wrong markets** | Heating buildings or light-duty cars wastes scarce clean H₂ vs heat pumps / BEVs | Society / climate | Prioritize steel, chemicals, shipping, aviation, seasonal storage |
| **Safety & codes** | Flammability, embrittlement, permitting | Cities, regulators | Codes & standards; leak detection; materials qualification |
| **Water & land** | Electrolysis water + RES land footprint at multi-Gt H₂ scale | Host regions | Seawater desalination coupling; siting studies (Terlouw mismatch 2024) |
| **Demand uncertainty** | Offtake risk → high WACC → higher $`\mathrm{LCOH}`$ | Financiers | CfDs, offtake mandates, public procurement (green steel) |

**Terlouw *et al.*, Nat. Commun. 2024 (future H₂ economies):** large-scale scenarios imply **environmental trade-offs** and **supply–demand mismatch**—production potential and demand centers do not automatically align; logistics and water matter. [DOI 10.1038/s41467-024-51251-7](https://doi.org/10.1038/s41467-024-51251-7)

**Kountouris *et al.*, Nat. Commun. 2024 (EU infrastructure):** unified planning of production, pipelines, and storage; blue can reduce near-term cost but risks lock-in; green self-sufficiency is feasible but capital-heavy. [DOI 10.1038/s41467-024-49867-w](https://doi.org/10.1038/s41467-024-49867-w)

---

## 6. Open questions / modeling gaps

1. **Observed vs announced electrolyser CAPEX** — learning-curve studies (IRENA 2020) vs reports of rising electrolyser prices in the early 2020s; need transparent project-level cost databases.
2. **True delivered cost of traded H₂ carriers** — liquefied H₂ vs NH₃ vs LOHC under real boil-off, bunkering, and cracking costs.
3. **Blue H₂ with low methane leakage** — whether monitored “best” supply chains can meet strict carbon-intensity thresholds that Howarth–Jacobson default cases fail.
4. **Optimal sector allocation** of scarce clean H₂ under binding renewable build rates (avoid diverting to building heat).
5. **Seasonal underground storage** (salt caverns) cost, geology availability, and purity management at TWh scale.
6. **SOEC / industrial heat integration** — when high electrical efficiency beats low-CAPEX AWE/PEM.

---

## 7. Key papers & reports (curated)

| # | Work | Why it matters |
|---|------|----------------|
| 1 | IRENA (2020), *Green Hydrogen Cost Reduction* | Canonical breakdown of electricity vs electrolyser CAPEX; learning rates; USD/kg pathways |
| 2 | Staffell *et al.*, *EES* 2019 | Broad systems view of H₂ & fuel cells |
| 3 | Davis *et al.*, *Science* 2018 | Net-zero hard-to-abate roles; P2G2P efficiency |
| 4 | Abdin *et al.*, *RSER* 2020 | Energy-vector review; volumetric density; logistics cost snippets |
| 5 | Terlouw *et al.*, *EES* 2022 | Large-scale electrolysis TEA + environment |
| 6 | Howarth & Jacobson 2021 | Blue H₂ GHG critique (methane) |
| 7 | Brandt *et al.*, *Nat. Energy* 2024 | EU regulation ↔ green H₂ cost & emissions |
| 8 | Ueckerdt *et al.*, *Joule* 2024 | Blue vs green cost competitiveness |
| 9 | Galimova *et al.*, *Appl. Energy* 2023 | Transport chains erase remote production advantage |
| 10 | Nat. Commun. 2024 infrastructure + mismatch papers | System planning, lock-in, trade-offs |
| 11 | Brauns & Turek, *ACS Energy Lett.* 2023 | Industrial AWE research needs |
| 12 | Badgett *et al.*, *Chem. Rev.* 2025 | PEM at GW scale |
| 13 | MacFarlane *et al.*, *Joule* 2020 | Ammonia as carrier/fuel roadmap |
| 14 | Krishnan *et al.*, *IJHE* 2023 | Alkaline & PEM stack cost trajectories |

---

## 8. Suggested reading order

1. **IRENA 2020** executive summary (cost drivers & USD/kg pathways)  
2. **Staffell 2019** (where H₂ fits in the energy system)  
3. **Davis 2018** §§ on fuels & storage (efficiency reality check)  
4. **Howarth & Jacobson 2021** + **Ueckerdt 2024** (blue vs green debate)  
5. **Brandt 2024** (policy can move $`\mathrm{LCOH}`$ by ~1 €/kg)  
6. **Galimova 2023** + **Kountouris 2024** (delivery & networks)  
7. **Brauns 2023** / **Badgett 2025** (technology cost-down levers)

---

## Bottom line

**Hydrogen’s plant-gate cost** is no longer mysterious: for green H₂, **electricity price × specific consumption** sets the floor; electrolyser CAPEX, utilization, and WACC set how far above that floor you sit. Grey/blue remain cheaper in most places today; green can approach **USD 1–2/kg** only with **very cheap renewables**, scaled manufacturing, and lower cost of capital.

**What limits widespread use as an energy carrier** is not a single missing catalyst—it is the stack of (i) that production premium, (ii) **volumetric logistics**, (iii) **low round-trip efficiency** versus batteries, (iv) **infrastructure coordination**, and (v) the need to reserve scarce clean H₂ for **hard-to-electrify** demands. Literature increasingly converges on **prioritized niches** rather than a universal hydrogen economy.

---

## References (BibTeX snippet)

```bibtex
@techreport{IRENA2020GHCR,
  author      = {{International Renewable Energy Agency}},
  title       = {Green Hydrogen Cost Reduction: Scaling up Electrolysers to Meet the 1.5°C Climate Goal},
  year        = {2020},
  institution = {IRENA},
  url         = {https://www.irena.org/publications/2020/Dec/Green-hydrogen-cost-reduction}
}
@article{Staffell2019,
  author  = {Staffell, Iain and Scamman, Daniel and Abad, Anthony Velazquez and Balcombe, Paul and Dodds, Paul E. and Ekins, Paul and Shah, Nilay and Ward, Kate R.},
  title   = {The role of hydrogen and fuel cells in the global energy system},
  journal = {Energy \& Environmental Science},
  volume  = {12}, pages = {463--491}, year = {2019},
  doi     = {10.1039/c8ee01157e}
}
@article{Davis2018,
  author  = {Davis, Steven J. and Lewis, Nathan S. and Shaner, Matthew and Aggarwal, Sonia and Arent, Doug and Azevedo, In{\^e}s L. and Benson, Sally M. and Bradley, Thomas and Brouwer, Jack and Chiang, Yet-Ming and Clack, Christopher T. M. and Cohen, Armond and Doig, Stephen and Edmonds, Jae and Fennell, Paul and Field, Christopher B. and Hannegan, Bryan and Hodge, Bri-Mathias and Hoffert, Martin I. and Ingersoll, Eric and Jaramillo, Paulina and Lackner, Klaus S. and Mach, Katharine J. and Mastrandrea, Michael and Ogden, Joan and Peterson, Per F. and Sanchez, Daniel L. and Sperling, Daniel and Stagner, Joseph and Trancik, Jessika E. and Yang, Chi-Jen and Caldeira, Ken},
  title   = {Net-zero emissions energy systems},
  journal = {Science},
  volume  = {360}, pages = {eaas9793}, year = {2018},
  doi     = {10.1126/science.aas9793}
}
@article{Abdin2020,
  author  = {Abdin, Zainul and Zafaranloo, Ali and Rafiee, Ahmad and M{\'e}rida, Walter and Lipi{\'n}ski, Wojciech and Khalilpour, Kaveh},
  title   = {Hydrogen as an energy vector},
  journal = {Renewable and Sustainable Energy Reviews},
  volume  = {120}, pages = {109620}, year = {2020},
  doi     = {10.1016/j.rser.2019.109620}
}
@article{Terlouw2022,
  author  = {Terlouw, Tom and Bauer, Christian and McKenna, Russell and Mazzotti, Marco},
  title   = {Large-scale hydrogen production via water electrolysis: a techno-economic and environmental assessment},
  journal = {Energy \& Environmental Science},
  volume  = {15}, pages = {3583--3602}, year = {2022},
  doi     = {10.1039/d2ee01023b}
}
@article{HowarthJacobson2021,
  author  = {Howarth, Robert W. and Jacobson, Mark Z.},
  title   = {How green is blue hydrogen?},
  journal = {Energy Science \& Engineering},
  volume  = {9}, pages = {1676--1687}, year = {2021},
  doi     = {10.1002/ese3.956}
}
@article{Brandt2024,
  author  = {Brandt, Jonathan and Iversen, Thore and Eckert, Christoph and Peterssen, Fridolin and Bensmann, Boris and Beer, Michael and Weyer, Hartmut and Hanke-Rauschenbach, Richard},
  title   = {Cost and competitiveness of green hydrogen and the effects of the European Union regulatory framework},
  journal = {Nature Energy},
  year    = {2024},
  doi     = {10.1038/s41560-024-01511-z}
}
@article{Ueckerdt2024,
  author  = {Ueckerdt, Falko and Verpoort, Philipp C. and Anantharaman, Rahul and Bauer, Christian and Beck, Fiona J. and Longden, Thomas and Roussanaly, Simon},
  title   = {On the cost competitiveness of blue and green hydrogen},
  journal = {Joule},
  year    = {2024},
  doi     = {10.1016/j.joule.2023.12.004}
}
@article{Galimova2023,
  author  = {Galimova, Tansu and Fasihi, Mahdi and Bogdanov, Dmitrii and Breyer, Christian},
  title   = {Impact of international transportation chains on cost of green e-hydrogen: Global cost of hydrogen and consequences for Germany and Finland},
  journal = {Applied Energy},
  volume  = {347}, pages = {121369}, year = {2023},
  doi     = {10.1016/j.apenergy.2023.121369}
}
@article{Kountouris2024,
  author  = {Kountouris, Ioannis and Bramstoft, Rasmus and Madsen, Theis and Gea-Berm{\'u}dez, Juan and M{\"u}nster, Marie and Keles, Dogan},
  title   = {A unified European hydrogen infrastructure planning to support the rapid scale-up of hydrogen production},
  journal = {Nature Communications},
  year    = {2024},
  doi     = {10.1038/s41467-024-49867-w}
}
@article{Terlouw2024Mismatch,
  author  = {Terlouw, Tom and Rosa, Lorenzo and Bauer, Christian and McKenna, Russell},
  title   = {Future hydrogen economies imply environmental trade-offs and a supply-demand mismatch},
  journal = {Nature Communications},
  year    = {2024},
  doi     = {10.1038/s41467-024-51251-7}
}
@article{Brauns2023,
  author  = {Brauns, J{\"o}rn and Turek, Thomas},
  title   = {Affordable Green Hydrogen from Alkaline Water Electrolysis: Key Research Needs from an Industrial Perspective},
  journal = {ACS Energy Letters},
  volume  = {8}, pages = {1203--1212}, year = {2023},
  doi     = {10.1021/acsenergylett.2c02897}
}
@article{Badgett2025,
  title   = {Proton Exchange Membrane (PEM) Water Electrolysis: Cell-Level Considerations for Gigawatt-Scale Deployment},
  journal = {Chemical Reviews},
  year    = {2025},
  doi     = {10.1021/acs.chemrev.3c00904}
}
@article{MacFarlane2020,
  author  = {MacFarlane, Douglas R. and others},
  title   = {A Roadmap to the Ammonia Economy},
  journal = {Joule},
  volume  = {4}, pages = {1186--1205}, year = {2020},
  doi     = {10.1016/j.joule.2020.04.004}
}
@article{Krishnan2023,
  title   = {Present and future cost of alkaline and PEM electrolyser stacks},
  journal = {International Journal of Hydrogen Energy},
  year    = {2023},
  doi     = {10.1016/j.ijhydene.2023.05.031}
}
```
