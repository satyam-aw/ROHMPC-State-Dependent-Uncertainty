# Local batch 06: approved PDF review edits

Prepared 6 December 2026. This batch follows the local batch 05 source. The patch contains only this batch and is already applied locally. Overleaf has not been edited.

The reviewed, annotated PDF is preserved as main_reviewed_20261206.pdf. The rebuilt main.pdf contains the revised manuscript.

## Replacement locations and short replies

Line numbers below refer to main.tex immediately before this batch and after this batch. Use the search anchor or the patch after earlier edits move the lines. The IDs are the actual annotation UUIDs from the reviewed PDF.

### III.A title

- Comment ID: Chat-approved
- Before line: 109; after line: 111.
- Replacement: Replace the heading with Tracking-Error Radius Propagation under State Feedback.
- Short reply: Renamed the subsection to describe its result.

### Reference sets

- Comment ID: 13cbbf2a-3387-4b8d-a7a1-19ac61911fee; 54e3d5e1-d6fc-47e4-b80c-a459293ba7f0
- Before line: 101; after line: 102.
- Replacement: Replace only Omega and Upsilon by W_ref and N_ref in the two set definitions and the following sentence. Keep Delta, G_eta, omega, nu, and Omega_f. The two definitions now occupy aligned rows.
- Short reply: Renamed the fixed reference sets; retained the disturbance/noise maps and their parameters.

### Pointwise process bound

- Comment ID: 42cf3863-15be-4924-9e7e-7714739987df
- Before line: 62; after line: 62.
- Replacement: Change the 24 pointwise function calls b( to b_d(, the standalone $b$ to $b_d$, and the appendix expression $b+b_eta$ to $b_d+b_eta$. The patch records the exact TeX. Preserve bar b_d, b_eta, affine b_j, and the existing defined constant L_{b,K}.
- Short reply: Added the d subscript consistently to distinguish the process bound from the state-dependent noise bound.

### Segment inclusions

- Comment ID: d1313d5b-2e68-4123-aa7c-129870b59aa3
- Before line: 178; after line: 180.
- Replacement: Extend both displayed segment definitions to show S_o subset T subset Z and S_c subset T subset Z.
- Short reply: Both segment-to-cross-section inclusions are now explicit.

### Sasfi connection

- Comment ID: e9ddbfcf-5851-406c-bbeb-665c2314a1bc
- Before line: 186; after line: 188.
- Replacement: Replace the paragraph below Proposition 1 with the specific tightening/path-admissibility explanation and the Proposition 5 citation.
- Short reply: Clarified that tightening guarantees admissibility of the contraction-analysis paths, and stated how our cross-section argument provides it.

### IV.A cross-reference

- Comment ID: 3654cefe-507a-429f-873f-912bb66f0a88
- Before line: 292; after line: 294.
- Replacement: Identify the interpolation segments and refer to Section III.B via sec:direct-output.
- Short reply: Added the reference to the error-dynamics derivation.

### Terminal box name

- Comment ID: a44f7fd9-e964-474c-aef7-dd8ff88e4853
- Before line: 330; after line: 332.
- Replacement: Add 'the terminal error-radius box' before its displayed definition.
- Short reply: Named B_f when introducing it.

### Boundary conditions

- Comment ID: 25e8bba1-5392-449d-b176-f4e1d4327a00
- Before line: 335; after line: 337.
- Replacement: Replace 'radius-face conditions' with the requirement that the radius dynamics point into or along the boundary of B_f.
- Short reply: Explained the non-strict inward-pointing boundary conditions, including tangency.

### Terminal nesting

- Comment ID: 65840e21-7a9d-4fa1-a7ae-4b0dabd8002b
- Before line: 344; after line: 346.
- Replacement: Separate invariance of Z_f times B_f from constraint satisfaction. Add the displayed nested cross-section inclusion for r<=r_f and s<=s_f; refer to this equation in Appendix E.
- Short reply: Added the explicit nesting inclusion and separated the invariance and constraint-satisfaction arguments.

### Shifted-candidate wording

- Comment ID: a81e0219-e82b-4106-862a-55a87e7d0775
- Before line: 370; after line: 377.
- Replacement: Replace the sentence with 'Reusing the previous plan's predicted center and tracking radius at time t+h therefore yields'.
- Short reply: Clarified what is reused from the previous prediction.

## Open notation questions: unchanged

- Comment c2c29b7e-7d07-4cf9-ae01-5c0eace03aff and follow-up 6e5df891-fc5e-4236-a622-c7d942237301: S_c and F_s are retained. S_s is mathematically valid; the segment labels describe the observer/controller roles, whereas F_s names the tracking-radius field. Matching the subscripts is optional.
- Comment 9f5e1077-1deb-4fe3-ab4e-463966142255: bar r_0 is retained pending the notation decision. A bar does not universally denote a supplied prior; that meaning comes from the definition in this draft. Removing the bar remains an equally valid simplification.

## Scope and later Overleaf application

- The mathematical assumptions, vector fields, gains, numerical inputs, recorded results, and terminal conditions are unchanged.
- The new terminal inclusion restates the nesting already following from the definition of T. It is not an additional assumption.
- The reference to Sasfi et al., Proposition 5, was checked against the primary paper: https://arxiv.org/html/2209.11713v2
- The title-page date is updated to 6 December 2026.
- This patch follows overleaf_batch_05.patch. To update Overleaf incrementally, apply the batch 05 changes first and then this batch, retaining the existing comment threads as appropriate.
- Existing figure assets are unchanged by this batch.
- The optional notation changes above have not been silently included.
