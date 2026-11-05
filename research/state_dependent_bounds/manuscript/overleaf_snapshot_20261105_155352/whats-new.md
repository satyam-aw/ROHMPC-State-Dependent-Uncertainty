# What is new — Output_CCM_Satyam

Compared with the previous export of this paper.

Since the previous export: 3 new comments, 23 thread with new repliess, 20 newly resolveds, 58 new tracked changes.

Short ids like `C012` are the ones in the Markdown from this run. They shift when comments are added above them, so an id here will not match the same comment in an older export.

## 3 new comments

### C018 — main.tex, line 129, § General State-Dependent Tube Bounds > State feedback an…

Satyam Awasthi, 2026-11-05T15:26:06.508000+00:00

On: **\dot\ell=-(\rho-L_{b,K})\ell+b(z,v).**

> Introduced L_{b,K} to bound variation directly along the feedback direction.

### C024 — main.tex, line 188, § General State-Dependent Tube Bounds > Observer allowanc…

Satyam Awasthi, 2026-11-05T15:43:26.687000+00:00

On: **Select a locally Lipschitz b**

> Introduced L_{b,K}

### C039 — main.tex, line 826, § State-Feedback and Output-Feedback Propagation > Physic…

Satyam Awasthi, 2026-11-05T15:50:48.587000+00:00

On: **b(x,u)\le b(z,v)+L_x\sqrt R+L_{b,K}s.**

> Introduced L_{b,K}

## 23 threads with new replies

### C005 — main.tex, line 50, § Preliminaries > Plant, observer, and nominal prediction

Johannes Kohler originally wrote:

> can you remind me why we can do state-dependent error in dynamics
> but only linear output equations?
> just that i know
> if restriction is not needed; of course nicer if we can do
> h(x), \eta\in N(x,u)
> not …

**Satyam Awasthi, 2026-11-05T15:04:44.457000+00:00**

> Yes we can allow state-dependent measurement noise too.  I kept the measurement-noise set fixed to reuse the existing noise certificate. Would you prefer allowing state-dependent measurement noise in the general formulation, while retaining constant noise in the Falcon illustration?

### C001 — main.tex, line 40, § Introduction

Johannes Kohler originally wrote:

> what does that mean? you mean we optimize the initial state?

**Satyam Awasthi, 2026-11-05T10:38:25.009000+00:00**

> Yes,the initial nominal state is an optimization variable. I replaced “free-center” with this explicit description in the introduction and the later remark.

### C006 — main.tex, line 55, § Preliminaries > Plant, observer, and nominal prediction

Johannes Kohler originally wrote:

> i guess with this you want to say that D(x,u) is centerd around zero, wlog?

**Satyam Awasthi, 2026-11-05T11:03:42.105000+00:00**

> Yes, I intended that a known systematic bias can be absorbed into the nominal model. However, the general disturbance set need not be centered or symmetric. I removed the sentence to avoid suggesting that this is an additional assumption of the general formulation.

### C007 — main.tex, line 55, § Preliminaries > Plant, observer, and nominal prediction

Johannes Kohler originally wrote:

> is T a cholesky decomposition, please specify

**Satyam Awasthi, 2026-11-05T11:07:25.983000+00:00**

> Specified that T is the upper-triangular Cholesky factor of P

### C008 — main.tex, line 60, § Preliminaries > Plant, observer, and nominal prediction

Johannes Kohler originally wrote:

> not mathematically specified
> what is the domain
> which neighborhood
>
> either just assume it's lipschitz
> or be precise where

**Satyam Awasthi, 2026-11-05T11:11:29.824000+00:00**

> Defined  D explicitly and stated the domain of  b. The separate inequality specifying (L_x,L_u) now explicitly applies to pairs in  D.

### C010 — main.tex, line 63, § Preliminaries > Plant, observer, and nominal prediction

Johannes Kohler originally wrote:

> uncommon wording
> you mean that the disturbance is independent of the input?
> or only state-dependent

