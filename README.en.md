# Self-Assembled Monolayers (SAMs): molecularly ordered organic films on oxide and metal surfaces

- Date: 2026-12-04 17:11 (Asia/Shanghai)
- Field: Chemistry
- Status: Open — formal statement, NOT proved

## Background

Self-Assembled Monolayers (SAMs) are organic monolayer films that form spontaneously on a substrate and contain ordered molecules. Each molecule typically has three parts: an anchoring headgroup that chemisorbs to the substrate, an intermediate chain (most often an alkyl chain) held together by inter-chain van der Waals packing, and a terminal functional group exposed outward that sets the properties of the external surface. By changing the headgroup, chain length and terminal group, surface wettability, chemical reactivity, biocompatibility and electronic properties can be tuned at the nanoscale.

Before the SAM concept, Langmuir–Blodgett films were studied from the 1930s: molecules arranged into a monolayer at the liquid–gas interface and were then transferred onto a solid surface, but early films were mostly amorphous and weakly bound. In 1980, Jacob Sagiv (Weizmann Institute of Science, Israel) showed for the first time that a molecular monolayer can be formed directly by adsorption from solution: silane-terminated molecules chemisorb on hydroxyl-bearing oxide surfaces (silicon oxide, glass, and similar) through siloxane (Si–O–Si) bonds to produce well-defined ordered monolayers; octadecyltrichlorosilane (OTS) is a representative system. He also showed that different molecules could be incorporated into the monolayer to tune functions such as fluorescence and wetting.

In June 1983, Ralph G. Nuzzo and David L. Allara (then at Bell Labs) demonstrated two-dimensional self-assembled monolayers of sulfur-functionalized long-chain molecules strongly bound to bare metal surfaces on highly crystalline gold films. Using infrared and other optical spectroscopies, they inferred the packing, orientation and the outward direction of the functional groups, providing a scientific basis for the rational design of functional SAMs. Later, George M. Whitesides (Harvard University) and his team advanced SAM applications and patterning, developing soft lithography, microcontact printing, and the use of SAMs as resists in nanofabrication.

During film growth, after a clean metal or oxide substrate is immersed in a dilute molecular solution, adsorption, surface diffusion, nucleation and growth first produce a fairly dense coverage within seconds to minutes. A slower reorganization step then follows, which at room temperature may take several hours, giving a denser packing and fewer defects.

SAMs are now widely used in biosensors and chemical sensors, molecular electronics, anti-corrosion coatings, lubrication, microelectronics manufacturing, medical diagnostics, and electrode-interface modification in batteries and solar cells; public records mention more than ten thousand SAM-related patents. In terms of established recognition, the 2022 Kavli Prize in Nanoscience was awarded to Jacob Sagiv, Ralph Nuzzo, David Allara and George Whitesides for their development of self-assembled monolayers on material surfaces; the 2026 Clarivate Citation Laureates in Chemistry list Allara, Nuzzo and Sagiv among the representative researchers behind the development of self-assembled monolayers (SAMs).

This should be distinguished from the 2007 Nobel Prize in Chemistry, awarded to Gerhard Ertl for studies of chemical reaction processes on solid surfaces (heterogeneous catalysis). SAMs belong to molecular-scale surface self-assembly and interface engineering; this topic does not repeat that awarded work. SAMs themselves have not yet received a Nobel Prize.

## Proposition

Core open problem: can a reproducible general design rule be established that predicts SAM packing density, molecular orientation, defect density and terminal-surface functionality from the anchoring headgroup, chain length and substrate type alone, while remaining stable under target temperature, solvent and service conditions?

The formal statement is given only as a placeholder (see `candidateStatement` in Topic.lean): for a given molecular structure, substrate and preparation conditions, establish the correspondence between monolayer structural parameters and external-surface properties. This repository does not provide a provable chemical conclusion or mathematical theorem.

## Expected Contribution

