# Overleaf batch 03: immediate comments only

Original line numbers refer to main (2).tex / the pre-batch snapshot (1082 lines; SHA256 f99e174043a46931c8c7109626399f901bd896e546d820f799e150e670606e03). They are not the post-edit line numbers. Apply replacements from bottom to top, or locate the exact quoted text.

Comments refer to the 2026-11-05T17-03-32Z export: C013, C028, C029, C023, C045. No live Overleaf edits or comment actions have been performed.

This batch changes notation, terminology, equation references, and explanations only. The non-squared formulation, state-dependent noise extension, exact-supremum redesign, domain arguments, and terminal construction remain deferred.

## Simple comment replies

### C013: Rename the total tracking error

> Replaced p with e_tot = x - z = e + delta throughout the manuscript, keeping epsilon for the scalar global estimation-error radius.

### C028: Use error bound and define its role

> Replaced observer allowance with error bound and specified that Q_o bounds the additive contribution in the squared estimation-error differential inequality.

### C029: Label and cite the feedback Lipschitz condition

> Numbered the condition defining L_{b,K} and referenced it in the state-feedback, direct output-feedback, and cascaded-bound derivations, including their appendix calculations.

### C023: Identify B and explain a sufficient finiteness condition

> Recalled B as the input Jacobian and referenced its introduction. Added that continuous differentiability of f_0 and compactness of D ensure the supremum is finite; compactness is a sufficient condition, not a new global assumption.

### C045: Simplify the matrix-cancellation wording

> Simplified the wording to state that the auxiliary matrix terms cancel, consistently in the main text and appendix.

## Exact replacements

All blocks below compare the original pre-batch source directly with the final source, so overlapping requests are combined. Each replacement heading identifies its comment ID(s). Multiple IDs mean that the replacement combines edits for those comments.

### Replacement 1 [C028]: original line(s) 38-38

Replace:

~~~latex
State-dependent model-error bounds permit smaller robust tubes where the model is more accurate. With output measurements, the true state at which the mismatch acts is unknown: the uncertainty allowance must cover both estimation error and deviation from the nominal prediction.
~~~

With:

~~~latex
State-dependent model-error bounds permit smaller robust tubes where the model is more accurate. With output measurements, the true state at which the mismatch acts is unknown: the uncertainty bound must cover both estimation error and deviation from the nominal prediction.
~~~

### Replacement 2 [C013]: original line(s) 67-67

Replace:

~~~latex
e=x-\hat x,\quad \delta=\hat x-z,\quad p=x-z=e+\delta,\\
~~~

With:

~~~latex
e=x-\hat x,\quad \delta=\hat x-z,\quad e_{\mathrm{tot}}=x-z=e+\delta,\\
~~~

### Replacement 3 [C013]: original line(s) 71-71

Replace:

~~~latex
$R$ bounds the squared estimation error $V_e$, and $r=\sqrt R$ is the corresponding estimation-error radius bound. We call $p$ the true-to-nominal, or total, tracking error. The symbol $P$ is distinct from a terminal-cost matrix. Since $p=e+\delta$,
~~~

With:

~~~latex
$R$ bounds the squared estimation error $V_e$, and $r=\sqrt R$ is the corresponding estimation-error radius bound. We call $e_{\mathrm{tot}}$ the true-to-nominal, or total, tracking error. The symbol $P$ is distinct from a terminal-cost matrix. Since $e_{\mathrm{tot}}=e+\delta$,
~~~

### Replacement 4 [C013]: original line(s) 73-73

Replace:

~~~latex
\norm p_P\le\sqrt R+s.
~~~

With:

~~~latex
\norm{e_{\mathrm{tot}}}_P\le\sqrt R+s.
~~~

### Replacement 5 [C013]: original line(s) 94-94

Replace:

~~~latex
With exact state measurements, apply $u=v+Kp$ and propagate $\dot z=f_0(z,v)$. Let $A=\partial f_0/\partial x$, $B=\partial f_0/\partial u$, and suppose
~~~

With:

~~~latex
With exact state measurements, apply $u=v+K e_{\mathrm{tot}}$ and propagate $\dot z=f_0(z,v)$. Let $A=\partial f_0/\partial x$, $B=\partial f_0/\partial u$, and suppose
~~~

### Replacement 6 [C013]: original line(s) 98-98

Replace:

~~~latex
holds along the state--input segments used in the incremental argument. Integration along $(z+\theta p,v+\theta Kp)$ and Cauchy--Schwarz give
~~~

With:

~~~latex
holds along the state--input segments used in the incremental argument. Integration along $(z+\theta e_{\mathrm{tot}},v+\theta K e_{\mathrm{tot}})$ and Cauchy--Schwarz give
~~~

### Replacement 7 [C013]: original line(s) 100-100

Replace:

~~~latex
\frac{d}{dt}\norm p_P\le-\rho\norm p_P+b(x,u).
~~~

With:

~~~latex
\frac{d}{dt}\norm{e_{\mathrm{tot}}}_P\le-\rho\norm{e_{\mathrm{tot}}}_P+b(x,u).
~~~

### Replacement 8 [C013, C029]: original line(s) 105-109

Replace:

~~~latex
\[
\bigl|b(z+p,v+Kp)-b(z,v)\bigr|
\le L_{b,K}\norm p_P
\]
for all $(z,v),(z+p,v+Kp)\in\cD$. The choice
~~~

With:

~~~latex
\begin{equation}\label{eq:b-feedback-lipschitz}
\bigl|b(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}})-b(z,v)\bigr|
\le L_{b,K}\norm{e_{\mathrm{tot}}}_P.
\end{equation}
This condition holds for all $(z,v),(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}})\in\cD$. The choice
~~~

### Replacement 9 [C029]: original line(s) 112-112

Replace:

~~~latex
For a true-to-nominal radius $\ell\ge0$, define the state-feedback mismatch bound $\bar b_{\rm sf}$ over a tube cross-section by
~~~

With:

~~~latex
For a true-to-nominal radius $\ell\ge0$, define the state-feedback mismatch bound $\bar b_{\rm sf}$ over a tube cross-section; condition~\eqref{eq:b-feedback-lipschitz} gives its upper bound:
~~~

### Replacement 10 [C013]: original line(s) 115-115

Replace:

~~~latex
&:=\sup_{\norm p_P\le\ell}b(z+p,v+Kp),\label{eq:b-sf}\\
~~~

With:

~~~latex
&:=\sup_{\norm{e_{\mathrm{tot}}}_P\le\ell}b(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}}),\label{eq:b-sf}\\
~~~

### Replacement 11 [C013]: original line(s) 119-119

Replace:

~~~latex
In the supremum, $p$ ranges over all possible total tracking errors with $\norm p_P\le\ell$. All represented state--input pairs and their nominal-to-state segments must lie in $\cD$. The supremum bounds the mismatch throughout the tube cross-section at the current prediction time. In the radius dynamics below, the supremum~\eqref{eq:b-sf} can be replaced by a locally Lipschitz upper bound, such as the explicit Lipschitz bound~\eqref{eq:b-sf-lip}. Propagating
~~~

With:

~~~latex
In the supremum, $e_{\mathrm{tot}}$ ranges over all possible total tracking errors with $\norm{e_{\mathrm{tot}}}_P\le\ell$. All represented state--input pairs and their nominal-to-state segments must lie in $\cD$. The supremum bounds the mismatch throughout the tube cross-section at the current prediction time. In the radius dynamics below, the supremum~\eqref{eq:b-sf} can be replaced by a locally Lipschitz upper bound, such as the explicit Lipschitz bound~\eqref{eq:b-sf-lip}. Propagating
~~~

### Replacement 12 [C013]: original line(s) 125-125

Replace:

~~~latex
\norm{p_0}_P\le\ell_0\quad\Longrightarrow\quad\norm{p_t}_P\le\ell_t
~~~

With:

~~~latex
\norm{e_{\mathrm{tot},0}}_P\le\ell_0\quad\Longrightarrow\quad\norm{e_{\mathrm{tot},t}}_P\le\ell_t
~~~

### Replacement 13 [C023]: original line(s) 148-148

Replace:

~~~latex
Define $b_\eta:=\max_{\eta\in\mathcal N}\norm{TLF\eta}_2$ and assume the following input-sensitivity constant is finite:
~~~

With:

~~~latex
Define $b_\eta:=\max_{\eta\in\mathcal N}\norm{TLF\eta}_2$. Recall the input Jacobian $B(x,u)=\partial f_0(x,u)/\partial u$ from Section~\ref{sec:state-feedback}, and assume the following input-sensitivity constant is finite:
~~~

### Replacement 14 [C013, C023, C029]: original line(s) 152-152