**Satyam Awasthi, 2026-11-05T11:17:38.430000+00:00**

> input-independent -- added clearer wording.

### C011 — main.tex, line 67, § Preliminaries > Plant, observer, and nominal prediction

Johannes Kohler originally wrote:

> I would prefer not to use p as a notation
> anything else, epsilon?
> (p is often position)

**Satyam Awasthi, 2026-11-05T15:39:53.317000+00:00**

> Agreed that p could be confused with position. We already use epsilon for the scalar constant estimation-error radius, so using it for the total tracking-error vector could be confusing. Would e_{tot}=x-z=e+\delta be a clearer alternative?

### C014 — main.tex, line 89, § Preliminaries > Well-posedness

Johannes Kohler originally wrote:

> put reference of equations here

**Satyam Awasthi, 2026-11-05T11:18:43.791000+00:00**

> added

### C015 — main.tex, line 118, § General State-Dependent Tube Bounds > State feedback an…

Johannes Kohler originally wrote:

> this is correct;
> for later implementation
> It's better if we define a constant for this
> and we can directly compute this constant tightly;
> depending on b(x,u)
> so this is correct; but if we have b, dire …

**Satyam Awasthi, 2026-11-05T15:22:03.354000+00:00**

> Introduced L_{b,K} to bound variation directly along the feedback direction.

### C016 — main.tex, line 119, § General State-Dependent Tube Bounds > State feedback an…

Johannes Kohler originally wrote:

> first didn't get what this entnece measn
> you are just saying that (III.4) provides an upper bound based on Lipschitz?
> this is easier to follow if you reference the relevant equations

**Satyam Awasthi, 2026-11-05T13:22:31.635000+00:00**

> Added explicit references to the supremum definition and its Lipschitz upper bound. And clarified this expression can replace the supremum in the radius dynamics.

### C017 — main.tex, line 121, § General State-Dependent Tube Bounds > State feedback an…

Johannes Kohler originally wrote:

> initial condition was stated twice

**Satyam Awasthi, 2026-11-05T12:09:34.501000+00:00**

> 👍

### C033 — main.tex, line 777, § State-Feedback and Output-Feedback Propagation > State-…

Johannes Kohler originally wrote:

> it feels correct;
> but it's hard to see
>
> can you reshuffle the equations so that it's one chain
>
> so, start with
>
> d/dt(|p|-\ell)\leq
>
> use \stackrel{\eqref{}} to highlight which equations you plug in
>
> I …

**Satyam Awasthi, 2026-11-05T15:46:59.706000+00:00**

> Moved scalar comparison to the start and wrote the substitutions as referenced inequality chains. Distinguished the exact-supremum estimate with rho from the explicit Lipschitz propagation with rho-L_{b,K}.

### C035 — main.tex, line 780, § State-Feedback and Output-Feedback Propagation > Paths…

Johannes Kohler originally wrote:

> ?

**Satyam Awasthi, 2026-11-05T13:25:29.005000+00:00**

> Replaced “virtual” with “ideal state-feedback input” for clarity

### C037 — main.tex, line 791, § State-Feedback and Output-Feedback Propagation > Paths…

Johannes Kohler originally wrote:

> please reference somewhere here the equation on sigma_K

**Satyam Awasthi, 2026-11-05T14:08:21.496000+00:00**

> Added the reference to the definition of  sigma_K

### C019 — main.tex, line 150, § General State-Dependent Tube Bounds > Noisy outputs and…

Johannes Kohler originally wrote:

> why not just setting it equal?

**Satyam Awasthi, 2026-11-05T12:13:43.195000+00:00**

> Defined  sigma_K equal to the supremum and stated its finiteness explicitly.

### C038 — main.tex, line 818, § State-Feedback and Output-Feedback Propagation > Physic…

Johannes Kohler originally wrote:

> true, i think we call it a 
> "Metzler matrix"

**Satyam Awasthi, 2026-11-05T15:49:47.281000+00:00**

> Named the coefficient matrix as Metzler and added a short explanation of why its exponential is nonnegative, supporting the comparison argument.

