# ThreeTwin Architecture — Technical White Paper

**Status:** explanatory, not normative.  
**Source:** [ThreeTwinArchitectureNext](https://github.com/thatao72/three-twin-architecture-next), reviewed default-branch commit `1a9e844885241dabd5cffc3df0213fae02c7deea`.  
**Audience:** first-time technical readers, architects, and applied mathematicians.

## Introduction: semantic responsibilities

ThreeTwin distinguishes passive educational memory from active reasoning. **KnowledgeTwin** stores learner-independent mathematics, including problems, solutions, valid transformations, and error structures. **TeachingTwin** stores reusable pedagogical objectives, strategies, assessment policies, and measurement meanings. **LearnerTwin** stores accepted learner estimates and educational history. Product Capabilities perform interpretation, verification, inference, decision, and action realization; authorization and accepted-state transitions remain separate controls.

A learner's answer is neither mathematical verification nor proof of mastery. The architecture preserves evidence, interpretation, verified meaning, measured outcome, inference proposal, and accepted state as distinct categories.

## Reading guide

Sections 1–3 below explain the joint learner state, assessment, and observation model. Sections 4–6 describe pedagogical decisions and the operational lifecycle. The final section distinguishes semantic contracts from bounded implementation and empirical assurance. This paper describes the current design, not historical migrations.

---
# Part I — Mathematical Architecture

The contracts below define the semantic and mathematical objects used throughout this paper. Coordinate-indexed views do not imply independent, separately persistent scalar laws.

## 1. Typed joint learner belief

Let \(X_I\) be the initialized typed measurable joint latent domain over admitted exact coordinates \(Z_{KR}\subseteq K\times R\). The latent truth is \(x\in X_I\); the accepted learner estimate is a coherent joint measure \(b\in\mathcal P(X_I)\). An immutable LearnerState holds \(b\), not identity, revisions, or history. Marginals are supported derived queries; independence and a Cartesian support are not presumed. A bounded finite implementation may use exact rational masses on explicitly admitted joint support. The general ontology does not mandate that finite representation or a universal MIRT parameterization.

Teaching's \(Z_T\) is an index space of typed measurement definitions, not a measurement value space. An admitted \(J=(M,A)\) has identical nonempty exact-coordinate support for Knowledge mathematical family \(M\) and Teaching policy \(A\). A legal \(\rho\) yields \(\widetilde J=(\widetilde M(\rho),A)\), retaining exactly the same \(A\).

The original response chain is

\[
S(A_{\rm raw})=A_{\rm sem},\quad
\delta_1(A_{\rm sem},\widetilde M)=V,\quad
\delta_2(V,A)=D.
\]

Semantic interpretation, Knowledge verification, and Teaching assessment are separate responsibilities. The complete typed \(D\) is evidence, not an accepted learner state.

## 2. Joint observation/state model and posterior

A ResponseModelFamily is \(F=(\mathrm{ModelDomain},\Theta_{\rm legal},P)\), with immutable instance \(M_\theta=(F,\theta)\). The model declares a common typed pre/post latent domain \(X_S\) and separate observation domain \(D_O\). Its normalized law is

\[
P_\theta(dd,dx'\mid x):X_S\longrightarrow\mathcal P(D_O\times X_S).
\]

The observation marginal is \(L_\theta(dd\mid x)=P_\theta(dd,X_S\mid x)\). A conditional transition \(T_\theta(dx'\mid x,d)\) is **derived** where the marginal is positive, and is not applied independently. The joint law need not factorize; singular and deterministic transitions are allowed.

For actual complete measurement \(D=d\), \(H(D,M_\theta)\) evaluates the nonnegative unnormalized joint-kernel slice \(Y_d\) under the declared observation measure. Coherent update is

\[
U(b,Y_d)=\widehat b,\qquad
\widehat b(dx')=
\frac{\int b(dx)\,Y_d(x,dx')}
{\int\!\int b(dx)\,Y_d(x,du)}.
\]

Actual model applicability and any lawful correspondence or lift between \(X_S\) and \(X_I\) are explicit obligations. For a local model, a frame-preserving lift is lawful only when the local conditional law depends on the full pre-state solely through the scoped coordinates, out-of-scope coordinates are physically unchanged, and joint-support closure holds; otherwise another warranted compatible lift or a full-domain kernel is needed. Unchanged physical coordinates need not have unchanged posterior marginals, because observing one coordinate can inform correlated coordinates. Neither silent independence nor a second transition is authorized. Zero or unsupported evidence likelihood is not a default posterior. \(Y_d\) and \(\widehat b\) are nonpersistent ordinary intermediates.

## 3. Pedagogical selection and realization

Pedagogical Decision consumes LearnerState and fixed governed Teaching/statistical dependencies and returns an AssessmentRequirement or NonAssessmentRequirement. Both are educational requirements \(Q\) with intent, modality, hard constraints, provenance, and optional guidance.

An AssessmentRequirement carries a normalized **joint TargetLaw** over typed TargetPoints. A point binds an immutable configured model, nonempty exact educational scope, and applicable constraints/correspondence. Educational scope, model state coordinates, and observation support are distinct. Teaching owns the Objective and comparison contract. Validity of a target law does not prove optimizer optimality. Educational Action realizes \(Q\) from legal resources without learner-specific reselection or silent reweighting. Nonassessment modalities need not use \(J\), \(A\), or assessment evidence.

### Example: differentiating a composite function

Suppose the target is the admitted coordinate for *executing the chain rule*. A learner's incorrect derivative alone does not identify whether the chain rule was misunderstood or an algebraic simplification failed. The Knowledge mathematical family defines the problem and valid transformations; the Teaching policy identifies the measurements the realized item can legitimately elicit. Semantic interpretation preserves what the learner wrote, Knowledge verification checks the mathematics, and Teaching evaluation emits typed measurements. The actual configured model interprets the complete result under its joint observation law and produces a posterior proposal. Only authorized LearnerTwin management may accept a replacement belief. The next PD choice then uses accepted state, rather than the proposal itself.

# Part II — Operational Architecture

## 4. Operational lifecycle and first irreversible boundary

Initialization is a separately authorized operation with an explicit initial law and verified nonexistence; missing or unavailable records are not proof of a fresh learner. LearnerTwin management owns learner identity, coherent snapshot, immutable StateRevision history, ordered educational history, and the opaque ManagementRevision compare identity.

The workflow admits at most one active learning cycle per learner across sessions/devices, or one exclusive maintenance claim. It atomically binds the original learner snapshot, authorized active slot, fixed eligible Inventory view, and immutable configuration/dependencies. PD and EA operate before durable delivery.

**Presentation adoption is the first irreversible boundary.** Before any delivery effect, the workflow commits the exact original \(Q\), selected target, legal \(\rho\), realized mathematical object, identical policy \(A\), registered family, actual immutable Response Model, source and applicability evidence, attempt identity, and canonical learner-visible payload or immutable recoverable dependencies. Prepared, committed, served, and genuinely viewed are distinct states. Recovery must reuse the same committed item and model; no redraw, re-instantiation, target resampling, or replacement with current Inventory.

## 5. Response acceptance, diagnosis, and terminal management

Response acceptance authenticates genuine original answer bytes against the committed Presentation and exact learner/session/attempt. At most one original response is accepted per attempt. The accepted event is distinct from diagnosis; an identical retry retrieves the original authenticated occurrence, whereas changed bytes or binding conflict. Cancellation and acceptance are mutually exclusive.

Diagnosis uses the original accepted response, Presentation, \(J\), \(\rho\), policy, and actual model to execute interpretation, verification, Teaching measurement, \(H\), and \(U\). A proposed posterior is not write permission. Authorized LearnerTwin management checks the coherent current snapshot, prior StateRevision, expected ManagementRevision, exact event associations, and permitted state replacement or history-only disposition. Terminal commit establishes accepted outcome, immutable revision/receipt as applicable, and slot release.

## 6. Transactions, event custody, recovery, and trust

The bounded local workflow uses **caller-owned transactions** to atomically couple applicable slot changes, authenticated event appends, response acceptance, and terminal learner management. Physical co-location alone does not establish atomicity. No universal distributed transaction or transaction across an external provider wait is implied.

The current bounded EventStore uses canonical inline payload bytes and trusted SQLite custody. It does not store a per-event issuer, verifier, MAC, signature, or replacement digest. Source issuer identity is retained only when genuine external source authentication supplies it; the Presentation has its own authenticated binding. Immutable authenticated event occurrences, exact identities and original bytes, ordered history, and idempotent operation handling support retry and recovery. An uncertain acknowledgment requires recovery of the exact committed event, not an assumption that no effect occurred. Runtime checks belong at actual trust, ingress, consumption, mutation, and recovery boundaries; a digest or HMAC elsewhere in the system alone proves neither authorization nor semantic correctness. Stale ManagementRevision, conflicting event bindings, missing committed Presentation, corrupt original evidence, or indeterminate required facts must fail closed.

Repository changes and successful local tests do not by themselves activate a deployed release. Cutover and recovery must respect active or recovering cycles and actual data compatibility.

# Part III — Assurance and Interpretation

## 7. Assurance boundary and normative references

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
