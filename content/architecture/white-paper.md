# ThreeTwin Architecture — Technical White Paper

**Status:** explanatory, not normative.  
**Source:** [ThreeTwinArchitectureNext](https://github.com/thatao72/three-twin-architecture-next), reviewed default-branch commit `1a9e844885241dabd5cffc3df0213fae02c7deea`.  
**Audience:** first-time technical readers, architects, and applied mathematicians.

## Introduction: semantic responsibilities

ThreeTwin distinguishes passive educational memory from active reasoning. **KnowledgeTwin** stores learner-independent mathematics, including problems, solutions, valid transformations, and error structures. **TeachingTwin** stores reusable pedagogical objectives, strategies, assessment policies, and measurement meanings. **LearnerTwin** stores accepted learner estimates and educational history. Product Capabilities perform interpretation, verification, inference, decision, and action realization; authorization and accepted-state transitions remain separate controls.

A learner's answer is neither mathematical verification nor proof of mastery. The architecture preserves evidence, interpretation, verified meaning, measured outcome, inference proposal, and accepted state as distinct categories.

## Reading guide

The notation table first identifies the mathematical kind and space of each object. Sections 1–3 develop coordinates, measurement and joint inference; Section 4 describes decision spaces. Sections 5–9 explain external boundaries, execution, evidence acceptance, state commitment and recovery. The final section distinguishes semantic contracts from bounded implementation and empirical assurance. This paper describes the current design, not historical migrations.

---
# Part I — Mathematical Architecture

The contracts below define the semantic and mathematical objects used throughout this paper. Coordinate-indexed views do not imply independent, separately persistent scalar laws.

## Notation and mathematical conventions

The paper distinguishes **indices**, **values**, **states**, **probability laws**, **kernels**, and **operations**. They are not interchangeable. Unless stated otherwise, a space is typed and measurable; \(\mathcal P(X)\) denotes the set of probability measures on \(X\), and a kernel \(X\to\mathcal P(Y)\) assigns a probability law on \(Y\) to each input \(x\in X\). An arrow describes a mathematical input/output contract, not permission to persist a result.

| Symbol | Kind / space | Meaning |
| --- | --- | --- |
| \(K\), \(R\) | Index sets | Knowledge identifiers and observable-performance Responsibility identifiers, respectively. |
| \(Z_{KR}\subseteq K\times R\) | Admitted exact-coordinate index set | Only governed Knowledge–Responsibility pairs are valid; \(R\) is not mechanically generated from \(K\). |
| \(Z_T\) | Teaching measurement index set | Each admitted index refers to a pinned, typed measurement definition; it is **not** itself a score/value domain. |
| \(X_I\) | Typed measurable joint latent state space | The initialized learner's possible latent states over admitted exact coordinates. |
| \(x\in X_I\) | Latent state | A possible underlying learner state, not directly observed or stored as fact. |
| \(b\in\mathcal P(X_I)\) | Probability measure | The accepted coherent joint learner belief about \(x\). |
| \(X_S\) | Typed model pre/post state space | The actual Response Model's state domain, possibly local relative to \(X_I\). |
| \(D_O\) | Typed observation space | The configured Response Model's complete prospective observation support, including governed patterns where applicable. |
| \(M\), \(A\), \(J=(M,A)\) | Mathematical family, Teaching policy, assessment pair | Reusable mathematical content and immutable educational measurement policy. |
| \(\rho\), \(\widetilde M(\rho)\) | Legal realization parameter, realized item | A permitted concrete instance of the mathematical family. |
| \(A_{\mathrm{raw}}\), \(A_{\mathrm{sem}}\), \(V\), \(D\) | Original answer, semantic representation, verification result, diagnostic measurement | Distinct successive evidence objects. \(D\) is not the latent state. |
| \(F,\theta,M_\theta\) | Model family, legal parameters, immutable configured model | \(M_\theta=(F,\theta)\); distinct from the mathematical problem family \(M\). |
| \(P_\theta\) | Kernel \(X_S\to\mathcal P(D_O\times X_S)\) | Joint law of observation and next latent state conditional on prior latent state. |
| \(L_\theta\), \(T_\theta\) | Observation marginal, derived conditional transition | Both derive from \(P_\theta\); \(T_\theta\) is not a second independent evolution. |
| \(Y_d\) | Nonnegative observation-conditioned kernel slice | Evaluated at the actual supported complete observation \(d\). |
| \(\widehat b\) | Probability measure | Posterior **proposal**, not automatically accepted LearnerTwin memory. |
| \(Q\) | Typed educational requirement | Learner-specific intent chosen by PD; assessment and nonassessment forms differ. |
| TargetPoint, TargetLaw | Typed target value, probability law over joint target values | Assessment target selection prior to EA realization; not an observed learner posterior. |

Subscripts carry different meanings: \(I\) denotes the initialized learner domain, \(S\) the statistical model's state domain, \(O\) the observation domain, and \(T\) Teaching's measurement indices. The letter \(M\) is overloaded in established architecture notation: \(M\) inside \(J=(M,A)\) is a **mathematical problem family**, while \(M_\theta\) is a **statistical Response Model**. The subscript \(\theta\) is essential when distinguishing them.

## 1. Educational coordinates and the learner-state space

### 1.1 Indices are not measurements or mastery values

An exact educational coordinate is \(z=(k,r)\in Z_{KR}\), with \(k\in K\) identifying Knowledge and \(r\in R\) identifying a governed observable-performance Responsibility. Admission of a pair says that this particular Knowledge–Responsibility association is meaningful. It does **not** assert that a learner can perform it, nor that a single response establishes mastery.

For each initialized coordinate, a state representation supplies a typed latent value domain. The joint state space \(X_I\) is the set of **admissible combined states** equipped with its measurable structure. The architecture does not assert

\[
X_I=\prod_{z\in Z_{KR}}X_z.
\]

Such a product can describe an ambient coordinate representation, but actual joint support may exclude combinations, and some coordinates may be vector-valued or non-discrete. A finite profile can enumerate explicitly admitted joint tuples; that is one implementation, not the general ontology.

### 1.2 The learner is represented by a law, not a point estimate

A hypothetical latent truth is \(x\in X_I\). LearnerTwin instead holds an accepted coherent probability measure

\[
b\in\mathcal P(X_I),\qquad b(X_I)=1.
\]

For a supported coordinate projection \(\pi_C:X_I\to X_C\), where \(C\) is an ordered set of admitted exact coordinates, the joint marginal is the pushforward

\[
b_C=(\pi_C)_\#b,\qquad b_C(B)=b\bigl(\pi_C^{-1}(B)\bigr).
\]

This formula explains what a marginal **means**; it does not promise that every arbitrary projection is executable. The representation declares which marginal queries it supports. A pair of one-coordinate marginals generally does not determine \(b\): correlations and joint-support restrictions matter.

A **LearnerState** is an immutable holder of one such Belief. Learner identity, revision identifiers, custody, and educational history belong to LearnerTwin management, not to the mathematical state \(x\) or the belief \(b\). An accepted belief is a conditional estimate, not certified latent truth.

## 2. Assessment as a typed measurement pipeline

### 2.1 From mathematical family to actual task

A reusable assessment is the immutable learner-independent pair

\[
J=(M,A).
\]

Here \(M\) defines a mathematical problem family and \(A\) defines its Teaching-owned assessment policy. Their exact admitted coordinate supports are the **same nonempty set**. The policy is a functionally meaningful specification of which evidence can be measured and how; it is not a learner-specific score.

A legal realization parameter \(\rho\) selects a concrete mathematical item \(\widetilde M(\rho)\). The realized assessment is

\[
\widetilde J=(\widetilde M(\rho),A).
\]

The Teaching policy \(A\) remains **identical** under realization; changing \(A\) would change the admitted assessment meaning, not merely its presentation.

### 2.2 Teaching indices and measured values

\(Z_T\) indexes typed Teaching measurement definitions. For each applicable index \(t\in Z_T\), its pinned definition specifies what may be measured and the permitted value type or domain. Consequently, a diagnostic result is not simply a vector of real-valued scores indexed by \(Z_T\). It is a **complete typed bundle** conforming to the applicable assessment scope, including governed absence or unresolved cases where declared.

The assessment and the configured Response Model must agree on the exact coordinate support and compatible pinned measurement definitions. The model's \(D_O\) is its declared **joint observation domain**, not a synonym for \(Z_T\). A model can restrict the allowed joint patterns of measurement values without redefining Teaching's measurements.

### 2.3 Assessment as a composition of functions

For a fixed admitted \(J=(M,A)\) and legal realization \(\rho\), define the **partial, typed diagnostic operation** (the notation \(\operatorname{Diag}_{J,\rho}\) is explanatory, not a new canonical API):

\[
\operatorname{Diag}_{J,\rho}:
\mathcal A_{\rm raw}^{J,\rho}\rightharpoonup\mathcal D_A,
\qquad
a\longmapsto
\delta_2\!\left(\delta_1(S(a),\widetilde M(\rho)),A\right).
\]

Here \(\mathcal A_{\rm raw}^{J,\rho}\) is the admissible original-response domain for the **actually presented** item, and \(\mathcal D_A\) denotes the complete typed diagnostic-result domain permitted by \(A\). The partial arrow means that malformed, unsupported, ambiguous beyond permitted bounds, or unauthorized inputs can fail rather than produce a fabricated measurement. These space names are mathematical exposition, not new persisted schemas.

The component contracts can be read as

\[
\begin{aligned}
S &: \mathcal A_{\rm raw}^{J,\rho}\rightharpoonup\mathcal A_{\rm sem},\\
\delta_1(\,\cdot\,,\widetilde M(\rho)) &: \mathcal A_{\rm sem}\rightharpoonup\mathcal V_{J,\rho},\\
\delta_2(\,\cdot\,,A) &: \mathcal V_{J,\rho}\rightharpoonup\mathcal D_A.
\end{aligned}
\]

These are **typed conceptual domains**, not a claim that one universal global response or verification type exists for all mathematical subjects.

### 2.4 What semantic evidence and verified evidence contain

\(A_{\rm sem}=S(A_{\rm raw})\) is a structured **semantic account of what the learner actually expressed**. Rather than just a normalized answer string, it may identify mathematical expressions, claims, relations, qualifiers, conditions, steps and their references to parts of the original response. Its graph-like structure preserves the distinction between *the learner asserted \(p\)* and *\(p\) is true*. Interpretation must not invent missing work or silently convert an ambiguous expression into a mathematically preferred one.

For example, if the presented task is to differentiate \(f(x)=(x^2+1)^3\), a learner may submit

\[
a:\quad f'(x)=3(x^2+1)^2.
\]

An illustrative semantic representation contains the claim “the derivative of \((x^2+1)^3\) equals \(3(x^2+1)^2\),” its expression tree, the equality relation and an anchor to the original answer. **It does not yet say** that the equality is valid, nor that the learner lacks chain-rule knowledge.

Knowledge verification consumes that original semantic evidence together with the **realized mathematical requirements** from \(\widetilde M(\rho)\). It returns \(V\), a typed *VerifiedASem*: the original semantic evidence retained by identity, findings tied to exact \(z\) and original semantic targets, verified/refuted mathematical judgments with supporting evidence, and explicit coverage/limitations. Verification is not merely a Boolean correctness flag. For the example, it can refute the asserted derivative because the correct derivative is \(6x(x^2+1)^2\). A refuted mathematical claim does **not** by itself establish the learner's mental cause of error.

The mathematical family \(M\) supplies fixed verification requirements and the legal \(\rho\)-dependent context; \(\rho\) may instantiate the problem but must not silently switch its declared verification requirements. The Teaching policy \(A\) does not perform mathematical verification or read the raw problem anew.

### 2.5 How \(J=(M,A)\) controls the complete pipeline

\(J\) has **two distinct roles** at diagnosis time. Its \(M\) component determines the realized mathematical object and the Knowledge verification obligations. Its \(A\) component fixes the educational objective, exact coordinate support, permitted measurement indices and typed value domains, criteria, evidence requirements, ambiguity rules and evaluation semantics.

Teaching's evaluation is the governed operation

\[
\operatorname{Eval}_A:\mathcal V_{J,\rho}\rightharpoonup\mathcal D_A,
\qquad V\longmapsto D.
\]

It examines the *verified* findings and coverage against the **precommitted** Teaching criteria. For the derivative example, a policy might permit a measurement about derivative correctness and a separately justified measurement about exhibited application of the inner derivative. Whether the latter can be emitted depends on the actual observable evidence and the admitted policy: **a missing factor alone does not automatically identify a particular misconception**. A criterion can be satisfied, not satisfied, unobserved or unresolved according to its governed meaning; unobserved evidence is not negative evidence.

An emitted measurement has a typed exact-coordinate/index/value association, schematically \((z,t,v)\), where \(z\in Z_{KR}\), \(t\in Z_T\), and \(v\) belongs to the pinned value domain for \(t\). This tuple is **illustrative notation**, not a universal concrete \(D\) schema. A complete \(D\) must satisfy the assessment scope and the configured model's declared joint observation support before inference.

The statistical model used for inference is also bound to the **actual** admitted mathematical family and realization: the Assessment-owned association \(\Gamma_M(\rho)\) returns the complete immutable \(M_\theta\). Consequently, an actual assessment has the governed chain

\[
(J,\rho,A_{\rm raw})
\;\longrightarrow\;
(\widetilde M(\rho),A,V,D,M_\theta)
\;\longrightarrow\;
H(D,M_\theta)=Y_D.
\]

This schematic arrow suppresses the intermediate semantic object and authorization checks, not their obligations. The assessment **measurement function** \(\operatorname{Diag}_{J,\rho}\) maps responses to evidence; it is **not** itself a map from latent learner truth to responses. The latter probabilistic relation is the configured Response Model's \(P_\theta\).

## 3. Statistical model: joint observation and state evolution

### 3.1 Model family, parameter, and domains

A statistical ResponseModelFamily is

\[
F=(\mathrm{ModelDomain},\Theta_{\rm legal},P),\qquad
M_\theta=(F,\theta),\quad\theta\in\Theta_{\rm legal}.
\]

\(\mathrm{ModelDomain}\) declares a common typed pre/post state space \(X_S\), a **separate** typed observation space \(D_O\), applicable exact educational support, and relevant owner-defined conditions. \(\theta\) contains legal law-defining parameters. The actual configured \(M_\theta\) is immutable; its legal construction alone does not prove calibration or applicability to a given learner and task.

The core object is a normalized joint Markov kernel

\[
P_\theta:\ X_S\longrightarrow\mathcal P(D_O\times X_S),
\qquad
x\longmapsto P_\theta(\,\cdot\,\mid x).
\]

For each pre-state \(x\), \(P_\theta\) assigns a probability law to the **pair** \((d,x')\): an observation \(d\in D_O\) and a post-state \(x'\in X_S\). In measure notation,

\[
P_\theta(B\times C\mid x)
=\Pr_\theta(D\in B,\ X'\in C\mid X=x)
\]

for measurable \(B\subseteq D_O\) and \(C\subseteq X_S\). This is a statement about the configured model's law, not an assertion that \(X\), \(D\), or \(X'\) are directly observed.

### 3.2 Marginal observation law and conditional transition

The observation marginal is

\[
L_\theta(B\mid x)=P_\theta(B\times X_S\mid x).
\]

Where a conditional law is well-defined, \(T_\theta(C\mid x,d)\) describes post-state behavior conditional on the observed \(d\). It is **derived from** the same joint law \(P_\theta\). There is no additional independently applied transition. The general kernel need not factorize into independent coordinates, and the architecture permits singular or deterministic transitions. Writing a conditional probability does not require a universal density.

### 3.3 Evaluating the actual evidence

The diagnostic result \(D=d\) must be the **original complete** typed measurement supported by the actual model's \(D_O\). The observation evaluator

\[
H(d,M_\theta)\longrightarrow Y_d
\]

takes that actual result and configured model and returns a nonnegative observation-conditioned kernel slice \(Y_d(x,dx')\), interpreted relative to the model's declared observation reference measure. For a discrete observation domain, it may be understood as the joint probability mass associated with the particular observation \(d\); continuous or mixed domains require the corresponding declared measure/disintegration semantics. The general contract does not require a density with respect to a universal post-state measure.

Given a belief \(b\) **on the same applicable state space**, inference combines prior mass and the evaluated slice. Define the evidence normalizer

\[
c_d=\int_{X_S} b(dx)\,Y_d(x,X_S).
\]

When the observation is supported and \(0<c_d<\infty\), the posterior proposal is

\[
\widehat b(C)=U(b,Y_d)(C)
=\frac{\displaystyle\int_{X_S}b(dx)\,Y_d(x,C)}
{\displaystyle c_d},
\qquad C\subseteq X_S\ \text{measurable}.
\]

Thus \(U\) is a **belief-update operation**, not a grader and not a persistence operation. Zero, unsupported, or indeterminate evidence does not license an invented posterior. The evaluated \(Y_d\) and proposed \(\widehat b\) are ordinary nonpersistent intermediates.

### 3.4 Local models and the initialized joint domain

The accepted learner belief is generally on \(X_I\), while a configured model may operate on a smaller \(X_S\). Therefore the preceding update formula cannot simply be applied to \(b\in\mathcal P(X_I)\) when \(X_S\ne X_I\). A lawful correspondence or **lift** is required before updating the initialized joint belief.

For one permitted frame-preserving local lift, the model's conditional law must depend on the full pre-state only through the scoped coordinates; out-of-scope latent coordinates remain **physically unchanged**; and the resulting joint states must stay in admissible support. If these conditions fail, another justified compatible lift or a full-domain model is needed. A local marginal posterior cannot be silently pasted into the full state under an independence assumption.

Importantly, an out-of-scope coordinate that does not physically change can still have a **changed posterior marginal**. If the prior jointly relates two topics, observing performance on one can provide information about the other. This is precisely why the belief is joint.

## 4. Pedagogical Decision and Educational Action: spaces of choices

Pedagogical Decision (PD) is a learner-specific selection capability. In its governed composition it receives the original accepted LearnerState and fixed authorized Teaching/statistical dependencies and returns a typed requirement:

\[
\mathrm{PD}(\mathrm{LearnerState})\ \longrightarrow\
Q\in\{\mathrm{AssessmentRequirement},\mathrm{NonAssessmentRequirement}\}.
\]

This signature names two **requirement variants**, not a numerical two-element set. Both carry educational intent, modality, hard constraints, provenance, and permitted optional guidance. The PD output is a choice of **educational requirement**, not the actual realized question or an updated belief.

For assessment, define a typed **TargetPoint** as a joint value binding an immutable configured Response Model, a nonempty exact educational scope, point-specific hard constraints, and any required governed correspondence. Let \(\mathcal T_Q\) denote the set of admissible such joint target values under the fixed search-space and policy context. The **TargetLaw** is

\[
\mu_Q\in\mathcal P(\mathcal T_Q).
\]

The notation \(\mathcal T_Q\) is explanatory shorthand for the validated target space; it is not a new product object or independent authority. The law is over **whole target points**. It must not be reconstructed from independent model, scope, or constraint marginals, nor silently reweighted after seeing available inventory. Educational scope, the model's state coordinates, and its observation support are distinct sets; differences require lawful correspondence.

Teaching owns the Objective and its comparison contract. A validated TargetLaw establishes a legal distribution, **not** proof that the optimizer found the best one. Educational Action (EA) takes the selected requirement and governed eligible resources and **realizes** an allowed activity. It does not perform a second learner-specific PD optimization. Nonassessment requirements need not define a TargetLaw or use an assessment pair \(J\).

### 4.1 What is optimized, and how it relates to an actual assessment

The current accepted belief \(b\) is the decision's information state. A candidate TargetPoint \(t\) specifies an immutable statistical model, exact educational scope and constraints/correspondence. That model supplies a prospective observation law. For a compatible model on the same state domain, its **predictive observation distribution** is

\[
p_t(B\mid b)=\int_{X_S} L_{\theta_t}(B\mid x)\,b(dx),
\qquad B\subseteq D_{O,t}.
\]

When \(X_S\ne X_I\), the expression requires the appropriate lawful correspondence of the full joint belief. The distribution describes **possible future observations**, not an already received answer. The model's joint kernel also describes possible post-activity state evolution, so a Teaching objective may assess more than expected answer correctness.

Teaching defines a governed value and comparison, abstractly

\[
v_t=\operatorname{Objective}(\mathrm{LearnerState}(b),t),
\qquad
\operatorname{compare}(v_t,v_u)\in\{-1,0,1\},
\]

with failure for indeterminate or incompatible comparisons. The value need not be a scalar. Depending on the explicit Teaching policy, it can express expected diagnostic discrimination, anticipated learning benefit, or another justified educational goal. **No particular information-gain or expected-score formula is universally mandated.** PD uses this Objective and an optimizer to return a legal **joint TargetLaw** over target points; its validity alone does not prove optimality.

The connection to \(J\) is mediated by EA. From the selected TargetPoint, EA examines admitted \(J=(M,A)\) and legal \(\rho\), obtains their actual configured model

\[
M_\theta=\Gamma_M(\rho),
\]

and checks whether the **actual** model law, educational scope, Teaching measurement semantics, applicability and hard constraints satisfy the selected target. It selects a compatible candidate under the governed comparison/selection policy, then realizes \(\widetilde J=(\widetilde M(\rho),A)\). Thus the design goal is indeed to find an assessment whose **expected response observations under the current learner belief** serve the educational objective, but **PD optimizes target/model semantics and EA realizes a compatible \(J,\rho\)**. It is incorrect to identify \(J\) alone with a deterministic function \(X_I\to D_O\), or to claim that PD directly searches the live \(J\) inventory.

### Example: differentiating a composite function

Suppose the target is the admitted coordinate for *executing the chain rule*. A learner's incorrect derivative alone does not identify whether the chain rule was misunderstood or an algebraic simplification failed. The Knowledge mathematical family defines the problem and valid transformations; the Teaching policy identifies the measurements the realized item can legitimately elicit. Semantic interpretation preserves what the learner wrote, Knowledge verification checks the mathematics, and Teaching evaluation emits typed measurements. The actual configured model interprets the complete result under its joint observation law and produces a posterior proposal. Only authorized LearnerTwin management may accept a replacement belief. The next PD choice then uses accepted state, rather than the proposal itself.

# Part II — Execution, External Boundaries, and Commitment

Part I described *what* the mathematical objects mean: the accepted learner belief \(b\), the educational requirement \(Q\), the assessment \(J=(M,A)\), the observation \(D\), and the proposed posterior \(\widehat b\). Part II explains *how an actual learning interaction uses those objects without confusing a computed result with an accepted fact*. Its central questions are: **What is outside ThreeTwin? What crosses the boundary? Who is responsible for each operation? When does a candidate become a committed fact?**

## 5. System boundary: learner, LLM services, and internal responsibility

![ThreeTwin logical system boundary: learner and LLM are external](images/part-ii-system-boundary.svg)

*Figure 1. Logical ownership and external trust crossings. Learner responses are potential learner evidence; external LLM outputs are candidates subject to internal validation. Arrows are conceptual, not a network topology.*

**ThreeTwin is a logical architecture, not the entirety of its hosting infrastructure.** KnowledgeTwin, TeachingTwin, LearnerTwin and their authorized Capabilities are internal *responsibility boundaries*. A UI, network, database or model endpoint can be deployed in different physical arrangements without changing who owns mathematical truth, pedagogical meaning, statistical inference or accepted learner state.

Two external interactions are especially important and must not be conflated:

1. **The learner is external.** The learner's latent state \(x\in X_I\) is not directly accessible. ThreeTwin presents an activity and receives an observable response. That response can become evidence about \(x\) only after it is accepted and interpreted under the committed assessment and configured statistical model.
2. **The LLM service is external.** ThreeTwin may call an LLM to propose semantic interpretations or to assist authorized design/generation work. Its output is an **untrusted candidate**, not automatically mathematical truth, Teaching measurement, an admitted assessment, a valid statistical model or an authorized state change. Model nondeterminism, service updates, timeouts and retries are external-service realities; internal contracts determine which outputs may be consumed.

Other external sources may provide curricula, mathematical references, policy inputs or empirical calibration data. Their arrival does not itself admit a Knowledge coordinate, Teaching policy, calibrated Response Model or product release. UI, transport, identity providers and storage are *supporting execution infrastructure*; whether a particular component is hosted inside or outside a deployment is separate from ThreeTwin's logical authority.

| Boundary | Incoming or outgoing object | Internal responsibility and acceptance condition |
| --- | --- | --- |
| ThreeTwin → learner | Committed, learner-visible Presentation | Workflow fixes the original selected item and dependencies **before** delivery. Delivery, serving and actual viewing are not equivalent. |
| Learner → ThreeTwin | Original response bytes \(A_{\rm raw}\) | Response Acceptance binds exact bytes to the committed learner/session/attempt/Presentation and admits at most one response for that attempt. |
| ThreeTwin → external LLM | Authorized task-specific request | The calling Capability constrains the request and its permitted information. For response-only semantic interpretation \(S\), the LLM must **not** receive the question, \(J\), expected answer, Teaching policy or learner state. |
| External LLM → ThreeTwin | Candidate semantic structure or other proposed artifact | The responsible internal boundary validates provenance, original-byte grounding, types, scope and applicable contracts; a valid structure alone is not proof of semantic fidelity. |
| External reference/calibration source → ThreeTwin | Source material or empirical evidence | Governed admission, mathematical conformance, model calibration and release authorization remain separate from receiving the source. |

The learner's response and the LLM's output therefore have **different epistemic status**. A learner response is potential *evidence about the learner*. An LLM output is a *proposal about how to represent or process evidence*. The latter does not become a second learner observation simply because a model generated it.

## 6. One learning cycle: from accepted belief to external presentation

![Learning cycle sequence with Presentation, response, and terminal commitment boundaries](images/part-ii-learning-sequence.svg)

*Figure 2. Conceptual sequence of one assessment cycle. The three labeled commit boundaries are distinct; an external learner or LLM wait does not belong inside a single local transaction. The final commit is performed through authorized Workflow and LearnerTwin Management operations.*

### 6.1 Start from an authorized, coherent snapshot

An initialized LearnerTwin holds an accepted belief \(b\in\mathcal P(X_I)\). Its **LearnerState** is a thin immutable holder of that belief; learner identity, history and revision metadata belong to **LearnerTwin Management**, not to the mathematical state itself.

Workflow obtains a coherent snapshot of the learner's accepted state, its immutable **StateRevision** and opaque **ManagementRevision**. The former identifies the state being used; the latter is the management compare identity against which a later change must be authorized. Initialization is separately authorized with a governed initial law and verified nonexistence; a missing or unavailable record is not proof that the learner is new.

A learner may have **at most one active learning cycle across sessions/devices**, or an exclusive maintenance claim. Cycle admission atomically acquires the appropriate learner-level claim and binds the original snapshot, authorized configuration/dependencies and a fixed eligible Inventory view. This prevents concurrent interactions from silently treating different states as the same current state.

### 6.2 Decide, realize, and then commit what will be presented

Using the original accepted LearnerState, **PD** produces an educational requirement \(Q\). For assessment, its TargetLaw describes statistically and pedagogically desired target points; it does not itself name the final question. **EA** samples the target according to the governed law, obtains eligible registered \(J=(M,A)\) candidates from the fixed Inventory view, checks legal \(\rho\) and the actual model association \(M_\theta=\Gamma_M(\rho)\), selects a compatible candidate and realizes \(\widetilde J=(\widetilde M(\rho),A)\). EA must not independently optimize again for the learner or silently relax \(Q\).

These operations are **internal computation**. They may produce ordinary transient objects; neither a selected target nor a realized candidate means that a learner has seen anything. In particular, an external LLM call used in an authorized preparatory or design path is not itself permission to replace \(Q\), \(A\), \(M_\theta\) or the chosen realization.

**Presentation adoption is the first irreversible boundary.** Before a delivery effect, Workflow commits the exact original requirement, selected target, admitted \(J\), legal \(\rho\), realized problem, unchanged \(A\), actual immutable Response Model, applicable source and authorization bindings, attempt identity, and the exact learner-visible payload or immutable dependencies sufficient to recover it.

The distinction is:

\[
\underbrace{Q,\ J,\ \rho,\ \widetilde J}_{\text{computed or selected}}
\quad\xrightarrow{\text{Presentation adoption}}\quad
\underbrace{\text{committed Presentation}}_{\text{fixed for this attempt}}
\quad\xrightarrow{\text{external delivery}}\quad
\text{learner}.
\]

A prepared item, committed item, served item and genuinely viewed item are not interchangeable. After adoption, retry or recovery must reuse **that same committed item and model**—not redraw a target, choose another \(J\), instantiate a new problem or consult the current Inventory as a substitute.

## 7. External response, acceptance, and diagnosis

### 7.1 Receiving a response is not yet accepting evidence

The learner interacts with the externally presented activity and submits an original answer. The transport may duplicate, delay or lose acknowledgments. The raw incoming payload is therefore not yet an accepted \(A_{\rm raw}\).

**Response Acceptance** authenticates the genuine original response bytes and their exact committed learner/session/attempt/Presentation association. At most one original response is accepted for an attempt. Repeating the *same* accepted operation recovers the original occurrence; changed bytes or incompatible binding are conflicts, not a second observation. Cancellation and response acceptance are mutually exclusive.

Acceptance fixes **what was actually submitted**. It does not establish whether the response is mathematically true, what educational criterion it satisfies or how the learner belief should change.

### 7.2 An external LLM may propose \(A_{\rm sem}\), but cannot decide \(V\) or \(D\)

For the currently governed response-only semantic interpretation profile, \(S\) receives the **exact accepted original response bytes**, an opaque response reference and necessary authentication metadata. It must not be supplied the question, \(J\), \(M\), \(A\), an expected answer, Knowledge verification context or learner state. This prevents a model from rewriting what the learner said in light of the expected solution.

The LLM may return a candidate semantic graph describing grounded units, observed mathematical surfaces, relations, qualifiers, stance and uncertainty. Internal validation checks its exact source spans, references, structure, coverage and admissible types against the original bytes. This yields an admissible \(A_{\rm sem}\) when the contract is satisfied; structural checks do **not** prove that the LLM captured the learner's meaning correctly. Unresolved interpretation must remain unresolved rather than be repaired by guessing.

Next, **Knowledge-owned verification** \(\delta_1\) applies the realized mathematical requirements from \(\widetilde M(\rho)\) to the accepted semantic evidence. It produces \(V\): the original semantic graph retained by identity, exact-coordinate mathematical findings, supporting evidence, complete target coverage and explicit limitations. A finding can establish or refute a mathematical claim; missing evidence or an unsupported capability does not silently become refutation.

Then **Teaching-owned evaluation** \(\delta_2=\operatorname{Eval}_A\) applies the **unchanged, precommitted** policy \(A\) to \(V\). It emits only permitted typed measurements \(D\) at authorized exact \(z\), measurement indices and value domains. Teaching does not ask the LLM to rejudge mathematical truth, inspect the raw problem anew or change the rubric after observing the answer.

The internal diagnostic sequence is therefore:

\[
\begin{aligned}
\text{accepted }A_{\rm raw}
&\xrightarrow[\text{external candidate; internal checks}]{S} A_{\rm sem}\\
&\xrightarrow[\widetilde M(\rho)]{\delta_1} V
\xrightarrow[A]{\delta_2}D\\
&\xrightarrow[M_\theta]{H}Y_D
\xrightarrow[b]{U}\widehat b.
\end{aligned}
\]

The actual \(M_\theta\) must be the model bound to the realized and committed assessment, not a model chosen after seeing \(D\). \(H\) evaluates the typed observation under its joint observation/state law; \(U\) computes a posterior **proposal**. Neither \(D\), \(Y_D\) nor \(\widehat b\) independently grants LearnerTwin write permission.

## 8. Committing the result: mathematical update versus managed state

Part I defines the mathematical transformation

\[
(b,D,M_\theta)\longmapsto Y_D\longmapsto\widehat b.
\]

Part II must distinguish it from the **managed state transition**. The posterior \(\widehat b\) is a computed candidate. **LearnerTwin Management**, under Workflow authorization, is responsible for whether a new accepted state revision is committed or an authorized history-only/other terminal disposition applies.

Before terminal commitment, the operation must be bound to the correct learner and custody namespace, the original accepted response and committed Presentation, the applicable predecessor **StateRevision**, and the expected **ManagementRevision** from the coherent snapshot. An outdated management compare identity or conflicting event lineage cannot silently overwrite newer accepted state.

A successful terminal commit establishes the authorized accepted outcome, the applicable immutable revision and receipt, ordered educational history, and release of the active learner claim. Thus:

| Mathematical layer | Operational layer |
| --- | --- |
| \(b\): accepted belief used as inference input | Coherent learner snapshot with StateRevision and ManagementRevision |
| \(D\): typed evidence from the actual assessment | Authenticated, committed response and diagnosis associations |
| \(\widehat b\): posterior proposal | Candidate for authorized state replacement, **not** a committed revision |
| \(U(b,Y_D)\): probability operation | LearnerTwin Management's guarded terminal state/history operation |

The next PD cycle consumes the **newly accepted** LearnerState, never an uncommitted posterior. This separation protects the meaning of the mathematical model when external interaction or infrastructure execution fails.

## 9. Failure, retry, custody, and assurance at the boundary

The preceding boundaries explain why operational mechanisms are necessary. An external learner may submit twice; an LLM may time out or return a malformed candidate; a network acknowledgment may disappear after a successful commit; a process may crash between stages. None of these facts licenses ThreeTwin to invent evidence, redraw a committed assessment, substitute a new model or update the learner state speculatively.

The required behavioral guarantees are:

- **No duplicate learner observation:** response acceptance admits at most one original response for an attempt; exact retries recover the same authenticated occurrence.
- **No change of experiment after commitment:** the committed Presentation, \(J\), \(\rho\), \(A\), actual model and learner-visible content remain fixed for recovery.
- **No external-model authority escalation:** LLM outputs are candidate data subject to the calling Capability's contract; they cannot authorize mathematical findings, Teaching measurements or learner-state writes by themselves.
- **No partial accepted-state transition:** the authorized terminal state/history change and applicable Workflow/event effects are committed coherently or remain uncommitted.
- **No false success after an uncertain acknowledgment:** recovery resolves the original committed event or receipt rather than assuming that a timeout means no effect.
- **No stale-state overwrite:** ManagementRevision comparison and original predecessor/event bindings guard terminal changes.

The bounded local workflow uses **caller-owned SQLite transactions** to couple applicable slot changes, authenticated event appends, response acceptance and terminal learner management. It does **not** assume one transaction can span a waiting learner, an external LLM provider or an arbitrary distributed service. A local transaction is kept around the actual local commit, not an entire external interaction.

The EventStore retains immutable original event facts and canonical inline payload bytes under trusted local custody. In the current bounded design it does not require a separate per-event issuer, verifier, MAC, signature or replacement digest. Genuine external-source authentication, exact original bytes, Presentation binding, ordered event history, guarded management and idempotent recovery establish their respective guarantees; a digest alone would establish neither semantic correctness nor write authorization.

Failure to authenticate a required source, recover a committed Presentation, validate an LLM candidate, interpret a response within declared bounds, apply a supported model, or reconcile an uncertain commit must **fail closed** at the relevant boundary. The system must preserve what is already committed and refrain from manufacturing a later stage.

Finally, a successful repository change or local test run is not itself a deployed release. Release activation, recovery of in-flight cycles, empirical model calibration and operational readiness require separate evidence. The contracts above describe the intended responsibilities; the current bounded implementation does not prove that every possible deployment or external provider satisfies them.

# Part III — Assurance and Interpretation

## 10. Assurance boundary and normative references

The current bounded finite belief and local workflow implementations do not prove general multidimensional-model calibration, optimizer fidelity, full curriculum coverage, arbitrary-domain numerical inference, or production-wide operational maturity. Semantic admission, mathematical conformance, empirical calibration, and runtime authorization are distinct.

Normative sources are in ThreeTwinArchitectureNext under:
- authority/principles/conceptual_architecture.yaml
- authority/principles/cross_cutting_architecture.yaml
- authority/product/learner_twin.yaml
- authority/product/assessment.yaml
- authority/product/teaching_twin.yaml
- authority/product/response_model_and_inference.yaml
- authority/product/pedagogical_decision.yaml
- authority/product/educational_action.yaml
- authority/product/learning_workflow.yaml

These documents are explanatory only; normative authority remains with the source repository.
