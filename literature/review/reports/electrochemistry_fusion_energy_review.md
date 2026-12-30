# Literature review: Electrochemistry in fusion energy

**Focus:** Where electrochemical reactions, cells, and potential measurements enter deuterium–tritium fusion: tritiated-water electrolysis, hydrogen-isotope separation, blanket chemistry, tritium sensing, and water-coolant corrosion potential.

**Companion note:** Fission uses are reviewed in `electrochemistry_nuclear_energy_review.md`. The four gaps on electrolyser life, isotope-separation throughput, FLiBe redox measurement, and ITER cooling-water potential are examined in `electrochemistry_fusion_open_questions_review.md`.

**Generated:** 2026-12-30 (Asia/Shanghai)

**Library status:** This run is a Cloud agent. The laptop-only Zotero knowledge base was not available, so no local-library query was performed. Every source below is **Not in library**. A title or abstract alone is not treated as full-text verification. ITER has not operated, so coolant-potential numbers for ITER are model results, not plant measurements.

---

## Executive summary

Fusion does not generate electricity by an electrochemical cell. Electrochemistry still sits in the fuel cycle and in materials control, because tritium is scarce, radioactive, and chemically bound as water, hydride, or fluoride.

| Use | Electrochemical role | Maturity from the sources read | Main limit |
|-----|----------------------|--------------------------------|------------|
| Water detritiation | Electrolysis splits tritiated water so catalytic exchange can strip tritium from the hydrogen stream | Selected for the ITER Water Detritiation System; laboratory electrolysers tested for radiation dose | Polymer radiation life, tritium holdup in the membrane, deuterium co-enrichment |
| Isotope separation | Electrolysis, fuel cells, and graphene pumps enrich or deplete H, D, and T | Laboratory separation factors of order 8–20 | Low throughput relative to fusion plants; Nafion degradation in tritium service |
| FLiBe blanket | Redox potential set by TF/T₂ controls alloy corrosion | Laboratory redox control with beryllium; fusion-relevant compatibility data remain sparse | Coupled tritium recovery and corrosion; no qualified long-life structural material identified in the 2024 ORNL assessment |
| Liquid lithium blanket | Direct electrolysis of LiT through a lithium-ion ceramic | Proof of concept with H and D, not a flowing tritium blanket | Scale-up, flowing lithium, and impurity control |
| Pb–Li blanket | Electrochemical transfer of oxide and other light impurities into chloride salt | Bench demonstration of impurity transfer | Mainstream tritium extraction remains permeation, not electrolysis |
| Hydrogen / tritium sensing | Proton-conducting ceramics measure hydrogen activity | Laboratory sensors aimed at Pb–Li blankets | Calibration in flowing, irradiated breeder; tritium-specific qualification |
| Water cooling | Radiolysis sets the electrochemical corrosion potential of stainless steel and copper alloys | Chemistry specifications and mixed-potential models; no operating ITER data | Hydrogen addition may not suppress radiolysis in the plasma-flux region |

The fusion literature therefore uses electrochemistry in two different ways. In the tritium plant, electrolysis is a process step. In blankets and cooling loops, electrode potential or redox potential is a control variable for corrosion and impurity chemistry.

---

## 1. Scope

This note covers electrochemical steps that support a deuterium–tritium fusion plant. Cryogenic distillation is mentioned only where a source contrasts it with electrolysis, because ITER’s isotope separation system is a distillation system rather than an electrochemical one. Plasma physics, magnet power supplies, and superconducting cables are outside the scope.

Evidence labels match the companion fission note: full text or substantial publisher text was used for numerical claims; abstract-only sources are identified as such.

---

## 2. Water detritiation: electrolysis as the front end

Tritiated water is produced when tritium exchanges into cooling water, permeates into steam systems, or is oxidized in detritiation dryers. Discharging that water is limited by tritium emission rules, so the water has to be processed and the tritium returned to the fuel cycle.

