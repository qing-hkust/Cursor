# Literature review: Electrochemistry in nuclear energy

**Focus:** Where electrochemical reactions, measurements, and cells are used across the nuclear fuel cycle: reactor coolant and materials, aqueous and molten-salt fuel treatment, uranium recovery from water, nuclear-coupled hydrogen electrolysis, and decontamination.

**Companion note:** Fusion uses are reviewed in `electrochemistry_fusion_energy_review.md`.

**Generated:** 2026-12-30 (Asia/Shanghai)

**Library status:** This run is a Cloud agent. The laptop-only Zotero knowledge base and OneDrive corpus were not available, so no local-library query was performed. Every source below is **Not in library**. External retrieval used web search, publisher or agency pages, OpenAlex, Semantic Scholar, and Crossref. A title or abstract alone is not treated as full-text verification.

---

## Executive summary

Electrochemistry is already an operating tool in nuclear energy, and a development tool for several fuel-cycle steps that are not yet industrial for commercial light-water-reactor fuel.

| Use | What electrochemistry does | Maturity from the sources read | Main limit |
|-----|----------------------------|--------------------------------|------------|
| Light-water coolant chemistry | Sets and indicates the electrochemical corrosion potential (ECP) that governs stress-corrosion cracking | Plant practice in BWRs and PWRs | Hydrogen dose, nitrogen-16 transport, and competing cracking modes |
| Zirconium cladding corrosion | Oxide growth and hydrogen pickup are coupled ionic and electronic transport problems | Established mechanism framework; alloy-specific | Quantitative prediction of transition and pickup |
| Aqueous reprocessing | Valence adjustment of U, Np, and Pu without added redox salts | Demonstrated in PUREX equipment, including a plant demonstration | Used as a unit operation inside aqueous flowsheets |
| Molten-salt pyroprocessing | Oxide reduction, electrorefining, and draw-down of actinides | Engineering treatment of EBR-II metal fuel; oxide routes at laboratory and pilot scale | Dendrites, oxide-ion transport, anode life, salt cleanup, safeguards |
| Molten-salt reactors | Redox potential controls alloy corrosion; voltammetry can track salt composition | Demonstrated in principle, including the Molten Salt Reactor Experiment | Durable reference electrodes and irradiated-cable performance |
| Uranium from water | Electrosorption and reductive deposition concentrate uranyl | Strong laboratory results, including natural seawater tests | Natural seawater is ~3 ppb U; many high capacities come from spiked solutions |
| Nuclear hydrogen | Low-temperature electrolysis is demonstrated on a nuclear site; high-temperature steam electrolysis is the efficiency target | 1 MW PEM demonstration; HTSE still precommercial in the IAEA 2025 roadmap | Stack life, heat integration, and cost |
| Decontamination | Anodic dissolution removes a thin contaminated metal layer | Commercial for accessible conducting surfaces | Geometry, secondary waste, and effluent |

The durable scientific core is potential control. In a reactor, the relevant potential is the mixed corrosion potential of structural alloys in irradiated water or molten salt. In reprocessing, the relevant potentials are actinide redox couples relative to salt decomposition and to lanthanide deposition. In uranium recovery from seawater, the relevant issue is selective reduction of a trace ion against a large excess of other ions, oxygen, and water.

---

## 1. Scope and evidence rules

This review covers electrochemical processes that support nuclear fission energy. It does not review reactor physics, enrichment by centrifuges, or purely thermochemical hydrogen cycles except where an agency source contrasts them with electrolysis.

Claims are labeled by what was actually read:

- **Full text or substantial publisher text read:** used for numerical claims.
- **Abstract or agency summary read:** used only for the claim stated in that abstract or summary.
- **Not verified:** a number that appears only in a secondary source, or a paper whose full text was not retrieved.

Molten-salt potentials are meaningful only with the stated reference electrode, salt, and temperature. Where a source reports a potential, the review keeps that source's reference scale.

---

## 2. Operating reactors: coolant potential and cladding corrosion

### 2.1 Boiling-water reactors

In a boiling-water reactor (BWR), boiling strips hydrogen from the core coolant and leaves radiolytic oxygen and hydrogen peroxide. Sarott's Leibstadt overview states that, under normal water chemistry, the ECP of BWR components is typically about +100 to +300 mV versus the standard hydrogen electrode (SHE). The same overview states that the ECP must be lowered below −230 mV (SHE) to reduce the probability of intergranular stress-corrosion cracking or to slow existing cracks. [DOI 10.2533/000942905777675336](https://doi.org/10.2533/000942905777675336) **Not in library.** Full text of the overview was read.

Hydrogen water chemistry injects hydrogen so that radiolytic oxidants recombine. Sarott states that protecting core internals can require at least about 2 ppm hydrogen in the feedwater, and that this concentration increased main-steam-line dose rates attributed to nitrogen-16 by about a factor of six at Leibstadt. Noble-metal chemical addition deposits platinum-group particles that catalyze oxidant recombination, so the same ECP target can be approached at lower hydrogen. Sarott reports that Leibstadt chose hydrogen water chemistry and additional shielding rather than noble-metal addition, citing uncertainty and the near-irreversibility of the noble-metal treatment. That plant choice is an operating decision, not evidence that noble-metal addition is ineffective.