### C020 — main.tex, line 152, § General State-Dependent Tube Bounds > Noisy outputs and…

Johannes Kohler originally wrote:

> ?

**Satyam Awasthi, 2026-11-05T12:35:42.272000+00:00**

> Replaced “explicit mismatch allowance” with a description of B_dir as an upper bound on the process-disturbance magnitude over the error cross-section.

### C021 — main.tex, line 157, § General State-Dependent Tube Bounds > Noisy outputs and…

Johannes Kohler originally wrote:

> there is not uncertainty in the applied input
> there is a different between the applied input and the ideal state-feedback input

**Satyam Awasthi, 2026-11-05T12:37:04.913000+00:00**

> Corrected this: the applied input is known. The additional term bounds the effect of its difference from the ideal state-feedback input.

### C023 — main.tex, line 171, § General State-Dependent Tube Bounds > Observer allowanc…

Johannes Kohler originally wrote:

> let's try to find a different workd; i think you mean the bound on the model mismatch?

**Satyam Awasthi, 2026-11-05T13:12:54.514000+00:00**

> Agreed, observer allowance is a little vague and imprecise. What I exactly mean here, by Q is the additive contribution in the squared estimation-error differential inequality.  Would “estimation-error growth bound” be clearer?

### C026 — main.tex, line 223, § General State-Dependent Tube Bounds > Coupled propagati…

Johannes Kohler originally wrote:

> please refernece na equation, otherwise not clear

**Satyam Awasthi, 2026-11-05T15:45:02.580000+00:00**

> Replaced 'the mismatch model is valid' with the explicit disturbance-bound requirement and its equation reference.

### C027 — main.tex, line 223, § General State-Dependent Tube Bounds > Coupled propagati…

Johannes Kohler originally wrote:

> ?

**Satyam Awasthi, 2026-11-05T15:45:06.635000+00:00**

> added

### C040 — main.tex, line 971, § From Observer LMIs to the Error Inequality

Johannes Kohler originally wrote:

> ? cancel in what way

**Satyam Awasthi, 2026-11-05T14:12:13.110000+00:00**

> The envelope inequalities contribute  -W-H, while the dynamics LMI contributes +W+H.

### C032 — main.tex, line 662, Figure 1

Johannes Kohler originally wrote:

> looks ok, would be a bit more convincing if the state-dependent part is larger
> i.e., i see the difference, but the difference is like 5% up to
>
> fo rother mechanical problems, most of the model error i …

**Johannes Kohler, 2026-10-30T16:53:53.950000+00:00**

> Example of other applicaitons where state difference was significant:
> Figure 3 in this paper shows experimental evidence
> https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9006856
>
> The sasfi paper shows numerical comparisons in example
>
> and this paper shows for ABB robots, Figure 3 (flexible = state-dependent, rigid = global)
> https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11595237

## 20 comments were marked resolved