Replace:

~~~latex
Compare the implemented input with the ideal state-feedback input $v+Kp$. Their difference is $-Ke$. Thus estimation error affects both the physical mismatch region and the nominal feedback action. For radii $\norm e_P\le r$ and $\norm p_P\le\ell$, define the following upper bound on the process-disturbance magnitude over the error cross-section:
~~~

With:

~~~latex
This finiteness condition holds whenever $\cD$ is compact, since Assumption~\ref{ass:wellposed} makes $B$ continuous.
Compare the implemented input with the ideal state-feedback input $v+K e_{\mathrm{tot}}$. Their difference is $-Ke$. Thus estimation error affects both the physical mismatch region and the nominal feedback action. For radii $\norm e_P\le r$ and $\norm{e_{\mathrm{tot}}}_P\le\ell$, condition~\eqref{eq:b-feedback-lipschitz} and the input Lipschitz bound~\eqref{eq:b-lipschitz} give the following upper bound on the process-disturbance magnitude over the error cross-section:
~~~

### Replacement 15 [C013]: original line(s) 157-157

Replace:

~~~latex
The term $L_u\kappa_Pr$ bounds the effect of the difference $u-(v+Kp)=-Ke$ on the input-dependent process-disturbance bound. Under the stated contraction, input-sensitivity, and domain conditions, the coupled comparison equations are
~~~

With:

~~~latex
The term $L_u\kappa_Pr$ bounds the effect of the difference $u-(v+K e_{\mathrm{tot}})=-Ke$ on the input-dependent process-disturbance bound. Under the stated contraction, input-sensitivity, and domain conditions, the coupled comparison equations are
~~~

### Replacement 16 [C028]: original line(s) 168-168

Replace:

~~~latex
\subsection{Observer allowances and cascaded error tubes}\label{sec:general-forcing}
~~~

With:

~~~latex
\subsection{Observer error bounds and cascaded error tubes}\label{sec:general-forcing}
~~~

### Replacement 17 [C028]: original line(s) 171-171

Replace:

~~~latex
Let $Q_o(x,u)\ge0$ be a locally Lipschitz pointwise observer allowance such that, uniformly over the admissible disturbances, noise, and observer states on the certified segments,
~~~

With:

~~~latex
Let $Q_o(x,u)\ge0$ be a locally Lipschitz pointwise error bound for the additive contribution in the following squared estimation-error inequality, uniformly over the admissible disturbances, noise, and observer states on the certified segments:
~~~

### Replacement 18 [C029]: original line(s) 188-188

Replace:

~~~latex
Select a locally Lipschitz bound $q(z,v,R,s)\ge\bar Q_o(z,v,R,s)$ for the squared estimation-radius dynamics below. For the physical-bound construction, use $\hat x=z+\delta$, $x=\hat x+e$, and $u=v+K\delta$. Equation~\eqref{eq:b-lipschitz} and the definition of $L_{b,K}$ give
~~~

With:

~~~latex
Select a locally Lipschitz bound $q(z,v,R,s)\ge\bar Q_o(z,v,R,s)$ for the squared estimation-radius dynamics below. For the physical-bound construction, use $\hat x=z+\delta$, $x=\hat x+e$, and $u=v+K\delta$. Equations~\eqref{eq:b-lipschitz} and~\eqref{eq:b-feedback-lipschitz} give
~~~

### Replacement 19 [C028]: original line(s) 200-200

Replace:

~~~latex
Equations~\eqref{eq:pointwise-allowance}--\eqref{eq:forcing-supremum} then yield $\dot V_e\le-\lambda V_e+q$ whenever the errors lie in the predicted tube. This allowance and the tracking inequality below define the coupled propagation used by the MPC. Section~\ref{sec:reuse} later supplies an alternative allowance from a reused matrix certificate.
~~~

With:

~~~latex
Equations~\eqref{eq:pointwise-allowance}--\eqref{eq:forcing-supremum} then yield $\dot V_e\le-\lambda V_e+q$ whenever the errors lie in the predicted tube. This error bound and the tracking inequality below define the coupled propagation used by the MPC. Section~\ref{sec:reuse} later supplies an alternative error bound from a reused matrix certificate.
~~~

### Replacement 20 [C028]: original line(s) 203-203

Replace:

~~~latex
Use the tracking contraction condition~\eqref{eq:tracking-contraction} on the segment joining $(z,v)$ to $(\hat x,v+K(\hat x-z))$, and the selected observer allowance from~\eqref{eq:pointwise-allowance}--\eqref{eq:forcing-supremum}. Define $\gamma:=\norm{TLC T^{-1}}_2$ and recall the noise allowance $b_\eta$ from Section~\ref{sec:direct-output}. Equation~\eqref{eq:errors} then implies
~~~

With:

~~~latex
Use the tracking contraction condition~\eqref{eq:tracking-contraction} on the segment joining $(z,v)$ to $(\hat x,v+K(\hat x-z))$, and the selected observer error bound from~\eqref{eq:pointwise-allowance}--\eqref{eq:forcing-supremum}. Define $\gamma:=\norm{TLC T^{-1}}_2$ and recall the noise bound $b_\eta$ from Section~\ref{sec:direct-output}. Equation~\eqref{eq:errors} then implies
~~~

### Replacement 21 [C028]: original line(s) 230-230

Replace:

~~~latex
Their containment in $\cD$ ensures applicability of the observer and tracking inequalities. The selected observer allowance must be valid throughout the first segment, including its uncertainty and noise conditions; the tracking condition must hold throughout the second.
~~~

With:

~~~latex
Their containment in $\cD$ ensures applicability of the observer and tracking inequalities. The selected observer error bound must be valid throughout the first segment, including its uncertainty and noise conditions; the tracking condition must hold throughout the second.
~~~

### Replacement 22 [C028]: original line(s) 281-281

Replace:

~~~latex
We use the cascaded tube dynamics~\eqref{eq:tubes}, with any observer allowance and tube forcing satisfying Assumptions~\ref{ass:domain}--\ref{ass:radii}. Section~\ref{sec:reuse} supplies one concrete choice of these ingredients through certificate reuse.
~~~

With:

~~~latex
We use the cascaded tube dynamics~\eqref{eq:tubes}, with any observer error bound and tube forcing satisfying Assumptions~\ref{ass:domain}--\ref{ass:radii}. Section~\ref{sec:reuse} supplies one concrete choice of these ingredients through certificate reuse.
~~~

### Replacement 23 [C028]: original line(s) 443-443

Replace:

~~~latex
Recall the pointwise observer Jacobian $A_o=A-LC$ from Section~\ref{sec:direct-output}. The reused global certificate supplies a particular pair $(\lambda,Q_o)$ for the general observer inequality~\eqref{eq:pointwise-allowance}: its decay coefficient is $\lambda>0$, and its allowance is constant,
~~~

With:

~~~latex
Recall the pointwise observer Jacobian $A_o=A-LC$ from Section~\ref{sec:direct-output}. The reused global certificate supplies a particular pair $(\lambda,Q_o)$ for the general observer inequality~\eqref{eq:pointwise-allowance}: its decay coefficient is $\lambda>0$, and its error bound is constant,
~~~

### Replacement 24 [C045]: original line(s) 463-463

Replace:

~~~latex
Adding the two envelope inequalities and the dynamics LMI eliminates the auxiliary matrices: the terms $-W$ and $-H$ from the envelope inequalities sum with $+W$ and $+H$ from the dynamics LMI to zero. Evaluating the resulting quadratic form at $[Pe;1]$ gives
~~~

With:

~~~latex
Adding the two envelope inequalities and the dynamics LMI cancels the auxiliary matrix terms $W$ and $H$. Evaluating the resulting quadratic form at $[Pe;1]$ gives
~~~

### Replacement 25 [C028]: original line(s) 481-481

Replace:

~~~latex
The objective is to replace the global observer forcing $q_0$ by a smaller allowance that remains valid for the local process set. Starting from the model $d=E_0w_x$, $w_x\in\mathcal W(x,u)$, we now specialize to a family parameterized by a scalar amplitude:
~~~

With:

~~~latex
The objective is to replace the global observer forcing $q_0$ by a smaller error bound that remains valid for the local process set. Starting from the model $d=E_0w_x$, $w_x\in\mathcal W(x,u)$, we now specialize to a family parameterized by a scalar amplitude:
~~~

### Replacement 26 [C028]: original line(s) 567-567

Replace:

~~~latex
Here $\mathcal W(x)$ is a set of admissible disturbance components, $E_0w_x$ is the physical disturbance, $W(a)$ is its auxiliary matrix envelope, and $q(a)$ is the scalar forcing allowance in the estimation-error inequality. For use in MPC, $x$ is unknown. We must next bound $a(x)$ over the predicted error tube so that the same local forcing is valid for every true state represented by that tube. For the positive-forcing formulation in Assumption~\ref{ass:radii}, choose $\Delta$ such that $q_0-\Delta>0$.
~~~

With:

~~~latex
Here $\mathcal W(x)$ is a set of admissible disturbance components, $E_0w_x$ is the physical disturbance, $W(a)$ is its auxiliary matrix envelope, and $q(a)$ is the scalar forcing error bound in the estimation-error inequality. For use in MPC, $x$ is unknown. We must next bound $a(x)$ over the predicted error tube so that the same local forcing is valid for every true state represented by that tube. For the positive-forcing formulation in Assumption~\ref{ass:radii}, choose $\Delta$ such that $q_0-\Delta>0$.
~~~

### Replacement 27 [C028]: original line(s) 596-596

Replace:

~~~latex
Since $\Delta\ge0$, the allowance $q(a)$ is nondecreasing in $a$. For every state in the predicted tube,
~~~

With:

~~~latex
Since $\Delta\ge0$, the error bound $q(a)$ is nondecreasing in $a$. For every state in the predicted tube,
~~~

### Replacement 28 [C028]: original line(s) 628-628

Replace:

~~~latex
Only the centered acceleration disturbance components 7--9 are scaled. The remaining process components, measurement noise, and nominal bias retain their baseline values. We use $\beta=0.25$ and the velocity law in Section~\ref{sec:velocity-envelope}. This is a synthetic uncertainty model, not a new identification or UQ result. The experiment reuses the saved $X,P,L,K,W,H,\lambda$ and solves no new SDP. It evaluates the nested-envelope allowance from Section~\ref{sec:reuse} in the general cascaded dynamics~\eqref{eq:tubes}. The direct $(r,\ell)$ construction and the Young-based allowance~\eqref{eq:young-tube} have not been evaluated numerically here.
~~~

With:

~~~latex
Only the centered acceleration disturbance components 7--9 are scaled. The remaining process components, measurement noise, and nominal bias retain their baseline values. We use $\beta=0.25$ and the velocity law in Section~\ref{sec:velocity-envelope}. This is a synthetic uncertainty model, not a new identification or UQ result. The experiment reuses the saved $X,P,L,K,W,H,\lambda$ and solves no new SDP. It evaluates the nested-envelope error bound from Section~\ref{sec:reuse} in the general cascaded dynamics~\eqref{eq:tubes}. The direct $(r,\ell)$ construction and the Young-based error bound~\eqref{eq:young-tube} have not been evaluated numerically here.
~~~

### Replacement 29 [C028]: original line(s) 643-643

Replace:

~~~latex
Noise allowance $b_\eta$ & 0.0263274351963\\
~~~

With:

~~~latex
Noise bound $b_\eta$ & 0.0263274351963\\
~~~

### Replacement 30 [C028]: original line(s) 684-684

Replace:

~~~latex
A general state-dependent physical mismatch bound yields a tube-wide uncertainty allowance. With exact state measurements, the true-state radius has the nominal-mismatch-plus-variation structure of contraction-based state-feedback MPC. With noisy outputs, estimation error additionally affects the possible state/input region and the implemented feedback. The observer allowance provides a second realization through coupled estimation and observer-to-nominal radii; the MPC theorem applies to these cascaded tubes under the stated certificate and terminal assumptions.
~~~

With:

~~~latex
A general state-dependent physical mismatch bound yields a tube-wide uncertainty bound. With exact state measurements, the true-state radius has the nominal-mismatch-plus-variation structure of contraction-based state-feedback MPC. With noisy outputs, estimation error additionally affects the possible state/input region and the implemented feedback. The observer error bound provides a second realization through coupled estimation and observer-to-nominal radii; the MPC theorem applies to these cascaded tubes under the stated certificate and terminal assumptions.
~~~

### Replacement 31 [C013]: original line(s) 713-713

Replace:

~~~latex
With $p=x-z$ and $u=v+Kp$, subtracting the nominal dynamics gives
~~~

With:

~~~latex
With $e_{\mathrm{tot}}=x-z$ and $u=v+K e_{\mathrm{tot}}$, subtracting the nominal dynamics gives
~~~

### Replacement 32 [C013]: original line(s) 715-715

Replace:

~~~latex
\dot p=f_0(z+p,v+Kp)-f_0(z,v)+d=\bar A_Kp+d,
~~~

With:

~~~latex
\dot e_{\mathrm{tot}}=f_0(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}})-f_0(z,v)+d=\bar A_K e_{\mathrm{tot}}+d,
~~~

### Replacement 33 [C013]: original line(s) 719-720

Replace:

~~~latex
\bar A_K=\int_0^1\bigl[A(z+\theta p,v+\theta Kp)
+B(z+\theta p,v+\theta Kp)K\bigr]d\theta.
~~~

With:

~~~latex
\bar A_K=\int_0^1\bigl[A(z+\theta e_{\mathrm{tot}},v+\theta K e_{\mathrm{tot}})
+B(z+\theta e_{\mathrm{tot}},v+\theta K e_{\mathrm{tot}})K\bigr]d\theta.
~~~

### Replacement 34 [C013]: original line(s) 726-726

Replace:

~~~latex
For $p\ne0$, constant $P$, Cauchy--Schwarz, and the physical bound give
~~~

With:

~~~latex
For $e_{\mathrm{tot}}\ne0$, constant $P$, Cauchy--Schwarz, and the physical bound give
~~~

### Replacement 35 [C013]: original line(s) 728-731

Replace:

~~~latex
\frac{d}{dt}\norm p_P
&=\frac{p^\top P\bar A_Kp+p^\top Pd}{\norm p_P}\\
&\le-\rho\norm p_P+\norm d_P
\le-\rho\norm p_P+b(x,u).
~~~

With:

~~~latex
\frac{d}{dt}\norm{e_{\mathrm{tot}}}_P
&=\frac{e_{\mathrm{tot}}^\top P\bar A_K e_{\mathrm{tot}}+e_{\mathrm{tot}}^\top Pd}{\norm{e_{\mathrm{tot}}}_P}\\
&\le-\rho\norm{e_{\mathrm{tot}}}_P+\norm d_P
\le-\rho\norm{e_{\mathrm{tot}}}_P+b(x,u).
~~~

### Replacement 36 [C013]: original line(s) 742-742

Replace:

~~~latex
\frac{d}{dt}(\norm p_P-\ell)
~~~

With:

~~~latex
\frac{d}{dt}(\norm{e_{\mathrm{tot}}}_P-\ell)
~~~

### Replacement 37 [C013]: original line(s) 744-744

Replace:

~~~latex
-\rho(\norm p_P-\ell)+b(x,u)-\bar b_{\rm sf}(z,v,\ell)\\
~~~

With:

~~~latex
-\rho(\norm{e_{\mathrm{tot}}}_P-\ell)+b(x,u)-\bar b_{\rm sf}(z,v,\ell)\\
~~~

### Replacement 38 [C013]: original line(s) 746-748

Replace:

~~~latex
-\rho(\norm p_P-\ell)
+\bar b_{\rm sf}(z,v,\norm p_P)-\bar b_{\rm sf}(z,v,\ell)\\
&=f_\ell(t,\norm p_P)-f_\ell(t,\ell).
~~~

With:

~~~latex
-\rho(\norm{e_{\mathrm{tot}}}_P-\ell)
+\bar b_{\rm sf}(z,v,\norm{e_{\mathrm{tot}}}_P)-\bar b_{\rm sf}(z,v,\ell)\\
&=f_\ell(t,\norm{e_{\mathrm{tot}}}_P)-f_\ell(t,\ell).
~~~

### Replacement 39 [C013]: original line(s) 750-750

Replace:

~~~latex
Thus $\frac{d}{dt}\norm{p_t}_P\le f_\ell(t,\norm{p_t}_P)$ and
~~~

With:

~~~latex
Thus $\frac{d}{dt}\norm{e_{\mathrm{tot},t}}_P\le f_\ell(t,\norm{e_{\mathrm{tot},t}}_P)$ and
~~~

### Replacement 40 [C013]: original line(s) 752-752

Replace:

~~~latex
$\norm{p_0}_P\le\ell_0$, yields $\norm{p_t}_P\le\ell_t$.
~~~

With:

~~~latex
$\norm{e_{\mathrm{tot},0}}_P\le\ell_0$, yields $\norm{e_{\mathrm{tot},t}}_P\le\ell_t$.
~~~

### Replacement 41 [C013]: original line(s) 757-757

Replace:

~~~latex
\frac{d}{dt}(\norm p_P-\ell)\le-\rho(\norm p_P-\ell),
~~~

With:

~~~latex
\frac{d}{dt}(\norm{e_{\mathrm{tot}}}_P-\ell)\le-\rho(\norm{e_{\mathrm{tot}}}_P-\ell),
~~~

### Replacement 42 [C013]: original line(s) 759-760

Replace:

~~~latex
\norm{p_t}_P-\ell_t
\le e^{-\rho t}\bigl(\norm{p_0}_P-\ell_0\bigr)\le0.
~~~

With:

~~~latex
\norm{e_{\mathrm{tot},t}}_P-\ell_t
\le e^{-\rho t}\bigl(\norm{e_{\mathrm{tot},0}}_P-\ell_0\bigr)\le0.
~~~

### Replacement 43 [C013]: original line(s) 764-764

Replace:

~~~latex
\frac{d}{dt}(\norm p_P-\ell)
~~~

With:

~~~latex
\frac{d}{dt}(\norm{e_{\mathrm{tot}}}_P-\ell)
~~~

### Replacement 44 [C013]: original line(s) 766-766

Replace:

~~~latex
-\rho\norm p_P+b(x,u)
~~~

With:

~~~latex
-\rho\norm{e_{\mathrm{tot}}}_P+b(x,u)
~~~

### Replacement 45 [C013]: original line(s) 768-768

Replace:

~~~latex
&\le-\rho\norm p_P+b(z,v)+L_{b,K}\norm p_P
~~~

With:

~~~latex
&\le-\rho\norm{e_{\mathrm{tot}}}_P+b(z,v)+L_{b,K}\norm{e_{\mathrm{tot}}}_P
~~~

### Replacement 46 [C013]: original line(s) 770-770

Replace:

~~~latex
&=-(\rho-L_{b,K})(\norm p_P-\ell),
~~~

With:

~~~latex
&=-(\rho-L_{b,K})(\norm{e_{\mathrm{tot}}}_P-\ell),
~~~

### Replacement 47 [C013, C029]: original line(s) 772-772

Replace:

~~~latex
where the second line uses the definition of $L_{b,K}$ at $(x,u)=(z+p,v+Kp)$.
~~~

With:

~~~latex
where the second inequality uses~\eqref{eq:b-feedback-lipschitz} at $(x,u)=(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}})$.
~~~

### Replacement 48 [C013]: original line(s) 774-775

Replace:

~~~latex
$\norm{p_t}_P-\ell_t\le
e^{-(\rho-L_{b,K})t}(\norm{p_0}_P-\ell_0)\le0$.
~~~

With:

~~~latex
$\norm{e_{\mathrm{tot},t}}_P-\ell_t\le
e^{-(\rho-L_{b,K})t}(\norm{e_{\mathrm{tot},0}}_P-\ell_0)\le0$.
~~~

### Replacement 49 [C013]: original line(s) 780-780

Replace:

~~~latex
Using the total tracking error $p$, define the ideal state-feedback input $u_{\rm sf}=v+Kp$. The direct output-feedback construction uses three paths: the nominal-to-true segment $(z+\theta p,v+\theta Kp)$, the input segment $(x,u_{\rm sf}-\theta Ke)$, and the observer segment $(\hat x+\theta e,u)$. Require all of them to lie in the domain where~\eqref{eq:tracking-contraction},~\eqref{eq:observer-contraction-general},~\eqref{eq:input-estimation-factor}, and the physical bound apply. These path inclusions must hold for every $\norm p_P\le\ell$ and $\norm e_P\le r$ represented by a prediction. These are the domain conditions for the direct $(r,\ell)$ construction; the later cascaded $(R,s)$ formulation uses the segments in Assumption~\ref{ass:domain}.
~~~

With:

~~~latex
Using the total tracking error $e_{\mathrm{tot}}$, define the ideal state-feedback input $u_{\rm sf}=v+K e_{\mathrm{tot}}$. The direct output-feedback construction uses three paths: the nominal-to-true segment $(z+\theta e_{\mathrm{tot}},v+\theta K e_{\mathrm{tot}})$, the input segment $(x,u_{\rm sf}-\theta Ke)$, and the observer segment $(\hat x+\theta e,u)$. Require all of them to lie in the domain where~\eqref{eq:tracking-contraction},~\eqref{eq:observer-contraction-general},~\eqref{eq:input-estimation-factor}, and the physical bound apply. These path inclusions must hold for every $\norm{e_{\mathrm{tot}}}_P\le\ell$ and $\norm e_P\le r$ represented by a prediction. These are the domain conditions for the direct $(r,\ell)$ construction; the later cascaded $(R,s)$ formulation uses the segments in Assumption~\ref{ass:domain}.
~~~

