# Overleaf batch 02: exact replacements and comment replies

Line numbers below refer to the uploaded main (1).tex (1047 lines, SHA256 c3f0fd187c70576920aa08216f243a476e2c4a1ae182e4a27c06251bf7c51ffa). They refer to the pre-batch file, not the revised local main.tex. Line numbers shift after edits; use the quoted text anchors or apply changes from the bottom upward.

C015 has eight coordinated replacements; apply all eight, then post its reply once. C031 and C032 share one proof replacement.

Scope: C005, C015, C017, C024, C031, C032, C036.
C021 remains deferred. The C022/C025 terminology is unchanged.
No Overleaf comment has been posted or resolved by this local batch.

## 1. C005: Clarify the output and measurement-noise choices

Original line(s): **82-82**. The added explanation is at **line 84** in the revised local main.tex.

If the earlier C005 edit is already in Overleaf, replace only the paragraph beginning "We use a linear output map and a fixed noise set" with the revised explanation below. Keep the preceding process-disturbance paragraph unchanged.

Replace:

~~~latex
Process disturbance enters the estimation error directly. It influences observer-to-nominal tracking indirectly through $e$; the observer equation itself contains no additive plant process disturbance.
~~~

With:

~~~latex
Process disturbance enters the estimation error directly. It influences observer-to-nominal tracking indirectly through $e$; the observer equation itself contains no additive plant process disturbance.

The numerical illustration uses a linear output map and a fixed measurement-noise set to reuse the existing certificates. State-dependent noise sets can also be accommodated by bounding their observer-injection contribution over each predicted tube cross-section.
~~~

Simple comment reply:

> I kept the measurement-noise set fixed to reuse the existing noise certificate and isolate the effect of state-dependent process uncertainty. State-dependent noise could also be handled by bounding its observer-injection contribution over each predicted tube cross-section. Would you prefer allowing state-dependent measurement noise in the general formulation, while retaining constant noise in the Falcon illustration?

Keep C005 open for Johannes's feedback on this scope question. For now, this edit only clarifies the explanation; do not change the noise model, propagation equations, certificates, or numerical experiment.

## 2. C015: Define the feedback-direction constant and state-feedback bound

Original line(s): **103-110**.

Replace:

~~~latex
Put $\kappa_P=\norm{KT^{-1}}_2$. 
For a true-to-nominal radius $\ell\ge0$, define the state-feedback mismatch bound $\bar b_{\rm sf}$ over a tube cross-section by
\begin{align}
\bar b_{\rm sf}(z,v,\ell)
&:=\sup_{\norm p_P\le\ell}b(z+p,v+Kp),\label{eq:b-sf}\\
\bar b_{\rm sf}(z,v,\ell)
&\le b(z,v)+(L_x+L_u\kappa_P)\ell.\label{eq:b-sf-lip}
\end{align}
~~~

With:

~~~latex
Put $\kappa_P=\norm{KT^{-1}}_2$. Choose a feedback-direction Lipschitz constant $L_{b,K}\ge0$ satisfying
\[
\bigl|b(z+p,v+Kp)-b(z,v)\bigr|
\le L_{b,K}\norm p_P
\]
for all $(z,v),(z+p,v+Kp)\in\cD$. The choice
$L_{b,K}=L_x+L_u\kappa_P$ is valid by~\eqref{eq:b-lipschitz}.
Bounding the variation of $b$ directly along this feedback direction can yield a smaller constant.
For a true-to-nominal radius $\ell\ge0$, define the state-feedback mismatch bound $\bar b_{\rm sf}$ over a tube cross-section by
\begin{align}
\bar b_{\rm sf}(z,v,\ell)
&:=\sup_{\norm p_P\le\ell}b(z+p,v+Kp),\label{eq:b-sf}\\
\bar b_{\rm sf}(z,v,\ell)
&\le b(z,v)+L_{b,K}\ell.\label{eq:b-sf-lip}
\end{align}
~~~

