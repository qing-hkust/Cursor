# Literature review: Four open questions on electrochemistry in fusion

**Focus:** Evidence on the four gaps left by the fusion survey: tritiated-water electrolyser life, electrochemical isotope-separation throughput, FLiBe redox measurement, and ITER cooling-water hydrogen and corrosion potential.

**Companion notes:** `electrochemistry_fusion_energy_review.md` and `electrochemistry_nuclear_energy_review.md`.

**Generated:** 2026-12-30 (Asia/Shanghai)

**Library status:** Cloud run. The laptop Zotero knowledge base was not available. Every source below is **Not in library**. Abstract-only sources are labeled. Model results are labeled as model results.

---

## Answers in brief

| Question | What the sources support | What they do not support |
|----------|--------------------------|--------------------------|
| Can a solid-polymer electrolyser survive the ITER water-detritiation dose and tritium concentration? | Nafion mechanical strength and ion-exchange capacity have been shown beyond the 530 kGy, 2-year, 9 TBq/kg design basis, including a 2-year immersion in 1.38 × 10¹² Bq/kg tritiated water. Tritium-beta damage of the backbone matched gamma and electron-beam damage at the same dose. | A full electrolyser lifetime under simultaneous current, temperature, and tritium. Conductivity can fall even when the backbone is intact. Bound tritium in the membrane remains a maintenance issue. |
| Can electrochemical isotope separation reach fusion throughput? | Laboratory separation factors of about 8–20, and a measured graphene-pump flux of about 0.8 mmol h⁻¹ cm⁻² at 0.5 V. | A demonstrated fusion fuel-cycle separator. Published scale-up figures are projections for heavy-water production, not DEMO tritium throughput. Cryogenic distillation remains the reference method. |
| Which measurement can follow FLiBe redox state for a blanket cycle? | Static FLiBe potentials have been measured with a dynamic beryllium electrode. Square-wave voltammetry and open-circuit potential tracked impurity removal after beryllium contact at about 600 °C. Flow-enhanced sensors ran for more than 900 h in a 15 kg FLiBe loop. | A neutron-irradiated, flowing fusion blanket measurement of TF and T₂ over an operating cycle. The 900 h loop result is a fission-oriented FLiBe test, not a fusion blanket. |
| Which hydrogen specification and corrosion-potential limit will ITER cooling water use? | Several documents exist, and they do not state the same hydrogen value. Corrosion-potential limits used so far are transferred from light-water-reactor models. ITER has no operating potential data. | A settled operating hydrogen specification or a measured corrosion-potential limit. |

---

## 1. Electrolyser life for water detritiation

### 1.1 The design basis