### Replacement 50 [C013]: original line(s) 784-784

Replace:

~~~latex
\dot p=f_0(x,u_{\rm sf})-f_0(z,v)
~~~

With:

~~~latex
\dot e_{\mathrm{tot}}=f_0(x,u_{\rm sf})-f_0(z,v)
~~~

### Replacement 51 [C013]: original line(s) 795-795

Replace:

~~~latex
\frac{d}{dt}\norm p_P&\le-\rho\norm p_P+b(x,u)+\sigma_K\norm e_P.
~~~

With:

~~~latex
\frac{d}{dt}\norm{e_{\mathrm{tot}}}_P&\le-\rho\norm{e_{\mathrm{tot}}}_P+b(x,u)+\sigma_K\norm e_P.
~~~

### Replacement 52 [C013, C029]: original line(s) 797-797

Replace:

~~~latex
The norm estimates hold almost everywhere, with the zero-norm interpretation justified as in Appendix~\ref{app:tracking-bound}. Using $u_{\rm sf}=v+Kp$ and $u-u_{\rm sf}=-Ke$, the input Lipschitz bound and the definition of $L_{b,K}$ give
~~~

With:

~~~latex
The norm estimates hold almost everywhere, with the zero-norm interpretation justified as in Appendix~\ref{app:tracking-bound}. Using $u_{\rm sf}=v+K e_{\mathrm{tot}}$ and $u-u_{\rm sf}=-Ke$, the input Lipschitz bound~\eqref{eq:b-lipschitz} and condition~\eqref{eq:b-feedback-lipschitz} give
~~~

### Replacement 53 [C013]: original line(s) 800-800

Replace:

~~~latex
&\le b(z,v)+L_{b,K}\norm p_P+L_u\kappa_P\norm e_P.
~~~

With:

~~~latex
&\le b(z,v)+L_{b,K}\norm{e_{\mathrm{tot}}}_P+L_u\kappa_P\norm e_P.
~~~

### Replacement 54 [C013]: original line(s) 803-803

Replace:

~~~latex
Set $a=\norm e_P$ and $c=\norm p_P$ within this proof. Subtract~\eqref{eq:direct-radii} to obtain
~~~

With:

~~~latex
Set $a=\norm e_P$ and $c=\norm{e_{\mathrm{tot}}}_P$ within this proof. Subtract~\eqref{eq:direct-radii} to obtain
~~~

### Replacement 55 [C028]: original line(s) 819-819

Replace:

~~~latex
\paragraph{Physical bounds to squared-error allowances.}
~~~

With:

~~~latex
\paragraph{Physical bounds to squared-error bounds.}
~~~

### Replacement 56 [C029]: original line(s) 824-824

Replace:

~~~latex
For $0<\alpha<2\rho_o$, the inequality $2ab\le\alpha a^2+b^2/\alpha$ proves~\eqref{eq:young-allowance}. In the cascaded tube, $x=z+\delta+e$ and $u=v+K\delta$, hence
~~~

With:

~~~latex
For $0<\alpha<2\rho_o$, the inequality $2ab\le\alpha a^2+b^2/\alpha$ proves~\eqref{eq:young-allowance}. In the cascaded tube, $x=z+\delta+e$ and $u=v+K\delta$, so~\eqref{eq:b-lipschitz} and~\eqref{eq:b-feedback-lipschitz} give
~~~

### Replacement 57 [C045]: original line(s) 971-971

Replace:

~~~latex
Rewrite the first two inequalities in \eqref{eq:lmis} as $\mathcal S(E_0w)-W\preceq0$ and $\mathcal S(-LF\eta)-H\preceq0$, and add the third. The terms $-W$ and $-H$ from the first two inequalities sum with $+W$ and $+H$ from the third inequality to zero:
~~~

With:

~~~latex
Rewrite the first two inequalities in \eqref{eq:lmis} as $\mathcal S(E_0w)-W\preceq0$ and $\mathcal S(-LF\eta)-H\preceq0$, and add the third. The auxiliary matrix terms $W$ and $H$ cancel:
~~~