A 2026 accepted manuscript from the Paul Scherrer Institute summarizes a decade of noble-metal work: online injection of a dilute platinum compound, preferably at a low rate under reducing conditions and repeated over time, and the observation that platinum interparticle distance can be more informative than surface loading alone. Direct verification of particle distributions on plant components was still incomplete in that manuscript. [PSI accepted manuscript](https://www.dora.lib4ri.ch/psi/dload/psi%3A90251/PDF/Ritter-2026-A_decade_of_research_on-(accepted_version).pdf) **Not in library.** The accepted-manuscript text was read; journal pagination was not independently confirmed.

Macdonald and Engelhardt place the same issue in a radiolysis framework: oxidizing radiolysis products raise ECP and promote intergranular cracking in BWRs. [DOI 10.3390/cmd3040038](https://doi.org/10.3390/cmd3040038) **Not in library.** The open article text was read.

### 2.2 Pressurized-water reactors

Pressurized-water reactor (PWR) primary circuits are kept reducing by dissolved hydrogen. Macdonald and Engelhardt state that hydrogen suppresses radiolysis, that the ECP is then dominated by the hydrogen electrode reaction, and that the ECP is displaced to approximately −0.85 V (SHE). They also state that this potential is below the critical potential for intergranular cracking of sensitized stainless steels, and more negative than the critical potential associated with hydrogen-induced cracking of mill-annealed Alloy 600. Their text gives a hydrogen range of 20 to 50 cm³/kg H₂O in one passage. **Not in library.**

IAEA-TECDOC-2099 (2025) records the operating ranges used by utilities rather than a single universal optimum. It cites EPRI guidance of 25–50 mL/kg dissolved hydrogen, notes that some authors advocate lower values, and records later practice: an EPRI plant average near 35 mL/kg in 2000–2006 that rose by about 11% through 2021; an EDF target of 35–45 mL/kg; and a typical Japanese range of 25–35 mL/kg. The same TECDOC states that peak primary-water stress-corrosion crack growth of nickel alloys has been associated with about 20 mL/kg, while too little hydrogen risks incomplete radiolysis suppression. Elevated hydrogen can also change nickel solubility and crud deposition. [IAEA-TECDOC-2099](https://www-pub.iaea.org/MTCD/publications/PDF/TE-2099web.pdf) **Not in library.** The relevant hydrogen section was read.

The electrochemical point is that PWR hydrogen control is a compromise among radiolysis suppression, nickel-alloy cracking, and corrosion-product transport. ECP is the measurable link between coolant chemistry and those materials responses. A mixed-potential and oxide-growth analysis extended from BWR conditions to PWR chemistry reported agreement with in-pile loop data within ±100 mV; that comparison is a model-validation claim from the paper abstract, not a reanalysis here. [DOI 10.1080/00223131.2022.2127955](https://doi.org/10.1080/00223131.2022.2127955) **Not in library.** Abstract only.

### 2.3 Zirconium alloy cladding

Waterside corrosion of zirconium cladding is electrochemical even though the usual plant measurement is oxide thickness and hydrogen content, not a polarization curve. The net reaction is oxidation of zirconium by water, with oxygen transport through the oxide and a balancing cathodic process that can deliver hydrogen to the metal.

Motta, Couet, and Comstock review corrosion and hydrogen pickup of cladding alloys. Their abstract states that small composition or microstructure changes produce large, alloy-specific differences; that pretransition kinetics are subparabolic; and that oxide protectiveness is lost at a transition thickness. They rationalize subparabolic kinetics and the hydrogen fraction with a coupled current charge-compensation model: hydrogen pickup increases when electron transport decreases, because hydrogen ingress is then required to close the reaction. [DOI 10.1146/annurev-matsci-070214-020951](https://doi.org/10.1146/annurev-matsci-070214-020951) **Not in library.** Abstract and bibliographic record were read; the full review was not retrieved. Detailed oxide-structure claims beyond that abstract are therefore not repeated as verified findings.

Stoll and Slavinskaya likewise describe zirconium corrosion as a coupled diffusive and electrochemical process and note a shortage of direct electrochemical measurements relative to the size of the empirical literature. [DOI 10.1080/00223131.2022.2127954](https://doi.org/10.1080/00223131.2022.2127954) **Not in library.** Abstract and publisher text excerpts were read.

---

## 3. Aqueous reprocessing

Commercial aqueous reprocessing is dominated by solvent extraction, especially PUREX. Electrochemistry enters as valence control, dissolution, and waste treatment.

Baumgärtner and Schmieder reviewed the early industrial logic: electrolytic oxidation and reduction can change the valence of plutonium, uranium, or neptunium, dissolve fuel or cladding, and destroy process chemicals, while avoiding the salt waste produced by chemical redox reagents. They note early use for anodic dissolution of uranium metal and cladding, and electrolytic production of hydrazine-stabilized U(IV). [DOI 10.1524/ract.1978.25.34.191](https://doi.org/10.1524/ract.1978.25.34.191) **Not in library.** Abstract record was used; the 1978 full text was not re-read in this run.

Schmieder and Galla describe scale-up of electroredox equipment from laboratory cells to the Wiederaufarbeitungsanlage Karlsruhe. Their abstract states that integrating electroreduction of Pu(IV) into liquid–liquid extractors increased plutonium–uranium separation, and that electrooxidation of Pu(III) and hydrazine simplified later steps and reduced contaminated waste. [DOI 10.1023/a:1003834914332](https://doi.org/10.1023/a:1003834914332) **Not in library.** Abstract only.

Kosyakov and Marchenko summarize later literature on electrochemical stabilization of U, Np, and Pu valences during PUREX, dissolution of PuO₂, isolation of noble metals from high-level waste, and breakdown of spent solvents and complexants. [DOI 10.1134/s1066362208040012](https://doi.org/10.1134/s1066362208040012) **Not in library.** Abstract only.

These sources support a bounded conclusion. Aqueous electrochemistry is a practical way to set actinide valence and to avoid some chemical reductants, inside the extraction flowsheet. The accessible evidence in this run is mostly abstract-level for the aqueous plant literature, so process efficiencies and plant inventories are omitted.

---

## 4. Molten-salt pyroprocessing of used fuel

### 4.1 Why molten salts

Kersten, Hawthorne, Williamson, Akolkar, and Duval summarize the process case for electrochemical recycling. Molten salts are used because ionic conductivity is high (they cite values above 1 S/cm) and the electrochemical window is wide (above 3 V). They also cite exchange current densities of about 10–100 mA/cm² for solid-metal deposition in high-temperature salts, and they attribute radiation tolerance to rapid recombination in the salt, in contrast to radiolytic damage in aqueous-organic solvents. [DOI 10.1149/2.f06213f](https://doi.org/10.1149/2.f06213f) **Not in library.** Full perspective text was read.

The same perspective states the fuel-type split that organizes the rest of this section. Metal fuel can go directly to electrorefining. Oxide fuel from light-water reactors needs a prior reduction to metal. Fluoride fuel from a molten-salt reactor would be treated in a fluoride salt rather than in the chloride salts used for metal-fuel refining.

Mirza, Abdulaziz, Maskell, and Wilcock review electrochemical reactor design for reduction, winning, and refining, including precursor form, oxide-to-salt ratio, and oxide-ion concentration as scale-up variables. They also state that pure plutonium metal need not be isolated, because uranium and the other actinides can be recovered together when reduction potentials lie close together. [DOI 10.1039/d2ee02010f](https://doi.org/10.1039/d2ee02010f) **Not in library.** Substantial publisher text was read.

### 4.2 Oxide reduction

For oxide fuel, Kersten et al. describe a porous steel basket of chopped fuel as the cathode, LiCl with about 1 wt% Li₂O at 650 °C, and reduction of UO₂ at potentials negative of −2.40 V versus SHE. They place lithium deposition near −2.47 V versus SHE at the same temperature, only about 70 mV more cathodic, so lithium metal can form and reduce oxide chemically as well as electrochemically. The rate-limiting step they emphasize is outward transport of oxide ion through the solid pellet. Excess Li₂O can make lanthanide-oxide reduction thermodynamically unfavorable relative to lithium deposition. **Not in library.**

Choi and Jeong's earlier overview is the standard process review of oxide reduction in pyroprocessing. [DOI 10.1016/j.pnsc.2015.11.001](https://doi.org/10.1016/j.pnsc.2015.11.001) **Not in library.** Metadata were confirmed; the full 2015 text was not re-read in this run, so its numerical results are not quoted.

Wang et al. (2025) review electrode and salt choices for electroreduction and electrorefining. They state that platinum anodes are common in laboratory oxide-reduction cells but are limited by cost and dissolution, and that graphite anodes can form carbonate that accumulates in the salt. [DOI 10.1007/s11243-025-00660-8](https://doi.org/10.1007/s11243-025-00660-8) **Not in library.** Publisher text was read. The same review reports that the United States has electrorefined nearly 5 tons of used fuel, with uranium and plutonium dissolution of 99.8% and above 99%, and a highest current efficiency of about 80%. The mass figure is consistent with a later DOE statement about recovered HALEU, but the dissolution and current-efficiency percentages were not checked against an INL primary report in this run. Those percentages are **Not verified**.

### 4.3 Electrorefining, co-deposition, and draw-down

After reduction, Kersten et al. describe electrorefining in LiCl–KCl at about 500 °C, or in LiCl at about 650 °C. The metal fuel is the anode. Actinides and many fission products dissolve as chlorides. Noble metals and cladding remain in the anode basket. Uranium can be deposited on one cathode, while a more cathodic cathode co-deposits uranium with plutonium, americium, and neptunium. The deposit is then distilled to remove salt and consolidated.

Lanthanides accumulate in the salt. As their activity rises, their deposition potentials move positive and they can co-deposit with actinides. Draw-down electrolyzes a portion of the salt to remove residual actinides and lanthanides. In chloride salt, the anodic product of draw-down is chlorine. Kersten et al. note that voltammetry can monitor lanthanide concentration so that only part of the salt is treated.

They also identify the unresolved electrode kinetics. At the high actinide concentrations used in a refiner, often above 2 wt%, actinide reactions can be quasi-reversible or irreversible on the voltammetric timescale. Intermediate-valence species can leave the electrode and lower coulombic efficiency. Uranium deposits are typically dendritic; dendrites can detach and reduce recovery.

Hege, Jackson, and Shafer review uranium electrochemistry in molten salts used as coolants and pyroprocessing electrolytes. The reduction sequence they summarize is a one-electron U(IV)/U(III) couple followed by a three-electron deposition of U(III) to uranium metal. They state that current spectroscopic consensus favors hexachloro complexes as the limiting U(III) and U(IV) speciation in chloride melts, and that diffusion is the central transport process in electrorefining. In FLiBe, they note that U(III) reduction to metal lies close to the Be(II)/Be couple, which crowds the solvent window. [DOI 10.1149/1945-7111/acafa9](https://doi.org/10.1149/1945-7111/acafa9) **Not in library.** Substantial publisher text was read.

### 4.4 What has been operated

The clearest engineering example is treatment of Experimental Breeder Reactor-II metal fuel at Idaho National Laboratory. A DOE account dated 31 August 2023 states that spent fuel is placed in a high-temperature molten salt and that an electric current separates highly enriched uranium metal from fission products. The recovered uranium is cleaned and blended down to high-assay low-enriched uranium (HALEU). The same account states that nearly 5 metric tons of HALEU material had been recovered, with a plan to recover approximately 10 metric tons by December 2028. [DOE, 31 August 2023](https://www.energy.gov/ne/articles/spent-nuclear-fuel-retired-government-reactor-getting-second-life) **Not in library.** The DOE page was read.

This is electrometallurgical treatment of sodium-bonded metal fuel, not a commercial plant for light-water-reactor oxide fuel. Im, Lee, and Woo review pyroprocessing together with safeguards and policy. Their accessible text emphasizes that electrorefining is used to recover uranium and transuranics, and that national flowsheets differ: a Korean sequence prioritizes uranium recovery, whereas a United States electrowinning approach co-recovers uranium and transuranics, including with a liquid cadmium cathode. [DOI 10.1007/s11814-024-00263-6](https://doi.org/10.1007/s11814-024-00263-6) **Not in library.** Publisher excerpts were read. Proliferation resistance is a design intent of co-recovery, not a completed safeguards demonstration. The policy paper itself states that pyroprocessing still requires a robust safeguards framework, because the aqueous-reprocessing safeguards system does not transfer unchanged to a hot, batch, high-temperature process.

Yang, Foster, Kim, and Choi review electrochemical monitoring for pyroprocessing. Their abstract identifies multi-element melts, flowing salt, and sensor stability as the practical barriers, and it links monitoring to both efficiency and nonproliferation. [DOI 10.1007/s11814-024-00260-9](https://doi.org/10.1007/s11814-024-00260-9) **Not in library.** Abstract and bibliographic record were read; the full review was not retrieved, so specific sensor accuracies from that paper are not quoted.

Tylka, Willit, Prakash, and Williamson showed that voltammetry can be used for quantitative analysis of actinides in molten salts. [DOI 10.1149/2.0281512jes](https://doi.org/10.1149/2.0281512jes) **Not in library.** Metadata confirmed; full experimental detail was not re-read, so detection limits are not quoted.

### 4.5 Fluoride salts and molten-salt-reactor fuel

Chloride pyroprocessing experience does not transfer directly to fluoride reactor fuel. An Oak Ridge National Laboratory roadmap (July 2025) states that neither bench-scale nor large-scale electrowinning from fluoride salts had yet been demonstrated in the nuclear industry, and it lists measurement of U/TRU and fission-product redox potentials in fluoride salts as a prerequisite. [DOI 10.2172/3030847](https://doi.org/10.2172/3030847) **Not in library.** The roadmap text was read.

Evarts et al. (2026) argue that actinide–lanthanide separation margins in fluoride salts are narrow, and that selectivity will require cathode interactions, redox control, and fluoride-compatible processing rather than inert-electrode potentials alone. They also identify dehalogenation of fission-product salt as a waste-minimization step. [DOI 10.1021/acs.est.6c02696](https://doi.org/10.1021/acs.est.6c02696) **Not in library.** Abstract and an author manuscript excerpt were read. This is a perspective, not a demonstration of a closed fluoride fuel cycle.

An older FLiNaK study reported that uranium could be removed by cathodic deposition, while thorium and the lanthanides studied were too stable for quantitative electrodeposition under those conditions. [DOI 10.1080/18811248.2005.9711054](https://doi.org/10.1080/18811248.2005.9711054) **Not in library.** Publisher excerpt only. The result is salt- and electrode-specific.

---

## 5. Molten-salt reactors: redox control and electrochemical monitoring

In a molten-salt reactor, the fuel or coolant salt is itself an electrolyte in contact with structural alloys. Corrosion is largely a redox problem: if the salt is sufficiently oxidizing, chromium and other alloying elements dissolve.

Zhang, Forsberg, Simpson, Guo, and coauthors reviewed redox-potential control in molten fluoride salts. Their abstract identifies fission, tritium production by transmutation, and contamination by metal fluorides or other oxidizing impurities as the main drivers. Control methods listed are gas sparging, contact with a reducing metal, and soluble redox buffers. Measurement methods listed are electrochemical sensors and optical spectroscopy. [DOI 10.1016/j.corsci.2018.08.035](https://doi.org/10.1016/j.corsci.2018.08.035) **Not in library.** Abstract read from the Semantic Scholar record; the Elsevier full text was not retrieved.

An NRC technical letter report prepared by Idaho National Laboratory (April 2025) evaluates electrochemical monitoring for molten-salt reactors. It states that redox-potential monitoring and control were demonstrated in the Molten Salt Reactor Experiment, a fluoride-fueled system. It also states that “redox potential” is widely used but not uniquely defined: it may mean a measured electrode potential, or a fluorine or chlorine chemical potential. More positive redox potential generally means a more corrosive salt toward structural alloys. [NRC TLR-RES/DE/REB-2025-04](https://www.nrc.gov/docs/ML2508/ML25080A225.pdf) **Not in library.** The report text was read.

The same NRC assessment records several limits that should bound any claim that online electrochemical control is ready for licensing use:

- Fission is mildly oxidizing toward dissolved uranium, so fuel salt drifts oxidizing unless corrected.
- In fluoride salt, disproportionation of UF₃ constrains the usable UF₄/UF₃ ratio.
- For chloride fuel salts, the report finds limited data and limited established practice. UCl₃ is expected to be more stable than UF₃, while UCl₄ is corrosive and should be minimized.
- Graphite and boron-nitride reference-electrode designs for fluorides had not been demonstrated for long-term operation. Boron-nitride containers were described as generally stable for up to 12 days.
- Cable performance for electrochemical measurements in high radiation fields was not fully understood.
- Potentiometry and voltammetry remain attractive because they can, in principle, be run in-line, unlike discrete sampling followed by ICP-MS.

Klie, Rodrigues, and Delpech developed a dynamic reference electrode for fluoride melts, based on generating a transient redox system in situ. [DOI 10.1016/j.electacta.2016.02.042](https://doi.org/10.1016/j.electacta.2016.02.042) **Not in library.** Abstract-level confirmation of the electrode concept; long-term reactor qualification is not claimed by the NRC report.

Delpech and coauthors later reviewed corrosion mitigation in molten salts, including the materials side of the same redox problem. [DOI 10.3390/ma17030581](https://doi.org/10.3390/ma17030581) **Not in library.** Metadata confirmed; full text not used for numerical claims.

A 2026 *Materials Transactions* review by Fukumoto and coauthors restates the control requirement in operational terms: the salt potential must stay inside a window compatible with the structural alloy, and that window moves as fission products, corrosion products, impurities, and actinide ratios change. Buffers discussed include U(IV)/U(III) and Sm(III)/Sm(II). [Materials Transactions 67, MT-M2026010](https://www.jstage.jst.go.jp/article/matertrans/67/10/67_MT-M2026010/_html/-char/en) **Not in library.** Publisher HTML was read. The DOI was not independently confirmed in Crossref during this run, so the J-STAGE URL is the locator used here.

---

## 6. Uranium recovery from water

### 6.1 The separation problem

Seawater uranium is dilute. Liu et al. give the concentration as about 3 ppb, or 3 μg/L, and state that amidoxime polymer sorbents had reached about 3.9 mg/g in a 56-day marine test. [DOI 10.1038/nenergy.2017.7](https://doi.org/10.1038/nenergy.2017.7) **Not in library.** Full publisher text was read.

Resource totals in this literature are not consistent and should not be collapsed into one inventory. Liu et al. cite about 7.6 million tons of identified land uranium and about 4.5 billion tons in seawater. A 2025 *Nature Sustainability* paper instead describes terrestrial reserves of about 1.5 million tonnes. Both papers were read at the abstract or introduction level for these figures. The disagreement is reported here; this review does not adjudicate reserve statistics.

Electrochemical uranium extraction uses the electrode in two related ways. Electrosorption concentrates ions in the double layer or on binding sites. Electrodeposition reduces U(VI) to a less soluble U(IV) solid, which removes the Coulomb barrier of accumulated cations and can regenerate binding sites. Raj, Carrier, Youden, and coauthors review capacitive deionization, electrodeposition, electrodialysis, and electrocoagulation, and they separate drinking-water treatment, site remediation, and seawater mining as different use cases. [DOI 10.1016/j.cej.2024.152341](https://doi.org/10.1016/j.cej.2024.152341) **Not in library.** Substantial publisher text was read from an earlier retrieval of the article page.

### 6.2 What the high capacities mean

Liu, Cui, Chu, and coauthors applied a half-wave rectified alternating voltage to an amidoxime-functionalized carbon electrode. In uranium-spiked real seawater, they reported an extraction capacity of 1,932 mg/g, about nine times their physicochemical control, and kinetics about four times faster. The 1,932 mg/g value was obtained at an initial concentration of about 1,000 ppm or higher, where the physicochemical control saturated near 200–220 mg/g. That is a spiked-solution capacity, not a natural-seawater capacity.

In unspiked seawater at about 3.0 ppb, the same paper flowed 4 L and recovered 1.62 μg of uranium electrochemically, versus 0.56 μg by physicochemical adsorption. The authors identified the aerated deposit as a uranium peroxide, (UO₂)O₂·2H₂O, formed after initial reduction and reaction with peroxide from oxygen reduction. Under nitrogen, the deposit was UO₂. The product identity therefore depends on dissolved oxygen.

Later papers address selectivity and energy use, which the spiked-capacity metric does not capture.

Guo et al. constructed a coordination-and-reduction interface and reported 2.65 mg g⁻¹ d⁻¹ from 25 L of real seawater over 24 h, with a black UO₂ product and low alkali co-deposition. [DOI 10.1038/s41467-025-57113-0](https://doi.org/10.1038/s41467-025-57113-0) **Not in library.** Abstract and introduction were read. The daily capacity is a materials metric under the stated seawater test; it is not a plant production rate.

Wang et al. reported a bipolar cell that couples cathodic uranium reduction with an alternative anodic reaction, operating at 0.6 V. In natural seawater they report uranium selectivity above 85.3%, stability over 45 cycles, energy use of 1,944 kWh per kg U, and a stated cost of US$83.2 per kg U. [DOI 10.1038/s41893-025-01567-z](https://doi.org/10.1038/s41893-025-01567-z) **Not in library.** Abstract and opening text were read. The cost and energy figures are the authors' reported values for that device and test boundary. They are not a market price for nuclear fuel, and they should not be compared with mined-uranium prices without the same system boundary.

Reviews in 2024–2026 agree on the remaining barriers: competing ions, especially vanadium for amidoxime sites; side reactions including oxygen reduction and hydrogen evolution; biofouling; electrode life; and the energy cost of moving and contacting enormous water volumes. [DOI 10.1016/j.cej.2024.152341](https://doi.org/10.1016/j.cej.2024.152341); [DOI 10.1007/s11426-025-3148-4](https://doi.org/10.1007/s11426-025-3148-4); [DOI 10.1002/adfm.202529094](https://doi.org/10.1002/adfm.202529094); [DOI 10.1039/d6ee05545a](https://doi.org/10.1039/d6ee05545a) **Not in library.** The *Chemical Engineering Journal* review and the *Advanced Functional Materials* abstract were read. The *Science China Chemistry* and 2026 *Energy & Environmental Science* items were confirmed by metadata and abstract or publisher summary; their internal performance tables were not re-extracted.

A practical reading of this literature is that electrochemical methods can accelerate and concentrate uranium relative to passive sorption, including in natural seawater tests. They have not been shown, in the sources read here, to supply fuel-cycle quantities of uranium at a demonstrated industrial cost.

---

## 7. Nuclear electricity and heat for hydrogen electrolysis

Nuclear plants already consume hydrogen for generator cooling and, in BWRs, for hydrogen water chemistry. Electrolysis can supply that hydrogen on site, and it can also be considered for larger hydrogen production.

### 7.1 Demonstrated low-temperature electrolysis

DOE reported on 7 March 2023 that Nine Mile Point had begun producing hydrogen by low-temperature electrolysis, replacing trucked hydrogen previously made from fossil fuels, and that the hydrogen would be used for plant operations. The project was described as a cost-shared demonstration. [DOE, 7 March 2023](https://www.energy.gov/ne/articles/nine-mile-point-begins-clean-hydrogen-production) **Not in library.**

Constellation's announcement of the same date states that the system is a 1 MW PEM electrolyzer that uses 1.25 MW and produces 560 kg of hydrogen per day. [Constellation, 7 March 2023](https://www.constellationenergy.com/news/2023/Constellation-Starts-Production-at-Nations-First-One-Megawatt-Demonstration-Scale-Nuclear-Powered-Clean-Hydrogen-Facility.html) **Not in library.** Those capacity figures are the operator's stated demonstration values.

A Nuclear Energy Institute technical note states that the plant uses hydrogen mainly for generator cooling and for injection into reactor coolant to mitigate intergranular stress-corrosion cracking, and that the installed system was expected to save about US$1 million per year relative to delivered hydrogen. [NEI DNP-TIP-2023-04](https://www.nei.org/getContentAsset/5da20dfc-cb09-454e-ac74-f22ae63487b7/8d8ff8d6-b2ae-401b-a63c-f6b108e809d2/DNP-TIP-2023-04-Nine-Mile-Point-Clean-Hydrogen-Production.pdf) **Not in library.** The note was read. It is an industry summary of expected savings, not an audited cost study.

This demonstration shows that a commercial nuclear station can host a megawatt-scale electrolyzer for its own hydrogen demand. Merchant hydrogen cost remains a separate question from that plant-supply demonstration.

### 7.2 High-temperature steam electrolysis

IAEA-TECDOC-1859 (2018) describes high-temperature steam electrolysis in solid-oxide cells. It states that, at 800–1000 °C, electricity consumption can be about 35% lower than conventional electrolysis, because part of the energy is supplied as heat. For one stated case it gives 2.6 kWh of electricity, 0.6 kWh of low-temperature heat, and 0.5 kWh of high-temperature heat per normal cubic meter of hydrogen, an electricity-to-hydrogen efficiency near 90%, and an overall efficiency near 50%. The same TECDOC identifies hydrogen-electrode lifetime, limited by degradation, as the main remaining issue. [IAEA-TECDOC-1859](https://www-pub.iaea.org/MTCD/Publications/PDF/TE-1859web.pdf) **Not in library.** The relevant technology section was read. These figures are the TECDOC's synthesis of earlier development results, including an INL test facility, not a 2026 commercial guarantee.

IAEA Nuclear Energy Series Guide NR-G-4.1 (2025) updates the deployment picture. It states that high-temperature electrolysis is generally more efficient than low-temperature electrolysis because steam supplies part of the energy, and that nuclear heat can raise efficiency relative to PEM or alkaline electrolysis. It also states that stack lifetime is currently significantly shorter for solid-oxide cells than for PEM electrolysis. As of that guide, HTSE was being tested at a few hundred kilowatts and below 0.5 MW, with commercialization expected above 1 MW. For a light-water reactor, the useful nuclear heat is mainly the heat of vaporization from steam at about 150–300 °C; the further temperature rise to about 700–850 °C is supplied by recuperation and electrical topping heat. [IAEA NR-G-4.1](https://www-pub.iaea.org/MTCD/publications/PDF/p15633-PUB2096_web.pdf) **Not in library.** The HTSE section was read.

The electrochemical conclusion is therefore split by temperature. Low-temperature nuclear electrolysis is demonstrated at pilot scale for plant hydrogen. High-temperature electrolysis is the route that can use nuclear heat to reduce electrical demand, and its pacing items remain cell durability and thermal integration. Thermochemical cycles are outside the scope of this electrochemical review.

---

## 8. Electrochemical decontamination

OECD Nuclear Energy Agency guidance describes electrochemical decontamination as anodic dissolution of metal and oxide from conducting surfaces. The workpiece is the anode, either immersed in an electrolyte bath or treated with a moving pad. The method is limited to conducting materials and is poorly suited to complex geometries such as small-diameter pipes. Electropolishing is described as commercially available, capable of decontamination factors typically above 100:1, and generally removing less than 25 μm of metal, leaving a smoother surface with lower tendency to recontaminate. Phosphoric-acid electrolyte must be regenerated or replaced when dissolved iron becomes high enough to precipitate iron phosphate. [OECD/NEA decontamination techniques](https://www.oecd-nea.org/upload/docs/application/pdf/2020-12/decontec.pdf) **Not in library.** The electrochemical section was read.

A 2024 European PREDIS deliverable describes UK National Nuclear Laboratory work on electrolytically assisted surface decontamination, including a gel electrolyte intended for localized in-situ treatment. Coupon tests removed on the order of 10–25 μm from stainless steels. [PREDIS D4.4](https://predis-h2020.eu/wp-content/uploads/2024/05/PREDIS_D4.4-Decontamination_Final-30.4.2024.pdf) **Not in library.** The relevant section was read. These coupon results show that a thin contaminated layer can be removed; they are not a plant decontamination factor.

Electrochemical decontamination is thus a mature surface treatment for accessible metals, with the usual nuclear constraint that the dissolved activity becomes a secondary waste stream.

---

## 9. Cross-cutting gaps

Several gaps recur across otherwise separate applications.

1. **Reference electrodes and potential scales.** Pyroprocessing, molten-salt reactors, and plant ECP measurements all depend on a stable reference. High-temperature reference electrodes remain a practical limit for long-duration molten-salt service, according to the 2025 NRC assessment.

2. **Selectivity under real inventories.** Actinide–lanthanide separation in chloride refiners is established enough to operate, but dendrites, multivalent intermediates, and salt loading still limit recovery. Fluoride salts have narrower published separation margins and less engineering demonstration. Seawater electrodes face a different selectivity problem: uranium at ppb levels against high concentrations of other ions.

3. **Radiation and impurities.** Molten salts tolerate radiation better than organic process solvents, but oxide, moisture, and fission products still shift redox conditions. Irradiated cable qualification for online electrochemical sensors was identified as incomplete.

4. **Scale and waste.** Engineering electrorefining of metal fuel is real. Commercial oxide-fuel pyroprocessing is not established by the sources read here. Every electrochemical cleanup step, including decontamination and draw-down, creates a secondary stream that has to be immobilized.

5. **Evidence quality.** Many recent uranium-extraction papers report capacities from spiked solutions. Many aqueous-reprocessing electrochemical papers are older plant studies whose full texts were not re-read here. Deployment claims should stay attached to the fuel type, salt, concentration, and test duration that were actually measured.

---

## 10. Key sources

| Topic | Source | What was used | Library |
|-------|--------|---------------|---------|
| Electrochemical UNF recycling | Kersten et al., *Electrochem. Soc. Interface* (2021), [10.1149/2.f06213f](https://doi.org/10.1149/2.f06213f) | Process sequence, salt properties, oxide-reduction and dendrite limits | Not in library |
| Molten-salt nuclear electrochemistry | Mirza et al., *Energy Environ. Sci.* (2023), [10.1039/d2ee02010f](https://doi.org/10.1039/d2ee02010f) | Reactor design, co-recovery, scale-up variables | Not in library |
| Uranium speciation and redox | Hege et al., *J. Electrochem. Soc.* (2023), [10.1149/1945-7111/acafa9](https://doi.org/10.1149/1945-7111/acafa9) | U(IV)/U(III)/U metal sequence; chloride complexes; FLiBe window | Not in library |
| EBR-II electrochemical recovery | DOE Office of Nuclear Energy (31 Aug 2023) | Nearly 5 t HALEU recovered; 10 t planned by Dec 2028 | Not in library |
| MSR electrochemical monitoring | Cao, Fredrickson, Marsden, NRC TLR-RES/DE/REB-2025-04 | MSRE experience; reference-electrode and chloride-salt gaps | Not in library |
| Fluoride redox control | Zhang et al., *Corros. Sci.* (2018), [10.1016/j.corsci.2018.08.035](https://doi.org/10.1016/j.corsci.2018.08.035) | Control and measurement methods; abstract | Not in library |
| BWR ECP control | Sarott, *Chimia* (2005), [10.2533/000942905777675336](https://doi.org/10.2533/000942905777675336) | −230 mV (SHE) criterion; hydrogen and noble-metal practice | Not in library |
| PWR hydrogen chemistry | IAEA-TECDOC-2099 (2025) | Utility hydrogen ranges and competing effects | Not in library |
| Zr cladding corrosion | Motta, Couet, Comstock, *Annu. Rev. Mater. Res.* (2015), [10.1146/annurev-matsci-070214-020951](https://doi.org/10.1146/annurev-matsci-070214-020951) | Coupled corrosion and hydrogen pickup; abstract | Not in library |
| Aqueous electroredox | Schmieder and Galla, *J. Appl. Electrochem.* (2000), [10.1023/a:1003834914332](https://doi.org/10.1023/a:1003834914332) | PUREX electroreduction scale-up; abstract | Not in library |
| Seawater uranium, spiked and natural | Liu et al., *Nat. Energy* (2017), [10.1038/nenergy.2017.7](https://doi.org/10.1038/nenergy.2017.7) | HW-ACE method; 1,932 mg/g only in spiked tests | Not in library |
| Low-voltage seawater cell | Wang et al., *Nat. Sustain.* (2025), [10.1038/s41893-025-01567-z](https://doi.org/10.1038/s41893-025-01567-z) | 0.6 V; authors' energy and cost figures | Not in library |
| Nuclear PEM demonstration | DOE and Constellation (7 Mar 2023) | Nine Mile Point low-temperature electrolysis | Not in library |
| HTSE status | IAEA-TECDOC-1859 (2018); IAEA NR-G-4.1 (2025) | Efficiency rationale; durability and scale | Not in library |
| Electrochemical decontamination | OECD/NEA decommissioning guidance | DF and metal-removal bounds | Not in library |

---

## 11. Open questions

- Can oxide-fuel reduction and refining be operated at commercial throughput with acceptable anode life, salt recycle, and safeguards accounting?
- Which reference electrode and redox buffer can hold a molten-salt reactor inside its alloy window for a full operating cycle, in fluoride and in chloride salts?
- For seawater uranium, what recovery, selectivity, and energy use are obtained in untreated seawater over months, after biofouling and electrode aging, rather than in short spiked tests?
- For nuclear hydrogen, what stack life and heat-integration scheme make high-temperature electrolysis preferable to the already demonstrated low-temperature route?
- How should plant ECP targets be set when the same hydrogen addition that slows one cracking mode can accelerate another or change crud transport?

---

## Method note

Search terms covered pyroprocessing, molten-salt reactor redox control, light-water coolant potential, zirconium corrosion, aqueous reprocessing electrochemistry, uranium extraction from water, nuclear hydrogen electrolysis, and electrochemical decontamination. OpenAlex was used to confirm recent review coverage. Crossref was used to confirm DOIs where the query succeeded. Numbers were taken only from pages or abstracts that were read. Where a secondary review reported an efficiency that was not checked against a primary plant report, the review says so.
