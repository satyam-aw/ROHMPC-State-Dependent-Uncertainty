# Local batch 07: emphasize state-dependent process and measurement uncertainty

Prepared 6 December 2026. This batch follows batch 06. The changes are applied locally; Overleaf has not been edited.

These are presentation edits only. The equations, assumptions, numerical tables, figure assets, and recorded experiments are unchanged.

## Replacement locations

Line numbers refer to main.tex immediately before and after this batch. The patch contains the exact old/new text.

### Introduction

Before line 37; revised line 37.

Replace:

> State-dependent model-error bounds permit smaller robust tubes where the model is more accurate. With output measurements, the true state at which the mismatch acts is unknown. The disturbance and noise bounds must therefore cover both estimation error and deviation from the nominal prediction.

With:

> We construct estimation and tracking radii for state--input-dependent process-disturbance bounds and state-dependent measurement-noise bounds. Since the true state is unmeasured, both bounds must cover the predicted error cross-section.

### Local uncertainty sets

Before line 62; revised line 62.

Replace:

> Assume known, nonnegative, locally Lipschitz functions $b_d(x,u)$ and $b_\eta(x)$ satisfying

With:

> The process-disturbance set $\mathcal D_w(x,u)$ may vary with the true state and input, while the measurement-noise set $\mathcal N(x)$ may vary with the true state. Assume known, nonnegative, locally Lipschitz functions $b_d(x,u)$ and $b_\eta(x)$ satisfying

### Observer-injected measurement noise

Before line 69; revised line 69.

Replace:

> Here $b_d$ bounds the process disturbance, and $b_\eta$ bounds the noise contribution to the observer.

With:

> Here $b_d(x,u)$ bounds the local process disturbance, while $b_\eta(x)$ bounds measurement noise after injection into the observer through $LF$.

### III.C heading

Before line 170; revised line 170.

Replace:

> \subsection{Bounds over the predicted tube cross-section}

With:

> \subsection{State-Dependent Disturbance and Noise Bounds}

### III.C opening

Before line 171; revised line 171.

Replace:

> The represented state--input pairs at a prediction time form

With:

> The true state is unmeasured. We therefore enclose the physical bounds $b_d(x,u)$ and $b_\eta(x)$ over the predicted error cross-section, obtaining computable bounds in terms of $(z,v,r,s)$. The represented state--input pairs at a prediction time form

### III.D uncertainty contributions

Before line 221; revised line 221.

Replace:

> The subscripts $o$ and $s$ identify the observer-error and tracking-radius derivatives. The process bound enters the estimation radius, and the noise bound enters both radius equations.

With:

> The subscripts $o$ and $s$ identify the observer-error and tracking-radius derivatives. The process bound enters the estimation radius, and the noise bound enters both radius equations. These uncertainty contributions can vary along the prediction as the nominal state, input, and error radii evolve.

### Falcon specialization

Before line 440; revised line 440.

Replace:

> \subsection{Velocity-dependent process disturbance}\label{sec:falcon-uncertainty}\label{sec:velocity-envelope}
For the state ordering above, define

With:

> \subsection{Velocity-dependent process disturbance}\label{sec:falcon-uncertainty}\label{sec:velocity-envelope}
This illustration specializes the general formulation to a velocity-dependent process-disturbance bound and a constant measurement-noise set $\mathcal N(x)\equiv\mathcal N_0$.

For the state ordering above, define

### Falcon constant-noise definition

Before line 479; revised line 481.

Replace:

> where $B_\eta:=\max_{\eta\in\mathcal N_0}\norm{TLF\eta}_2$ is the constant-noise specialization. These are the bounds used in the radius equations~\eqref{eq:tubes}.

With:

> where $B_\eta:=\max_{\eta\in\mathcal N_0}\norm{TLF\eta}_2$. These are the bounds used in the radius equations~\eqref{eq:tubes}.

## Scope

The main theory permits state-input-dependent process uncertainty and state-dependent measurement noise. The Falcon illustration continues to use a velocity-dependent process bound and constant measurement noise. No additional noise model or numerical experiment has been introduced.

The decisions to retain S_c, F_s, and the barred initial prior remain in force. This patch can be applied after batch 06 when transferring the local edits to Overleaf.
