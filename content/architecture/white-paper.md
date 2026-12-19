# ThreeTwin Architecture — Technical White Paper

**Status:** explanatory, not normative.  
**Source:** [ThreeTwinArchitectureNext](https://github.com/thatao72/three-twin-architecture-next), reviewed default-branch commit `1a9e844885241dabd5cffc3df0213fae02c7deea`.  
**Audience:** first-time technical readers, architects, and applied mathematicians.

## Introduction: semantic responsibilities

ThreeTwin distinguishes passive educational memory from active reasoning. **KnowledgeTwin** stores learner-independent mathematics, including problems, solutions, valid transformations, and error structures. **TeachingTwin** stores reusable pedagogical objectives, strategies, assessment policies, and measurement meanings. **LearnerTwin** stores accepted learner estimates and educational history. Product Capabilities perform interpretation, verification, inference, decision, and action realization; authorization and accepted-state transitions remain separate controls.

A learner's answer is neither mathematical verification nor proof of mastery. The architecture preserves evidence, interpretation, verified meaning, measured outcome, inference proposal, and accepted state as distinct categories.

## Reading guide

The notation table first identifies the mathematical kind and space of each object. Sections 1–3 develop coordinates, measurement and joint inference; Section 4 describes decision spaces. The remaining sections explain the operational lifecycle. The final section distinguishes semantic contracts from bounded implementation and empirical assurance. This paper describes the current design, not historical migrations.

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

# Part II — Operational Architecture

## 5. Operational lifecycle and first irreversible boundary

Initialization is a separately authorized operation with an explicit initial law and verified nonexistence; missing or unavailable records are not proof of a fresh learner. LearnerTwin management owns learner identity, coherent snapshot, immutable StateRevision history, ordered educational history, and the opaque ManagementRevision compare identity.

The workflow admits at most one active learning cycle per learner across sessions/devices, or one exclusive maintenance claim. It atomically binds the original learner snapshot, authorized active slot, fixed eligible Inventory view, and immutable configuration/dependencies. PD and EA operate before durable delivery.

**Presentation adoption is the first irreversible boundary.** Before any delivery effect, the workflow commits the exact original \(Q\), selected target, legal \(\rho\), realized mathematical object, identical policy \(A\), registered family, actual immutable Response Model, source and applicability evidence, attempt identity, and canonical learner-visible payload or immutable recoverable dependencies. Prepared, committed, served, and genuinely viewed are distinct states. Recovery must reuse the same committed item and model; no redraw, re-instantiation, target resampling, or replacement with current Inventory.

## 6. Response acceptance, diagnosis, and terminal management

Response acceptance authenticates genuine original answer bytes against the committed Presentation and exact learner/session/attempt. At most one original response is accepted per attempt. The accepted event is distinct from diagnosis; an identical retry retrieves the original authenticated occurrence, whereas changed bytes or binding conflict. Cancellation and acceptance are mutually exclusive.

Diagnosis uses the original accepted response, Presentation, \(J\), \(\rho\), policy, and actual model to execute interpretation, verification, Teaching measurement, \(H\), and \(U\). A proposed posterior is not write permission. Authorized LearnerTwin management checks the coherent current snapshot, prior StateRevision, expected ManagementRevision, exact event associations, and permitted state replacement or history-only disposition. Terminal commit establishes accepted outcome, immutable revision/receipt as applicable, and slot release.

## 7. Transactions, event custody, recovery, and trust

The bounded local workflow uses **caller-owned transactions** to atomically couple applicable slot changes, authenticated event appends, response acceptance, and terminal learner management. Physical co-location alone does not establish atomicity. No universal distributed transaction or transaction across an external provider wait is implied.

The current bounded EventStore uses canonical inline payload bytes and trusted SQLite custody. It does not store a per-event issuer, verifier, MAC, signature, or replacement digest. Source issuer identity is retained only when genuine external source authentication supplies it; the Presentation has its own authenticated binding. Immutable authenticated event occurrences, exact identities and original bytes, ordered history, and idempotent operation handling support retry and recovery. An uncertain acknowledgment requires recovery of the exact committed event, not an assumption that no effect occurred. Runtime checks belong at actual trust, ingress, consumption, mutation, and recovery boundaries; a digest or HMAC elsewhere in the system alone proves neither authorization nor semantic correctness. Stale ManagementRevision, conflicting event bindings, missing committed Presentation, corrupt original evidence, or indeterminate required facts must fail closed.

Repository changes and successful local tests do not by themselves activate a deployed release. Cutover and recovery must respect active or recovering cycles and actual data compatibility.

# Part III — Assurance and Interpretation

## 8. Assurance boundary and normative references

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
