# Session Handoff — 2026-03-05 (Dynamic Extensions Research)

## What Was Done
- Advisor meeting debrief: three major conceptual extensions explored
- Dispatched 3 parallel research agents (~260k tokens, ~160 web searches, ~50 papers)
- All research COMPLETE — findings synthesized in this session
- NO writing done yet — all findings are in this handoff document

## Current State
- Branch: `main`, clean working tree
- Primary document to update: `docs/DISSERTATION_CHAPTER_PH.md`
- The dissertation chapter currently has 10 sections (Abstract through Conclusion, ~760 lines)

## The Three Research Threads (from Advisor Meeting)

### Thread 1: Basins of Attraction & Dynamic Systems
**Core idea**: Extend essence from static structure to dynamic response. Geology as a dynamical system: x_{k+1} = f(x_k, u_k). Different geologies = different f = different attractor landscapes.

**Key papers found**:
- Jansen et al. (2009) — reservoir simulation as state-space dynamical system
- He et al. (2023) — Koopman linearization for reservoir dynamics (SPE Journal)
- Moon et al. (2019) — PH predicts flow properties from pore structure (Water Resources Research)
- Thompson et al. (2023) — PH tracks dynamic changes in dissolving carbonates (WRR)
- Venkataraman et al. (2016) — PH of reconstructed attractors for classification (IEEE ICIP)
- Das et al. (2024) — PH distinguishes periodic vs chaotic regimes (arXiv:2408.15834)
- Kramar et al. (2016) — "Double PH" for Rayleigh-Bénard convection (Physica D, 334)
- Shah et al. (2025) — PH detects bifurcation routes to chaos
- Frascati & Lanzoni (2009) — meandering rivers as attractor systems (JGR Earth Surface)
- Phillips (1992, 2003, 2006, 2011) — nonlinear dynamics in geomorphology
- Stolum (1996) — river meandering as self-organization (Science)
- Leopold & Wolman (1957) — channel pattern bifurcation boundary
- Kleinhans & van den Berg (2011) — extended channel pattern thresholds
- Conley (1978); Dey et al. (2020) — Conley index and computational basin decomposition
- Lipinski et al. (2023) — persistent Conley-Morse graphs (arXiv:2107.02115)

**Proposed definition of response essence**: Topological equivalence class of the basin-of-attraction structure, formalized via Morse-Smale decomposition.

**Novel contributions**: (1) PH of reservoir trajectories via Takens embedding, (2) Double PH for geological response, (3) Response essence via Morse-Smale decomposition, (4) Testing structural PH → response PH.

**State space models**: Classical SSM IS reservoir simulation. Koopman provides linear representation. ML SSMs (S4/Mamba) have 2025 geoscience applications (pore pressure, well logs, seismic).

**Formation dynamics (future work emphasis)**: Meandering = self-organized criticality attractor. Leopold-Wolman = bifurcation boundary. Delta lobe switching = limit cycles. Geological record = frozen attractor signature.

### Thread 2: Confidence Hierarchy & Feature Decomposition
**Core idea**: PH features have PROVABLE invariance (stability theorem). Use them as epistemic anchor to decompose features from other pathways into "provably invariant" vs "uncertain."

**MAJOR NOVELTY IDENTIFIED**: No prior work exploits the epistemic asymmetry between theorem-backed and empirically-derived features. This is a genuine gap.

**Key papers found**:
- CKA (Kornblith et al. 2019, arXiv:1905.00414) — global alignment, handles dim mismatch
- RSA/RDMs (Kriegeskorte et al. 2008) — cross-modal comparison via pairwise distances
- SVCCA (Raghu et al. 2017, arXiv:1706.05806) — identifies specific aligned dimensions
- PWCCA (Morcos et al. 2018, arXiv:1806.05759) — noise-robust CCA
- Williams et al. (2024) — proved RSA/CKA/CCA are mathematically equivalent
- SLIDE (Gaynanova & Li 2019, arXiv:1707.06573) — shared/partially-shared/individual decomposition
- JIVE (Lock et al. 2013) — joint and individual variation
- TCAV (Kim et al. 2018, arXiv:1711.11279) — concept activation vectors in networks
- Concept Bottleneck Models (Koh et al. 2020, arXiv:2007.04612)
- Linear Probing (Alain & Bengio 2016, arXiv:1610.01644)
- Muttenthaler et al. (2025) — dimensions of alignment (Nature Machine Intelligence)
- DINOv2 (Oquab et al. 2023, arXiv:2304.07193) — features are linearly decodable
- Topological regularization (Chen et al. 2023; Clough et al. 2020)
- Dempster-Shafer Theory for evidence combination with asymmetric reliability

