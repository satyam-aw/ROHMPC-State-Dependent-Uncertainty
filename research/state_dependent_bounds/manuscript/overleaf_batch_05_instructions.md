# Local batch 05: November manuscript review

Prepared 4 December 2026. Baseline: commit **7917938**, the checkpoint before these review fixes.

This batch is implemented locally. The accompanying patch records the exact source changes against the committed baseline. The Overleaf project has not been edited.

## Files for the later Overleaf update

- **main.tex**: revised source.
- **falcon_norm_tube_comparison.pdf**: new vector figure, replotted from the existing norm-radius CSV. Upload this asset when applying the Section V change.
- **falcon_tube_comparison.pdf**: retained for the earlier quadratic calculation in Appendix F.
- **main.pdf**: compiled review copy.
- **overleaf_batch_05.patch**: exact old/new source text and hunk locations.

Apply source blocks in the existing Overleaf file, using track changes if available, so existing comment threads can be retained. Line numbers below refer to the committed baseline and the completed local source; they will shift after each replacement. Section headings and equation labels are the reliable search anchors.

## Replacement locations

| Source block | Baseline lines | Revised local lines |
| --- | --- | --- |
| Introduction | 37–43 | 36–42 |
| Preliminaries | 44–99 | 43–107 |
| General State-Dependent Tube Bounds | 100–288 | 108–259 |
| Robust Output-Feedback MPC | 289–437 | 260–426 |
| Former certificate/example sections, conclusion, and references | 438–758 | 427–550 |
| Appendix preamble and all appendices | 759–1045 | 551–1052 |

For each row, the replacement is the complete indicated source block in the revised main.tex. The patch supplies the exact removals and additions. Also apply the patch's preamble changes for full subsection labels, title, and date. The changes are interdependent: the terminal proof and Falcon example now refer to the explicit norm-radius equations.

## Feedback mapping and short replies

These are feedback quotations from the email/PDF review, not invented Overleaf comment IDs.

| Feedback | Local change | Suggested short reply |
| --- | --- | --- |
| “section headers II.A instead of just A” | Main headings print II.A, III.B, etc.; appendix headings print “Appendix A,” with A.1 subsection labels. | Updated the heading labels so the main sections and appendices are distinguishable. |
| “Why is D and Z not the same?” | A single admissible/certificate set Z is used. A smaller certified region must also become the MPC admissible set. | I now use the same set for admissibility and certificate validity. |
| III.21 should be guaranteed using tightening | Each Jacobian segment point is represented as an element of the full error cross-section. Tightening puts the cross-section inside Z; convexity of Z is unnecessary. | The path condition now follows from tightening; it is no longer a separate convexity assumption. |
| State-dependent measurement noise | Noise is N(x), with bound b_eta(x); the selected cross-section bound is b_eta(z)+L_eta(r+s). Input-dependent noise terms are removed. | The noise set now depends only on the state, and I simplified the resulting bounds. |
| Assumption 3 is unnecessary for Lemma 1 | Lemma 1 uses local well-posedness, error inequalities, and tube containment. There is no global invariant radius rectangle along the prediction horizon. | I removed the radius-box requirement from the containment lemma. |
| Terminal radius conditions should be local | The product construction is Z_f times B_f. Face inequalities are imposed only for z in Z_f and v=kappa_f(z). A singleton nominal equilibrium is covered explicitly. | The radius-box conditions are now local to the terminal set under the terminal controller. |
| Boundary conditions in Lemma 1 | Both boundaries are explicit: estimation error at r with tracking error at most s, and tracking error at s with estimation error at most r. Zero radii use outward velocity bounds. | I made both boundary checks explicit and kept the terminal construction separate. |
| Switching between squared and non-squared expressions | The main development and Falcon illustration use r and s throughout. The main observer field follows directly from the physical process/noise norm bounds. | Sections III–V now use the same r,s equations. The previous quadratic calculation is in a separately labeled appendix. |
| V.6 connection is unclear | The main example is the existing saved norm-radius propagation with its matching global comparison. The earlier LMI-based example is in Appendix F. | The Falcon example now evaluates the radius equations used in the main formulation directly. |
| Main text and appendix proofs are hard to navigate | A targets state-feedback equations; B observer/tracking derivatives; C the Falcon radius comparison; D the velocity bound; E the terminal product construction; F the earlier quadratic calculation. Every proof identifies its target. | I separated the proofs by claim and added explicit equation references at their openings. |
| Coupling constant, missing arguments, proof justifications | Gamma is defined from the given metric, observer gain, and output Jacobian. Selected bound functions show full arguments, and appendix inequality steps cite their assumptions. | I clarified how gamma is obtained and added the missing arguments and inequality references. |
| Terminal-cost derivative convention | The derivative of V_f is a row vector, so its product with f_0 is scalar. | I made the derivative convention explicit. |

## Mathematical choice that deserves review

The boundary-invariance argument now uses an explicit sufficient regularity condition in Assumption 1: uncertainty sets have fixed compact parameter sets and parameterizations locally Lipschitz in the state/input, uniformly over those parameters. This supplies regularity for the vector field at the tube boundary without requiring contraction certificates on a larger set than Z. Scaled boxes with locally Lipschitz amplitudes, including the prescribed Falcon law, fit this condition.

This is stronger than merely assuming that the scalar functions b and b_eta are locally Lipschitz. It is a stated sufficient assumption for this proof, rather than a claim that every uncertainty-set model has this property. Review it alongside the containment lemma.

## Numerical provenance

The new main figure and tables use the existing run in:

research/state_dependent_bounds/results/20260910_211448/

Inputs checked: dynamic_bound_result.mat and tube_comparison.csv; 6413 CSV samples, final time 32 s.

| Quantity | Global | Local |
| --- | ---: | ---: |
| Estimation radius | 0.105717761840721 | 0.0979251338855388 |
| Tracking radius | 0.576726992054827 | 0.535803227621661 |

Final reductions are 7.3711624% and 7.0958642%, respectively. Local radii never exceed the matching global radii in the saved CSV. Both cases use the same metric, gains, selected contraction rates, noise, and initial radii.

The main comparison uses the norm-based ODE. Its local estimation radius remains larger than the original quadratic observer radius 0.07442638619. The earlier quadratic result (6.68019% relative to its own global bound) is retained separately in Appendix F. These percentages belong to different constructions.

No new SDP, radius integration, nominal MPC optimization, or closed-loop plant experiment was run for this batch. The existing CSV was replotted as a vector PDF. Finite contraction/derivative samples are numerical audits; continuous-domain certificate assumptions and compatible Falcon terminal ingredients remain unverified.

## Local checks

- MiKTeX compilation with automatic package installation disabled.
- Cross-references resolved; no undefined references, duplicate labels, overfull boxes, or underfull boxes in the final LaTeX log.
- PDF pages rendered and inspected.
- Main numerical parameters and final values checked against the saved MAT/CSV files.
- Patch checked against the committed baseline.

The earlier checkpoint is committed. This review batch remains local for review before the later Overleaf update.