- `C001` main.tex, line 40, § Introduction, resolved by Satyam Awasthi — what does that mean? you mean we optimize the initial state?
- `C002` main.tex, line 40, § Introduction, resolved by Satyam Awasthi — ?
- `C006` main.tex, line 55, § Preliminaries > Plant, observer, and nominal prediction, resolved by Johannes Kohler — i guess with this you want to say that D(x,u) is centerd around zero, wlog?
- `C007` main.tex, line 55, § Preliminaries > Plant, observer, and nominal prediction, resolved by Satyam Awasthi — is T a cholesky decomposition, please specify
- `C008` main.tex, line 60, § Preliminaries > Plant, observer, and nominal prediction, resolved by Satyam Awasthi — not mathematically specified what is the domain which neighborhood either just assume it's lipschitz or be precise where
- `C009` main.tex, line 60, § Preliminaries > Plant, observer, and nominal prediction, resolved by Satyam Awasthi — agree, not sure why this is highlighted here
- `C010` main.tex, line 63, § Preliminaries > Plant, observer, and nominal prediction, resolved by Satyam Awasthi — uncommon wording you mean that the disturbance is independent of the input? or only state-dependent
- `C014` main.tex, line 89, § Preliminaries > Well-posedness, resolved by Satyam Awasthi — put reference of equations here
- `C015` main.tex, line 118, § General State-Dependent Tube Bounds > State feedback an…, resolved by Satyam Awasthi — this is correct; for later implementation It's better if we define a constant for this and we can directly compute this constant tightly; depending on b(x,u) so …
- `C016` main.tex, line 119, § General State-Dependent Tube Bounds > State feedback an…, resolved by Satyam Awasthi — first didn't get what this entnece measn you are just saying that (III.4) provides an upper bound based on Lipschitz? this is easier to follow if you reference …
- `C017` main.tex, line 121, § General State-Dependent Tube Bounds > State feedback an…, resolved by Satyam Awasthi — initial condition was stated twice
- `C033` main.tex, line 777, § State-Feedback and Output-Feedback Propagation > State-…, resolved by Satyam Awasthi — it feels correct; but it's hard to see can you reshuffle the equations so that it's one chain so, start with d/dt(|p|-\ell)\leq use \stackrel{\eqref{}} to highl …
- `C035` main.tex, line 780, § State-Feedback and Output-Feedback Propagation > Paths…, resolved by Satyam Awasthi — ?
- `C037` main.tex, line 791, § State-Feedback and Output-Feedback Propagation > Paths…, resolved by Satyam Awasthi — please reference somewhere here the equation on sigma_K
- `C019` main.tex, line 150, § General State-Dependent Tube Bounds > Noisy outputs and…, resolved by Satyam Awasthi — why not just setting it equal?
- `C020` main.tex, line 152, § General State-Dependent Tube Bounds > Noisy outputs and…, resolved by Satyam Awasthi — ?
- `C021` main.tex, line 157, § General State-Dependent Tube Bounds > Noisy outputs and…, resolved by Satyam Awasthi — there is not uncertainty in the applied input there is a different between the applied input and the ideal state-feedback input
- `C026` main.tex, line 223, § General State-Dependent Tube Bounds > Coupled propagati…, resolved by Satyam Awasthi — please refernece na equation, otherwise not clear
- `C027` main.tex, line 223, § General State-Dependent Tube Bounds > Coupled propagati…, resolved by Satyam Awasthi — ?
- `C040` main.tex, line 971, § From Observer LMIs to the Error Inequality, resolved by Satyam Awasthi — ? cancel in what way

## 58 new tracked changes

