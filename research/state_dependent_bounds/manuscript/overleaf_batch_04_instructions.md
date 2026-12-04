# Overleaf batch 04: coordinated formulation revision

Baseline: committed main.tex at 379ef40; 1083 lines; SHA256 2252e87c8ff7b5fe8e3180c0a4bb96d43605aaec41b4c0e82fd4520b4ab313ec. Original line numbers below refer to this baseline, not to the revised source.

Comment IDs refer to the 2026-11-05T18-21-19Z export. IDs may change in later exports. The substantive changes are local only; no Overleaf comment has been posted or resolved.

## Scope and review status

- Main theory and MPC propagate non-squared radii (r,s). The Young-alpha conversion is removed.
- General outputs h(x) and state/input-dependent noise are allowed under the stated Jacobian, envelope, neighborhood, and regularity assumptions.
- The direct quadratic LMI route remains a separate certificate choice with r_min > 0; its radius coordinate exactly recovers the saved Falcon propagation.
- Saved Falcon parameter/result/residual values and the figure are unchanged. No new SDP, plant experiment, noise identification, or continuous-domain numerical certification was performed.
- The domain-margin, invariant-radius-box, and augmented-terminal requirements remain assumptions to verify for a concrete model. The convex-domain argument is sufficient, not a proof for arbitrary nonlinear constraint domains.
- Keep the substantive formulation/proof threads open for Johannes to review after posting the replies below. Do not mark them resolved automatically.
- C027 (earlier C021, tighter optional supremum) remains deferred; its statement is retained in the optional total-error appendix. Related-work additions (C035), stationary-radius refinements (C036), and a stronger numerical example (C037) remain pending.

## Suggested comment replies

### C005 / C015: General output and noise model

> The general model now permits h(x) and a state/input-dependent noise set. I added the corresponding observer Jacobian, output-injection bound, and locally Lipschitz noise envelope over the true-state/input tube cross-section. The Falcon example remains the linear-output, constant-noise specialization of its saved certificate.

### C013: Non-squared radii

> Sections II–IV now use r and s directly. I removed the Young-alpha conversion. Section V separately derives a norm-radius field directly from the original quadratic LMI certificate and proves its exact equivalence to the saved R = r^2 propagation on r > 0.

### C020 / C009: Supremum versus computed function

> The exact state-feedback supremum is now b_sf^star. The locally Lipschitz function bar b_sf is the selected upper bound used in the radius ODE. The same distinction is explicit for the process and measurement-noise bounds over the output-feedback cross-section.

### C008 / C033 / C040: Domain and segment conditions

> I distinguished the physical constraint set from the certificate domain, gave the segments independent parameters, and added a sufficient convex-domain argument in Appendix C. The containment proof explicitly requires validity for slightly enlarged sections; finite grid checks do not establish these assumptions.

### C016: Initial prior

> The non-squared initial estimation prior is now a numbered equation, referenced at MPC initialization.

### C034: Terminal invariance

> The terminal assumption is now stated for the augmented state (z,r,s). The product Z_f x B is retained as a sufficient construction, with its invariance and worst-radius constraint conditions spelled out.

### C030: Purpose of the integral formula

> I removed the general squared-coordinate solution from Section III. Its integrating-factor derivation is now grouped with the direct quadratic certificate in Appendix G, where it proves the saved-run equivalence and local/global comparison.

### C004 / C039: State-feedback relation and proof grouping

> The state-feedback comparison is stated as recovery of the nominal-mismatch-plus-variation structure under our assumptions, rather than equality of the constants in the two cited papers. Appendix proofs are grouped by the claims they support; the alternative total-error construction is separate from the MPC initialization.

## Exact section replacements

Apply the following blocks from bottom to top in Reviewing mode to retain the original line locations. Each block supplies the full replacement text for its original range. Use the named section boundaries to confirm the selection, especially if Overleaf line numbers have shifted. Do not replace or re-upload the entire file if retaining existing review anchors is important.

The abstract and reproducibility appendix remain hidden. The bibliography remains unchanged.

### Replacement 1 [Presentation]: Update sharing-draft date

Original lines **27–27**. Revised local lines **27–27**. Replace this original range with:

~~~latex
\date{6 November 2026}
~~~

### Replacement 2 [C013]: Update the hidden abstract

Original lines **32–33**. Revised local lines **32–33**. Replace this original range with:

~~~latex
\begin{abstract}
We study state-dependent process uncertainty in a continuous-time output-feedback tube MPC formulation. Starting from a general physical mismatch bound, we derive state-feedback and output-feedback tubes. A Schur-complement construction reduces its auxiliary process envelope for nested local disturbance sets without changing the metric or gains. The general construction propagates non-squared estimation and observer-to-nominal tracking radii, with a separate realization supplied directly by the quadratic certificate. We state recursive-feasibility and robust-constraint-satisfaction guarantees under the stated assumptions for an MPC formulation with an optimized initial nominal center, following the architecture of K\"ohler, M\"uller, and Allg\"ower. A Falcon numerical example reuses existing offline certificates and gives a 6.68\% final-time estimation-radius reduction relative to the baseline-equivalent global propagation. The experiment concerns radius dynamics under a prescribed speed schedule; it is not a closed-loop plant simulation. Continuous-domain certification, rigorous numerical residual treatment, local uncertainty validation, and a nonempty compatible terminal set remain unresolved.
~~~

### Replacement 3 [C004, C005, C013]: Update the introduction

Original lines **37–43**. Revised local lines **37–43**. Replace this original range with:

~~~latex
\section{Introduction}
State-dependent model-error bounds permit smaller robust tubes where the model is more accurate. With output measurements, the true state at which the mismatch acts is unknown: the uncertainty bound must cover both estimation error and deviation from the nominal prediction.

We start from a general locally Lipschitz bound on the physical mismatch. Section~\ref{sec:general} derives state-feedback and output-feedback tubes, states their domain and regularity conditions, and establishes containment. Section~\ref{sec:mpc} uses the cascaded estimation and tracking radii in an MPC formulation with recursive feasibility and robust constraint satisfaction under the stated assumptions. This construction follows the MPC formulation of K\"ohler et al.~\cite{kohler2021}, in which the initial nominal state is optimized; joint nominal and tube prediction and the shifted-candidate argument are established ingredients of that framework. Section~\ref{sec:reuse} then supplies a tractable bound on the disturbance contribution to the estimation error using the offline certificate of Benders et al.~\cite{benders2025,rohmpc}. The nested disturbance family and scalar amplitude are needed only for this realization. The general model permits nonlinear outputs and state-dependent measurement noise; the saved numerical example retains its linear output and constant noise.

With exact state measurements, the radius propagation has the nominal-mismatch-plus-variation structure used in Dubied et al.~\cite{dubied2026} and Sasfi et al.~\cite{sasfi2023}; the constants here follow from our stated dynamics and metric assumptions. We use a constant metric and fixed gains, a fixed regulation target, and time-invariant constraints. The Falcon illustration retains the existing certificate and saved tube-propagation results.
~~~

### Replacement 4 [C005, C008, C009, C013, C015]: Replace Section II: model, uncertainty envelopes, and notation

Original lines **44–91**. Revised local lines **44–99**. Replace this original range with:

~~~latex
\section{Preliminaries}
\subsection{Plant, observer, and nominal prediction}
Consider
\begin{subequations}\label{eq:system}
\begin{align}
\dot x&=f_0(x,u)+d, & d&\in\mathcal D_w(x,u),\\
y&=h(x)+F\eta, & \eta&\in\mathcal N(x,u),\\
\dot{\hat x}&=f_0(\hat x,u)+L\bigl(y-h(\hat x)\bigr),\\
\dot z&=f_0(z,v), & u&=v+K(\hat x-z).
\end{align}
\end{subequations}
Here $x,\hat x,z\in\R^n$ and $u,v\in\R^{n_u}$; $v$ is the nominal input. The process-disturbance sets $\mathcal D_w(x,u)$ are nonempty, and the measurement-noise sets $\mathcal N(x,u)$ are nonempty and compact. The matrices $L,F,K$ are fixed. We use a shared constant metric $P=P_\delta\succ0$, with $X=P^{-1}$ and upper-triangular Cholesky factor $T^\top T=P$. In particular, $\dot P=\dot X=0$, and $\norm e_P=\sqrt{e^\top Pe}=\norm{Te}_2$.

Let $\cD\subseteq\R^n\times\R^{n_u}$ be the domain on which the uncertainty bounds and selected certificates hold. The physical admissible set is $\mathcal Z:=\{(x,u):g_j(x,u)\le0,\ j=1,\ldots,n_g\}$. These sets have different roles: membership in $\mathcal Z$ expresses the system constraints, whereas membership in $\cD$ permits the error analysis. Their relationship is specified by the domain-containment conditions below.

Assume known, nonnegative, locally Lipschitz envelopes $b,b_\eta$ satisfying, for every $(x,u)\in\cD$,
\begin{subequations}\label{eq:physical-bounds}
\begin{align}
\norm d_P&\le b(x,u), &&d\in\mathcal D_w(x,u),\label{eq:physical-bound}\\
\norm{LF\eta}_P&\le b_\eta(x,u), &&\eta\in\mathcal N(x,u).\label{eq:noise-bound}
\end{align}
\end{subequations}
Regularity is required of these envelopes; it does not follow from compactness of each noise set alone. Individual admissible disturbance and noise signals need not be differentiable in time. For the explicit bounds used below, choose constants such that, for pairs in $\cD$,
\begin{subequations}\label{eq:envelope-lipschitz}
\begin{align}
|b(x,u)-b(z,v)|&\le L_x\norm{x-z}_P+L_u\norm{u-v}_2,\label{eq:b-lipschitz}\\
|b_\eta(x,u)-b_\eta(z,v)|&\le L_{\eta,x}\norm{x-z}_P+L_{\eta,u}\norm{u-v}_2.\label{eq:noise-lipschitz}
\end{align}
\end{subequations}
Other certified locally Lipschitz enclosures may be used instead of these particular estimates. Input-independent envelopes are written as $b(x)$ or $b_\eta(x)$.

Define the estimation, observer-to-nominal, and total tracking errors by
\begin{equation}\label{eq:error-definitions}
 e=x-\hat x,\qquad \delta=\hat x-z,\qquad e_{\mathrm{tot}}=x-z=e+\delta.
\end{equation}
Their non-squared radius bounds are $\norm e_P\le r$ and $\norm\delta_P\le s$. Consequently,
\begin{equation}\label{eq:total}
\norm{e_{\mathrm{tot}}}_P\le r+s.
\end{equation}
Writing $\chi=h(x)-h(\hat x)$, subtraction of the model equations gives
\begin{subequations}\label{eq:errors}
\begin{align}
\dot e&=f_0(x,u)-f_0(\hat x,u)-L\chi+d-LF\eta,\\
\dot\delta&=f_0(\hat x,u)-f_0(z,v)+L\chi+LF\eta.
\end{align}
\end{subequations}
Process disturbance enters the estimation error directly. It influences observer-to-nominal tracking through $e$. Measurement noise enters both error equations directly, with opposite signs. Its envelope must therefore enter both radius equations.

\subsection{Time and prediction notation}
Actual signals use a single time subscript, for example $x_t,\hat x_t,u_t$, with continuous physical time $t$. Plans are computed at $t\in\{0,h,2h,\ldots\}$, where $h>0$ is the sampling period. Predicted trajectories use paired subscripts: $z_{\tau\mid t},v_{\tau\mid t},r_{\tau\mid t},s_{\tau\mid t}$ are predictions computed at update $t$ for physical time $t+\tau$, with continuous prediction time $\tau\in[0,H_p]$ and horizon $H_p\ge h$. A dot differentiates actual signals with respect to physical time and predictions with respect to $\tau$, holding the update time fixed. The initial estimation-radius prior is $\bar r_0$. Time subscripts are omitted in pointwise derivations; parentheses denote function evaluation.

\subsection{Well-posedness}
\begin{assumption}[Well-posed model and observer]\label{ass:wellposed}
The functions $f_0$ and $h$ are continuously differentiable on neighborhoods of the domains used below. Given initial states and admissible locally bounded measurable disturbance, noise, and control signals, the dynamics~\eqref{eq:system} admit unique absolutely continuous solutions over the intervals considered.
\end{assumption}
~~~

### Replacement 5 [C004, C005, C009, C013, C016, C020, C033, C039, C040]: Replace Section III: non-squared bounds and containment

Original lines **92–280**. Revised local lines **100–288**. Replace this original range with:

~~~latex
\section{General State-Dependent Tube Bounds}\label{sec:general}
\subsection{State feedback and a computable disturbance bound}\label{sec:state-feedback}
With exact state measurements, apply $u=v+K e_{\mathrm{tot}}$ and propagate $\dot z=f_0(z,v)$. Let $A=\partial f_0/\partial x$ and $B=\partial f_0/\partial u$. Suppose
\begin{equation}\label{eq:tracking-contraction}
(A+BK)^\top P+P(A+BK)\preceq-2\rho P,\qquad\rho>0,
\end{equation}
holds along the nominal-to-true state--input segment. Integration along this segment and Cauchy--Schwarz give
\begin{equation}\label{eq:state-feedback-error}
\frac{d}{dt}\norm{e_{\mathrm{tot}}}_P\le-\rho\norm{e_{\mathrm{tot}}}_P+b(x,u).
\end{equation}
Norm derivative inequalities are understood almost everywhere along absolutely continuous trajectories. Appendix~\ref{app:general-output} provides the derivative calculation and comparison proof.

Put $\kappa_P=\norm{KT^{-1}}_2$. Choose a feedback-direction constant $L_{b,K}\ge0$ satisfying
\begin{equation}\label{eq:b-feedback-lipschitz}
|b(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}})-b(z,v)|
\le L_{b,K}\norm{e_{\mathrm{tot}}}_P
\end{equation}
for the pairs in $\cD$. The choice $L_{b,K}=L_x+L_u\kappa_P$ follows from~\eqref{eq:b-lipschitz}; computing the variation along the feedback direction can give a tighter constant.

For a total-error radius $\ell\ge0$, the exact worst-case value is
\begin{equation}\label{eq:sf-supremum}
 b_{\rm sf}^\star(z,v,\ell):=
 \sup_{\norm{e_{\mathrm{tot}}}_P\le\ell}b(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}}).
\end{equation}
The function used to propagate the radius is a selected nonnegative locally Lipschitz upper bound,
\begin{equation}\label{eq:b-sf}
 \bar b_{\rm sf}(z,v,\ell)\ge b_{\rm sf}^\star(z,v,\ell).
\end{equation}
These are distinct objects: the supremum specifies what must be enclosed, while $\bar b_{\rm sf}$ is the computable function in the prediction. A direct choice from~\eqref{eq:b-feedback-lipschitz} is
\begin{equation}\label{eq:b-sf-lip}
 \bar b_{\rm sf}(z,v,\ell):=b(z,v)+L_{b,K}\ell.
\end{equation}
Provided the represented segments lie in $\cD$, propagating
\begin{equation}\label{eq:state-feedback-radius}
 \dot\ell=-\rho\ell+\bar b_{\rm sf}(z,v,\ell)
\end{equation}
from $\ell_0\ge\norm{e_{\mathrm{tot},0}}_P$ preserves containment. With~\eqref{eq:b-sf-lip}, this is
\begin{equation}\label{eq:state-feedback-lip}
 \dot\ell=-(\rho-L_{b,K})\ell+b(z,v).
\end{equation}
Positivity of $\rho-L_{b,K}$ concerns boundedness, rather than finite-interval containment. This nominal-mismatch-plus-variation structure follows the bounding principle in~\cite{dubied2026,sasfi2023}; its constants depend on the dynamics and metric assumed here.

\subsection{Non-squared estimation and tracking inequalities}\label{sec:direct-output}
Write $C_h(x):=\partial h(x)/\partial x$ and $A_o(x,u):=A(x,u)-LC_h(x)$. For the norm-based observer construction, suppose
\begin{equation}\label{eq:observer-contraction-general}
 A_o^\top P+PA_o\preceq-2\rho_oP,\qquad\rho_o>0,
\end{equation}
on the true-to-estimated state segment at the applied input. Integrating its Jacobian gives
\begin{equation}\label{eq:observer-segment}
 \bar A_o=\int_0^1 A_o(\hat x+\theta_o e,u)\,d\theta_o,
 \qquad \dot e=\bar A_oe+d-LF\eta.
\end{equation}
Since~\eqref{eq:observer-contraction-general} is affine in $A_o$, it also holds for $\bar A_o$. Thus
\begin{equation}\label{eq:observer-norm-bound}
 \frac{d}{dt}\norm e_P\le-\rho_o\norm e_P+b(x,u)+b_\eta(x,u).
\end{equation}
For tracking, choose a finite $\gamma\ge0$ with
\begin{equation}\label{eq:output-coupling}
 \norm{TLC_h(x)T^{-1}}_2\le\gamma
\end{equation}
on these observer segments. Integrating $h(x)-h(\hat x)$ gives $\norm{L\chi}_P\le\gamma\norm e_P$. The contraction condition~\eqref{eq:tracking-contraction} on the nominal-to-estimated state--input segment then yields
\begin{equation}\label{eq:tracking-bound}
 \frac{d}{dt}\norm\delta_P\le-\rho\norm\delta_P+\gamma\norm e_P+b_\eta(x,u).
\end{equation}
Appendix~\ref{app:tracking-bound} derives both inequalities, including their zero-norm interpretation. Linear outputs are recovered by $h(x)=Cx$, for which $C_h=C$ and $\gamma=\norm{TLC T^{-1}}_2$.

\subsection{Bounds over the predicted tube cross-section}\label{sec:general-forcing}
At each prediction time the possible actual pairs form
\begin{equation}\label{eq:tube-cross-section}
 \mathcal T(z,v,r,s):=\{(z+\delta+e,v+K\delta):\norm e_P\le r,\ \norm\delta_P\le s\}.
\end{equation}
Select nonnegative locally Lipschitz functions $\bar b_d,\bar b_\eta$ such that
\begin{subequations}\label{eq:tube-envelopes}
\begin{align}
 \bar b_d(z,v,r,s)&\ge\sup_{(x,u)\in\mathcal T(z,v,r,s)}b(x,u),\label{eq:process-tube-bound}\\
 \bar b_\eta(z,v,r,s)&\ge\sup_{(x,u)\in\mathcal T(z,v,r,s)}b_\eta(x,u).\label{eq:noise-tube-bound}
\end{align}
\end{subequations}
The selected functions, rather than the suprema themselves, enter the ODEs. Require them to be nondecreasing in $r$ and $s$ on the admissible prediction domain. The explicit Lipschitz choices below satisfy this property.

Analogously to~\eqref{eq:b-feedback-lipschitz}, choose $L_{\eta,K}\ge0$ satisfying
\begin{equation}\label{eq:noise-feedback-lipschitz}
 |b_\eta(z+\delta,v+K\delta)-b_\eta(z,v)|\le L_{\eta,K}\norm\delta_P.
\end{equation}
The value $L_{\eta,x}+L_{\eta,u}\kappa_P$ is sufficient. Using $\hat x=z+\delta$ and the two Lipschitz conditions gives
\begin{align*}
 b(x,u)&\le b(\hat x,u)+L_x\norm e_P
 \le b(z,v)+L_{b,K}\norm\delta_P+L_x\norm e_P,\\
 b_\eta(x,u)&\le b_\eta(z,v)+L_{\eta,K}\norm\delta_P+L_{\eta,x}\norm e_P.
\end{align*}
Consequently, one computable pair is
\begin{subequations}\label{eq:explicit-tube-bounds}
\begin{align}
 \bar b_d&=b(z,v)+L_x r+L_{b,K}s,\label{eq:explicit-process-bound}\\
 \bar b_\eta&=b_\eta(z,v)+L_{\eta,x}r+L_{\eta,K}s.\label{eq:explicit-noise-bound}
\end{align}
\end{subequations}
A known geometry of the local uncertainty sets can instead supply a tighter enclosure. For example, if $\mathcal N(x,u)=a_\eta(x,u)\mathcal N_0$, with $a_\eta\ge0$ locally Lipschitz and $\mathcal N_0$ compact, then $b_\eta(x,u)=a_\eta(x,u)\max_{\nu\in\mathcal N_0}\norm{LF\nu}_P$ is a valid pointwise envelope. It must still be enclosed over~\eqref{eq:tube-cross-section}. Evaluating noise only at $(z,v)$ would omit possible true states and applied inputs.

\subsection{Coupled propagation and tube containment}\label{sec:coupled}
The direct norm construction uses
\begin{subequations}\label{eq:norm-fields}
\begin{align}
 F_o^{\rm norm}(z,v,r,s)&=-\rho_o r+\bar b_d(z,v,r,s)+\bar b_\eta(z,v,r,s),\label{eq:norm-observer-field}\\
 F_s(z,v,r,s)&=-\rho s+\gamma r+\bar b_\eta(z,v,r,s).\label{eq:tracking-radius}
\end{align}
\end{subequations}
Both state-dependent uncertainty envelopes are therefore used in the estimation radius, and the measurement-noise envelope also appears directly in the tracking radius. These equations follow directly from the norm inequalities. A joint upper bound on $b(x,u)+b_\eta(x,u)$ over the cross-section may replace the separate sum in $F_o^{\rm norm}$, provided it has the same regularity and monotonicity properties. A separate noise envelope is still required in $F_s$.

To also accommodate an observer certificate obtained directly from an LMI, let $F_o$ denote the selected estimation-radius field. It must give a uniform boundary bound:
\begin{equation}\label{eq:observer-radius-certificate}
 \norm e_P=r,\ \norm\delta_P\le s
 \quad\Longrightarrow\quad \frac{d}{dt}\norm e_P\le F_o(z,v,r,s)
\end{equation}
for every represented uncertainty realization. If $r=0$, require the corresponding velocity bound $F_o(z,v,0,s)\ge\norm{d-LF\eta}_P$ at $e=0$; the norm choice below satisfies it. The norm choice~\eqref{eq:norm-observer-field} supplies this bound. Section~\ref{sec:reuse} supplies a separate choice directly from a quadratic certificate. Fix the chosen fields throughout MPC operation and propagate the same non-squared radii:
\begin{subequations}\label{eq:tubes}
\begin{align}
 \dot z&=f_0(z,v),\\
 \dot r&=F_o(z,v,r,s),\\
 \dot s&=F_s(z,v,r,s).
\end{align}
\end{subequations}

\begin{assumption}[Certificates and domain containment]\label{ass:domain}
For all $(x,u)\in\cD$, the physical bounds~\eqref{eq:physical-bounds} hold. The tracking condition~\eqref{eq:tracking-contraction} and coupling bound~\eqref{eq:output-coupling} hold on the segments where they are used. The selected observer construction supplies~\eqref{eq:observer-radius-certificate}; for $F_o=F_o^{\rm norm}$, it follows from~\eqref{eq:observer-contraction-general}. For every represented $\norm e_P\le r$, $\norm\delta_P\le s$, put $\hat x=z+\delta$, $x=z+\delta+e$, and $u=v+K\delta$. The segments
\begin{equation}\label{eq:domain-segments}
\begin{aligned}
 \mathcal S_o&:=\{(z+\delta+\theta_o e,v+K\delta):\theta_o\in[0,1]\},\\
 \mathcal S_c&:=\{(z+\theta_c\delta,v+\theta_c K\delta):\theta_c\in[0,1]\}
\end{aligned}
\end{equation}
lie in $\cD$. The parameters $\theta_o$ and $\theta_c$ vary independently. These certificate and envelope conditions also hold for slightly enlarged error cross-sections around each feasible prediction, with uniform local bounds on compact time intervals. This neighborhood requirement permits comparison before containment has been established.
\end{assumption}
The inclusions are imposed for the entire error cross-section, not merely its nominal center. They are distinct from the constraints $(x,u)\in\mathcal Z$. Appendix~\ref{app:domain-box} gives a sufficient condition based on convexity of $\cD$ and tightened constraints; otherwise the segment inclusions must be enforced explicitly.