- Interface engineering: customizing surface properties at the molecular scale, providing controllable surface-modification tools for biointerfaces, chemical/biological sensors and molecular electronic devices.
- Nanomanufacturing: SAM-based patterning and resist strategies supporting microelectronic fabrication and device miniaturization.
- Materials and processes: surface-modification coatings, lubrication and anti-corrosion, electrode-interface modification, and related areas. Typical preparation involves substrate cleaning, immersion and adsorption from dilute solution, annealing/reorganization, and characterization by contact angle, infrared/Raman spectroscopy, X-ray photoelectron spectroscopy (XPS) and scanning probe microscopy (STM/AFM).

## Limits and Risks

- Monolayer order depends on chain length, temperature, solvent, substrate roughness and reagent purity; steps, defects and adsorbed impurities cannot be fully eliminated.
- The long-term serviceability of thiol–gold SAMs under thermal stress, solvent immersion and oxidizing environments remains limited; silane systems are sensitive to surface water content and ambient humidity.
- Existing literature mostly addresses specific systems, and a mature general predictive model has not yet been established; this repository does not present any result as a proven conclusion.
- The topic selection is based on public research attention, influence and existing recognition; it does not constitute a prediction of any Nobel Prize outcome, nor does it represent original scientific research.

## References

- The Kavli Prize: The 2022 Kavli Prize in Nanoscience (Sagiv, Nuzzo, Allara, Whitesides), https://www.kavliprize.org/prizes/nanoscience/2022
- NTU Institute of Advanced Studies: Self-Assembled Monolayers (SAMs): 2022 Kavli Prize in Nanoscience, https://www.ntu.edu.sg/ias/news-events/news/detail/self-assembled-monolayers-(sams)-2022-kavli-prize-in-nanoscience
- Penn State Eberly College of Science: David Allara awarded 2022 Kavli Prize in Nanoscience, https://science.psu.edu/news/allara-2022-kavli-prize-nanoscience
- ACS Applied Nano Materials: Self-Assembled Monolayers as Platforms for Nanobiotechnology and Biointerface Research (2025 review), https://pubs.acs.org/doi/full/10.1021/acsanm.5c00790
- Physics Today: Organic thin films: From monolayers on liquids to multilayers on solids, https://physicstoday.aip.org/features/organic-thin-films-from-monolayers-on-liquids-to-multilayers-on-solids
- ACS Nano: The 2022 Kavli Prize in Nanoscience: Self-Assembled Monolayers, https://pubs.acs.org/doi/full/10.1021/acsnano.2c06775
- AJE: 2026 Nobel Prize in Chemistry prediction (summary of the three 2026 Citation Laureate directions in Chemistry), https://www.aje.cn/arc/2026-nobel-prize-chemistry-prediction
- FreshFromChina: Who Will Win the 2026 Nobel Prize in Chemistry? Three Breakthrough Research Areas, https://freshfromchina.com/who-will-win-the-2026-nobel-prize-in-chemistry-three-breakthrough-research-areas-are-in-the-spotlight/
- Alliance Chemical: 2026 Chemistry Nobel Picks: Self-Assembled Monolayers & More (Allara/Nuzzo/Sagiv citation-laureate entry and landmark-paper years), https://alliancechemical.com/blogs/news/nobel-prize-chemistry-2026-predictions-self-assembled-monolayers

## Repository Structure

- `README.md`: Chinese abstract (this repository's Chinese file)
- `README.en.md`: English abstract, aligned section by section with the Chinese file
- `Topic.lean`: Lean 4 open-proposition stub (`sorry`, unfinished proof)
- `lakefile.toml`: Lake project configuration, library name `NobelDaily`
- `lean-toolchain`: pinned toolchain `leanprover/lean4:v4.37.0-rc1`
- `.gitignore`: ignores build artifacts and manifest files
- `CHANGELOG.md`: version changelog (bilingual ZH/EN)

## Honesty Boundaries

- The "likely to be awarded" framing is a topic-selection judgment based on public attention, influence and existing recognition; it does not constitute a prediction of a Nobel Prize outcome and does not represent original scientific research.
- The cloud runtime does not install the Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass. The `sorry` in `Topic.lean` denotes an open goal and does not represent a completed proof.
- This repository does not store any credentials, tokens or passwords, and such information is not written into files or commit messages.

## License

Apache-2.0. See the license statement in the repository; literature copyrights belong to their original authors and sources.
