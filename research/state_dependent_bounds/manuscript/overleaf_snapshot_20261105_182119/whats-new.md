# What is new — Output_CCM_Satyam

Compared with the previous export of this paper.

Since the previous export: 4 thread with new repliess, 4 newly resolveds, 114 new tracked changes.

Short ids like `C012` are the ones in the Markdown from this run. They shift when comments are added above them, so an id here will not match the same comment in an older export.

## 4 threads with new replies

### C028 — main.tex, line 173, § General State-Dependent Tube Bounds > Observer error bo…

Johannes Kohler originally wrote:

> let's try to find a different workd; i think you mean the bound on the model mismatch?

**Satyam Awasthi, 2026-11-05T18:13:44.257000+00:00**

> Replaced observer allowance with error bound and specified that Q_o bounds the additive contribution in the squared estimation-error differential inequality.

### C029 — main.tex, line 189, § General State-Dependent Tube Bounds > Observer error bo…

Satyam Awasthi originally wrote:

> Introduced L_{b,K}

**Satyam Awasthi, 2026-11-05T18:14:31.015000+00:00**

> Numbered the condition defining L_{b,K} and referenced it in the state-feedback, direct output-feedback, and cascaded-bound derivations, including their appendix calculations.

### C023 — main.tex, line 148, § General State-Dependent Tube Bounds > Noisy outputs and…

Johannes Kohler originally wrote:

> so this assumes that B is finitte; where is B defined

**Satyam Awasthi, 2026-11-05T18:17:49.655000+00:00**

> Recalled B as the input Jacobian and referenced its introduction. Added that continuous differentiability of f_0 and compactness of D ensure the supremum is finite.

### C046 — main.tex, line 973, § From Observer LMIs to the Error Inequality

Johannes Kohler originally wrote:

> language

**Satyam Awasthi, 2026-11-05T18:18:47.185000+00:00**

> Simplified the wording.

## 4 comments were marked resolved

- `C014` main.tex, line 68, § Preliminaries > Plant, observer, and nominal prediction, resolved by Satyam Awasthi — I would prefer not to use p as a notation anything else, epsilon? (p is often position)
- `C028` main.tex, line 173, § General State-Dependent Tube Bounds > Observer error bo…, resolved by Satyam Awasthi — let's try to find a different workd; i think you mean the bound on the model mismatch?
- `C029` main.tex, line 189, § General State-Dependent Tube Bounds > Observer error bo…, resolved by Satyam Awasthi — Introduced L_{b,K}
- `C023` main.tex, line 148, § General State-Dependent Tube Bounds > Noisy outputs and…, resolved by Satyam Awasthi — so this assumes that B is finitte; where is B defined

## 114 new tracked changes