\begin{assumption}[Admissible radii and regularity]\label{ass:radii}
The selected fields $F_o,F_s$ are locally Lipschitz in $(z,v,r,s)$ and quasimonotone in the radius pair: $F_o$ is nondecreasing in $s$ for fixed $r$, and $F_s$ is nondecreasing in $r$ for fixed $s$. There is a rectangle
\begin{equation}\label{eq:radius-box}
 \mathcal B=[r_{\min},r_{\max}]\times[0,s_{\max}],\qquad 0\le r_{\min}<r_{\max},
\end{equation}
on whose boundaries, for all admissible nominal pairs,
\begin{equation}\label{eq:box-boundaries}
\begin{aligned}
 F_o(z,v,r_{\min},s)&\ge0,& F_o(z,v,r_{\max},s)&\le0,\\
 F_s(z,v,r,0)&\ge0,& F_s(z,v,r,s_{\max})&\le0.
\end{aligned}
\end{equation}
An externally supplied prior satisfies
\begin{equation}\label{eq:initial-prior}
 \norm{x_0-\hat x_0}_P\le\bar r_0,\qquad\bar r_0\in[r_{\min},r_{\max}].
\end{equation}
The observer evolves continuously according to~\eqref{eq:system}.
\end{assumption}
These regularity and monotonicity properties hold on the same neighborhood of the feasible radius pairs. Quasimonotonicity permits coupled comparison: one component cannot decrease its derivative bound when the other radius is increased. It holds for~\eqref{eq:norm-fields} with the chosen monotone envelopes. The norm construction allows $r_{\min}=0$; a certificate field containing $1/r$ will require $r_{\min}>0$. The boundary conditions imply invariance of $\mathcal B$, as shown in Appendix~\ref{app:domain-box}. They are assumptions to verify on the full selected augmented domain, rather than automatic consequences of contraction.

\begin{lemma}[Tube containment]\label{lem:tube}
Under Assumptions~\ref{ass:wellposed}--\ref{ass:radii}, let a nominal signal and radii satisfy~\eqref{eq:tubes} and the domain conditions. Apply $u=v+K(\hat x-z)$. If $\norm{e_0}_P\le r_0$ and $\norm{\delta_0}_P\le s_0$, then
\[
 \norm{e_t}_P\le r_t,\qquad \norm{\delta_t}_P\le s_t
\]
throughout the interval of existence.
\end{lemma}
\begin{proof}
On the estimation boundary,~\eqref{eq:observer-radius-certificate} gives
\[
 \frac{d}{dt}(\norm e_P-r)\le0.
\]
On the tracking boundary,~\eqref{eq:tracking-bound} and~\eqref{eq:noise-tube-bound} give
\[
 \frac{d}{dt}(\norm\delta_P-s)\le\gamma(\norm e_P-r)\le0
\]
while the estimation bound holds. The local regularity and coupled comparison conditions prevent either error from crossing its radius outward. Domain containment keeps the derivative bounds applicable throughout this argument. Appendix~\ref{app:tracking-bound} gives the comparison details, including zero radii.
\end{proof}
For the same nominal signals and initial radii, smaller comparison fields give no larger radii when the upper field is quasimonotone and both propagations satisfy these assumptions. Appendix~\ref{app:radius-comparison} proves this order statement. A comparison of bounds alone does not establish a closed-loop performance improvement.

With exact state measurements, replace the observer by $\hat x=x$ and use Section~\ref{sec:state-feedback}; the estimation propagation equation is then removed. Setting sensor noise to zero while retaining an observer does not eliminate process-driven estimation error. An alternative non-squared $(r,\ell)$ construction for the total tracking error is recorded in Appendix~\ref{app:direct-total}; the MPC below uses $(r,s)$ so its tracking initialization is available from $\hat x$.

\subsection{Velocity bounds from the error radii}\label{sec:velocity-tube}
Let $S_v$ select the translational velocity components, so $v_x=S_vx$ is the true velocity; $v$ remains the nominal input. With $T^\top T=P$, define
\begin{equation}\label{eq:velocity-metric-factor}
 c_v:=\norm{S_vT^{-1}}_2.
\end{equation}
Then $\norm{S_ve}_2\le c_v r$ and $\norm{S_v\delta}_2\le c_v s$. Using $x=z+\delta+e$ and the triangle inequality gives
\begin{equation}\label{eq:velocity-bound-general}
 \norm{S_vx}_2\le\norm{S_vz}_2+\norm{S_v\delta}_2+\norm{S_ve}_2
 \le\norm{S_vz}_2+c_v(r+s).
\end{equation}
Appendix~\ref{app:velocity-bound} provides the metric-norm calculation. This enclosure allows a velocity-dependent uncertainty model to account for every true state in the tube cross-section.
~~~

### Replacement 6 [C013, C016, C034]: Replace Section IV: MPC and augmented terminal ingredients

Original lines **281–422**. Revised local lines **289–437**. Replace this original range with:

~~~latex
\section{Robust Output-Feedback MPC}\label{sec:mpc}
We use the cascaded tube dynamics~\eqref{eq:tubes}, with a fixed choice of comparison fields satisfying Assumptions~\ref{ass:domain}--\ref{ass:radii}. Section~\ref{sec:reuse} supplies one concrete choice of these ingredients through certificate reuse.

\subsection{Tightened constraints and MPC initialization}\label{sec:mpc-problem}
For each state--input constraint $g_j(x,u)\le0$, impose the worst-case condition over the predicted error tube:
\begin{equation}\label{eq:tightening}
\sup_{\norm e_P\le r,\ \norm\delta_P\le s}
 g_j(z+\delta+e,v+K\delta)\le0.
\end{equation}
For an affine constraint $a_j^\top x+b_j^\top u\le c_j$, substituting $x=z+\delta+e$ and $u=v+K\delta$ gives the uncertain contribution $(a_j^\top+b_j^\top K)\delta+a_j^\top e$. With $T^\top T=P$, maximization over the tracking-error ball gives
\[
\max_{\norm\delta_P\le s}(a_j^\top+b_j^\top K)\delta
=s\norm{(a_j^\top+b_j^\top K)T^{-1}}_2.
\]
Similarly, maximization over the estimation-error ball gives
\[
\max_{\norm e_P\le r}a_j^\top e
=r\,\norm{a_j^\top T^{-1}}_2.
\]
These maxima follow from the Cauchy--Schwarz inequality and are attained in the corresponding maximizing directions. Since the two errors range independently over their balls, the two margins add. Define the tightening constants
\[
c_{s,j}:=\norm{(a_j^\top+b_j^\top K)T^{-1}}_2,
\qquad c_{e,j}:=\norm{a_j^\top T^{-1}}_2.
\]
For fixed affine constraints, metric $P$, and gain $K$, these constants can be computed offline. The resulting tightened constraint is
\begin{equation}\label{eq:affine-tightening}
a_j^\top z+b_j^\top v
+\underbrace{c_{s,j}s}_{\text{tracking-error margin}}
+\underbrace{c_{e,j}r}_{\text{estimation-error margin}}
\le c_j.
\end{equation}
This expression gives the exact worst-case affine constraint value over all estimation and tracking error pairs satisfying their respective radius bounds. The margins vary along the prediction through $r$ and $s$.
Using the time notation in Section II, the tightened state--input constraints~\eqref{eq:tightening} (or~\eqref{eq:affine-tightening} for affine constraints), certificate-domain conditions in Assumption~\ref{ass:domain}, and radius bounds $(r_{\tau\mid t},s_{\tau\mid t})\in\mathcal B$ are imposed for every $\tau\in[0,H_p]$. A numerical implementation that checks constraints only at selected prediction times must additionally establish constraint satisfaction between those times.
At update $t$, minimize the predicted horizon cost
\begin{equation}\label{eq:cost}
J_t=\int_0^{H_p}\ell(z_{\tau\mid t},v_{\tau\mid t})\,d\tau+V_f(z_{H_p\mid t}),
\end{equation}
where $\ell$ is the stage-cost rate, its integral is the accumulated running cost, and $V_f$ is the terminal cost. Initialize $r_{0\mid 0}=\bar r_0$ using the prior~\eqref{eq:initial-prior}. At subsequent updates, retain the previous plan's propagated bound:
\begin{equation}\label{eq:radius-update}
r_{0\mid t+h}=r_{h\mid t}.
\end{equation} The prediction satisfies~\eqref{eq:tubes}, the constraints above, and
\begin{equation}\label{eq:init}
\norm{\hat x_t-z_{0\mid t}}_P\le s_{0\mid t},\quad
(z_{H_p\mid t},r_{H_p\mid t},s_{H_p\mid t})\in\Omega_f.
\end{equation}
Here $\Omega_f$ is the augmented terminal set defined in Section~\ref{sec:terminal}.
The initial nominal center $z_{0\mid t}$ is free. For the selected feasible plan, apply
\[
u_{t+\tau}=v_{\tau\mid t}+K\bigl(\hat x_{t+\tau}-z_{\tau\mid t}\bigr),\qquad 0\le\tau<h,
\]
and initialize the next prediction with $r_{0\mid t+h}=r_{h\mid t}$. Lemma~\ref{lem:tube} ensures $\norm{e_{t+h}}_P\le r_{h\mid t}$, so this remains a valid estimation-error bound. Theorem~\ref{thm:mpc} establishes recursive feasibility and constraint satisfaction without requiring optimality. Superscript $*$ denotes optimal plans and the minimum horizon cost in the cost-decrease inequality~\eqref{eq:decrease} of Theorem~\ref{thm:mpc}.
\subsection{Terminal Ingredients and Recursive Feasibility}\label{sec:terminal}
\begin{assumption}[Augmented terminal ingredients]\label{ass:terminal}
There are a nonempty compact augmented terminal set $\Omega_f\subseteq\{(z,r,s):(r,s)\in\mathcal B\}$ and a terminal controller $v=\kappa_f(z)$ such that the augmented dynamics
\[
 \dot z=f_0(z,\kappa_f(z)),\qquad
 \dot r=F_o(z,\kappa_f(z),r,s),\qquad
 \dot s=F_s(z,\kappa_f(z),r,s)
\]
leave $\Omega_f$ invariant. At every point of $\Omega_f$, the tightened constraints~\eqref{eq:tightening} and domain conditions in Assumption~\ref{ass:domain} hold. The terminal closed-loop dynamics are well posed. For the cost assertion, additionally assume $\ell,V_f\ge0$ and
\begin{equation}\label{eq:terminalcost}
 \nabla V_f(z)f_0(z,\kappa_f(z))\le-\ell(z,\kappa_f(z))
\end{equation}
on the nominal projection of $\Omega_f$.
\end{assumption}
Invariance is required for $(z,r,s)$ jointly. One sufficient construction is $\Omega_f=Z_f\times\mathcal B$, where $Z_f$ is a compact invariant nominal terminal set and all tightened and domain constraints hold at $(r_{\max},s_{\max})$. Nesting of the error balls and invariance of $\mathcal B$ then establish the terminal conditions for every radius pair in the product. This is a sufficient construction; a smaller augmented invariant set can also be used.

\begin{theorem}[Recursive Feasibility and Robust Constraint Satisfaction]\label{thm:mpc}
Suppose Assumptions~\ref{ass:wellposed}--\ref{ass:terminal} hold and the initial MPC problem is feasible. Applying a feasible plan satisfying~\eqref{eq:init} and initializing $r_{0\mid0}=\bar r_0$ and $r_{0\mid t+h}=r_{h\mid t}$ at subsequent updates gives recursive feasibility and continuous-time robust constraint satisfaction for all disturbances in the assumed sets. If \eqref{eq:terminalcost} holds and the selected feasible plans attain the minimum horizon cost among all feasible plans, then
\begin{equation}\label{eq:decrease}
J_{t+h}^*\le J_t^*-\int_0^h\ell(z_{\tau\mid t}^*,v_{\tau\mid t}^*)\,d\tau.
\end{equation}
\end{theorem}
\begin{proof}
\leavevmode\par\smallskip\noindent\textbf{Part 1: Recursive feasibility.}\par\nobreak\smallskip\noindent
Suppose the plan $(z_{\tau\mid t},v_{\tau\mid t},r_{\tau\mid t},s_{\tau\mid t})$ is feasible at update $t$. For $0\le\tau\le H_p-h$, define
\[
\begin{aligned}
z^c_{\tau\mid t+h}&=z_{\tau+h\mid t}, &\qquad v^c_{\tau\mid t+h}&=v_{\tau+h\mid t},\\
r^c_{\tau\mid t+h}&=r_{\tau+h\mid t}, & s^c_{\tau\mid t+h}&=s_{\tau+h\mid t}.
\end{aligned}
\]
Evaluating the shifted-candidate definition at $\tau=0$ gives
\[
z^c_{0\mid t+h}=z_{h\mid t},\qquad
r^c_{0\mid t+h}=r_{h\mid t},\qquad
s^c_{0\mid t+h}=s_{h\mid t}.
\]
The estimation-radius update rule~\eqref{eq:radius-update} sets $r_{0\mid t+h}=r_{h\mid t}$, so the candidate has the required initial radius $r^c_{0\mid t+h}=r_{0\mid t+h}$. Lemma~\ref{lem:tube}, applied over the previous control interval, ensures $\norm{e_{t+h}}_P\le r_{h\mid t}$ and $\norm{\hat x_{t+h}-z_{h\mid t}}_P\le s_{h\mid t}$.
Using the shifted initial center and tracking radius therefore yields
\[
\norm{\hat x_{t+h}-z^c_{0\mid t+h}}_P
=\norm{\hat x_{t+h}-z_{h\mid t}}_P
\le s_{h\mid t}=s^c_{0\mid t+h}.
\]
Thus the candidate satisfies the prescribed estimation-radius initialization and the initial tracking bound in~\eqref{eq:init}. On this shifted interval the candidate reproduces the previous feasible trajectory. The coupled nominal and tube dynamics~\eqref{eq:tubes} and prediction constraints have no explicit time dependence. Consequently, the shifted candidate continues to satisfy those dynamics, the tightened constraints~\eqref{eq:tightening}, certificate-domain conditions, and radius bounds.

At $\tau=H_p-h$, the candidate reaches the previous terminal point in $\Omega_f$. Over the remaining $h$ units of time, apply $v^c_{\tau\mid t+h}=\kappa_f(z^c_{\tau\mid t+h})$ and continue the nominal and radius dynamics. Terminal invariance under Assumption~\ref{ass:terminal} and invariance of $\mathcal B$ keep this continuation in $\Omega_f$, where all tightened and domain constraints hold. Its endpoint therefore satisfies the new terminal condition. This constructs a feasible plan at update $t+h$; induction from initial feasibility proves recursive feasibility.

\par\medskip\noindent\textbf{Part 2: Robust constraint satisfaction.}\par\nobreak\smallskip\noindent
During each applied interval, Lemma~\ref{lem:tube} gives $\norm e_P\le r_{\tau\mid t}$ and $\norm\delta_P\le s_{\tau\mid t}$. The actual pair satisfies $x_{t+\tau}=z_{\tau\mid t}+\delta+e$ and $u_{t+\tau}=v_{\tau\mid t}+K\delta$, and hence belongs to the set over which~\eqref{eq:tightening} takes its supremum. Consequently,
\[
g_j(x_{t+\tau},u_{t+\tau})\le
\sup_{\norm e_P\le r_{\tau\mid t},\ \norm\delta_P\le s_{\tau\mid t}}
g_j(z_{\tau\mid t}+\delta+e,v_{\tau\mid t}+K\delta)\le0.
\]
This holds throughout every applied interval and for all admissible disturbances.

\par\medskip\noindent\textbf{Part 3: Optimal-cost decrease.}\par\nobreak\smallskip\noindent
Now take an optimal plan at update $t$. Let $z_{f,\sigma}$, $0\le\sigma\le h$, be the appended terminal trajectory, with $z_{f,0}=z_{H_p\mid t}^*$ and input $\kappa_f(z_{f,\sigma})$. The shifted candidate has cost
\[
\begin{aligned}
J_{t+h}^{c}
={}&\int_h^{H_p}\ell(z_{\tau\mid t}^*,v_{\tau\mid t}^*)\,d\tau\\
&+\int_0^h\ell(z_{f,\sigma},\kappa_f(z_{f,\sigma}))\,d\sigma+V_f(z_{f,h}).
\end{aligned}
\]
Integrating~\eqref{eq:terminalcost} along the terminal continuation gives
\[
\int_0^h\ell(z_{f,\sigma},\kappa_f(z_{f,\sigma}))\,d\sigma
+V_f(z_{f,h})\le V_f(z_{H_p\mid t}^*).
\]
The terminal-cost decrease therefore covers the accumulated stage cost of the appended interval. Substituting this bound and comparing with~\eqref{eq:cost} yields
\[
\begin{aligned}
J_{t+h}^{c}
&\le\int_h^{H_p}\ell(z_{\tau\mid t}^*,v_{\tau\mid t}^*)\,d\tau+V_f(z_{H_p\mid t}^*)\\
&=J_t^*-\int_0^h\ell(z_{\tau\mid t}^*,v_{\tau\mid t}^*)\,d\tau.
\end{aligned}
\]
Since the next optimal cost is no greater than the cost of this feasible candidate, $J_{t+h}^*\le J_{t+h}^{c}$, which establishes~\eqref{eq:decrease}.
\end{proof}
\par\medskip\noindent
The shifted-and-extended candidate provides a feasible fallback. If a suboptimal solver returns a feasible plan whose horizon cost does not exceed the candidate cost, the same argument establishes the cost-decrease inequality for the selected plans.

\par\medskip
\begin{remark}[Relation to \cite{kohler2021}]
As in Section IV-B of~\cite{kohler2021}, the optimizer selects the initial nominal state subject to the tracking-error bound. The shifted center $z^c_{0\mid t+h}=z_{h\mid t}$ belongs to the feasible candidate constructed in the proof of Theorem~\ref{thm:mpc}; it is not imposed on the newly optimized plan. The estimation radius is initialized using~\eqref{eq:radius-update}. Section IV-C of~\cite{kohler2021} instead fixes the initial nominal center to the current estimate and establishes recursive feasibility under its corresponding terminal conditions. Here, we retain the free-center architecture and incorporate the general state-dependent forcing from Section~\ref{sec:general}.
\end{remark}
The horizon-cost decrease in~\eqref{eq:decrease} bounds the accumulated nominal running cost. By~\eqref{eq:total}, the true-state deviation satisfies
\[
\norm{x-x_{\rm ref}}_P\le\norm{z-x_{\rm ref}}_P+r+s.
\]
Define the applied nominal signal by $z^{\rm app}_{t+\tau}:=z_{\tau\mid t}$ for sampling instants $t$ and $0\le\tau<h$. This signal may jump when the optimizer recenters the nominal state. Consequently, if $z^{\rm app}_t\to x_{\rm ref}$ as physical time tends to infinity, then
\[
\limsup_{t\to\infty}\norm{x_{t}-x_{\rm ref}}_P
\le r_{\max}+s_{\max},
\]
where $t$ denotes continuous time. Nominal convergence is an additional condition here; it is not established by the cost-decrease inequality alone.
~~~

### Replacement 7 [C003, C005, C013, C015, C030]: Replace Section V: direct quadratic-certificate specialization

Original lines **423–611**. Revised local lines **438–662**. Replace this original range with:

~~~latex
\section{Reusing a Global Observer Certificate}\label{sec:reuse}
\subsection{Global baseline certificate}\label{sec:baseline}
This section specializes the general model to $h(x)=Cx$ and a fixed noise set $\mathcal N_0$ contained in the certified global uncertainty envelope. Define the constant injection bound
\[
 b_{\eta,0}:=\max_{\eta\in\mathcal N_0}\norm{LF\eta}_P.
\]
For this specialization write $V_e:=e^\top Pe$. These choices match the saved observer certificate. State-dependent noise and nonlinear outputs are covered by Section~\ref{sec:general} when their corresponding envelope and contraction conditions are available; their extension has not been evaluated in the saved Falcon experiment.
For this realization, write $d=E_0w_x$ with $E_0\in\R^{n\times m}$ and $w_x\in\mathcal W(x,u)$. Assume the local component sets satisfy
\[
\mathcal W(x,u)\subseteq\cW_0,
\qquad \cW_0=\{w\in\R^m:|w_j|\le\bar w_j,\ j=1,\ldots,m\},\quad\bar w_j>0.
\]
The global box is used only to reuse the existing observer certificate. The general mismatch construction in Section~\ref{sec:general} does not require this geometry.
\paragraph{LMIs and error inequality.}
The starting point is the offline robust output-feedback design of Benders et al.~\cite{benders2025}. Let $\epsilon\ge0$ denote the constant estimation-error radius supplied by its global observer certificate, expressed here in the $P$-norm:
\[
\norm{x-\hat x}_P\le\epsilon,
\qquad\text{equivalently}\qquad V_e\le\epsilon^2.
\]
This invariant bound holds provided $V_{e,0}\le\epsilon^2$ and the global baseline satisfies the certificate-validity conditions in Assumption~\ref{ass:domain}.

This subsection recovers the constant radius $\epsilon$ from the global certificate; Section~\ref{sec:local-envelope} then constructs the local process-envelope reduction.
For a vector $d\in\R^n$, introduce the symmetric off-diagonal block
\begin{equation}
\mathcal S(d)=\begin{bmatrix}0&d\\d^\top&0\end{bmatrix}.
\end{equation}
For the linear output, $A_o=A-LC$. The saved construction gives a differential inequality directly for $V_e$:
\begin{equation}\label{eq:pointwise-allowance}
 \dot V_e\le-\lambda V_e+Q_o(x,u),\qquad\lambda>0.
\end{equation}
In the global baseline the additive error bound is constant,
\[
Q_o(x,u)\equiv q_0=\lambda\epsilon^2.
\]
Let $W$ and $H$ be symmetric process and noise envelope matrices, respectively. The following observer-certificate LMIs are taken from the ROHMPC implementation accompanying Benders et al.~\cite{benders2025,rohmpc}, specialized to a constant metric and expressed in the present notation. They are sufficient design conditions for $\dot V_e+\lambda V_e\le q_0$:
\begin{subequations}\label{eq:lmis}
\begin{align}
\mathcal S(E_0w)&\preceq W &&\forall w\in\cW_0,\label{eq:baseline-process}\\
\mathcal S(-LF\eta)&\preceq H &&\forall\eta\in\mathcal N_0,\label{eq:baseline-noise}\\
W+H+\begin{bmatrix}XA_o^\top+A_oX+\lambda X&0\\0&-q_0\end{bmatrix}&\preceq0.
\end{align}
\end{subequations}
The last inequality is a condition on the pointwise observer Jacobian $A_o$ defined in Section~\ref{sec:direct-output}. It must hold along the true-to-estimated state segments of Assumption~\ref{ass:domain}.

To see explicitly how these LMIs imply the error bound, first use the global baseline uncertainty $w_x\in\cW_0$, writing $w=w_x$. Using the segment average~\eqref{eq:observer-segment}, the error dynamics are
\[
\dot e=\bar A_oe+d_e,\qquad d_e:=E_0w-LF\eta.
\]
The affine dynamics LMI remains valid with $A_o$ replaced by $\bar A_o$, by the segment argument in Section~\ref{sec:direct-output}.

Adding the two envelope inequalities and the dynamics LMI cancels the auxiliary matrix terms $W$ and $H$. Evaluating the resulting quadratic form at $[Pe;1]$ gives
\begin{equation}\label{eq:global-dissipation}
\dot V_e\le-\lambda V_e+q_0.
\end{equation}
The expanded calculation and equivalent congruence transformation are given in Appendix~\ref{app:observer-certificate}.

\paragraph{Non-squared radius field from the quadratic certificate.}
For the cross-section~\eqref{eq:tube-cross-section}, select a locally Lipschitz bound
\begin{equation}\label{eq:forcing-supremum}
 q_{\rm tube}(z,v,r,s)\ge
 \sup_{(x,u)\in\mathcal T(z,v,r,s)}Q_o(x,u).
