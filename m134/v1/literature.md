# M134: literature comparison and coverage

Search cutoff: 28 December 2026. The question is whether earlier work supplies the **same pointwise lower bound**: one fixed flat pulse and a specified transition on the full infinite ladder, for every sufficiently large real detuning. Scalar saddle estimates, envelopes along a sequence, and finite-model results do not by themselves give that claim. The targeted refresh found no exact antecedent in the inspected material. This is not a priority or exhaustive-coverage claim.

## Cited works: publication status and editions

| Work | Status and edition used | Relevance |
| --- | --- | --- |
| Siemß et al., PRA 102, 033709 (2020), [DOI](https://doi.org/10.1103/PhysRevA.102.033709) | Published; [author v3](https://arxiv.org/pdf/2002.04588v3), §II C, (14)–(15), §§III A/H | Same Bragg Hamiltonian after reindexing the momentum fiber; adiabatic/near-resonant theory does not establish the fixed far-detuned entry estimate. |
| Müller, Chiow & Chu, PRA 77, 023609 (2008), [DOI](https://doi.org/10.1103/PhysRevA.77.023609) | Published; [author v3](https://arxiv.org/pdf/0704.2627v3), §§II–III, Appendix C | Quasi-Bragg approximations; not a relative, all-detuning lower estimate for this entry. |
| Karres, Derr & Giese, PRR 8, 033247 (2026), [DOI](https://doi.org/10.1103/wr69-9hr5) | Published; journal §II A, p. 033247-3 | “we truncate the system to the momentum classes” describes the diffraction calculation on four classes. This is not the full ladder at all large detunings. Their ref. 28 cites Siemß et al. |
| Alibabaei et al., PRL 137, 253402 (2026), [DOI](https://doi.org/10.1103/rffp-b82t) | Published 18 December 2026; journal p. 253402-3, ref. 71 | The linewidth “corresponds to the tunneling loss rate” of a Floquet state. Same-group forward citation of Siemß et al.; periodic drive and loss, not the one-pulse probability. |
| Chatel, Degert & Girard, PRA 70, 053414 (2004), [DOI](https://doi.org/10.1103/PhysRevA.70.053414) | Published; [HAL journal-layout copy](https://hal.science/hal-00008546v1/document), §II, (1) | The ordered weak-field term already includes a principal-value contribution. The relative error for the remaining infinite-ladder evolution is a different question. |
| Johnson, [arXiv:1508.04376v1](https://arxiv.org/abs/1508.04376v1) (2015) | **Preprint only in the records checked**; §§2–3 | Scalar endpoint saddle. No claim about the full ordered transition relies on this preprint. |
| Tlas, JAT 278, 105742 (2022), [DOI](https://doi.org/10.1016/j.jat.2022.105742) | Published; [author v2](https://arxiv.org/pdf/2003.12364v2) and [v3](https://arxiv.org/pdf/2003.12364v3), pp. 1–3; journal body not compared | The scalar lemma covers the centered bump (parameters A=1, B=2). The theorem beginning “there is a function” constructs a different bump for two-sided Fourier decay. Neither supplies ordered two-hop noncancellation or relative control of the remaining ladder paths. The December 2026 update to the author version is not a new journal publication. |
| Berry, J. Phys. A 15, 3693–3704 (1982), [DOI](https://doi.org/10.1088/0305-4470/15/12/021) | Published; [author-hosted journal PDF](https://michaelberryphysics.wordpress.com/wp-content/uploads/2013/07/berry110.pdf), §§5–6, (28)–(32) | Endpoint interference and weak spatial reflection; does not control the time-ordered two-gap ladder. |
| Augustynowicz & Perczyński, Appl. Math. 52, 33–66 (2025), [DOI](https://doi.org/10.4064/am2510-10-2024) | Published; [author v2](https://arxiv.org/pdf/2310.14650v2), Thms. 3–4, §6; journal body not compared | Oscillatory simplex expansions and a special resonance class. The authors note in §6 that “The general case involving the whole set (6.1) is a matter of further research.” The bounds needed here include returning blocks and a growing number of orders. |
| Perczyński & Madejski, Numer. Algorithms 98, 1481–1505 (2025 issue), [DOI](https://doi.org/10.1007/s11075-024-01841-9) | Published online 2024; [author v2](https://arxiv.org/pdf/2311.07142v2), §4.2, Thm. 2 | Opposite-frequency special pairs in a quadrature problem; not the same ordered relative estimate. |
| Matthies & Scheel, Trans. AMS 355, 747–773 (2003 issue), [DOI](https://doi.org/10.1090/S0002-9947-02-03143-4) | Published online 2002; [archived author manuscript](https://web.archive.org/web/20251108191739id_/https://www-users.cse.umn.edu/~scheel/preprints/ms_avg.pdf), Prop. 5.2, (5.3)–(5.4), p. 25; journal PDF access blocked | “there exists a sequence” in the small parameter: the estimate is for the transformed non-autonomous remainder with a supremum over data and phase. It is not pointwise in every large detuning for a fixed original-coordinate transition. |

Two additional published full-text checks were Jansen et al. ([DOI](https://doi.org/10.1103/PhysRevA.76.053629), p. 053629-2), whose model assumes “a (small) energy difference,” and Leprince et al. ([DOI](https://doi.org/10.1103/PhysRevA.111.063304), p. 063304-2, Eqs. (4) and (6)), where “first-order perturbation theory predicts” the scalar transfer and a multilevel calculation is separate. Neither answers the target question. Backward checks also followed Siemß et al. refs. 37 and 39, and Tlas’s citation of Johnson. The original screen’s abstract-only coverage for Joye–Mileti–Pfister, Jung, Cardin–Gramchev–Lovison, Bliokh–Freilikher–Makarov, Gandman–Rybak–Amitay (2014) and Boyd is not evidence of exclusion.

## Refresh log (28 December 2026)

- **OpenAlex** forward citations, `sort=publication_date:desc`, `per_page=8`; returned/total: `cites:W3006584984` 8/31; `cites:W4408065814` 1/1; `cites:W2005712362` 8/130; `cites:W2227361559` 8/39. Author searches: `A5047199968|A5025307529` + `Bragg diffraction` (from 2020-01-01), 8/15; `A5071779027|A5046776902` + `highly oscillatory` (from 2023-01-01), 3/3. These are discovery leads, not full texts.
- **Crossref**, `query.bibliographic`, `rows=5`: `Saddle-point integration of C infinity bump functions Steven G. Johnson` (0/5 identity matches); `Bump functions with monotone Fourier transforms satisfying decay bounds Tlas` (1/5). The primary-source/DOI pass checked 19 editions across 15 works at targeted sections, not cover to cover. Six metadata calls in that pass returned 429; DOI negotiation recovered five, and the author-hosted journal PDF supported Berry’s identity. The added Tlas, Karres and Alibabaei journal identities were separately confirmed in Crossref.
- **Google**, `Bragg atom diffraction off-resonant momentum transfer large detuning`: unusual-traffic challenge; no results used. General web fallback queries (raw hits, not unique papers):

```text
8 | Bragg atom diffraction off-resonant momentum transfer large detuning rectangular Gaussian pulse momentum ladder theory
8 | Bragg diffraction atom interferometry momentum lattice Doppler off-resonance scattering asymptotics velocity selectivity pulse
8 | "Fundamental Limits of Large Momentum Transfer in Optical Lattices" "Balancing quasi-Bragg regime and velocity selectivity" arxiv
8 | far off resonance multiphoton transition smooth compact support pulse time ordered asymptotics momentum diffraction Gevrey
6 | Kirsten-Siemß Fitzek Hammerer Bragg diffraction finite momentum detuning 2026 Perczyński Augustynowicz highly oscillatory potential multifrequency
6 | "Coherent coupling of momentum states: selectivity and phase control" Leprince Gondret DOI
6 | "Asymptotic expansions for the solution of a linear PDE with a multifrequency highly oscillatory potential" Augustynowicz Perczynski resonances Neumann 2026
6 | "Saddle-point integration of C" Johnson "bump" Fourier compactly supported asymptotics citation Boyd Gevrey
6 | "Bump Functions With Monotone Fourier Transforms Satisfying Decay Bounds" Tlas journal DOI
6 | "Exponential averaging for Hamiltonian evolution equations" "Matthies" "Scheel" Prop 5.2 pdf
6 | "Fundamental Limits of Large Momentum Transfer in Optical Lattices" "rffp-b82t"
5 | "am2510-10-2024" "Augustynowicz" IMPAN pdf
```