**Recommended pipeline**:
1. COMPUTE FEATURES → PH (20-50d), Geostat (~50d), DINOv2 (768d)
2. GLOBAL ALIGNMENT → CKA pairwise between all three
3. DECOMPOSITION → SLIDE: shared / partially-shared / individual
4. DIRECTED PROBING → Linear probes + T-CAV from DINOv2 → PH
5. CONFIDENCE HIERARCHY → DST with asymmetric reliability weights

**Confidence tiers**:
- Tier 1 (Proven): PH features — mathematically invariant
- Tier 2 (Corroborated): Features where PH + geostat + DINOv2 converge (SLIDE joint component)
- Tier 3 (Empirically invariant): LOGO passes but low CKA with PH
- Tier 4 (Uncertain): Unique to one pathway, no cross-pathway support

### Thread 3: Uncertainty Quantification from Feature Residuals
**Core idea**: PH-residual features in DINOv2 may encode aleatoric uncertainty (genuine intra-class variability) rather than noise. This uncertainty can inform Pipeline B retrieval.

**Key papers found**:
- Kendall & Gal (2017) — epistemic/aleatoric decomposition (foundational)
- Kotelevskii et al. (2025, arXiv:2511.12389) — uncertainty decomposition in feature space without ensembles
- DeCUR (Wang et al. ECCV 2024, arXiv:2309.05300) — PROVES unique features are meaningful, not noise
- Hedged Instance Embedding (Oh et al. ICLR 2019, arXiv:1810.00319) — embeddings as distributions
- MEIB (An et al. CVPR 2023) — maximum entropy information bottleneck
- UEC — per-dimension uncertainty weighting
- Proximity-Based Evidence Retrieval (2025, arXiv:2509.13338) — DST-based neighborhood consensus
- SMACNP (2024) — spatial neural processes with attention for sparse-data uncertainty
- Scheidt, Li & Caers (2018) — distance-based subsurface uncertainty (DIRECTLY FOUNDATIONAL)
- Arnold et al. (2018) — geological scenario probability (Math Geosciences)
- Hüllermeier & Waegeman (2021) — intra-class variability IS aleatoric uncertainty

**The propagation chain**:
```
PH features (bounded via stability theorem)
  → DeCUR decomposition → PH-aligned + PH-residual
  → Kotelevskii density model → aleatoric + epistemic
  → Heteroscedastic covariance (per-feature, per-class)
  → UEC-style uncertainty-weighted similarity
  → Neural Process encoder → (μ, σ) with structured uncertainty
```

## Proposed Chapter Extension (Section 10)

Add new §10: "Extensions: Dynamic Essence, Confidence Hierarchy, and Uncertainty" with subsections:
- §10.1 From Structural Essence to Response Essence
- §10.2 Persistent Homology of Dynamical Systems
- §10.3 Defining Response Essence via Basin-of-Attraction Topology
- §10.4 Formation Dynamics as Attractor Systems (future work emphasis)
- §10.5 State Space Models: Classical and Modern
- §10.6 The Confidence Hierarchy: PH as Epistemic Anchor
- §10.7 From Feature Residuals to Uncertainty Quantification
- §10.8 Implications for the Two-Pipeline Architecture

Current §10 (Conclusion) becomes §11.

## User Preferences
- Research first, write later (all research done; writing is next)
- Formation dynamics: equal depth but noted as secondary/future work
- Confidence hierarchy: full treatment (theory + methods + proof-of-concept sketch)
- Output goes into DISSERTATION_CHAPTER_PH.md

## Next Steps (PRIORITY ORDER)
1. Read this handoff + MEMORY.md to restore context
2. Read DISSERTATION_CHAPTER_PH.md (the target document, ~760 lines)
3. Write §10.1–10.8 into the chapter, integrating all research findings
4. Update references section with all new citations
5. Update abstract and conclusion to reflect broadened scope
6. Commit the changes

## Key Files
- `docs/DISSERTATION_CHAPTER_PH.md` — THE document to update
- `docs/EPISTEMOLOGICAL_OVERHAUL.md` — evidence hierarchy blueprint
- `docs/ESSENCE_UNDER_CONSTRAINT_CONTEXT.md` — two-pipeline architecture framing
- This handoff file — contains ALL research findings