\end{equation}
For $r>0$, define the alternative observer field
\begin{equation}\label{eq:lmi-radius-field}
 F_o^{\rm LMI}(z,v,r,s):=
 \frac{-\lambda r^2+q_{\rm tube}(z,v,r,s)}{2r}.
\end{equation}
At $\norm e_P=r$, differentiating $V_e=\norm e_P^2$ gives $\frac{d}{dt}\norm e_P\le F_o^{\rm LMI}$. Equivalently,
\[
 \frac{d}{dt}(V_e-r^2)\le-\lambda(V_e-r^2)
\]
while the error lies in the represented cross-section. This proves the boundary certificate~\eqref{eq:observer-radius-certificate} without dividing by the actual error norm at $e=0$. The MPC uses~\eqref{eq:tubes} with $F_o=F_o^{\rm LMI}$ and $F_s=-\rho s+\gamma r+b_{\eta,0}$.

This is a separate certificate choice, obtained directly from the LMIs through an exact change of radius coordinate. If $q_{\rm tube}$ is nondecreasing in $s$, the selected observer field has the off-diagonal monotonicity required in Assumption~\ref{ass:radii}. To keep $1/r$ regular and ensure the box boundary conditions, require constants valid over the full selected prediction domain such that
\begin{equation}\label{eq:lmi-radius-box}
\begin{gathered}
 0<q_{\min}\le q_{\rm tube}\le q_{\max},\qquad
 0<r_{\min}\le\sqrt{q_{\min}/\lambda},\\
 r_{\max}\ge\sqrt{q_{\max}/\lambda},\qquad
 s_{\max}\ge(\gamma r_{\max}+b_{\eta,0})/\rho.
\end{gathered}
\end{equation}
The field~\eqref{eq:lmi-radius-field} is locally Lipschitz on a neighborhood of this positive-radius rectangle. These restrictions belong to this certificate choice; the norm field does not require a positive radius floor.

In the global case $q_{\rm tube}=q_0=\lambda\epsilon^2$,
\begin{equation}\label{eq:comparison-global}
 \dot r=\frac{-\lambda r^2+q_0}{2r},\qquad r_0\ge\norm{e_0}_P,
\end{equation}
whose solution is
\begin{equation}\label{eq:global-solution}
 r_t=\sqrt{\epsilon^2+(r_0^2-\epsilon^2)e^{-\lambda t}}.
\end{equation}
At $r_0=\epsilon$ this recovers the constant baseline radius. The coordinate $R:=r^2$ satisfies $\dot R=-\lambda R+q_{\rm tube}$ exactly. Appendix~\ref{app:observer-certificate} derives this equivalence, the solution, and the local-versus-global comparison used in the numerical illustration.

\subsection{Local process-envelope reduction}\label{sec:local-envelope}
The objective is to replace the global observer forcing $q_0$ by a smaller error bound that remains valid for the local process set. Starting from the model $d=E_0w_x$, $w_x\in\mathcal W(x,u)$, we now specialize to a family parameterized by a scalar amplitude:
\begin{equation}\label{eq:scheduled-set}
\mathcal W(x,u)=\mathcal W(x)=D(a(x))\cW_0,
\qquad \beta\le a(x)\le1,\quad 0<\beta<1.
\end{equation}
Thus $w_x=D(a(x))w$ for some $w\in\cW_0$. Choose a fixed subset $\mathcal J\subseteq\{1,\ldots,m\}$ identifying the disturbance components assumed to vary with the operating state; the remaining components retain their global bounds. This is a modeling choice, and selecting all components is permitted. Define
\[
D(a)=\diag(d_1(a),\ldots,d_m(a)),\qquad
 d_j(a)=\begin{cases}a,&j\in\mathcal J,\\1,&j\notin\mathcal J.\end{cases}
\]
This construction is affine in $a$, has $D(1)=I$, and produces nested sets:
\begin{equation}\label{eq:set-nesting}
\beta\le a_1\le a_2\le1
\quad\Longrightarrow\quad
E_0D(a_1)\cW_0\subseteq E_0D(a_2)\cW_0.
\end{equation}
For a locally Lipschitz amplitude $a(x)$, specializing the physical mismatch bound~\eqref{eq:physical-bound} to this disturbance family gives
\[
b(x,u)=\max_{w\in\cW_0}\norm{TE_0D(a(x))w}_2.
\]
It is locally Lipschitz because $D$ is affine and $\cW_0$ is compact. The following matrix construction obtains $Q_o$ directly and does not require evaluation of this norm bound.
The inclusion follows from the centered box bounds $|w_j|\le\bar w_j$: increasing $a$ enlarges the bounds of the selected components while leaving the others fixed. It remains valid after applying $E_0$.

The scalar parameter serves two purposes: affine $D(a)$ makes the vertex quadratics defined before~\eqref{eq:vertex-maximum} convex in $a$, enabling the endpoint chord bound; nested disturbance sets allow an upper bound on $a(x)$ to cover the predicted tube.

A general matrix $D(x)$ can also describe state-dependent uncertainty, but need not have these properties. Its disturbance envelope would require a different bounding argument. Section~\ref{sec:velocity-envelope} specifies the velocity-dependent choice of $a(x)$.

Let $W\in\mathbb S^{n+1}$ satisfy the baseline process-envelope inequality~\eqref{eq:baseline-process}, where $\mathbb S^{n+1}$ denotes the symmetric $(n+1)\times(n+1)$ matrices. Introduce block notation for this envelope matrix:
\begin{equation}
W=\begin{bmatrix}Q&h_w\\h_w^\top&c\end{bmatrix},\qquad Q\succ0.
\end{equation}
Here $Q\in\mathbb S^n$ is the upper-left block, $h_w\in\R^n$ is the off-diagonal block, and $c\in\R$ is the bottom-right entry. These are fixed blocks of the global baseline envelope matrix $W$; the subscript in $h_w$ does not indicate dependence on the disturbance $w$. The following local construction assumes $Q\succ0$, keeps $Q$ and $h_w$ fixed, and reduces the scalar entry $c$ to accommodate smaller disturbance sets.

Taking the Schur complement with respect to $Q\succ0$ gives
\begin{equation}\label{eq:schur}
\mathcal S(E_0D(a)w)\preceq W
\iff (E_0D(a)w-h_w)^\top Q^{-1}(E_0D(a)w-h_w)\le c.
\end{equation}
At $a=1$, the matrix inequality in~\eqref{eq:schur} is the baseline process-envelope inequality~\eqref{eq:baseline-process}.
The matrix $Q^{-1}$ determines the quadratic weighting, $h_w$ its center, and $c$ the admissible level. The box $\cW_0$ has $2^m$ vertices $w^{(i)}$, obtained by choosing each component as $\pm\bar w_j$. Define
\[
\phi(w,a):=(E_0D(a)w-h_w)^\top Q^{-1}(E_0D(a)w-h_w),
\qquad \phi_i(a):=\phi(w^{(i)},a).
\]
Here $\phi_i$ is the expression at the fixed vertex $w^{(i)}$, regarded as a function of the scale $a$. Their pointwise maximum is
\begin{equation}\label{eq:vertex-maximum}
g(a)=\max_{i=1,\ldots,2^m}\phi_i(a)
=\max_{w\in\operatorname{vert}(\cW_0)}\phi(w,a).
\end{equation}
For fixed $a$, $\phi(\cdot,a)$ is convex, so its maximum over the box is attained at a vertex:
$g(a)=\max_{w\in\cW_0}\phi(w,a)$. Affine dependence of $D(a)$ makes each $\phi_i(a)$ convex in $a$; hence their maximum $g$ is convex. Nestedness also gives $g(\beta)\le g(1)$.
A convex function lies below its endpoint chord. Consequently,
\begin{equation}\label{eq:chord}
g(a)\le g(1)-\frac{1-a}{1-\beta}\bigl(g(1)-g(\beta)\bigr).
\end{equation}
The convexity calculations, geometric interpretation, and secant-slope comparison are given in Appendix~\ref{app:vertex-convexity}. The following proposition transfers this reduction to the process-envelope entry $c$ and the observer forcing $q_0$ by reducing both by the same amount.
\begin{proposition}[Local forcing from a fixed certificate]\label{prop:local}
Suppose the baseline certificate~\eqref{eq:lmis} holds exactly, $Q\succ0$, and the local disturbance sets have the structure~\eqref{eq:scheduled-set}. Choose
$0\le\Delta\le g(1)-g(\beta)$ and define
\begin{align}
\theta(a)&=\frac{1-a}{1-\beta},\\
W(a)&=\begin{bmatrix}Q&h_w\\h_w^\top&c-\Delta\theta(a)\end{bmatrix},\\
q(a)&=q_0-\Delta\theta(a).\label{eq:q}
\end{align}
For every $a\in[\beta,1]$, the reduced envelope satisfies $\mathcal S(E_0D(a)w)\preceq W(a)$ for all $w\in\cW_0$. Together with the unchanged noise envelope, this gives the derivative bound
$\dot V_e\le-\lambda V_e+q(a)$.
\end{proposition}
\begin{proof}
\leavevmode\par\smallskip\noindent\textbf{Step 1: Validity of the reduced process envelope.}\par\nobreak\smallskip\noindent
At $a=1$, $D(1)=I$. The process-envelope inequality~\eqref{eq:baseline-process} of the global baseline certificate, together with the Schur-complement equivalence~\eqref{eq:schur} and the vertex-maximum identity~\eqref{eq:vertex-maximum}, implies
\[
c\ge\max_{w\in\cW_0}\phi(w,1)=\max_i\phi_i(1)=g(1).
\]
Equation~\eqref{eq:chord} and the choice of $\Delta$ give $g(a)\le c-\Delta\theta(a)$. Applying the Schur-complement equivalence~\eqref{eq:schur} with $c$ replaced by $c-\Delta\theta(a)$ proves the reduced process-envelope inequality. \par\medskip\noindent\textbf{Step 2: Preservation of the observer certificate.}\par\nobreak\smallskip\noindent
To retain the dynamics certificate, reduce $q_0$ by the same amount as the bottom-right entry of $W$. Indeed, writing $B_o=XA_o^\top+A_oX+\lambda X$ gives
\[
W(a)+H+\diag(B_o,-q(a))
=W+H+\diag(B_o,-q_0)\preceq0.
\]
Thus the disturbance envelope can shrink while the dynamics LMI remains identical. Adding the reduced process-envelope inequality and the unchanged noise-envelope inequality~\eqref{eq:baseline-noise}, together with this dynamics inequality, yields $\dot V_e\le-\lambda V_e+q(a)$ by the quadratic-form calculation in Appendix~\ref{app:observer-certificate}.
\end{proof}
This gives the quadratic error bound~\eqref{eq:pointwise-allowance} with $Q_o(x,u)=q(a(x))$. The proof is uniform for every $a\in[\beta,1]$ and every $w\in\cW_0$; it does not freeze $a(x)$ along a trajectory. Here $w$ is the baseline disturbance variable, whereas $w_x=D(a(x))w$ belongs to the local set. At $a=1$, $W(a)=W$ and $q(a)=q_0$. For smaller $a$, the chord bound gives a guaranteed process-envelope reduction, which is transferred to the observer forcing without changing the metric or gains. The construction therefore follows the sequence
\[
\mathcal W(x)=D(a(x))\cW_0
\ \longrightarrow\ g(a)\ \longrightarrow\ W(a)\ \longrightarrow\ q(a).
\]
Here $\mathcal W(x)$ is a set of admissible disturbance components, $E_0w_x$ is the physical disturbance, $W(a)$ is its auxiliary matrix envelope, and $q(a)$ is the scalar forcing error bound in the estimation-error inequality. For use in MPC, $x$ is unknown. We must next bound $a(x)$ over the predicted error tube so that the same local forcing is valid for every true state represented by that tube. For the positive-radius conditions~\eqref{eq:lmi-radius-box}, choose $\Delta$ such that $q_0-\Delta>0$.
\subsection{Velocity-Dependent Disturbance Bound over the Predicted Tube}\label{sec:velocity-envelope}