- `T001` insertion, Satyam Awasthi, main.tex, line 38, § Introduction — the uncertainty bound
- `T002` deletion, Satyam Awasthi, main.tex, line 38, § Introduction — the uncertainty allowance
- `T003` insertion, Satyam Awasthi, main.tex, line 67, § Preliminaries > Plant, observer, and nominal prediction — e=x-\hat x,\quad \delta=\hat x-z,\quad e_{\mathrm{tot}}=x-z=e+\delta,\\
- `T004` deletion, Satyam Awasthi, main.tex, line 68, § Preliminaries > Plant, observer, and nominal prediction — e=x-\hat x,\quad \delta=\hat x-z,\quad p=x-z=e+\delta,\\
- `T005` insertion, Satyam Awasthi, main.tex, line 71, § Preliminaries > Plant, observer, and nominal prediction — We call $e_{\mathrm{tot}}$ the true-to-nominal, or total, tracking error. The symbol $P$ is distinct from a terminal-cos …
- `T006` deletion, Satyam Awasthi, main.tex, line 71, § Preliminaries > Plant, observer, and nominal prediction — We call $p$ the true-to-nominal, or total, tracking error. The symbol $P$ is distinct from a terminal-cost matrix. Since …
- `T007` insertion, Satyam Awasthi, main.tex, line 73, § Preliminaries > Plant, observer, and nominal prediction — \norm{e_{\mathrm{tot}}}_P\le\sqrt R+s
- `T008` deletion, Satyam Awasthi, main.tex, line 73, § Preliminaries > Plant, observer, and nominal prediction — \norm p_P\le\sqrt R+s
- `T009` insertion, Satyam Awasthi, main.tex, line 94, § General State-Dependent Tube Bounds > State feedback an… — apply $u=v+K e_{\mathrm{tot}}$ and propagate $\dot z=f_0(z,v)$. Let $A=\partial f_0/\partial x$, $B=\partial f_0/\partia …
- `T010` deletion, Satyam Awasthi, main.tex, line 94, § General State-Dependent Tube Bounds > State feedback an… — apply $u=v+Kp$ and propagate $\dot z=f_0(z,v)$. Let $A=\partial f_0/\partial x$, $B=\partial f_0/\partial u$, and suppos …
- `T011` insertion, Satyam Awasthi, main.tex, line 98, § General State-Dependent Tube Bounds > State feedback an… — holds along the state--input segments used in the incremental argument. Integration along $(z+\theta e_{\mathrm{tot}},v+ …
- `T012` deletion, Satyam Awasthi, main.tex, line 98, § General State-Dependent Tube Bounds > State feedback an… — holds along the state--input segments used in the incremental argument. Integration along $(z+\theta p,v+\theta Kp)$ and …
- `T013` insertion, Satyam Awasthi, main.tex, line 100, § General State-Dependent Tube Bounds > State feedback an… — \frac{d}{dt}\norm{e_{\mathrm{tot}}}_P\le-\rho\norm{e_{\mathrm{tot}}}_P+b(x,u).
- `T014` deletion, Satyam Awasthi, main.tex, line 101, § General State-Dependent Tube Bounds > State feedback an… — \frac{d}{dt}\norm p_P\le-\rho\norm p_P+b(x,u).
- `T015` insertion, Satyam Awasthi, main.tex, line 105, § General State-Dependent Tube Bounds > State feedback an… — \begin{equation}\label{eq:b-feedback-lipschitz} \bigl|b(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}})-b(z,v)\bigr| \le L_{b,K …
- `T016` deletion, Satyam Awasthi, main.tex, line 109, § General State-Dependent Tube Bounds > State feedback an… — \[ \bigl|b(z+p,v+Kp)-b(z,v)\bigr| \le L_{b,K}\norm p_P \] for all $(z,v),(z+p,v+Kp)\in\cD$. The choice
- `T017` insertion, Satyam Awasthi, main.tex, line 112, § General State-Dependent Tube Bounds > State feedback an… — For a true-to-nominal radius $\ell\ge0$, define the state-feedback mismatch bound $\bar b_{\rm sf}$ over a tube cross-se …
- `T018` deletion, Satyam Awasthi, main.tex, line 112, § General State-Dependent Tube Bounds > State feedback an… — For a true-to-nominal radius $\ell\ge0$, define the state-feedback mismatch bound $\bar b_{\rm sf}$ over a tube cross-se …
- `T019` insertion, Satyam Awasthi, main.tex, line 115, § General State-Dependent Tube Bounds > State feedback an… — &:=\sup_{\norm{e_{\mathrm{tot}}}_P\le\ell}b(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}}),\label{eq:b-sf}\\
- `T020` deletion, Satyam Awasthi, main.tex, line 116, § General State-Dependent Tube Bounds > State feedback an… — &:=\sup_{\norm p_P\le\ell}b(z+p,v+Kp),\label{eq:b-sf}\\
- `T021` insertion, Satyam Awasthi, main.tex, line 119, § General State-Dependent Tube Bounds > State feedback an… — In the supremum, $e_{\mathrm{tot}}$ ranges over all possible total tracking errors with $\norm{e_{\mathrm{tot}}}_P\le\el …
- `T022` deletion, Satyam Awasthi, main.tex, line 119, § General State-Dependent Tube Bounds > State feedback an… — In the supremum, $p$ ranges over all possible total tracking errors with $\norm p_P\le\ell$. All represented state--inpu …
- `T023` insertion, Satyam Awasthi, main.tex, line 125, § General State-Dependent Tube Bounds > State feedback an… — \norm{e_{\mathrm{tot},0}}_P\le\ell_0\quad\Longrightarrow\quad\norm{e_{\mathrm{tot},t}}_P\le\ell_t
- `T024` deletion, Satyam Awasthi, main.tex, line 126, § General State-Dependent Tube Bounds > State feedback an… — \norm{p_0}_P\le\ell_0\quad\Longrightarrow\quad\norm{p_t}_P\le\ell_t
- `T025` insertion, Satyam Awasthi, main.tex, line 148, § General State-Dependent Tube Bounds > Noisy outputs and… — Define $b_\eta:=\max_{\eta\in\mathcal N}\norm{TLF\eta}_2$. Recall the input Jacobian $B(x,u)=\partial f_0(x,u)/\partial …
- `T026` deletion, Satyam Awasthi, main.tex, line 148, § General State-Dependent Tube Bounds > Noisy outputs and… — Define $b_\eta:=\max_{\eta\in\mathcal N}\norm{TLF\eta}_2$ and assume the following input-sensitivity constant is finite
- `T027` insertion, Satyam Awasthi, main.tex, line 152, § General State-Dependent Tube Bounds > Noisy outputs and… — This finiteness condition holds whenever $\cD$ is compact, since Assumption~\ref{ass:wellposed} makes $B$ continuous. Co …
- `T028` deletion, Satyam Awasthi, main.tex, line 153, § General State-Dependent Tube Bounds > Noisy outputs and… — Compare the implemented input with the ideal state-feedback input $v+Kp$. Their difference is $-Ke$. Thus estimation err …
- `T029` insertion, Satyam Awasthi, main.tex, line 158, § General State-Dependent Tube Bounds > Noisy outputs and… — $u-(v+K e_{\mathrm{tot}})=-Ke$
- `T030` deletion, Satyam Awasthi, main.tex, line 158, § General State-Dependent Tube Bounds > Noisy outputs and… — $u-(v+Kp)=-Ke$
- `T031` insertion, Satyam Awasthi, main.tex, line 169, § General State-Dependent Tube Bounds > Observer error bo… — \subsection{Observer error bounds and cascaded error tubes}\label{sec:general-forcing}
- `T032` deletion, Satyam Awasthi, main.tex, line 170, § General State-Dependent Tube Bounds > Observer error bo… — \subsection{Observer allowances and cascaded error tubes}\label{sec:general-forcing}
- `T033` insertion, Satyam Awasthi, main.tex, line 172, § General State-Dependent Tube Bounds > Observer error bo… — Let $Q_o(x,u)\ge0$ be a locally Lipschitz pointwise error bound for the additive contribution in the following squared e …
- `T034` deletion, Satyam Awasthi, main.tex, line 173, § General State-Dependent Tube Bounds > Observer error bo… — Let $Q_o(x,u)\ge0$ be a locally Lipschitz pointwise observer allowance such that, uniformly over the admissible disturba …
- `T035` insertion, Satyam Awasthi, main.tex, line 189, § General State-Dependent Tube Bounds > Observer error bo… — Select a locally Lipschitz bound $q(z,v,R,s)\ge\bar Q_o(z,v,R,s)$ for the squared estimation-radius dynamics below. For …
- `T036` deletion, Satyam Awasthi, main.tex, line 189, § General State-Dependent Tube Bounds > Observer error bo… — Select a locally Lipschitz bound $q(z,v,R,s)\ge\bar Q_o(z,v,R,s)$ for the squared estimation-radius dynamics below. For …
- `T037` insertion, Satyam Awasthi, main.tex, line 201, § General State-Dependent Tube Bounds > Observer error bo… — Equations~\eqref{eq:pointwise-allowance}--\eqref{eq:forcing-supremum} then yield $\dot V_e\le-\lambda V_e+q$ whenever th …
- `T038` deletion, Satyam Awasthi, main.tex, line 201, § General State-Dependent Tube Bounds > Observer error bo… — Equations~\eqref{eq:pointwise-allowance}--\eqref{eq:forcing-supremum} then yield $\dot V_e\le-\lambda V_e+q$ whenever th …
- `T039` insertion, Satyam Awasthi, main.tex, line 204, § General State-Dependent Tube Bounds > Coupled propagati… — Use the tracking contraction condition~\eqref{eq:tracking-contraction} on the segment joining $(z,v)$ to $(\hat x,v+K(\h …
- `T040` deletion, Satyam Awasthi, main.tex, line 204, § General State-Dependent Tube Bounds > Coupled propagati… — Use the tracking contraction condition~\eqref{eq:tracking-contraction} on the segment joining $(z,v)$ to $(\hat x,v+K(\h …
- `T041` insertion, Satyam Awasthi, main.tex, line 231, § General State-Dependent Tube Bounds > Coupled propagati… — error bound
- `T042` deletion, Satyam Awasthi, main.tex, line 231, § General State-Dependent Tube Bounds > Coupled propagati… — allowance
- `T043` insertion, Satyam Awasthi, main.tex, line 282, § Robust Output-Feedback MPC — error bound
- `T044` deletion, Satyam Awasthi, main.tex, line 282, § Robust Output-Feedback MPC — allowance
- `T045` insertion, Satyam Awasthi, main.tex, line 444, § Reusing a Global Observer Certificate > Global baseline… — error bound
- `T046` deletion, Satyam Awasthi, main.tex, line 444, § Reusing a Global Observer Certificate > Global baseline… — allowance
- `T047` insertion, Satyam Awasthi, main.tex, line 464, § Reusing a Global Observer Certificate > Global baseline… — Adding the two envelope inequalities and the dynamics LMI cancels the auxiliary matrix terms $W$ and $H$. Evaluating the …
- `T048` deletion, Satyam Awasthi, main.tex, line 464, § Reusing a Global Observer Certificate > Global baseline… — Adding the two envelope inequalities and the dynamics LMI cancels $W,H$. Evaluating the resulting quadratic form at $[Pe …
- `T049` insertion, Satyam Awasthi, main.tex, line 482, § Reusing a Global Observer Certificate > Local process-e… — error bound
- `T050` deletion, Satyam Awasthi, main.tex, line 482, § Reusing a Global Observer Certificate > Local process-e… — allowance
- `T051` insertion, Satyam Awasthi, main.tex, line 568, § Reusing a Global Observer Certificate > Local process-e… — error bound
- `T052` deletion, Satyam Awasthi, main.tex, line 568, § Reusing a Global Observer Certificate > Local process-e… — allowance
- `T053` insertion, Satyam Awasthi, main.tex, line 597, § Reusing a Global Observer Certificate > Velocity-Depend… — error bound
- `T054` deletion, Satyam Awasthi, main.tex, line 597, § Reusing a Global Observer Certificate > Velocity-Depend… — allowance
- `T055` insertion, Satyam Awasthi, main.tex, line 629, § Numerical Illustration: Falcon Model > Prescribed local… — error bound
- `T056` deletion, Satyam Awasthi, main.tex, line 629, § Numerical Illustration: Falcon Model > Prescribed local… — allowance
- `T057` insertion, Satyam Awasthi, main.tex, line 644, § Numerical Illustration: Falcon Model > Prescribed local… — bound
- `T058` deletion, Satyam Awasthi, main.tex, line 644, § Numerical Illustration: Falcon Model > Prescribed local… — allowance
- `T059` insertion, Satyam Awasthi, main.tex, line 685, § Conclusion — bound
- `T060` deletion, Satyam Awasthi, main.tex, line 685, § Conclusion — allowance
- `T061` insertion, Satyam Awasthi, main.tex, line 685, § Conclusion — error bound
- `T062` deletion, Satyam Awasthi, main.tex, line 685, § Conclusion — allowance
- `T063` insertion, Satyam Awasthi, main.tex, line 714, § State-Feedback and Output-Feedback Propagation > State-… — With $e_{\mathrm{tot}}=x-z$ and $u=v+K e_{\mathrm{tot}}$, subtracting the nominal dynamics gives
- `T064` deletion, Satyam Awasthi, main.tex, line 715, § State-Feedback and Output-Feedback Propagation > State-… — With $p=x-z$ and $u=v+Kp$, subtracting the nominal dynamics gives
- `T065` insertion, Satyam Awasthi, main.tex, line 716, § State-Feedback and Output-Feedback Propagation > State-… — \dot e_{\mathrm{tot}}=f_0(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}})-f_0(z,v)+d=\bar A_K e_{\mathrm{tot}}+d,
- `T066` deletion, Satyam Awasthi, main.tex, line 717, § State-Feedback and Output-Feedback Propagation > State-… — \dot p=f_0(z+p,v+Kp)-f_0(z,v)+d=\bar A_Kp+d,
- `T067` insertion, Satyam Awasthi, main.tex, line 720, § State-Feedback and Output-Feedback Propagation > State-… — \bar A_K=\int_0^1\bigl[A(z+\theta e_{\mathrm{tot}},v+\theta K e_{\mathrm{tot}}) +B(z+\theta e_{\mathrm{tot}},v+\theta K …
- `T068` deletion, Satyam Awasthi, main.tex, line 721, § State-Feedback and Output-Feedback Propagation > State-… — \bar A_K=\int_0^1\bigl[A(z+\theta p,v+\theta Kp) +B(z+\theta p,v+\theta Kp)K\bigr]d\theta.
- `T069` insertion, Satyam Awasthi, main.tex, line 727, § State-Feedback and Output-Feedback Propagation > State-… — For $e_{\mathrm{tot}}\ne0$, constant $P$, Cauchy--Schwarz, and the physical bound give
- `T070` deletion, Satyam Awasthi, main.tex, line 728, § State-Feedback and Output-Feedback Propagation > State-… — For $p\ne0$, constant $P$, Cauchy--Schwarz, and the physical bound give
- `T071` insertion, Satyam Awasthi, main.tex, line 729, § State-Feedback and Output-Feedback Propagation > State-… — \frac{d}{dt}\norm{e_{\mathrm{tot}}}_P &=\frac{e_{\mathrm{tot}}^\top P\bar A_K e_{\mathrm{tot}}+e_{\mathrm{tot}}^\top Pd} …
- `T072` deletion, Satyam Awasthi, main.tex, line 732, § State-Feedback and Output-Feedback Propagation > State-… — \frac{d}{dt}\norm p_P &=\frac{p^\top P\bar A_Kp+p^\top Pd}{\norm p_P}\\ &\le-\rho\norm p_P+\norm d_P \le-\rho\norm p_P+b …
- `T073` insertion, Satyam Awasthi, main.tex, line 743, § State-Feedback and Output-Feedback Propagation > State-… — \frac{d}{dt}(\norm{e_{\mathrm{tot}}}_P-\ell)
- `T074` deletion, Satyam Awasthi, main.tex, line 744, § State-Feedback and Output-Feedback Propagation > State-… — \frac{d}{dt}(\norm p_P-\ell)
- `T075` insertion, Satyam Awasthi, main.tex, line 745, § State-Feedback and Output-Feedback Propagation > State-… — -\rho(\norm{e_{\mathrm{tot}}}_P-\ell)+b(x,u)-\bar b_{\rm sf}(z,v,\ell)\\
- `T076` deletion, Satyam Awasthi, main.tex, line 746, § State-Feedback and Output-Feedback Propagation > State-… — -\rho(\norm p_P-\ell)+b(x,u)-\bar b_{\rm sf}(z,v,\ell)\\
- `T077` insertion, Satyam Awasthi, main.tex, line 747, § State-Feedback and Output-Feedback Propagation > State-… — -\rho(\norm{e_{\mathrm{tot}}}_P-\ell) +\bar b_{\rm sf}(z,v,\norm{e_{\mathrm{tot}}}_P)-\bar b_{\rm sf}(z,v,\ell)\\ &=f_\e …
- `T078` deletion, Satyam Awasthi, main.tex, line 749, § State-Feedback and Output-Feedback Propagation > State-… — -\rho(\norm p_P-\ell) +\bar b_{\rm sf}(z,v,\norm p_P)-\bar b_{\rm sf}(z,v,\ell)\\ &=f_\ell(t,\norm p_P)-f_\ell(t,\ell).
- `T079` insertion, Satyam Awasthi, main.tex, line 751, § State-Feedback and Output-Feedback Propagation > State-… — Thus $\frac{d}{dt}\norm{e_{\mathrm{tot},t}}_P\le f_\ell(t,\norm{e_{\mathrm{tot},t}}_P)$ and
- `T080` deletion, Satyam Awasthi, main.tex, line 752, § State-Feedback and Output-Feedback Propagation > State-… — Thus $\frac{d}{dt}\norm{p_t}_P\le f_\ell(t,\norm{p_t}_P)$ and
- `T081` insertion, Satyam Awasthi, main.tex, line 753, § State-Feedback and Output-Feedback Propagation > State-… — $\norm{e_{\mathrm{tot},0}}_P\le\ell_0$, yields $\norm{e_{\mathrm{tot},t}}_P\le\ell_t$.
- `T082` deletion, Satyam Awasthi, main.tex, line 754, § State-Feedback and Output-Feedback Propagation > State-… — $\norm{p_0}_P\le\ell_0$, yields $\norm{p_t}_P\le\ell_t$.
- `T083` insertion, Satyam Awasthi, main.tex, line 758, § State-Feedback and Output-Feedback Propagation > State-… — \frac{d}{dt}(\norm{e_{\mathrm{tot}}}_P-\ell)\le-\rho(\norm{e_{\mathrm{tot}}}_P-\ell),
- `T084` deletion, Satyam Awasthi, main.tex, line 759, § State-Feedback and Output-Feedback Propagation > State-… — \frac{d}{dt}(\norm p_P-\ell)\le-\rho(\norm p_P-\ell),
- `T085` insertion, Satyam Awasthi, main.tex, line 760, § State-Feedback and Output-Feedback Propagation > State-… — \norm{e_{\mathrm{tot},t}}_P-\ell_t \le e^{-\rho t}\bigl(\norm{e_{\mathrm{tot},0}}_P-\ell_0\bigr)\le0.
- `T086` deletion, Satyam Awasthi, main.tex, line 761, § State-Feedback and Output-Feedback Propagation > State-… — \norm{p_t}_P-\ell_t \le e^{-\rho t}\bigl(\norm{p_0}_P-\ell_0\bigr)\le0.
- `T087` insertion, Satyam Awasthi, main.tex, line 765, § State-Feedback and Output-Feedback Propagation > State-… — \frac{d}{dt}(\norm{e_{\mathrm{tot}}}_P-\ell)
- `T088` deletion, Satyam Awasthi, main.tex, line 766, § State-Feedback and Output-Feedback Propagation > State-… — \frac{d}{dt}(\norm p_P-\ell)
- `T089` insertion, Satyam Awasthi, main.tex, line 767, § State-Feedback and Output-Feedback Propagation > State-… — -\rho\norm{e_{\mathrm{tot}}}_P+b(x,u)
- `T090` deletion, Satyam Awasthi, main.tex, line 768, § State-Feedback and Output-Feedback Propagation > State-… — -\rho\norm p_P+b(x,u)
- `T091` insertion, Satyam Awasthi, main.tex, line 769, § State-Feedback and Output-Feedback Propagation > State-… — &\le-\rho\norm{e_{\mathrm{tot}}}_P+b(z,v)+L_{b,K}\norm{e_{\mathrm{tot}}}_P
- `T092` deletion, Satyam Awasthi, main.tex, line 770, § State-Feedback and Output-Feedback Propagation > State-… — &\le-\rho\norm p_P+b(z,v)+L_{b,K}\norm p_P
- `T093` insertion, Satyam Awasthi, main.tex, line 771, § State-Feedback and Output-Feedback Propagation > State-… — &=-(\rho-L_{b,K})(\norm{e_{\mathrm{tot}}}_P-\ell),
- `T094` deletion, Satyam Awasthi, main.tex, line 772, § State-Feedback and Output-Feedback Propagation > State-… — &=-(\rho-L_{b,K})(\norm p_P-\ell),
- `T095` insertion, Satyam Awasthi, main.tex, line 773, § State-Feedback and Output-Feedback Propagation > State-… — where the second inequality uses~\eqref{eq:b-feedback-lipschitz} at $(x,u)=(z+e_{\mathrm{tot}},v+K e_{\mathrm{tot}})$.
- `T096` deletion, Satyam Awasthi, main.tex, line 774, § State-Feedback and Output-Feedback Propagation > State-… — where the second line uses the definition of $L_{b,K}$ at $(x,u)=(z+p,v+Kp)$.
- `T097` insertion, Satyam Awasthi, main.tex, line 775, § State-Feedback and Output-Feedback Propagation > State-… — $\norm{e_{\mathrm{tot},t}}_P-\ell_t\le e^{-(\rho-L_{b,K})t}(\norm{e_{\mathrm{tot},0}}_P-\ell_0)\le0$.
- `T098` deletion, Satyam Awasthi, main.tex, line 776, § State-Feedback and Output-Feedback Propagation > State-… — $\norm{p_t}_P-\ell_t\le e^{-(\rho-L_{b,K})t}(\norm{p_0}_P-\ell_0)\le0$.
- `T099` insertion, Satyam Awasthi, main.tex, line 781, § State-Feedback and Output-Feedback Propagation > Paths… — Using the total tracking error $e_{\mathrm{tot}}$, define the ideal state-feedback input $u_{\rm sf}=v+K e_{\mathrm{tot} …
- `T100` deletion, Satyam Awasthi, main.tex, line 781, § State-Feedback and Output-Feedback Propagation > Paths… — Using the total tracking error $p$, define the ideal state-feedback input $u_{\rm sf}=v+Kp$. The direct output-feedback …
- `T101` insertion, Satyam Awasthi, main.tex, line 785, § State-Feedback and Output-Feedback Propagation > Paths… — \dot e_{\mathrm{tot}}=f_0(x,u_{\rm sf})-f_0(z,v)
- `T102` deletion, Satyam Awasthi, main.tex, line 786, § State-Feedback and Output-Feedback Propagation > Paths… — \dot p=f_0(x,u_{\rm sf})-f_0(z,v)
- `T103` insertion, Satyam Awasthi, main.tex, line 796, § State-Feedback and Output-Feedback Propagation > Paths… — \frac{d}{dt}\norm{e_{\mathrm{tot}}}_P&\le-\rho\norm{e_{\mathrm{tot}}}_P+b(x,u)+\sigma_K\norm e_P.
- `T104` deletion, Satyam Awasthi, main.tex, line 797, § State-Feedback and Output-Feedback Propagation > Paths… — \frac{d}{dt}\norm p_P&\le-\rho\norm p_P+b(x,u)+\sigma_K\norm e_P.
- `T105` insertion, Satyam Awasthi, main.tex, line 798, § State-Feedback and Output-Feedback Propagation > Paths… — The norm estimates hold almost everywhere, with the zero-norm interpretation justified as in Appendix~\ref{app:tracking- …
- `T106` deletion, Satyam Awasthi, main.tex, line 799, § State-Feedback and Output-Feedback Propagation > Paths… — The norm estimates hold almost everywhere, with the zero-norm interpretation justified as in Appendix~\ref{app:tracking- …
- `T107` insertion, Satyam Awasthi, main.tex, line 801, § State-Feedback and Output-Feedback Propagation > Paths… — &\le b(z,v)+L_{b,K}\norm{e_{\mathrm{tot}}}_P+L_u\kappa_P\norm e_P.
- `T108` deletion, Satyam Awasthi, main.tex, line 802, § State-Feedback and Output-Feedback Propagation > Paths… — &\le b(z,v)+L_{b,K}\norm p_P+L_u\kappa_P\norm e_P.
- `T109` insertion, Satyam Awasthi, main.tex, line 804, § State-Feedback and Output-Feedback Propagation > Paths… — Set $a=\norm e_P$ and $c=\norm{e_{\mathrm{tot}}}_P$ within this proof. Subtract~\eqref{eq:direct-radii} to obtain
- `T110` deletion, Satyam Awasthi, main.tex, line 805, § State-Feedback and Output-Feedback Propagation > Paths… — Set $a=\norm e_P$ and $c=\norm p_P$ within this proof. Subtract~\eqref{eq:direct-radii} to obtain
- `T111` insertion, Satyam Awasthi, main.tex, line 820, § State-Feedback and Output-Feedback Propagation > Physic… — \paragraph{Physical bounds to squared-error bounds.}
- `T112` deletion, Satyam Awasthi, main.tex, line 821, § State-Feedback and Output-Feedback Propagation > Physic… — \paragraph{Physical bounds to squared-error allowances.}
- `T113` insertion, Satyam Awasthi, main.tex, line 825, § State-Feedback and Output-Feedback Propagation > Physic… — For $0<\alpha<2\rho_o$, the inequality $2ab\le\alpha a^2+b^2/\alpha$ proves~\eqref{eq:young-allowance}. In the cascaded …
- `T114` deletion, Satyam Awasthi, main.tex, line 826, § State-Feedback and Output-Feedback Propagation > Physic… — For $0<\alpha<2\rho_o$, the inequality $2ab\le\alpha a^2+b^2/\alpha$ proves~\eqref{eq:young-allowance}. In the cascaded …
