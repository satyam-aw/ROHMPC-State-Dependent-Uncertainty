# State-dependent output-feedback MPC manuscript

The current local working source is main.tex, matching the Overleaf filename.
It uses falcon_norm_tube_comparison.pdf from this directory. References are embedded;
no bibliography file is required. main.pdf is the saved compiled draft.

Build with:

    pdflatex --disable-installer -interaction=nonstopmode -halt-on-error main.tex
    pdflatex --disable-installer -interaction=nonstopmode -halt-on-error main.tex

LaTeX intermediate files are ignored by the directory's .gitignore. Final PDFs,
sources, figures, and annotated review PDFs remain versioned.

## Review history

- overleaf_snapshot_20261105/ preserves the initial downloaded source and the
  matching comment export dated 30 October.
- overleaf_snapshot_20261105_155352/ preserves a later source/comment export and
  the preceding local source.
- overleaf_comments_20261105_170332/ preserves the intervening comment export.
- overleaf_snapshot_20261105_182119/ preserves the latest downloaded source and
  comment export available for this checkpoint.
- overleaf_snapshot_20261105_before_batch02/ and
  overleaf_snapshot_20261105_before_batch03/ preserve the local batch inputs.
- overleaf_batch_01.patch, overleaf_batch_02.patch, and overleaf_batch_03.patch
  record local revision batches. The corresponding batch 02 and 03 instruction
  files contain exact replacements and proposed comment replies.
- New folder/ retains the earlier local draft; the dated annotated PDFs retain
  the earlier PDF review comments.

Comment identifiers and line numbers belong to their particular export. Use the
matching snapshot when interpreting an instruction file. Local working sources
and downloaded snapshots are retained separately.

The manuscript is a research draft. Its Falcon results are saved tube-ODE
propagation experiments, not closed-loop MPC simulations. No new SDP or plant
simulation was run for these manuscript revisions.

## Archived quadratic construction

archive/quadratic_certificate_appendix.tex preserves the former Appendix F and
its hidden reproducibility notes. It is a historical LaTeX fragment, not included
in main.tex. Its saved scripts, results, and figure assets remain in the repository.
The current Falcon section contains the norm-radius velocity estimate and its proof.