Use the velocity selector $S_v$ and conversion factor $c_v$ defined in Section~\ref{sec:velocity-tube}.
Consider the velocity-dependent amplitude law
\begin{equation}\label{eq:velocity-amplitude}
a(x)=\beta+(1-\beta)\frac{\norm{S_vx}_2^2}{v_{\max}^2},\qquad
\norm{S_vx}_2\le v_{\max}.
\end{equation}
The amplitude enters the physical process disturbance through
\[
d(x,w)=E_0D(a(x))w,\qquad w\in\cW_0.
\]
The matrix $D(a)$ is the component scaling defined in Section~\ref{sec:local-envelope}. Thus a bound on true speed determines an enclosing local process-disturbance set.

Combining the tube bound in Section~\ref{sec:velocity-tube} with the certified domain bound $\norm{S_vx}_2\le v_{\max}$ defines
\begin{equation}\label{eq:local-speed-bound}
v_{\rm up}:=\min\{v_{\max},\norm{S_vz}_2+c_v(r+s)\}.
\end{equation}
Thus $v_{\rm up}$ bounds true speed for every state in the predicted error tube that lies in the certified domain. The cap $v_{\max}$ requires domain containment of the true-state tube; a bound on the nominal speed alone does not establish it.

Since the amplitude law~\eqref{eq:velocity-amplitude} is nondecreasing in speed,
\begin{equation}\label{eq:local-amplitude-bound}
a(x)\le a_{\rm up}:=\beta+(1-\beta)(v_{\rm up}/v_{\max})^2.
\end{equation}
The set inclusion~\eqref{eq:set-nesting} then gives
\[
E_0D(a(x))\cW_0\subseteq E_0D(a_{\rm up})\cW_0.
\]
Since $\Delta\ge0$, the error bound $q(a)$ is nondecreasing in $a$. For every state in the predicted tube,
\[
Q_o(x,u)=q(a(x))\le q(a_{\rm up}(z,r,s)).
\]
Thus an implementable choice in~\eqref{eq:forcing-supremum} is $q_{\rm tube}(z,v,r,s):=q(a_{\rm up}(z,r,s))$. It bounds the whole cross-section without an additional Lipschitz correction. Proposition~\ref{prop:local} then gives
\begin{equation}\label{eq:local-observer-bound}
\dot V_e\le-\lambda V_e+q(a_{\rm up}),\qquad
q_{\rm tube}(z,v,r,s):=q(a_{\rm up}).
\end{equation}
More explicitly, the scalar used in the estimation-radius dynamics is
\[
q_{\rm tube}(z,v,r,s)=q_0-\Delta\frac{1-a_{\rm up}(z,r,s)}{1-\beta}.
\]
The local uncertainty model specifies $a(x)$, while the predicted state and radii determine its enclosing value $a_{\rm up}$. Since $q(a_{\rm up})\le q_0$, the local field~\eqref{eq:lmi-radius-field} is bounded above by the global field~\eqref{eq:comparison-global} at every common radius pair. The comparison in Appendix~\ref{app:observer-certificate} therefore gives no larger $r$ or $s$ for the same nominal signals, initial radii, and constant noise bound.
A separate-norm construction can be more conservative because it sums individually maximized contributions and need not recover the original SDP radius at $a=1$. Appendix~\ref{app:separate-norm} gives this comparison using the same model, metric, and gains.
~~~

### Replacement 8 [C013; numerical values unchanged]: Update Section VI: retain and correctly identify the saved experiment

Original lines **612–683**. Revised local lines **663–734**. Replace this original range with:

~~~latex
\section{Numerical Illustration: Falcon Model}
\subsection{Model and reproduced offline design}
The example uses the repository \cite{rohmpc} and the saved Falcon design from 10 September 2026. The 12-state model consists of position, attitude, translational velocity, and body angular velocity, with four rotor inputs. The nominal translational drag matrix is zero in this instance. Its Jacobians are therefore independent of translational velocity; this does not restrict the controller to hovering. The velocity domain is $[-2,2]^3$ m/s, giving $v_{\max}=\sqrt{12}$ m/s.

The original 1024-point Jacobian grid varies four rotor inputs, three angles, and three body rates at two endpoints each. Positions and translational velocities are zero at these points. This grid alone does not certify the continuous domain of the remaining nonlinear coordinates.

The reproduced robust-design and terminal-cost SDPs returned \texttt{OPTIMAL}, with objectives 1494.858118 and 38.564610, respectively. The first is a weighted combination of normalized squared tightening coefficients and squared estimation radius, not an optimized contraction rate. The second minimizes the trace of the terminal-cost matrix. Solver success does not ensure useful tightened constraints: the reproduced motor-input half-width was approximately 0.1200, whereas the associated global margin was 0.4619, leaving negative available width. Consequently, this design has not supplied the nonempty terminal set required by Theorem~\ref{thm:mpc}.

\subsection{Prescribed local uncertainty and parameters}\label{sec:falcon-uncertainty}
For the Falcon state ordering (position, attitude, translational velocity, body angular velocity), the velocity selector and disturbance scaling matrix are
\[
\begin{aligned}
S_v&=\begin{bmatrix}0_{3\times6}&I_3&0_{3\times3}\end{bmatrix},\\
D(a)&=\diag(I_6,aI_3,I_3).
\end{aligned}
\]
The scaled disturbance components enter the translational acceleration equations.
Only the centered acceleration disturbance components 7--9 are scaled. The remaining process components, measurement noise, and nominal bias retain their baseline values. We use $\beta=0.25$ and the velocity law in Section~\ref{sec:velocity-envelope}. This is a synthetic uncertainty model, not a new identification or UQ result. The experiment reuses the saved $X,P,L,K,W,H,\lambda$ and solves no new SDP. It evaluates the nested-envelope quadratic certificate using $F_o^{\rm LMI}$ from~\eqref{eq:lmi-radius-field}, with constant noise $b_{\eta,0}$. The norm-sum field $F_o^{\rm norm}$, state-dependent noise extension, and alternative $(r,\ell)$ propagation have not been evaluated numerically here.
\begin{table}[htbp]\centering
\caption{Saved certificate and local-envelope parameters (rounded).}
\setlength{\tabcolsep}{4pt}
\begin{tabular}{lr}\toprule
Quantity & Value\\\midrule
Observer decay coefficient $\lambda$ & 0.497029\\
Original radius $\epsilon$ & 0.07442638619\\
Global forcing $q_0$ & 0.002753187883\\
$g(1)$ & 0.00148773\\
$g(\beta)$ & 0.00104178\\
$\Delta=0.99[g(1)-g(\beta)]$ & 0.000441487\\
$q(\beta)$ & 0.0023117\\
Tracking contraction rate $\rho$ & 1.3\\
Observer coupling factor $\gamma$ & 6.5\\
Noise bound $b_{\eta,0}$ & 0.0263274351963\\
Velocity conversion factor $c_v$ & 3.49394763679\\
Condition number of $Q$ & 3474.67\\\bottomrule
\end{tabular}\label{tab:parameters}
\end{table}
The factor 0.99 retains a numerical cushion but does not repair an infeasible baseline certificate or provide a rigorous floating-point error bound.

\subsection{Radius propagation experiment}
A prescribed nominal speed is 0 m/s on $[0,8)$ s, 2.5 m/s on $[8,16)$ s, and 0 m/s on $[16,32]$ s. Initialize $r_0=\epsilon$, $s_0=0$. The saved run propagated the equivalent coordinate $R=r^2$ with $R_0=\epsilon^2$; its plotted radius is $r=\sqrt R$. Both cases use identical metrics, gains, initial bounds, tracking dynamics, and noise; only the local forcing versus $q_0$ changes. The global estimation radius equals $\epsilon$ by \eqref{eq:global-solution}.
\begin{table}[htbp]\centering
\caption{Final-time comparison at 32 s; these are bounds, not measured errors.}
\begin{tabular}{lrr}\toprule
Quantity & Global & State-dependent\\\midrule
Estimation radius $r$ & 0.07442638619 & 0.06945456129\\
Tracking radius $s$ & 0.392384 & 0.367532\\\bottomrule
\end{tabular}\label{tab:results}
\end{table}
The final estimation-radius reduction is $100(1-r_{\rm local}/\epsilon)=6.68019\%$. This is neither a time-average improvement nor a universal performance guarantee. The speed schedule is not a dynamically feasible quadrotor trajectory, and no MPC optimization or closed-loop plant simulation is performed.
\begin{figure}[htbp]\centering
\includegraphics[width=0.96\linewidth]{falcon_tube_comparison.pdf}
\caption{Tube-ODE propagation experiment with a prescribed low/high/low nominal-speed profile. The curves are replotted from the saved trajectory data; no closed-loop simulator is used.}\label{fig:tubes}
\end{figure}
The earlier separate-norm prototype produced a global equilibrium radius of approximately 0.105718 and a final local radius of 0.0979251, both above the original 0.0744264. These values belong to a different bound construction and do not indicate empirical calibration of the original $\epsilon$. The quadratic-envelope approach restores a baseline-equivalent comparison.

\subsection{Numerical checks and limitations}
The current experiment checks all 4096 original process vertices, all noise vertices, the 1024 original dynamics points, and all process vertices at 31 scale values. It additionally evaluates 1968 admissible random nonlinear error configurations. Table~\ref{tab:residuals} reports the saved residuals.
\begin{table}[htbp]\centering
\caption{Numerical audit; positive matrix residuals are tolerated numerically, not exact certificates.}
\begin{tabular}{lr}\toprule
Check & Maximum residual\\\midrule
Original process-envelope LMI & $+5.50832\,10^{-8}$\\
Original noise-envelope LMI & $+5.57035\,10^{-8}$\\
Observer dynamics LMI & $+5.45468\,10^{-8}$\\
Tracking LMI & $-0.0030671$\\
Local Schur envelope & $+5.63813\,10^{-8}$\\
Sampled nonlinear derivative excess & $-0.00229595$\\\bottomrule
\end{tabular}\label{tab:residuals}
\end{table}
The saved feasibility tolerance is $10^{-6}$. Small positive residuals mean feasibility within that numerical tolerance, not exact semidefinite feasibility. The convex-chord argument covers intermediate scales analytically only conditional on exact baseline inequalities. Finite Jacobian and nonlinear samples do not prove the domain-wide inequalities required in Assumption~\ref{ass:domain}. No closed-loop feasibility, safety, or stability claim for Falcon follows from these tests.
~~~

### Replacement 9 [C005, C013, C020]: Update the conclusion

Original lines **684–688**. Revised local lines **735–739**. Replace this original range with:

~~~latex
\section{Conclusion}
State-dependent process and measurement-noise envelopes give coupled non-squared estimation and observer-to-nominal tracking radii. The prediction uses computable upper bounds on the worst-case uncertainty over each cross-section. With exact state measurements, removing the observer yields the contraction-based state-feedback propagation. The output-feedback MPC uses a carried estimation prior, an optimized nominal center, and an augmented terminal invariant set to establish recursive feasibility and robust constraint satisfaction under the stated assumptions.

A separate direct LMI construction reuses the existing quadratic observer certificate. Its non-squared radius field is exactly equivalent to the saved squared-coordinate propagation on a positive-radius domain. The nested-box reduction and velocity enclosure recover the global baseline and reduce its local forcing. The recorded Falcon experiment illustrates this certificate choice, not the new norm-sum or state-dependent-noise construction. Continuous-domain and numerical certificate verification, validation of local uncertainty envelopes, compatible terminal ingredients, and closed-loop evaluation remain outstanding.
~~~

### Replacement 10 [C004, C005, C013, C020, C030, C033, C039, C040]: Replace the visible appendices in citation order

Original lines **708–1062**. Revised local lines **759–1024**. Replace this original range with:

~~~latex
\clearpage
\appendix
\section*{APPENDIX}

\section{State-Feedback Derivative and Comparison}\label{app:general-output}
With $e_{\mathrm{tot}}=x-z$ and $u=v+K e_{\mathrm{tot}}$, subtraction gives
\[
 \dot e_{\mathrm{tot}}=\bar A_K e_{\mathrm{tot}}+d,
\]
where
\[
 \bar A_K=\int_0^1[A(z+\theta e_{\mathrm{tot}},v+\theta K e_{\mathrm{tot}})
 +B(z+\theta e_{\mathrm{tot}},v+\theta K e_{\mathrm{tot}})K]\,d\theta.
\]
Integrating~\eqref{eq:tracking-contraction} gives $\bar A_K^\top P+P\bar A_K\preceq-2\rho P$. For $a:=\norm{e_{\mathrm{tot}}}_P>0$, Cauchy--Schwarz yields
\[
 \dot a=\frac{e_{\mathrm{tot}}^\top P\bar A_K e_{\mathrm{tot}}+e_{\mathrm{tot}}^\top Pd}{a}
 \le-\rho a+\norm d_P\le-\rho a+b(x,u).
\]
The zero-norm interpretation follows the argument in Appendix~\ref{app:tracking-bound}.

Let $f_\ell(t,a):=-\rho a+\bar b_{\rm sf}(z_t,v_t,a)$. The majorant condition~\eqref{eq:b-sf}, applied at the actual error norm, gives $\dot a\le f_\ell(t,a)$ on the certificate neighborhood. The predicted radius satisfies $\dot\ell=f_\ell(t,\ell)$. Local Lipschitz continuity and scalar comparison imply $a_t\le\ell_t$ from $a_0\le\ell_0$. For the explicit choice~\eqref{eq:b-sf-lip}, the substitution is
\begin{align*}
 \frac{d}{dt}(a-\ell)
 &\le-\rho a+b(x,u)+(\rho-L_{b,K})\ell-b(z,v)\\
 &\le-\rho a+b(z,v)+L_{b,K}a+(\rho-L_{b,K})\ell-b(z,v)\\
 &=-(\rho-L_{b,K})(a-\ell),
\end{align*}
where the second inequality uses~\eqref{eq:b-feedback-lipschitz}. Therefore
\[
 a_t-\ell_t\le e^{-(\rho-L_{b,K})t}(a_0-\ell_0)\le0.
\]
This proves containment for the selected computable bound; no optimization of the exact supremum is required.

\section{Non-Squared Output-Feedback Bounds and Containment}\label{app:tracking-bound}
\paragraph{Estimation error.}
Integrating $A_o=A-LC_h$ on the observer segment gives~\eqref{eq:observer-segment}. Constant $P$ and~\eqref{eq:observer-contraction-general} imply, for $a=\norm e_P>0$,
\begin{align*}
 \dot a&=\frac{e^\top P\bar A_oe+e^\top P(d-LF\eta)}{a}\\
 &\le-\rho_o a+\norm d_P+\norm{LF\eta}_P
 \le-\rho_o a+b(x,u)+b_\eta(x,u).
\end{align*}
This is~\eqref{eq:observer-norm-bound}, derived directly for the norm.

\paragraph{Observer-to-nominal error.}
Parameterize the feedback segment by $x_\theta=z+\theta\delta$, $u_\theta=v+\theta K\delta$. The dynamics difference is
\begin{equation}\label{eq:appendix-delta}
 \dot\delta=\bar A_K\delta+L\chi+LF\eta,\qquad
 \bar A_K=\int_0^1[A(x_\theta,u_\theta)+B(x_\theta,u_\theta)K]\,d\theta.
\end{equation}
The same integration of~\eqref{eq:tracking-contraction} bounds the contraction contribution by $-\rho\norm\delta_P$. Independently,
\[
 \chi=\int_0^1 C_h(\hat x+\theta_o e)e\,d\theta_o,
 \qquad \norm{L\chi}_P\le\gamma\norm e_P
\]
by~\eqref{eq:output-coupling}. For $c=\norm\delta_P>0$,
\begin{align*}
 \dot c&=\frac{\delta^\top P\bar A_K\delta}{c}
 +\frac{(T\delta)^\top T(L\chi+LF\eta)}{\norm{T\delta}_2}\\
 &\le-\rho c+\norm{L\chi+LF\eta}_P
 \le-\rho c+\gamma a+b_\eta(x,u).
\end{align*}
This proves~\eqref{eq:tracking-bound}.

\paragraph{Zero errors.}
An absolutely continuous vector has an absolutely continuous norm, whose derivative is zero almost everywhere on its zero set. Thus the norm inequalities above hold almost everywhere there as well. The zero-radius boundary condition also controls initial departure: at $e=0$, its instantaneous velocity is $d-LF\eta$, so its norm is bounded by $b+b_\eta$. At $\delta=0$, the observer-to-nominal velocity is $L\chi+LF\eta$, bounded by $\gamma a+b_\eta$. Consequently the selected norm fields bound outward motion even when a radius starts at zero. A squared-error tangency test alone would give no such bound at zero.

\paragraph{Coupled comparison.}
Set $a=\norm e_P$, $c=\norm\delta_P$, and
\[
 w_1=(a-r)_+,\qquad w_2=(c-s)_+,\qquad(q)_+:=\max\{q,0\}.
\]
Use the enlarged comparison pair $\widehat r=\max\{a,r\}=r+w_1$, $\widehat s=\max\{c,s\}=s+w_2$. If $w_1>0$, then $a=\widehat r$ and $c\le\widehat s$, so the boundary certificate evaluated at $(\widehat r,\widehat s)$ gives $\dot a\le F_o(z,v,\widehat r,\widehat s)$. If $w_2>0$, then $c=\widehat s$, $a\le\widehat r$, and~\eqref{eq:tracking-bound} with the noise envelope on this enlarged section gives $\dot c\le F_s(z,v,\widehat r,\widehat s)$. Thus certificates are evaluated only at the predicted pair or slightly enlarged pairs, never at a radius below a positive floor.

For a uniform local Lipschitz constant $M$, subtraction of the prediction equations yields $\dot w_i\le M(w_1+w_2)$ almost everywhere on $w_i>0$. On the zero set of $w_i$, its derivative is zero almost everywhere. Consequently
\[
 \frac{d}{dt}(w_1+w_2)\le2M(w_1+w_2).
\]
Since $w_1(0)=w_2(0)=0$, Gronwall's inequality gives $w_1=w_2=0$. The enlarged-section validity in Assumption~\ref{ass:domain} justifies the inequalities before containment is known. Continuation extends the local comparison across each admissible prediction interval. This establishes Lemma~\ref{lem:tube}, including zero radii for the norm choice. The off-diagonal monotonicity in Assumption~\ref{ass:radii} also supports comparisons between two different predicted radius trajectories, as used in Appendix~\ref{app:radius-comparison}.

\section{Domain Containment and Radius-Box Invariance}\label{app:domain-box}\label{app:radius-box}
\paragraph{A sufficient domain condition from tightening.}
Suppose $\cD$ is convex and $\mathcal Z\subseteq\cD$. If~\eqref{eq:tightening} holds for all constraint indices, then for every represented $(e,\delta)$ the true pair $(z+\delta+e,v+K\delta)$ lies in $\mathcal Z$. Taking $e=0$ shows that $(z+\delta,v+K\delta)$ also lies in $\mathcal Z$, and taking $e=\delta=0$ gives $(z,v)\in\mathcal Z$. Therefore both segments in~\eqref{eq:domain-segments} have endpoints in $\cD$. Convexity implies
\[
\begin{aligned}
 (z+\theta_c\delta,v+\theta_c K\delta)
 &=(1-\theta_c)(z,v)+\theta_c(z+\delta,v+K\delta)\in\cD,\\
 (z+\delta+\theta_o e,v+K\delta)
 &=(1-\theta_o)(z+\delta,v+K\delta)
   +\theta_o(z+\delta+e,v+K\delta)\in\cD.
\end{aligned}
\]
The two parameters are independent and the argument holds for every error pair. A positive domain margin for these sections is sufficient to retain the inclusions after slight radius enlargement, as required for comparison. If convexity, containment of $\mathcal Z$, or the required margin is unavailable, the corresponding segment constraints must instead be enforced explicitly. This is a sufficient straight-segment version of the domain-containment argument used in~\cite{sasfi2023}; it is not an assertion that arbitrary nonlinear constraint sets are convex.

\paragraph{Radius-box invariance.}
The four inequalities~\eqref{eq:box-boundaries} state that the locally Lipschitz radius vector field points inward or tangent on each face of $\mathcal B$. They imply forward invariance along admissible nominal signals. For the norm field, one sufficient self-consistent choice uses uniform bounds $\bar b_d\le B_d$, $\bar b_\eta\le B_\eta$ on the whole selected augmented domain and
\[
 r_{\min}=0,\qquad r_{\max}\ge(B_d+B_\eta)/\rho_o,\qquad
 s_{\max}\ge(\gamma r_{\max}+B_\eta)/\rho.
\]
Because the envelope bounds depend on the chosen radius domain, existence of a rectangle satisfying these inequalities must be checked; it does not follow from finiteness at a nominal point. For the LMI choice,~\eqref{eq:lmi-radius-box} gives
\[
 F_o^{\rm LMI}(r_{\min},s)\ge\frac{-\lambda r_{\min}^2+q_{\min}}{2r_{\min}}\ge0,
 \qquad F_o^{\rm LMI}(r_{\max},s)\le\frac{-\lambda r_{\max}^2+q_{\max}}{2r_{\max}}\le0.
\]
Its constant-noise tracking field satisfies the other two face conditions directly.

\section{Comparison under Ordered Radius Fields}\label{app:radius-comparison}
Fix the nominal signals and let $\xi_i=(r_i,s_i)$ solve $\dot\xi_i=\mathcal F_i(z,v,\xi_i)$ for $i=1,2$. Suppose $\xi_1(0)\le\xi_2(0)$ componentwise and
\begin{equation}\label{eq:radius-ordering}
 \mathcal F_1(z,v,\xi)\le\mathcal F_2(z,v,\xi)
\end{equation}
at every common radius pair in their comparison domain. Assume the upper field is locally Lipschitz and quasimonotone. For $W=\sum_{j=1}^2(\xi_{1,j}-\xi_{2,j})_+$, these properties yield $\dot W\le2M W$ on any compact interval, by the same positive-part calculation as in Appendix~\ref{app:tracking-bound}. Hence $W(0)=0$ gives $\xi_1(t)\le\xi_2(t)$.

For the direct norm fields with common $\rho_o,\rho,\gamma$, pointwise ordering of both selected process and noise envelopes is sufficient for~\eqref{eq:radius-ordering}. Ordering one envelope while changing the metric, gains, other envelope, or initialization is not this comparison. The special LMI local-versus-global comparison is derived separately in Appendix~\ref{app:observer-certificate}.

\section{Alternative Total-Tracking-Error Radius}\label{app:direct-total}
This optional construction propagates $\ell\ge\norm{e_{\mathrm{tot}}}_P$ rather than $s\ge\norm\delta_P$. It is not the initialization used in the MPC theorem. Write $u_{\rm sf}=v+K e_{\mathrm{tot}}$; the implemented input differs by $u-u_{\rm sf}=-Ke$. Define the finite input-sensitivity constant
\begin{equation}\label{eq:input-estimation-factor}
 \sigma_K:=\sup_{(x,u)\in\cD}\norm{TB(x,u)KT^{-1}}_2<\infty.
\end{equation}
Here $B=\partial f_0/\partial u$ as defined in Section~\ref{sec:state-feedback}; continuity on a compact $\cD$ is a sufficient finiteness condition. The relevant paths are the nominal-to-true feedback segment, the input segment $(x,u_{\rm sf}-\theta_u Ke)$, and the observer segment $(\hat x+\theta_o e,u)$, with independent segment parameters and domain validity for every represented error pair.

Integration along the input segment gives
\[
 \norm{f_0(x,u)-f_0(x,u_{\rm sf})}_P\le\sigma_K\norm e_P.
\]
The true-to-nominal error therefore satisfies
\[
 \frac{d}{dt}\norm{e_{\mathrm{tot}}}_P\le-\rho\norm{e_{\mathrm{tot}}}_P+b(x,u)+\sigma_K\norm e_P.
\]
The measurement-noise terms cancel in the true-to-nominal error dynamics; they still affect this error through the estimation error and implemented input. For $\norm e_P\le r$, $\norm{e_{\mathrm{tot}}}_P\le\ell$, the feedback and input Lipschitz conditions yield
\begin{equation}\label{eq:b-direct}
 B_{\rm dir}(z,v,r,\ell):=b(z,v)+L_{b,K}\ell+L_u\kappa_Pr,