JAEA report JAEA-Data/Code 2008-027 states the ITER basis used in the Japanese durability program: each solid-polymer electrolyser was planned for replacement every two years, and it had to keep its performance for two years in tritiated water at 9 TBq/kg. That exposure corresponds to at least 530 kGy. The same report selects Pt–Ir on Nafion N117, a Viton O-ring, and a polyimide insulator, after gamma and electron-beam tests up to 1600 kGy at room temperature or 343 K. [JAEA-Data/Code 2008-027](https://jopss.jaea.go.jp/search/servlet/search?5016892=) **Not in library.** The report text was read.

Iwai et al. (2006) state the same 9 TBq/kg, 2-year, 530 kGy basis. They report that Nafion N117 retained tensile strength and ion-exchange capacity up to 850 kGy in their irradiation tests. [DOI 10.1016/j.fusengdes.2005.09.036](https://doi.org/10.1016/j.fusengdes.2005.09.036) **Not in library.** Introduction and conclusions were read.

### 1.2 Surrogate irradiation and tritium immersion

Iwai, Hiroki, Yagi, Tamada, and Yamanishi (2008) report that Nafion N117 kept mechanical strength and ion-exchange capacity up to 1600 kGy. They recommend replacing a Teflon insulator with polyimide so that the cell can keep its electrolysis function to 530 kGy. Kapton showed no serious tensile-strength loss up to 1500 kGy. Viton kept tensile strength up to 1500 kGy while swollen in water, with negligible organic elution. [DOI 10.1016/j.fusengdes.2008.06.032](https://doi.org/10.1016/j.fusengdes.2008.06.032) **Not in library.** Abstract read.

The tritium test that matters most is the Broader Approach immersion. Iwai, Sato, Kawamura, and Yamanishi immersed Nafion in 1.38 × 10¹² Bq/kg tritiated water at room temperature for up to 2 years. That concentration is 1.38 TBq/kg, below the 9 TBq/kg design concentration. Elongation, tensile strength, and ion-exchange capacity versus dose matched gamma and electron-beam curves at the same equivalent dose. The authors conclude that gamma and electron-beam tests can stand in for tritium-beta damage of the membrane. Direct radiation damage dominated over radical attack from water radiolysis at room temperature. [DOI 10.1016/j.fusengdes.2013.05.051](https://doi.org/10.1016/j.fusengdes.2013.05.051) **Not in library.** Abstract read. The abstract does not state the absorbed dose of the two-year immersion, so this note does not convert concentration and time into a dose.

### 1.3 What still limits the electrolyser

A 2014 Iwai, Sato, and Yamanishi abstract, from the same immersion program, reports that ionic conductivity changed after the tritium exposure. The membrane turned yellowish. Infrared spectra showed a C–H bending peak, attributed to hydrophobic products that partly blocked the hydrophilic network. Acid treatment removed those products and the infrared peak. Solid-state ¹⁹F NMR after tritium immersion resembled the gamma-irradiated membrane, and the authors report no distinctive tritium-specific backbone degradation. [ETDE record for the 2014 Fusion Engineering and Design paper](https://www.osti.gov/etdeweb/biblio/22381693) **Not in library.** Abstract read. The DOI was not confirmed in Crossref in this run, so the ETDE locator is used.

An earlier Iwai et al. abstract states that free tritiated water leaves Nafion quickly, while bound tritiated water is harder to remove. [DOI 10.13182/fst08-a1853](https://doi.org/10.13182/fst08-a1853) **Not in library.** Abstract read in the fusion survey.

**Bounded answer.** Membrane backbone durability has been demonstrated beyond the 530 kGy mechanical and ion-exchange requirement, and tritium-beta damage of that backbone matched surrogate irradiation. That is not the same as a demonstrated two-year electrolyser life. Conductivity loss, bound tritium, seals, and insulators still set maintenance. The immersion test at 1.38 × 10¹² Bq/kg supports the damage mechanism; it is not itself the 9 TBq/kg design concentration.

---

## 2. Throughput of electrochemical isotope separation

### 2.1 The duty electrochemical methods would have to meet

Shere et al. state that cryogenic distillation is the leading conventional method and that ITER’s isotope separation system will use it. Their DEMO illustration is about 313 g of tritium consumed per day, with an inner-loop throughput that could reach about 13 kg/day if burn-up is 2%. Those are scenario values. They also state that graphene membranes have separation factors of the same order as high-selectivity electrolysis, about 70% lower energy use, operation near 0.5 V, and a much lower flux: 0.064 A/cm² at 0.5 V, against about 1.5 A/cm² for PEM electrolysis. For tritium service they name water inventory and Nafion degradation as the main challenges. [DOI 10.1016/j.ijhydene.2023.10.282](https://doi.org/10.1016/j.ijhydene.2023.10.282) **Not in library.** Publisher text was read in the fusion survey.

Sharma et al. (2026) review fusion isotope separation and state that cryogenic distillation is the reference technology for ITER, at 20–30 K, with a separation factor of 2.25 at 24 K. Their readiness table says the method is supported by fusion fuel-cycle experience, and that it has not been tested as a fully integrated DEMO-scale system at full tritium throughput. They also state that a direct comparison of energy, inventory, scalability, and readiness is difficult because the candidate technologies are at different stages, and none has been demonstrated as a complete tritium fuel-cycle separation system for a fusion power plant. [DOI 10.1002/smtd.70966](https://doi.org/10.1002/smtd.70966) **Not in library.** Open PMC text was read. The review focuses on sorbent methods; electrochemical pumping is not the center of that review.

Shaw and Butler modeled cryogenic distillation for DEMO protium removal and deuterium–tritium rebalancing. Their abstract concludes that cryogenic distillation is suitable in energy use and separation, and that one system size does not cover a range of feed compositions. They present the study as a base case for comparing other separation technologies. [DOI 10.1016/j.fusengdes.2019.02.083](https://doi.org/10.1016/j.fusengdes.2019.02.083) **Not in library.** Abstract read.

### 2.2 What electrochemical cells have actually processed

Lozada-Hidalgo et al. measured about 100% Faradaic efficiency for graphene electrochemical pumps. At 0.5 V they report a throughput of about 0.8 mmol h⁻¹ cm⁻² and a proton–deuteron separation factor of about 8. They then project that 30 m² of membrane would process about 50,000 m³ of gas mixture per year, equivalent to about 40 tons of heavy water per year, at about 26 Wh per mole. Those plant figures are projections from the laboratory flux. The comparison case in that paper is heavy-water production, not a fusion tritium plant. The same paper projects a protium–tritium separation factor of about 30 from the sieving mechanism; that tritium figure is a projection, not a measured tritium separation factor. [DOI 10.1038/ncomms15215](https://doi.org/10.1038/ncomms15215) **Not in library.** Publisher text was read.

Zabolockis et al. measured tritium separation factors in a laboratory PEM electrolyser–fuel cell system: 8.9 ± 0.7 on Nafion, 10 ± 1 on SPEEK, and 20 ± 4 on graphene-coated SPEEK. They state that scale-up was left for future work. The fuel cell recovered about 0.1 W. [DOI 10.1088/1741-4326/ad1af4](https://doi.org/10.1088/1741-4326/ad1af4) **Not in library.** Publisher text was read.

**Bounded answer.** Electrochemical cells have separated hydrogen isotopes in laboratory devices, with measured fluxes and separation factors. No source read here reports an electrochemical separator operating at ITER or DEMO fuel-cycle throughput, or with a tritium inventory demonstrated against cryogenic distillation. The 30 m² heavy-water projection cannot be read as a fusion throughput demonstration.

---

## 3. Redox measurement in FLiBe

### 3.1 What has been measured

Kelleher, Dolan, Anderson, and Sridharan measured redox potentials of molten Li₂BeF₄ with a dynamic beryllium reference electrode, in a static system, up to 600 °C. They report observed potentials from −1.792 ± 0.002 V to −0.465 ± 0.134 V, individual errors as low as ±4 mV, and a most-reducing acceptable measurement of −0.962 ± 0.011 V. They state that the probe can operate on a loop, and that the reported measurements were made on a static system. [DOI 10.13182/nt15-140](https://doi.org/10.13182/nt15-140) **Not in library.** Abstract read. The abstract frames the application as a fluoride-salt-cooled reactor, not a fusion blanket.

Olson, Garcia-Diaz, and Barthel, in a 2023 SRNL–Commonwealth Fusion Systems report, built a static FLiBe cell at about 600 °C. They verified a Ni/NiF₂ reference electrode in sintered boron nitride. After spiking the salt with FeCl₂, they used square-wave voltammetry to follow Fe and Cr removal once beryllium contacted the salt, and projected full contaminant removal after 24.1 h. Open-circuit potential of Hastelloy C-276 moved in the reducing direction as impurities were removed. Static 100 h immersion gave an average Hastelloy corrosion rate of 6.2 μm/year in research-grade FLiBe. The report states that beryllium contact removed impurities whose corrosive effect is analogous to hydrogen fluoride. It also states that fusion operation will generate corrosive hydrofluoric acid, and that further salt-chemistry work remains. [DOI 10.2172/2998318](https://doi.org/10.2172/2998318) **Not in library.** The report text was read. This is a static laboratory demonstration with chemical oxidant spikes, not a measurement of TF and T₂ in a breeding blanket.

### 3.2 Flowing salt, and what is still missing

Doniger, Jubinsky, Moore, Shaheen, and Hoyt report that Argonne flow-enhanced electrochemical sensors were installed in Kairos Power’s FLiBe loop, which holds 15 kg of LiF–BeF₂ at 66:34 mol%. The sensors ran for more than 900 h without noticeable damage or leaks. The report says the salt chemistry was stable, with minimal change in redox potential or dissolved metal ions. The potential axis of the published voltammogram was removed to protect company information, so the report does not give a transferable redox-potential value. [ANL/CFCT-24/29, 30 September 2024](https://www.sandia.gov/app/uploads/sites/273/2024/11/Assessment-of-Flow-Enhanced-Electrochemical-Sensor-Testing-and-Deployments-.pdf) **Not in library.** The Kairos section was read. This loop is a flowing FLiBe test relevant to fluoride-salt reactors. It is not a neutron-irradiated fusion blanket, and the report does not claim TF/T₂ speciation.

A 2022 meeting abstract describes a planned neutron-irradiated, forced-circulation FLiBe loop at the MIT reactor, with electrochemical probes for redox measurement and tritium transport. [DOI 10.1149/ma2022-0212765mtgabs](https://doi.org/10.1149/ma2022-0212765mtgabs) **Not in library.** Abstract only. This note does not treat that plan as an operated measurement.

The 2025 NRC assessment already cited in the fission survey found that fluoride reference electrodes had not been demonstrated for long-term operation, and that boron-nitride containers were generally stable for up to 12 days. That finding is about molten-salt reactors. It still bounds any claim that a fusion FLiBe blanket already has a qualified cycle-length reference electrode. [NRC TLR-RES/DE/REB-2025-04](https://www.nrc.gov/docs/ML2508/ML25080A225.pdf) **Not in library.**

**Bounded answer.** The measurements that exist are static redox and impurity measurements in FLiBe, plus a flowing FLiBe loop test that showed sensor survival for more than 900 h without publishing the redox values. No source read here reports TF and T₂ followed electrochemically through a neutron-irradiated fusion blanket cycle.

---

## 4. ITER cooling-water hydrogen and corrosion potential

### 4.1 The hydrogen values in the documents do not agree

An older ITER design guideline, Chapter 14 of the Generic Design Requirements, specifies 25 cm³/kg hydrogen for the primary heat-transfer loops of the first wall/blanket, divertor/limiter, and neutral-beam injector. The vacuum-vessel loop has no hydrogen specification in that table, and the note says the absence of hydrogen control still needed confirmation. [ITER Generic Design Requirements, Chapter 14](https://www.fusion.qst.go.jp/ITER/FDR/DRG2/DRG2_14Coolwater.pdf) **Not in library.** The chemistry table was read. Impurity limits in the extracted table are printed in mg/kg. Later ITER chemistry tables use ppb. This note does not treat those extracted mg/kg impurity entries as confirmed current limits.

Macdonald and Engelhardt (2022) state that the ITER IBED loop hydrogen concentration they used was 80 ppb, about 0.89 cm³/kg. Their mixed-potential model predicts about −0.324 V versus SHE outside the plasma-flux region and about +0.380 V versus SHE inside it. They state that ITER had not operated, so no plant potential data existed. [DOI 10.3390/cmd3040038](https://doi.org/10.3390/cmd3040038) **Not in library.** Article text was read in the fusion survey. 80 ppb and 25 cm³/kg are not the same concentration.

Carloni et al., in a conference paper on OSCAR-Fusion parametric studies, reproduce an ITER chemistry table in which hydrogen is listed as ≤80 ppb, with the note that the decision on hydrogen for chemistry and radiolysis control is pending. The same paper also says the hydrogen concentration for the IBED loop is set in a range of 10–60 ppm in the cited requirements document, and that the calculations used a setpoint of 25 ppm. It further equates 25 ml/kg with 250 ppb. Those statements are not mutually consistent. [Carloni et al., IAEA technical meeting paper](https://conferences.iaea.org/event/345/contributions/29919/attachments/15882/26707/3__Carloni_paper.pdf) **Not in library.** The paper text was read. The inconsistency is reported here; it is not resolved by choosing one line.

The 2024 Nuclear Fusion paper by Carloni et al. assesses activated corrosion products in the IBED loop with OSCAR-Fusion v1.4.a. It states that the corrosion and release rates used for stainless steel and copper alloy do not depend on pH, on cyclic oxidizing conditions from radiolysis species not fully recombined by hydrogen, or on fluid velocity. [DOI 10.1088/1741-4326/ad4d00](https://doi.org/10.1088/1741-4326/ad4d00) **Not in library.** Publisher text was read. That paper is an activated-corrosion-product assessment. It does not publish a measured electrochemical corrosion potential, and its corrosion rates omit the radiolysis effect that sets that potential.

### 4.2 Corrosion-potential limits

The corrosion-potential criteria used for ITER in the sources read here are transferred from light-water reactors. Macdonald and Engelhardt use a crack-growth criterion of 10⁻⁹ cm/s and compare the modeled ITER potentials with stainless-steel cracking thresholds from boiling-water-reactor experience. Molander’s 2008 review likewise starts from boiling-water-reactor chemistry and states that European studies did not find light-water-reactor-style radiolysis suppression in the ITER primary heat-transfer system. [Molander, AIChE 2008](https://skoge.folk.ntnu.no/prost/proceedings/aiche-2008/data/papers/P131977.pdf) **Not in library.**

**Bounded answer.** No operating ITER measurement yet fixes either the hydrogen specification or the corrosion-potential limit. The published documents disagree on the hydrogen value, and a 2024 ITER chemistry paper states that the hydrogen decision was still pending. Until those documents are reconciled and cooling water is irradiated in the operating machine, the corrosion-potential limit remains a model criterion transferred from fission reactors.

---

## 5. What would close each gap

1. **Electrolyser:** a full-cell endurance test at operating temperature and current, at the design tritium concentration, with conductivity, gas crossover, seal integrity, and bound-tritium inventory measured together.
2. **Isotope separation:** a continuous electrochemical cascade, with tritium, reporting throughput, separation factor, tritium inventory, and membrane life against a cryogenic-distillation base case.
3. **FLiBe redox:** a flowing, preferably irradiated, measurement that reports redox potential and TF/T₂ speciation with a reference electrode whose life is shown over the intended maintenance interval.
4. **ITER cooling water:** one current chemistry specification, with units that match, and measured corrosion potentials in the plasma-flux and out-of-flux regions during burn and dwell.

---

## 6. Key sources

| Question | Source | Evidence used | Library |
|----------|--------|---------------|---------|
| Electrolyser dose basis | Iwai et al., JAEA-Data/Code 2008-027 | 9 TBq/kg, 2 years, 530 kGy; material selection | Not in library |
| Membrane irradiation | Iwai et al., *Fusion Eng. Des.* (2008), [10.1016/j.fusengdes.2008.06.032](https://doi.org/10.1016/j.fusengdes.2008.06.032) | Nafion durability to 1600 kGy; abstract | Not in library |
| Tritium immersion | Iwai et al., *Fusion Eng. Des.* (2013), [10.1016/j.fusengdes.2013.05.051](https://doi.org/10.1016/j.fusengdes.2013.05.051) | 1.38 × 10¹² Bq/kg, up to 2 years; abstract | Not in library |
| Conductivity loss | Iwai, Sato, Yamanishi (2014), ETDE 22381693 | Hydrophobic products and conductivity; abstract | Not in library |
| Graphene pump flux | Lozada-Hidalgo et al., *Nat. Commun.* (2017), [10.1038/ncomms15215](https://doi.org/10.1038/ncomms15215) | 0.8 mmol h⁻¹ cm⁻²; 30 m² projection labeled as projection | Not in library |
| Fusion separation readiness | Sharma et al., *Small Methods* (2026), [10.1002/smtd.70966](https://doi.org/10.1002/smtd.70966) | No complete fusion-plant separation system demonstrated | Not in library |
| DEMO distillation model | Shaw and Butler, *Fusion Eng. Des.* (2019), [10.1016/j.fusengdes.2019.02.083](https://doi.org/10.1016/j.fusengdes.2019.02.083) | Cryogenic distillation as DEMO base case; abstract | Not in library |
| Static FLiBe potential | Kelleher et al., *Nucl. Technol.* (2016), [10.13182/nt15-140](https://doi.org/10.13182/nt15-140) | Dynamic Be electrode; static measurements; abstract | Not in library |
| Fusion FLiBe redox control | Olson et al., SRNL (2023), [10.2172/2998318](https://doi.org/10.2172/2998318) | Ni/NiF₂ reference; Be impurity removal at ~600 °C | Not in library |
| Flowing FLiBe sensors | Doniger et al., ANL/CFCT-24/29 (2024) | >900 h in a 15 kg FLiBe loop; potentials redacted | Not in library |
| Older ITER hydrogen table | ITER Generic Design Requirements, Chapter 14 | 25 cm³/kg | Not in library |
| Later ITER chemistry table | Carloni et al., IAEA meeting paper | ≤80 ppb; hydrogen decision pending; internal unit inconsistency | Not in library |
| ITER ACP assessment | Carloni et al., *Nucl. Fusion* (2024), [10.1088/1741-4326/ad4d00](https://doi.org/10.1088/1741-4326/ad4d00) | Corrosion rates omit unrecombined radiolysis | Not in library |

---

## Method note

Searches targeted electrolyser radiation durability, electrochemical isotope-separation flux, FLiBe electrochemical sensors, and ITER cooling-water chemistry. Crossref confirmed the DOIs cited as DOIs, except the 2014 conductivity paper, which is cited by its ETDE record. Numbers were taken from text that was read. Projections, model potentials, and abstract-only claims are labeled.
