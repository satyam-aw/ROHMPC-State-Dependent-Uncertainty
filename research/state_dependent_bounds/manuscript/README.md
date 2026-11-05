# State-dependent output-feedback MPC manuscript

The current local working source is main.tex, matching the Overleaf filename. It uses falcon_tube_comparison.pdf from this directory. References are embedded; no bibliography file is required.

Build with:

    pdflatex --disable-installer -interaction=nonstopmode -halt-on-error main.tex
    pdflatex --disable-installer -interaction=nonstopmode -halt-on-error main.tex

The untouched source downloaded on 5 November 2026 and its matching comment export are in overleaf_snapshot_20261105/. The comment export itself is dated 30 October 2026. The earlier local draft remains in New folder/.

The file overleaf_batch_01.patch records the first local wording and reference changes relative to the downloaded source. It has not been applied to Overleaf.

The manuscript is a research draft. Its Falcon results are saved tube-ODE propagation experiments, not closed-loop MPC simulations. No new SDP or plant simulation was run for this revision.