### 2.1 Combined electrolysis and catalytic exchange

Boniface, Gnanapragasam, Ryland, Suppiah, and Perevezentsev state that the ITER Water Detritiation System is based on combined electrolysis and catalytic exchange (CECE), and that the exchange column and the electrolyser are the two key components. Their 2017 paper evaluates those design conditions with a Canadian Nuclear Laboratories process model, including feeds with high deuterium. [DOI 10.1080/15361055.2017.1290970](https://doi.org/10.1080/15361055.2017.1290970) **Not in library.** Abstract read; optimized column conditions from the full paper were not re-extracted.

A 2021 Fusion for Energy procurement presentation describes the same CECE duty: crack tritiated water into hydrogen and oxygen, strip residual tritium from the hydrogen before stack discharge, and return tritium to the isotope separation system. The design point stated on those slides is 20 kg/h at 10 Ci/kg. The preliminary layout shows electrolyser units rated up to 500 Ci/kg and liquid-phase catalytic-exchange columns about 16 m tall and 500 mm in diameter. [F4E, ITER Business Meeting, 7–8 April 2021](https://indico.iter.org/event/14/attachments/95/137/Fuel_Cycle_Procurements_by_F4E.pdf) **Not in library.** The presentation was read. Procurement dates on those 2021 slides are not treated here as the 2026 project status.

An ITER Organization / ASNR tritium white paper describes the CECE flow in more detail. There is no liquid product: essentially all feed water is electrolysed. Fresh water and tritiated water enter at comparable rates, so electrolyser capacity is roughly twice the tritiated-water throughput. The electrolysers are solid-polymer cells rather than potassium-hydroxide cells, which avoids a liquid alkaline waste. Most of the hydrogen goes to the exchange column; a smaller fraction goes to isotope separation. [ASNR tritium white paper, ITER detritiation section](https://reglementation-controle.asnr.fr/sites/tritium/144/) **Not in library.** The page text was read.

Bukin et al. review water detritiation and conclude, from thermodynamic comparison, that water distillation and chemical exchange between hydrogen and water are the most promising methods. Their ITER comparison is the application case. [DOI 10.1080/15361055.2022.2099180](https://doi.org/10.1080/15361055.2022.2099180) **Not in library.** Abstract only. Distillation is therefore a competing industrial route; CECE is the route selected in the ITER design sources read here, not the only technically discussed route.

### 2.2 The electrolyser itself

Iwai, Yamanishi, Hiroki, Yagi, and Tamada designed a solid-polymer electrolyser for high-level tritiated water in the ITER Water Detritiation System. The abstract states an ITER requirement of 530 kGy, a cell built with Pt–Ir on Nafion N117, Viton seals, and polyimide insulation, and a gamma-irradiation test that demonstrated durability to 530 kGy. The electrolyser is designed for about 9 TBq/kg tritiated water. Tritiated water bound in the Nafion membrane was harder to remove than free water. [DOI 10.13182/fst08-a1853](https://doi.org/10.13182/fst08-a1853) **Not in library.** Abstract read.

An earlier Iwai et al. paper relates 9 TBq/kg for two years to that same 530 kGy dose and reports that Nafion retained tensile strength and ion-exchange capacity to 850 kGy in their irradiation tests. [DOI 10.1016/j.fusengdes.2005.09.036](https://doi.org/10.1016/j.fusengdes.2005.09.036) **Not in library.** Publisher text of the introduction and conclusions was read.

A 2024 Chinese review of CECE for light-water detritiation, written mainly for fission and reprocessing water, makes the same hardware distinction: alkaline electrolysers are treated as the mature option, with limited liquid inventory and better stated radiation tolerance, while PEM electrolysers avoid alkaline electrolyte but remain limited by tritium damage. [DOI 10.16511/j.cnki.qhdxxb.2024.27.019](https://doi.org/10.16511/j.cnki.qhdxxb.2024.27.019) **Not in library.** English abstract read. That fission-oriented review is useful for the electrolyser tradeoff; it is not an ITER design document.

Electrolysis in CECE has two jobs. It is the chemical step that converts water to hydrogen. It is also an isotope-separation step, because protium is released preferentially and tritium concentrates in the remaining water. That kinetic isotope effect is useful for enrichment and is a reason the electrolyser inventory becomes highly tritiated.

---

## 3. Electrochemical hydrogen-isotope separation

Cryogenic distillation is the established fusion isotope-separation method. Shere, Hill, Mays, Lawless, Brown, and Perera review ten alternatives for future fusion plants. They state that cryogenic distillation remains the leading conventional method, with separation factors of about 2.3 for H₂/D₂ and 1.5 for H₂/HD at 24 K, and that ITER’s isotope separation system will use cryogenic distillation. Their DEMO illustration assumes about 313 g of tritium consumed per day for 2 GW, and an inner-loop throughput that could reach about 13 kg/day if burn-up is 2%. Those DEMO numbers are scenario values from that review, not measured plant throughputs. [DOI 10.1016/j.ijhydene.2023.10.282](https://doi.org/10.1016/j.ijhydene.2023.10.282) **Not in library.** Substantial publisher text was read.

### 3.1 Graphene electrochemical pumping

Lozada-Hidalgo, Geim, and coauthors reported electrochemical pumping of protons and deuterons through chemical-vapour-deposited graphene. The abstract gives a proton–deuteron separation factor of around 8 despite cracks, and projects energy use orders of magnitude below existing heavy-water technology. It also projects that 30 m² of graphene could match the heavy-water output of modern plants, and that tritium separation should be more selective still. [DOI 10.1038/ncomms15215](https://doi.org/10.1038/ncomms15215) **Not in library.** Abstract and introduction were read. The separation factor is an experimental claim. The plant-scale energy and area figures are projections, not a demonstrated detritiation plant.

Shere et al. summarize later graphene and hexagonal boron nitride results: separation factors near 10, with about 8 on larger membranes because of defects, and later reports near 14. They state that the graphene membrane can operate near 0.5 V, against about 1.76 V for an alkaline electrolysis cell, and that the energy requirement is about 70% lower than electrolysis. They also state the practical limits: Pd or Pt decoration raises cost, and the reported proton flux is 0.064 A/cm² at 0.5 V, compared with about 1.5 A/cm² for PEM electrolysis and 0.5 A/cm² for alkaline electrolysis. For tritium service they identify water inventory and Nafion degradation as the major challenges. **Not in library.**

### 3.2 PEM electrolysis and fuel-cell enrichment

Zabolockis et al. built a water-phase tritium enrichment system from a PEM electrolyser and a fuel cell. Unmodified membranes gave electrolysis separation factors of 8.9 ± 0.7 for Nafion and 10 ± 1 for SPEEK. A graphene layer raised the Nafion result to 12 ± 3. SPEEK with graphene reached 20 ± 4. The fuel cell recovered on the order of 0.1 W in their test. [DOI 10.1088/1741-4326/ad1af4](https://doi.org/10.1088/1741-4326/ad1af4) **Not in library.** Open publisher text was read. This is a laboratory enrichment result. The authors themselves note that literature electrolysis separation factors can reach about 15, so their unmodified-membrane values are comparative measurements on their setup, not an upper bound for electrolysis.

Wang et al. review electrochemical H/D separation by water electrolysis, fuel cells, and electrochemical hydrogen pumping. [DOI 10.1039/d5ta02337h](https://doi.org/10.1039/d5ta02337h) **Not in library.** Abstract and metadata only; separation-factor tables from that review were not extracted.

Khan et al. review electrochemical tritium separation for fission and fusion. [DOI 10.1016/j.anucene.2025.111857](https://doi.org/10.1016/j.anucene.2025.111857) **Not in library.** Metadata and reference list were seen; the full text was not used for numerical claims.

The bounded conclusion is that electrochemical isotope effects are large enough to be interesting, and graphene can raise the separation factor further in laboratory cells. None of the sources read here shows an electrochemical separator replacing cryogenic distillation for ITER- or DEMO-scale throughput.

---

## 4. Blanket chemistry

### 4.1 FLiBe: tritium chemistry and corrosion are the same redox problem

Petti, Smolik, Simpson, and coauthors state the fusion FLiBe problem directly. Irradiation produces tritium and free fluorine. Fluorine can form TF, react with impurities, or attack structural metal. Corrosion is usually a redox process, and control is best achieved by controlling free fluorine with a redox agent. They selected beryllium for that role. [DOI 10.1016/j.fusengdes.2005.08.101](https://doi.org/10.1016/j.fusengdes.2005.08.101) **Not in library.** Publisher text was read.

The same JUPITER-II update reports laboratory redox tests with beryllium. HF at concentrations about 100 times higher than expected in a fusion blanket was converted rapidly to H₂, and dissolved beryllium continued to reduce HF after the metal was removed. The authors state that measurement limits prevented experiments at typical blanket HF concentrations. **Not in library.**

Pint, Kiosidou, Sulejmanovic, and Humrickhouse, in a 2024 ORNL materials assessment for FLiBe fusion blankets, state that pure FLiBe is not chemically inert once irradiation, moisture, or impurities shift the salt chemistry. Neutron irradiation can produce HF, and tritium can form TF, which behaves chemically like HF. Moisture can react with BeF₂ to generate HF. They write the redox reactions explicitly: beryllium captures free fluorine, and

$$
2\mathrm{TF} + \mathrm{Be} \rightarrow \mathrm{BeF_2} + \mathrm{T_2}
$$

The TF/T₂ ratio sets the salt redox potential and thereby the extent of corrosion. T₂ is the form recovered for fuel recycle. The same assessment states that little compatibility data exist for fusion-relevant materials in FLiBe, that much of the available data are static tests under mixed conditions, and that a salt-compatible, low-activation structural material for the stated blanket conditions had not yet been identified. [DOI 10.2172/2455087](https://doi.org/10.2172/2455087) **Not in library.** The report text was read.

Zhang et al. reviewed redox control for molten fluoride salts in the broader fission and fusion context: gas sparging, contact with a reducing metal, and soluble buffers, measured by electrochemical sensors or optical spectroscopy. Their 2018 assessment was that laboratory methods existed, but long-lived fluoride reference electrodes and non-isothermal loop demonstrations were still missing. [DOI 10.1016/j.corsci.2018.08.035](https://doi.org/10.1016/j.corsci.2018.08.035) **Not in library.** Abstract read, including the later Semantic Scholar record used in the fission note.

Vergari, Scarlat, Hayes, and Fratoni quantified the corrosion effect of neutron activation of FLiBe for FHR and ARC cases. [DOI 10.1016/j.nme.2022.101289](https://doi.org/10.1016/j.nme.2022.101289) **Not in library.** Abstract read from the publisher record; the full paper was not retrieved, so activation-rate numbers are not quoted.

Electrochemistry enters FLiBe blankets as redox measurement and control. It is not, in the sources read here, a demonstrated industrial tritium-extraction plant for a fusion blanket.

### 4.2 Liquid lithium: electrolysis of lithium tritide

Tritium in liquid lithium is chemically bound. Teprovich, Garcia-Diaz, and coauthors state that at 500 °C the tritium vapour pressure over lithium is only about 3.4 × 10⁻⁹ Pa, so vacuum recovery from the cover gas is ineffective, and that blanket inventory targets are near 1 appm. They demonstrated extraction of hydrogen and deuterium from molten lithium by electrolysis through a lithium-ion conducting ceramic in direct contact with the metal. The 2019 paper reports LLZO tests at 550 °C, with hydrogen release starting when the cell voltage was applied and stopping at open circuit. [DOI 10.1016/j.fusengdes.2018.11.018](https://doi.org/10.1016/j.fusengdes.2018.11.018) **Not in library.** Abstract, research highlights, and introduction were read. The experiment used hydrogen and deuterium, not a flowing tritium blanket.

The preceding SRNL report describes the same concept as a replacement for molten-salt extraction of LiT, and reports a laboratory exchange current density of 3.06 mA/cm² for LiH electrolysis at 350 °C with LLZO. [DOI 10.2172/1224027](https://doi.org/10.2172/1224027) **Not in library.** The OSTI abstract and the report excerpts returned with the search record were used for the current-density figure. This remains a proof of concept.

### 4.3 Pb–Li: impurity electrochemistry, permeation for tritium

Konys, Krauss, and Schroer review corrosion in lead alloys. For Pb–17Li they state that dissolution corrosion is the main mechanism for iron-based alloys, because the oxygen potential is too low for protective oxide films. Coatings are therefore required at blanket temperatures. That chemistry is different from lead–bismuth, where oxygen control can stabilize oxide films. [DOI 10.5006/1.3278330](https://doi.org/10.5006/1.3278330) **Not in library.** Abstract read.

Miyagaki, Yagi, and Okada studied electrochemical extraction and monitoring of impurities from lead–lithium and lithium using LiCl–KCl. Their abstract states that the work addresses transfer of hydrogen and nitrogen impurities. [DOI 10.1080/15361055.2020.1716457](https://doi.org/10.1080/15361055.2020.1716457) **Not in library.** Abstract-level confirmation. A related Fusion Engineering and Design paper reports that oxide impurities can transfer from Li–Pb into the chloride salt; about 60% transfer on contact is a claim from the publisher excerpt, and the full paper was not re-read, so that percentage is **Not verified** beyond the excerpt.

For tritium recovery from flowing Pb–Li, a 2023 ENEA study tested a permeator-against-vacuum mock-up at about 450 °C. [DOI 10.3390/en16073022](https://doi.org/10.3390/en16073022) **Not in library.** The abstract was read. The point for this review is limited: the tritium extractor tested in that paper is a permeation device. Electrochemistry is being explored for impurity removal and sensing, and is not the demonstrated tritium-extraction baseline in the sources read here.

Si, Lu, and Ji review compatibility of fusion structural materials with liquid lithium and Pb–Li, including flow effects and the need to measure and adjust oxygen. [DOI 10.1088/1742-6596/1637/1/012037](https://doi.org/10.1088/1742-6596/1637/1/012037) **Not in library.** Publisher excerpts were read. The review is a materials-compatibility source, not an electrochemical-sensor qualification.

---

## 5. Electrochemical hydrogen sensors for liquid breeders

Juhera, Colominas, and Abellà report amperometric hydrogen sensors intended for fusion reactors. The related IQS laboratory abstracts describe proton-conducting ceramics operated near 500–650 °C, in potentiometric or amperometric mode, for hydrogen measurement relevant to Pb–Li blankets. [DOI 10.1016/j.fusengdes.2017.01.049](https://doi.org/10.1016/j.fusengdes.2017.01.049) **Not in library.** The Elsevier full text was not retrieved. The DOI and title were confirmed by Crossref. Performance numbers from laboratory abstracts that were not re-read as the journal paper are not quoted.

A 2022 review of proton-conducting zirconates covers tritium monitors, recovery, and hydrogen pumps, and states that doping, electrode compatibility, and high-temperature sensing remain open. [PMC review of zirconate hydrogen devices](https://pmc.ncbi.nlm.nih.gov/articles/PMC9609721/) **Not in library.** The open review text was read. It is a materials review, not a fusion-blanket demonstration.

These sensors matter because blanket tritium accounting and corrosion control both need a chemical measurement that can survive the breeder. The sources read here support laboratory feasibility, not installed fusion-plant sensors.

---

## 6. Water-cooled components: corrosion potential under radiolysis

ITER cooling water is closer to light-water-reactor chemistry than to blanket chemistry, with two differences that affect electrochemistry: lower temperature, and radiolysis without the boiling and hydrogen stripping of a BWR.

Molander’s 2008 Studsvik review for the ITER tokamak cooling-water systems states that hydrogen was planned for most systems, except possibly the vacuum vessel, and that European studies found radiolysis suppression comparable to light-water reactors was not obtained. Residual oxidant was judged sufficient to keep the corrosion potential high. The chemistry table in that review, taken from earlier ITER specifications based on BWR guidelines, lists hydrogen addition of 25 cm³/kg. The same review flags copper-alloy corrosion in oxidizing water, crevice corrosion, and the need to know redox conditions before judging irradiation-assisted cracking. [Molander, AIChE 2008](https://skoge.folk.ntnu.no/prost/proceedings/aiche-2008/data/papers/P131977.pdf) **Not in library.** The presentation PDF was read. It is a 2008 review, not the current ITER chemistry specification.

Macdonald and Engelhardt later reviewed radiolysis and corrosion potential for water-cooled fission and fusion reactors. They state that ITER had not operated, so no plant electrochemical-corrosion-potential data existed. They summarize a Wikman et al. calculation, using 25 cm³/kg hydrogen, in which the potential during a plasma burn at 150 °C is about +100 mV versus SHE and falls to about −460 mV versus SHE during the dwell. In a separate calculation they use a dissolved-hydrogen concentration of 80 ppb, about 0.89 cm³/kg. In that case they predict about −0.324 V (SHE) outside the plasma-flux region, low enough in their model to keep crack growth below 10⁻⁹ cm/s, and about +0.380 V (SHE) in the plasma-flux region. The abstract of the same paper prints a crack-growth rate of 2.7 × 10⁻⁶ cm/s for that in-flux case; a nearby paragraph prints 2.5 × 10⁻⁶ cm/s. Both are model outputs. The authors recommend revisiting hydrogen water chemistry for ITER. [DOI 10.3390/cmd3040038](https://doi.org/10.3390/cmd3040038) **Not in library.** The open article text was read.

The 25 cm³/kg figure in the 2008 review and the 80 ppb figure in the 2022 review are not the same specification. This note does not reconcile them. Both sources agree on the electrochemical issue: hydrogen addition is intended to lower oxidant levels, and the corrosion potential is the link between radiolysis and cracking. Copper alloys are a separate concern because Molander’s review states that reducing conditions are needed to protect copper, while irradiated regions may remain oxidizing.

Saji’s ICONE paper estimates about 70 mV of potential difference between high-dose and out-of-flux regions from a long-cell corrosion model. [DOI 10.1115/icone20-power2012-55046](https://doi.org/10.1115/icone20-power2012-55046) **Not in library.** Abstract only.

---

## 7. What is established, and what is not

Established enough to appear in ITER fuel-cycle design sources:

- Water detritiation by electrolysis plus catalytic exchange.
- Cryogenic distillation, not electrolysis, for ITER isotope separation.
- Radiation qualification work on solid-polymer electrolyser materials.

Demonstrated in laboratories, not as fusion-plant processes:

- Graphene and PEM electrochemical isotope separation.
- Direct electrolysis of hydrogen or deuterium from lithium.
- Beryllium redox control of HF or TF in FLiBe.
- Proton-ceramic hydrogen sensors.

Still limiting:

- Tritium damage and tritium holdup in polymer electrolysers.
- Low flux of graphene isotope pumps.
- Coupled control of TF, T₂ permeation, and alloy corrosion in FLiBe, with sparse fusion-relevant compatibility data.
- Absence of operating electrochemical-corrosion-potential data for ITER cooling water.
- Disagreement among published ITER hydrogen specifications, which changes the predicted corrosion potential.

---

## 8. Key sources

| Topic | Source | What was used | Library |
|-------|--------|---------------|---------|
| ITER CECE design check | Boniface et al., *Fusion Sci. Technol.* (2017), [10.1080/15361055.2017.1290970](https://doi.org/10.1080/15361055.2017.1290970) | CECE as the ITER WDS basis; abstract | Not in library |
| ITER WDS procurement description | Piazza, F4E (2021) | 20 kg/h at 10 Ci/kg; electrolyser and column layout | Not in library |
| Tritiated-water electrolyser | Iwai et al., *Fusion Sci. Technol.* (2008), [10.13182/fst08-a1853](https://doi.org/10.13182/fst08-a1853) | 530 kGy; ~9 TBq/kg; Nafion holdup; abstract | Not in library |
| Fusion isotope-separation options | Shere et al., *Int. J. Hydrogen Energy* (2024), [10.1016/j.ijhydene.2023.10.282](https://doi.org/10.1016/j.ijhydene.2023.10.282) | Distillation baseline; graphene flux and voltage | Not in library |
| Graphene isotope pump | Lozada-Hidalgo et al., *Nat. Commun.* (2017), [10.1038/ncomms15215](https://doi.org/10.1038/ncomms15215) | Separation factor ~8; scale-up projections labeled as projections | Not in library |
| Graphene PEM tritium enrichment | Zabolockis et al., *Nucl. Fusion* (2024), [10.1088/1741-4326/ad1af4](https://doi.org/10.1088/1741-4326/ad1af4) | Separation factors 8.9 to 20 | Not in library |
| FLiBe redox and corrosion | Petti et al., *Fusion Eng. Des.* (2006), [10.1016/j.fusengdes.2005.08.101](https://doi.org/10.1016/j.fusengdes.2005.08.101) | TF formation; Be redox control | Not in library |
| FLiBe blanket materials | Pint et al., ORNL (2024), [10.2172/2455087](https://doi.org/10.2172/2455087) | TF/T₂ and corrosion; sparse compatibility data | Not in library |
| LiT electrolysis concept | Teprovich et al., *Fusion Eng. Des.* (2019), [10.1016/j.fusengdes.2018.11.018](https://doi.org/10.1016/j.fusengdes.2018.11.018) | H and D extraction from molten lithium | Not in library |
| Pb–Li corrosion chemistry | Konys et al., *Corrosion* (2007), [10.5006/1.3278330](https://doi.org/10.5006/1.3278330) | Low oxygen potential; dissolution corrosion; abstract | Not in library |
| ITER water chemistry, 2008 | Molander, AIChE (2008) | Hydrogen addition; radiolysis suppression concerns | Not in library |
| ITER corrosion-potential models | Macdonald and Engelhardt (2022), [10.3390/cmd3040038](https://doi.org/10.3390/cmd3040038) | Model ECPs; no operating data | Not in library |

---

## 9. Open questions

- Can a solid-polymer electrolyser hold performance and tritium containment at the concentration and dose required by the ITER water detritiation design?
- Can electrochemical isotope separation reach fusion throughput, or will it remain a low-inventory laboratory method beside cryogenic distillation?
- Which redox measurement can follow TF/T₂ in a flowing, irradiated FLiBe blanket for a full operating cycle?
- Can lithium-tritide electrolysis be scaled from hydrogen and deuterium coupons to flowing lithium at blanket temperature?
- Which hydrogen specification, and which corrosion-potential limit, will ITER cooling water actually use once radiolysis measurements exist?

---

## Method note

Searches covered water detritiation, electrochemical isotope separation, FLiBe redox chemistry, liquid-lithium and Pb–Li blankets, tritium sensors, and ITER cooling-water corrosion. Crossref was used to confirm DOIs where the query succeeded. Numbers were taken from source text that was read. Model predictions are labeled as model predictions. Laboratory separation factors are not treated as plant performance.