\end{equation}
and the analogous noise bound is $N_{\rm dir}:=b_\eta(z,v)+L_{\eta,K}\ell+L_{\eta,u}\kappa_Pr$. Thus one non-squared propagation is
\begin{equation}\label{eq:direct-radii}
\begin{aligned}
 \dot r&=-\rho_or+B_{\rm dir}+N_{\rm dir},\\
 \dot\ell&=-\rho\ell+B_{\rm dir}+\sigma_Kr.
\end{aligned}
\end{equation}
Initialize $r_0\ge\norm{x_0-\hat x_0}_P$ and $\ell_0\ge\norm{\hat x_0-z_0}_P+r_0$. Comparison establishes containment while these domain conditions hold. Denote the constant coefficient matrix of these radius equations by $M$. Its off-diagonal entries are nonnegative, so it is a Metzler matrix. Choosing $\mu$ large enough that $M+\mu I\ge0$ entrywise shows $e^{Mt}=e^{-\mu t}e^{(M+\mu I)t}\ge0$, which justifies the componentwise comparison. A tighter supremum over the two error balls can replace~\eqref{eq:b-direct} if a regular upper bound is available. With exact state measurement the observer propagation is removed and this reduces to the state-feedback radius law. The initialization involving $\ell_0$ is an additional requirement; containment alone does not supply the shifted initialization used in Theorem~\ref{thm:mpc}.

\section{Velocity Bound over the Error Tube}\label{app:velocity-bound}
Recall $c_v=\norm{S_vT^{-1}}_2$ and $T^\top T=P$. Cauchy--Schwarz and the induced norm bound give
\[
 \norm{S_ve}_2=\norm{S_vT^{-1}(Te)}_2
 \le c_v\norm e_P\le c_v r.
\]
Similarly, $\norm{S_v\delta}_2\le c_vs$. Substitution into the triangle inequality
\[
 \norm{S_vx}_2\le\norm{S_vz}_2+\norm{S_v\delta}_2+\norm{S_ve}_2
\]
gives~\eqref{eq:velocity-bound-general}.

\section{From Observer LMIs to the Error Inequality}\label{app:observer-certificate}
In the linear-output, fixed-noise specialization of Section~\ref{sec:reuse}, use the error dynamics $\dot e=\bar A_oe+d_e$, with $d_e=E_0w-LF\eta$ and $\bar A_o$ defined in~\eqref{eq:observer-segment}. The dynamics LMI is first integrated along that segment, so its pointwise $A_o$ is replaced by $\bar A_o$. The following calculation expands the implication from~\eqref{eq:lmis} to~\eqref{eq:global-dissipation}.
Rewrite the first two inequalities in \eqref{eq:lmis} as $\mathcal S(E_0w)-W\preceq0$ and $\mathcal S(-LF\eta)-H\preceq0$, and add the third. The auxiliary matrix terms $W$ and $H$ cancel:
\[
\underbrace{\mathcal S(E_0w)-W}_{\preceq0}
+\underbrace{\mathcal S(-LF\eta)-H}_{\preceq0}
+\underbrace{W+H+\diag(X\bar A_o^\top+\bar A_oX+\lambda X,-q_0)}_{\preceq0}
\preceq0.
\]
Since $\mathcal S$ is linear,
\[
\mathcal S(E_0w)+\mathcal S(-LF\eta)=\mathcal S(d_e),
\]
so the resulting matrix inequality is
\[
M:=\begin{bmatrix}
X\bar A_o^\top+\bar A_oX+\lambda X&d_e\\
d_e^\top&-q_0
\end{bmatrix}\preceq0.
\]
Negative semidefiniteness means $\xi^\top M\xi\le0$ for every vector $\xi$. Choosing $\xi=[Pe;1]$ and using $PX=XP=I$ and constant $P$ gives
\begin{align*}
\begin{bmatrix}Pe\\1\end{bmatrix}^{\!\top}M\begin{bmatrix}Pe\\1\end{bmatrix}
&=e^\top P(X\bar A_o^\top+\bar A_oX+\lambda X)Pe+2e^\top Pd_e-q_0\\
&=e^\top(\bar A_o^\top P+P\bar A_o)e+2e^\top Pd_e+\lambda e^\top Pe-q_0\\
&=\dot V_e+\lambda V_e-q_0\le0.
\end{align*}
This establishes the error inequality~\eqref{eq:global-dissipation}.
Equivalently, define the invertible matrix $G=\diag(P,1)$. The congruence transformation of $M$ by $G$ is
\begin{equation}\label{eq:observer-congruence}
G^\top MG=
\begin{bmatrix}\bar A_o^\top P+P\bar A_o+\lambda P&Pd_e\\d_e^\top P&-q_0\end{bmatrix}\preceq0.
\end{equation}
Indeed, $v^\top G^\top MGv=(Gv)^\top M(Gv)\le0$ for every $v$; invertibility makes the two matrix inequalities equivalent. Evaluating the transformed matrix at $[e;1]$ is identical to evaluating $M$ at $[Pe;1]$, because $G[e;1]=[Pe;1]$. These inequalities hold for every admissible $w,\eta$.


\paragraph{Radius coordinate and baseline solution.}
For $r\ge r_{\min}>0$,~\eqref{eq:lmi-radius-field} gives the identity
\[
 \frac{d}{dt}r^2=2rF_o^{\rm LMI}=-\lambda r^2+q_{\rm tube}(z,v,r,s).
\]
Thus $R:=r^2$ obeys exactly the saved squared-coordinate ODE. Conversely, a positive solution $R$ gives $r=\sqrt R$ satisfying the non-squared field. Multiplication of $\dot R+\lambda R=q_{\rm tube}$ by $e^{\lambda t}$ and integration gives
\begin{equation}\label{eq:general-radius-solution}
 R_t=e^{-\lambda t}r_0^2+
 \int_0^t e^{-\lambda(t-\tau)}q_{\rm tube}(z_\tau,v_\tau,r_\tau,s_\tau)\,d\tau.
\end{equation}
When $q_{\rm tube}=q_0=\lambda\epsilon^2$, the integral is $\epsilon^2(1-e^{-\lambda t})$. Taking the positive square root yields~\eqref{eq:global-solution}. Moreover, $V_{e,0}\le r_0^2$ and the observer inequality imply $V_e\le r^2$ by scalar comparison on admissible cross-sections, consistently with Lemma~\ref{lem:tube}.

\paragraph{Local versus global propagation.}
Let $R_{\rm loc}=r_{\rm loc}^2$ and $R_{\rm glob}=r_{\rm glob}^2$ have the same initial value. For the local choice in Section~\ref{sec:velocity-envelope}, write $q_{\rm loc,t}=q(a_{\rm up}(z_t,r_{\rm loc,t},s_{\rm loc,t}))\le q_0$. Subtracting the two squared-coordinate equations and using an integrating factor gives
\begin{equation}\label{eq:lmi-radius-ordering}
 R_{\rm loc,t}-R_{\rm glob,t}
 =\int_0^t e^{-\lambda(t-\tau)}(q_{\rm loc,\tau}-q_0)\,d\tau\le0.
\end{equation}
Hence $r_{\rm loc}\le r_{\rm glob}$. With the same initial tracking radius and constant noise $b_{\eta,0}$,
\begin{equation}\label{eq:lmi-tracking-ordering}
 s_{\rm loc,t}-s_{\rm glob,t}
 =\gamma\int_0^t e^{-\rho(t-\tau)}(r_{\rm loc,\tau}-r_{\rm glob,\tau})\,d\tau\le0.
\end{equation}
These comparisons concern two propagations of this same LMI certificate and require their domain and regularity conditions. They do not compare the LMI radius with the norm-sum construction.

\section{Vertex Maximum, Convexity, and Chord Bound}\label{app:vertex-convexity}
Recall $\phi(w,a)$, its vertex values $\phi_i(a)$, and $g(a)$ from Section~\ref{sec:local-envelope}.
\paragraph{Maximum over the disturbance box.}
For fixed $a$, the Hessian with respect to $w$ is
\[
\nabla_w^2\phi(w,a)=2D(a)^\top E_0^\top Q^{-1}E_0D(a)\succeq0,
\]
so $\phi(\cdot,a)$ is convex. Any $w\in\cW_0$ can be written as $w=\sum_i\theta_iw^{(i)}$ with $\theta_i\ge0$ and $\sum_i\theta_i=1$. Therefore,
\[
\phi(w,a)\le\sum_i\theta_i\phi(w^{(i)},a)\le\max_i\phi_i(a)=g(a).
\]
Since every box point is a convex combination of its vertices and the vertices belong to the box, $g(a)=\max_{w\in\cW_0}\phi(w,a)$. Thus the vertex maximum bounds the entire disturbance box, including its interior.

\paragraph{Convexity in the scheduling amplitude.}
For a fixed vertex, the affine dependence of $D(a)$ permits the representation
\[
E_0D(a)w^{(i)}-h_w=a p_i+r_i,
\qquad
\phi_i''(a)=2p_i^\top Q^{-1}p_i\ge0,
\]
where $p_i,r_i$ are fixed vectors. Each vertex function is consequently convex in $a$, and their pointwise maximum $g$ is convex as well, although it need not be differentiable where the maximizing vertex changes. Nestedness of $E_0D(a)\cW_0$ also gives $g(\beta)\le g(1)$.


\paragraph{Endpoint chord and secant slopes.}
A convex function lies below the chord joining its endpoint values. Writing
$a=\frac{1-a}{1-\beta}\beta+\frac{a-\beta}{1-\beta}\,1$ for $a\in[\beta,1]$ yields
\[
g(a)\le\frac{1-a}{1-\beta}g(\beta)+\frac{a-\beta}{1-\beta}g(1).
\]
This is the chord bound~\eqref{eq:chord}. For $\beta<a<1$, the same inequality can be expressed as a comparison of secant slopes:
\[
\frac{g(1)-g(a)}{1-a}\ge\frac{g(1)-g(\beta)}{1-\beta}.
\]
The secant ending at $1$ and starting at $a$ has slope at least as large as the secant from $\beta$ to $1$. Hence the chord provides a guaranteed reduction from the global value $g(1)$, without requiring derivatives of $g$.

\section{Comparison with Separate-Norm Disturbance Bounds}\label{app:separate-norm}
Retaining the model, metric, and gains from Section II and the uncertainty sets from Section~\ref{sec:local-envelope}, consider an alternative estimation-error bound obtained by bounding the process-disturbance and measurement-noise contributions separately. Derivative inequalities for error norms are understood to hold almost everywhere in time. If the disturbance-free observer error satisfies $\frac{d}{dt}\norm e_P\le-\rho_o\norm e_P$ for a contraction rate $\rho_o>0$, a radius bound can be propagated as
\begin{equation}
\dot r=-\rho_o r+b_{\rm rest}+a_{\rm up}b_{\rm acc}+b_{\eta,0}.
\end{equation}
Here $b_{\rm acc}=\max\norm{TE_{\rm acc}w_{\rm acc}}_2$ bounds the unscaled acceleration-disturbance contribution, $b_{\rm rest}$ bounds the remaining process contribution, and $b_{\eta,0}=\max_{\eta\in\mathcal N_0}\norm{TLF\eta}_2$ bounds measurement noise. Each maximum is taken over its corresponding admissible set.

For vector contributions $d_j(\omega_j)$ with $\omega_j\in\Omega_j$, this construction uses
\[
\max_{\omega\in\prod_j\Omega_j}\left\|\sum_j d_j(\omega_j)\right\|_P
\le\sum_j\max_{\omega_j\in\Omega_j}\norm{d_j(\omega_j)}_P.
\]
The triangle inequality and separate maximizations discard directional information: the individual largest contributions need not align to attain the sum of their norms. Thus this approach can be more conservative and need not recover the original SDP radius at $a=1$. Proposition~\ref{prop:local} retains the original quadratic certificate and recovers its global baseline at $a=1$.
~~~