- `T001` insertion, Satyam Awasthi, main.tex, line 40, § Introduction — the MPC formulation of K\"ohler et al.~\cite{kohler2021}, in which the initial nominal state is optimized;
- `T002` deletion, Satyam Awasthi, main.tex, line 40, § Introduction — the free-center architecture of K\"ohler et al.~\cite{kohler2021};
- `T003` insertion, Satyam Awasthi, main.tex, line 40, § Introduction — a tractable bound on the disturbance contribution to the estimation error
- `T004` deletion, Satyam Awasthi, main.tex, line 40, § Introduction — a tractable observer allowance
- `T005` deletion, Satyam Awasthi, main.tex, line 55, § Preliminaries > Plant, observer, and nominal prediction — The nominal model $f_0$ includes any identified constant bias.
- `T006` insertion, Satyam Awasthi, main.tex, line 55, § Preliminaries > Plant, observer, and nominal prediction — with $X=P^{-1}$. Let $T$ be the upper-triangular Cholesky factor of $P$, so $T^\top T=P$
- `T007` deletion, Satyam Awasthi, main.tex, line 55, § Preliminaries > Plant, observer, and nominal prediction — with $X=P^{-1}$ and $T^\top T=P$
- `T008` insertion, Satyam Awasthi, main.tex, line 55, § Preliminaries > Plant, observer, and nominal prediction — Let~$\cD\subseteq\R^n\times\R^{n_u}$ be the operating state--input domain. Assume a known locally Lipschitz function $b: …
- `T009` deletion, Satyam Awasthi, main.tex, line 55, § Preliminaries > Plant, observer, and nominal prediction — On the operating state--input domain $\cD$, assume a known nonnegative bound
- `T010` insertion, Satyam Awasthi, main.tex, line 59, § Preliminaries > Plant, observer, and nominal prediction — When explicit Lipschitz enclosures are used, choose $L_x,L_u\ge0$ such that, for all $(x,u),(z,v)\in\cD$,
- `T011` deletion, Satyam Awasthi, main.tex, line 60, § Preliminaries > Plant, observer, and nominal prediction — The envelope $b(x,u)$ is assumed locally Lipschitz in the state and input on a neighborhood of the domain; individual ad …
- `T012` insertion, Satyam Awasthi, main.tex, line 63, § Preliminaries > Plant, observer, and nominal prediction — Input-independent disturbance bounds are written as $b(x)$.
- `T013` deletion, Satyam Awasthi, main.tex, line 63, § Preliminaries > Plant, observer, and nominal prediction — State-only uncertainty is obtained by omitting the input dependence.
- `T014` insertion, Satyam Awasthi, main.tex, line 82, § Preliminaries > Plant, observer, and nominal prediction — Process disturbance enters the estimation error directly. It influences observer-to-nominal tracking indirectly through …
- `T015` deletion, Satyam Awasthi, main.tex, line 84, § Preliminaries > Plant, observer, and nominal prediction — Process disturbance enters the estimation error directly. It influences observer-to-nominal tracking indirectly through …
- `T016` insertion, Satyam Awasthi, main.tex, line 89, § Preliminaries > Well-posedness — the plant, observer, and nominal dynamics~\eqref{eq:system} admit
- `T017` deletion, Satyam Awasthi, main.tex, line 89, § Preliminaries > Well-posedness — the plant, observer, and nominal dynamics admit
- `T018` insertion, Satyam Awasthi, main.tex, line 104, § General State-Dependent Tube Bounds > State feedback an… — Put $\kappa_P=\norm{KT^{-1}}_2$. Choose a feedback-direction Lipschitz constant $L_{b,K}\ge0$ satisfying \[ \bigl|b(z+p, …
- `T019` deletion, Satyam Awasthi, main.tex, line 118, § General State-Dependent Tube Bounds > State feedback an… — Put $\kappa_P=\norm{KT^{-1}}_2$. For a true-to-nominal radius $\ell\ge0$, define the state-feedback mismatch bound $\bar …
- `T020` insertion, Satyam Awasthi, main.tex, line 119, § General State-Dependent Tube Bounds > State feedback an… — In the radius dynamics below, the supremum~\eqref{eq:b-sf} can be replaced by a locally Lipschitz upper bound, such as t …
- `T021` deletion, Satyam Awasthi, main.tex, line 119, § General State-Dependent Tube Bounds > State feedback an… — It may be replaced by a locally Lipschitz function that upper-bounds it for every admissible $(z,v,\ell)$.
- `T022` deletion, Satyam Awasthi, main.tex, line 121, § General State-Dependent Tube Bounds > State feedback an… — ,
- `T023` insertion, Satyam Awasthi, main.tex, line 129, § General State-Dependent Tube Bounds > State feedback an… — \dot\ell=-(\rho-L_{b,K})\ell+b(z,v).
- `T024` deletion, Satyam Awasthi, main.tex, line 129, § General State-Dependent Tube Bounds > State feedback an… — \dot\ell=-(\rho-L_x-L_u\kappa_P)\ell+b(z,v).
- `T025` insertion, Satyam Awasthi, main.tex, line 131, § General State-Dependent Tube Bounds > State feedback an… — Positivity of $\rho-L_{b,K}$ is not needed
- `T026` deletion, Satyam Awasthi, main.tex, line 131, § General State-Dependent Tube Bounds > State feedback an… — Positivity of $\rho-L_x-L_u\kappa_P$ is not needed
- `T027` insertion, Satyam Awasthi, main.tex, line 148, § General State-Dependent Tube Bounds > Noisy outputs and… — Define $b_\eta:=\max_{\eta\in\mathcal N}\norm{TLF\eta}_2$ and assume the following input-sensitivity constant is finite: …
- `T028` deletion, Satyam Awasthi, main.tex, line 150, § General State-Dependent Tube Bounds > Noisy outputs and… — Define $b_\eta:=\max_{\eta\in\mathcal N}\norm{TLF\eta}_2$ and choose a finite \begin{equation}\label{eq:input-estimation …
- `T029` insertion, Satyam Awasthi, main.tex, line 152, § General State-Dependent Tube Bounds > Noisy outputs and… — Compare the implemented input with the ideal state-feedback input $v+Kp$. Their difference is $-Ke$. Thus estimation err …
- `T030` deletion, Satyam Awasthi, main.tex, line 152, § General State-Dependent Tube Bounds > Noisy outputs and… — Compare the implemented input with the virtual state-feedback input $v+Kp$. Their difference is $-Ke$. Thus estimation e …
- `T031` insertion, Satyam Awasthi, main.tex, line 155, § General State-Dependent Tube Bounds > Noisy outputs and… — =b(z,v)+L_{b,K}\ell+L_u\kappa_Pr.
- `T032` deletion, Satyam Awasthi, main.tex, line 155, § General State-Dependent Tube Bounds > Noisy outputs and… — =b(z,v)+(L_x+L_u\kappa_P)\ell+L_u\kappa_Pr.
- `T033` insertion, Satyam Awasthi, main.tex, line 157, § General State-Dependent Tube Bounds > Noisy outputs and… — The term $L_u\kappa_Pr$ bounds the effect of the difference $u-(v+Kp)=-Ke$ on the input-dependent process-disturbance bo …
- `T034` deletion, Satyam Awasthi, main.tex, line 157, § General State-Dependent Tube Bounds > Noisy outputs and… — The term $L_u\kappa_Pr$ accounts for uncertainty in the applied input caused by estimation error.
- `T035` insertion, Satyam Awasthi, main.tex, line 188, § General State-Dependent Tube Bounds > Observer allowanc… — Select a locally Lipschitz bound $q(z,v,R,s)\ge\bar Q_o(z,v,R,s)$ for the squared estimation-radius dynamics below. For …
- `T036` deletion, Satyam Awasthi, main.tex, line 199, § General State-Dependent Tube Bounds > Observer allowanc… — Select a locally Lipschitz bound $q(z,v,R,s)\ge\bar Q_o(z,v,R,s)$ for the squared estimation-radius dynamics below. For …
- `T037` insertion, Satyam Awasthi, main.tex, line 223, § General State-Dependent Tube Bounds > Coupled propagati… — For all $(x,u)\in\cD$, the plant disturbance $d\in\mathcal D_w(x,u)$ satisfies~\eqref{eq:physical-bound}, the tracking c …
- `T038` deletion, Satyam Awasthi, main.tex, line 223, § General State-Dependent Tube Bounds > Coupled propagati… — On a neighborhood of the specified state--input region $\cD$, the mismatch model is valid, the tracking contraction cond …
- `T039` insertion, Satyam Awasthi, main.tex, line 410, § Robust Output-Feedback MPC > Terminal Ingredients and R… — As in Section IV-B of~\cite{kohler2021}, the optimizer selects the initial nominal state subject to the tracking-error b …
- `T040` deletion, Satyam Awasthi, main.tex, line 410, § Robust Output-Feedback MPC > Terminal Ingredients and R… — Our formulation follows the free-center approach in Section IV-B of~\cite{kohler2021}: the optimizer selects the initial …
- `T041` insertion, Satyam Awasthi, main.tex, line 463, § Reusing a Global Observer Certificate > Global baseline… — Adding the two envelope inequalities and the dynamics LMI eliminates the auxiliary matrices: the terms $-W$ and $-H$ fro …
- `T042` deletion, Satyam Awasthi, main.tex, line 463, § Reusing a Global Observer Certificate > Global baseline… — Adding the two envelope inequalities and the dynamics LMI cancels $W,H$.
- `T043` insertion, Satyam Awasthi, main.tex, line 735, § State-Feedback and Output-Feedback Propagation > State-… — \paragraph{State-feedback containment.} Define the scalar comparison field \[ f_\ell(t,a):=-\rho a+\bar b_{\rm sf}(z_t,v …
- `T044` deletion, Satyam Awasthi, main.tex, line 777, § State-Feedback and Output-Feedback Propagation > State-… — \paragraph{State-feedback containment.} While $\norm p_P\le\ell$, the definition of~\eqref{eq:b-sf} ensures \[ b(x,u)=b( …
- `T045` insertion, Satyam Awasthi, main.tex, line 780, § State-Feedback and Output-Feedback Propagation > Paths… — define the ideal state-feedback input
- `T046` deletion, Satyam Awasthi, main.tex, line 780, § State-Feedback and Output-Feedback Propagation > Paths… — define the virtual state-feedback input
- `T047` insertion, Satyam Awasthi, main.tex, line 792, § State-Feedback and Output-Feedback Propagation > Paths… — by integration of $B$ along the input segment and the definition of $\sigma_K$ in~\eqref{eq:input-estimation-factor}.
- `T048` deletion, Satyam Awasthi, main.tex, line 792, § State-Feedback and Output-Feedback Propagation > Paths… — by integration of $B$ along the input segment.
- `T049` insertion, Satyam Awasthi, main.tex, line 797, § State-Feedback and Output-Feedback Propagation > Paths… — The norm estimates hold almost everywhere, with the zero-norm interpretation justified as in Appendix~\ref{app:tracking- …
- `T050` deletion, Satyam Awasthi, main.tex, line 802, § State-Feedback and Output-Feedback Propagation > Paths… — The norm estimates hold almost everywhere, with the zero-norm interpretation justified as in Appendix~\ref{app:tracking- …
- `T051` insertion, Satyam Awasthi, main.tex, line 808, § State-Feedback and Output-Feedback Propagation > Paths… — -\rho_o+L_u\kappa_P&L_{b,K}\\ \sigma_K+L_u\kappa_P&-\rho+L_{b,K}
- `T052` deletion, Satyam Awasthi, main.tex, line 809, § State-Feedback and Output-Feedback Propagation > Paths… — -\rho_o+L_u\kappa_P&L_x+L_u\kappa_P\\ \sigma_K+L_u\kappa_P&-\rho+L_x+L_u\kappa_P
- `T053` insertion, Satyam Awasthi, main.tex, line 813, § State-Feedback and Output-Feedback Propagation > Paths… — The inequality is componentwise. Denote its constant coefficient matrix by $M$. It is a Metzler matrix, meaning that all …
- `T054` deletion, Satyam Awasthi, main.tex, line 818, § State-Feedback and Output-Feedback Propagation > Physic… — The inequality is componentwise and the off-diagonal entries are nonnegative. The matrix exponential is therefore entryw …
- `T055` insertion, Satyam Awasthi, main.tex, line 826, § State-Feedback and Output-Feedback Propagation > Physic… — b(x,u)\le b(z,v)+L_x\sqrt R+L_{b,K}s.
- `T056` deletion, Satyam Awasthi, main.tex, line 827, § State-Feedback and Output-Feedback Propagation > Physic… — b(x,u)\le b(z,v)+L_x\sqrt R+(L_x+L_u\kappa_P)s.
- `T057` insertion, Satyam Awasthi, main.tex, line 971, § From Observer LMIs to the Error Inequality — The terms $-W$ and $-H$ from the first two inequalities sum with $+W$ and $+H$ from the third inequality to zero:
- `T058` deletion, Satyam Awasthi, main.tex, line 971, § From Observer LMIs to the Error Inequality — The auxiliary matrices cancel:
