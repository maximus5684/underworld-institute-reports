# Event Horizon XII · Version 1.0

**The precision frontier for quantum memory certification**

Published 29 December 2026 on the [Underworld Institute reports site](https://maximus5684.github.io/underworld-institute-reports/event-horizon-xii/v1/). This is a preprint, not external peer review. Version 1.0 publishes the reviewed PDFs and LaTeX sources unchanged; their “Review copy 01” labels identify the reviewed files, not the status of this release.

## Read first

- `downloads/Readers-Guide-XII.pdf`: 2 illustrated pages. The chart on page 2 shows what 28.47 and 70.80 parts per million mean.
- `downloads/Precision-Frontier-XII.pdf`: 11 pages. The comparison on page 9 separates an abstract joint state, a physical fit for one fixed test and the best separation over all tests.
- `downloads/computation.zip`: three stand-alone numerical verifiers, plain-text input data, derivations and sample outputs. See REPLAY.md.
- `downloads/lean.zip`: Lean proof of the scaled comparison identity and positivity implication, downstream example and build transcript.
- `downloads/source.zip`: both LaTeX sources and instructions. The drawings are in the sources.

## What the checks establish

The specification-based reconstruction recovers the lower score ratio in [0.00002847299156900, 0.00002847299156901]. The ceiling used for the ratio agrees with the upper score allowed for any permitted strategy; 127,512 rows in 168 blocks passed the positive scaling check. A single simulator at 1/21 produces a full-state upper bound at most 0.0000707973456146, including both tails on each arm. Separate fixed-test fits give upper bounds of 0.00003011304 for the relaxed model and 0.00006203509 for a physical device. They do not determine feasibility at 0.00004.

All three numerical scripts reproduced the supplied transcripts from fresh extractions under Python 3.14.9. The formal proof and example compiled and replayed with Lean 4.36.0 and an existing Mathlib cache. The proof does not cover the physics, enumeration or computed numbers. Both PDFs were rebuilt from the packaged source, with matching extracted text, resolved references and no overfull boxes. Check the downloads using `sha256sum --strict -c SHA256SUMS` from `downloads/`.

This is AI-assisted theoretical work. The new implementations use separate sessions of the same model family, not independent cross-family numerical confirmation or external peer review. A separate scientific reading flagged an ambiguity in the preview. The corrected page distinguishes advance announcement of the menu from the private choice after delivery. The numerical bounds are not statistical confidence limits, instrument specifications or measured laboratory outcomes. The literature check supports a possible quantitative contribution, not a claim of priority.