Simple comment reply:

> Introduced L_{b,K} to bound variation directly along the feedback direction. The previous sum remains a valid choice; a direct computation can be tighter. Updated the corresponding bounds and comparison matrix consistently.

## 3. C017: Remove the dangling comma

Original line(s): **113-113**.

Replace:

~~~latex
\dot\ell=-\rho\ell+\bar b_{\rm sf}(z,v,\ell),
~~~

With:

~~~latex
\dot\ell=-\rho\ell+\bar b_{\rm sf}(z,v,\ell)
~~~

Simple comment reply:

> Removed the trailing comma. The initial condition remains only in the subsequent containment statement.

## 4. C015: Use the new constant in the explicit state-feedback radius

Original line(s): **121-121**.

Replace:

~~~latex
\dot\ell=-(\rho-L_x-L_u\kappa_P)\ell+b(z,v).
~~~

With:

~~~latex
\dot\ell=-(\rho-L_{b,K})\ell+b(z,v).
~~~

Simple comment reply:

> Introduced L_{b,K} to bound variation directly along the feedback direction. The previous sum remains a valid choice; a direct computation can be tighter. Updated the corresponding bounds and comparison matrix consistently.

## 5. C015: Update the effective-rate explanation

Original line(s): **123-123**.

Replace:

~~~latex
Positivity of $\rho-L_x-L_u\kappa_P$ is not needed
~~~

With:

~~~latex
Positivity of $\rho-L_{b,K}$ is not needed
~~~

Simple comment reply:

> Introduced L_{b,K} to bound variation directly along the feedback direction. The previous sum remains a valid choice; a direct computation can be tighter. Updated the corresponding bounds and comparison matrix consistently.

## 6. C015: Update the direct output-feedback disturbance bound

Original line(s): **147-147**.

Replace:

~~~latex
=b(z,v)+(L_x+L_u\kappa_P)\ell+L_u\kappa_Pr.
~~~

With:

~~~latex
=b(z,v)+L_{b,K}\ell+L_u\kappa_Pr.
~~~

Simple comment reply:

> Introduced L_{b,K} to bound variation directly along the feedback direction. The previous sum remains a valid choice; a direct computation can be tighter. Updated the corresponding bounds and comparison matrix consistently.

## 7. C015: Update both the derivation and the cascaded bound

Original line(s): **180-191**.

Replace:

~~~latex
Select a locally Lipschitz bound $q(z,v,R,s)\ge\bar Q_o(z,v,R,s)$ for the squared estimation-radius dynamics below. For the physical-bound construction, use $x=z+\delta+e$, $u=v+K\delta$, and $\kappa_P=\norm{KT^{-1}}_2$ to obtain
\begin{align*}
b(x,u)
&\le b(z,v)+L_x\bigl(\norm\delta_P+\norm e_P\bigr)
+L_u\kappa_P\norm\delta_P\\
&\le b(z,v)+L_x\sqrt R+(L_x+L_u\kappa_P)s.
\end{align*}
Substituting this nonnegative bound into~\eqref{eq:young-allowance} and taking the supremum in~\eqref{eq:forcing-supremum} gives the explicit choice
\begin{equation}\label{eq:young-tube}
q(z,v,R,s)=\frac{\bigl[b(z,v)+L_x\sqrt R
+(L_x+L_u\kappa_P)s+b_\eta\bigr]^2}{\alpha}.
\end{equation}
~~~

With:

~~~latex
Select a locally Lipschitz bound $q(z,v,R,s)\ge\bar Q_o(z,v,R,s)$ for the squared estimation-radius dynamics below. For the physical-bound construction, use $\hat x=z+\delta$, $x=\hat x+e$, and $u=v+K\delta$. Equation~\eqref{eq:b-lipschitz} and the definition of $L_{b,K}$ give
\begin{align*}
b(x,u)
&\le b(\hat x,u)+L_x\norm e_P\\
&\le b(z,v)+L_{b,K}\norm\delta_P+L_x\norm e_P\\
&\le b(z,v)+L_x\sqrt R+L_{b,K}s.
\end{align*}
Substituting this nonnegative bound into~\eqref{eq:young-allowance} and taking the supremum in~\eqref{eq:forcing-supremum} gives the explicit choice
\begin{equation}\label{eq:young-tube}
q(z,v,R,s)=\frac{\bigl[b(z,v)+L_x\sqrt R
+L_{b,K}s+b_\eta\bigr]^2}{\alpha}.
\end{equation}
~~~

Simple comment reply:

> Introduced L_{b,K} to bound variation directly along the feedback direction. The previous sum remains a valid choice; a direct computation can be tighter. Updated the corresponding bounds and comparison matrix consistently.

## 8. C024: Replace the vague validity statement with equation references

Original line(s): **215-215**.

Replace:

~~~latex
On a neighborhood of the specified state--input region $\cD$, the mismatch model is valid, the tracking contraction condition~\eqref{eq:tracking-contraction} holds, and a selected pair $(\lambda,Q_o)$ satisfies~\eqref{eq:pointwise-allowance}.
~~~

With:

~~~latex
For all $(x,u)\in\cD$, the plant disturbance $d\in\mathcal D_w(x,u)$ satisfies~\eqref{eq:physical-bound}, the tracking contraction condition~\eqref{eq:tracking-contraction} holds, and a selected pair $(\lambda,Q_o)$ satisfies~\eqref{eq:pointwise-allowance}.
~~~

Simple comment reply:

> Replaced 'the mismatch model is valid' with the explicit disturbance-bound requirement and its equation reference.

## 9. C031, C032: Rewrite the state-feedback comparison proof in a single logical order

Original line(s): **727-747**.

Replace:

~~~latex
\paragraph{State-feedback containment.}
While $\norm p_P\le\ell$, the definition of~\eqref{eq:b-sf} ensures
\[
b(x,u)=b(z+p,v+Kp)\le\bar b_{\rm sf}(z,v,\ell).
\]
Subtracting~\eqref{eq:state-feedback-radius} from~\eqref{eq:state-feedback-error} on such an interval gives
\[
\frac{d}{dt}(\norm p_P-\ell)\le-\rho(\norm p_P-\ell).
\]
Multiplying by $e^{\rho t}$ and integrating yields
\[
\norm{p_t}_P-\ell_t
\le e^{-\rho t}\bigl(\norm{p_0}_P-\ell_0\bigr)\le0.
\]
To justify continuation also when the initial difference or a later boundary difference is zero, define the scalar comparison field
\[
f_\ell(t,a):=-\rho a+\bar b_{\rm sf}(z_t,v_t,a),\qquad a\ge0.
\]
On intervals where the required paths are certified, the actual error satisfies
$\frac{d}{dt}\norm{p_t}_P\le f_\ell(t,\norm{p_t}_P)$, while
$\dot\ell_t=f_\ell(t,\ell_t)$. Scaling the fixed unit ball by $aT^{-1}$ parameterizes the error cross-section and shows that the supremum defining $\bar b_{\rm sf}$ is locally Lipschitz in $a$, with uniform local constants on the relevant compact prediction intervals. Scalar comparison therefore preserves $\norm{p_t}_P\le\ell_t$. The domain-containment conditions keep the derivative hypotheses applicable, giving continuation throughout the claimed interval. If the supremum is replaced by a locally Lipschitz upper bound, the propagated radius is a supersolution of the same comparison field, so containment is retained. This also establishes the validity of~\eqref{eq:state-feedback-lip}.
~~~

With:

~~~latex
\paragraph{State-feedback containment.}
Define the scalar comparison field
\[
f_\ell(t,a):=-\rho a+\bar b_{\rm sf}(z_t,v_t,a),\qquad a\ge0.
\]
Scaling a fixed unit ball by $aT^{-1}$ parameterizes the error cross-section. Local Lipschitz continuity of $b$ then gives local Lipschitz continuity of $\bar b_{\rm sf}$ in $a$, with uniform local constants on the relevant compact time intervals. On any interval where the required paths lie in the certified domain, the error inequality and radius dynamics give the chain
\begin{align*}
\frac{d}{dt}(\norm p_P-\ell)
&\stackrel{\eqref{eq:state-feedback-error},\,\eqref{eq:state-feedback-radius}}{\le}
-\rho(\norm p_P-\ell)+b(x,u)-\bar b_{\rm sf}(z,v,\ell)\\
&\stackrel{\eqref{eq:b-sf}}{\le}
-\rho(\norm p_P-\ell)
+\bar b_{\rm sf}(z,v,\norm p_P)-\bar b_{\rm sf}(z,v,\ell)\\
&=f_\ell(t,\norm p_P)-f_\ell(t,\ell).
\end{align*}
Thus $\frac{d}{dt}\norm{p_t}_P\le f_\ell(t,\norm{p_t}_P)$ and
$\dot\ell_t=f_\ell(t,\ell_t)$. Scalar comparison, initialized by
$\norm{p_0}_P\le\ell_0$, yields $\norm{p_t}_P\le\ell_t$.
The domain conditions keep the derivative hypotheses applicable throughout the interval.

For the exact supremum propagation~\eqref{eq:state-feedback-radius}, containment implies $b(x,u)\le\bar b_{\rm sf}(z,v,\ell)$. The first line of the chain therefore also yields
\[
\frac{d}{dt}(\norm p_P-\ell)\le-\rho(\norm p_P-\ell),
\qquad
\norm{p_t}_P-\ell_t
\le e^{-\rho t}\bigl(\norm{p_0}_P-\ell_0\bigr)\le0.
\]
For the explicit Lipschitz propagation~\eqref{eq:state-feedback-lip}, the corresponding chain is instead
\begin{align*}
\frac{d}{dt}(\norm p_P-\ell)
&\stackrel{\eqref{eq:state-feedback-error},\,\eqref{eq:state-feedback-lip}}{\le}
-\rho\norm p_P+b(x,u)
+(\rho-L_{b,K})\ell-b(z,v)\\
&\le-\rho\norm p_P+b(z,v)+L_{b,K}\norm p_P
+(\rho-L_{b,K})\ell-b(z,v)\\
&=-(\rho-L_{b,K})(\norm p_P-\ell),
\end{align*}
where the second line uses the definition of $L_{b,K}$ at $(x,u)=(z+p,v+Kp)$.
An integrating factor gives
$\norm{p_t}_P-\ell_t\le
e^{-(\rho-L_{b,K})t}(\norm{p_0}_P-\ell_0)\le0$.
Hence $\rho-L_{b,K}$ appears for the explicit Lipschitz propagation, whereas the sharper difference inequality with $\rho$ uses the exact supremum.
A locally Lipschitz upper bound on the exact supremum likewise gives a supersolution and preserves containment.
~~~

Simple comment reply:

> Moved scalar comparison to the start and wrote the substitutions as referenced inequality chains. Distinguished the exact-supremum estimate with rho from the explicit Lipschitz propagation with rho-L_{b,K}.

## 10. C015: Update the direct-output proof using the ideal input

Original line(s): **768-771**.

Replace:

~~~latex
The norm estimates hold almost everywhere, with the zero-norm interpretation justified as in Appendix~\ref{app:tracking-bound}. Because $u-v=K(p-e)$, the physical Lipschitz bound gives
\[
b(x,u)\le b(z,v)+(L_x+L_u\kappa_P)\norm p_P+L_u\kappa_P\norm e_P.
\]
~~~

With:

~~~latex
The norm estimates hold almost everywhere, with the zero-norm interpretation justified as in Appendix~\ref{app:tracking-bound}. Using $u_{\rm sf}=v+Kp$ and $u-u_{\rm sf}=-Ke$, the input Lipschitz bound and the definition of $L_{b,K}$ give
\begin{align*}
b(x,u)&\le b(x,u_{\rm sf})+L_u\kappa_P\norm e_P\\
&\le b(z,v)+L_{b,K}\norm p_P+L_u\kappa_P\norm e_P.
\end{align*}
~~~

Simple comment reply:

> Introduced L_{b,K} to bound variation directly along the feedback direction. The previous sum remains a valid choice; a direct computation can be tighter. Updated the corresponding bounds and comparison matrix consistently.

## 11. C015: Update the comparison matrix

Original line(s): **777-778**.

Replace:

~~~latex
-\rho_o+L_u\kappa_P&L_x+L_u\kappa_P\\
\sigma_K+L_u\kappa_P&-\rho+L_x+L_u\kappa_P
~~~

With:

~~~latex
-\rho_o+L_u\kappa_P&L_{b,K}\\
\sigma_K+L_u\kappa_P&-\rho+L_{b,K}
~~~

Simple comment reply:

> Introduced L_{b,K} to bound variation directly along the feedback direction. The previous sum remains a valid choice; a direct computation can be tighter. Updated the corresponding bounds and comparison matrix consistently.

## 12. C036: Name and explain the Metzler comparison matrix

Original line(s): **782-782**.

Replace:

~~~latex
The inequality is componentwise and the off-diagonal entries are nonnegative. The matrix exponential is therefore entrywise nonnegative; variation of constants preserves nonpositive initial error differences. Together with domain containment and continuation, this proves $\norm e_P\le r$ and $\norm{x-z}_P\le\ell$ throughout the interval. The radii remain nonnegative because their vector field is nonnegative on either zero-radius boundary.
~~~

With:

~~~latex
The inequality is componentwise. Denote its constant coefficient matrix by $M$. It is a Metzler matrix, meaning that all off-diagonal entries are nonnegative. For sufficiently large $\mu\ge0$, $M+\mu I$ is entrywise nonnegative, so the exponential power series gives
\[
e^{Mt}=e^{-\mu t}e^{(M+\mu I)t}\ge0,\qquad t\ge0,
\]
entrywise. Variation of constants therefore preserves nonpositive initial error differences. Together with domain containment and continuation, this proves $\norm e_P\le r$ and $\norm{x-z}_P\le\ell$ throughout the interval. The radii remain nonnegative because their vector field is nonnegative on either zero-radius boundary.
~~~

Simple comment reply:

> Named the coefficient matrix as Metzler and added a short explanation of why its exponential is nonnegative, supporting the comparison argument.

## 13. C015: Update the corresponding appendix estimate

Original line(s): **791-791**.

Replace:

~~~latex
b(x,u)\le b(z,v)+L_x\sqrt R+(L_x+L_u\kappa_P)s.
~~~

With:

~~~latex
b(x,u)\le b(z,v)+L_x\sqrt R+L_{b,K}s.
~~~

Simple comment reply:

> Introduced L_{b,K} to bound variation directly along the feedback direction. The previous sum remains a valid choice; a direct computation can be tighter. Updated the corresponding bounds and comparison matrix consistently.

## Open question: C011 — total tracking-error notation

Location: main.tex, line 67, where $p=x-z=e+\delta$ is defined, and its subsequent uses throughout the manuscript.

No replacement is proposed for application yet. Keep $p$ unchanged locally and leave C011 open pending agreement with Johannes.

Suggested comment reply:

> I agree that p could be confused with position. The manuscript already uses epsilon for the scalar constant estimation-error radius from the global observer certificate, so using epsilon for the total tracking-error vector as well could be confusing. Would e_tot = x - z = e + delta be a clearer alternative?
