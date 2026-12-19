# ThreeTwin Architecture

## Governed measurement, joint learner inference, and educational action

A learner's answer is evidence, not a direct observation of durable knowledge. ThreeTwin separates **KnowledgeTwin** (mathematical truth and educational-world semantics), **TeachingTwin** (pedagogical purpose and measurement definitions), and **LearnerTwin** (accepted joint belief and educational history). These are passive semantic memories. Active Product Capabilities interpret, verify, infer, decide, and realize actions; only an authorized transition changes persistent state.

### Exact educational coordinates

The governed coordinate space is \(Z_{KR}\subseteq K\times R\), where \(K\) denotes addressable Knowledge and \(R\) observable-performance Responsibilities. The same concept can support distinct Responsibilities. Not every pair is admitted.

### Reusable assessment and evidence

An assessment template \(J=(M,A)\) combines a Knowledge mathematical family with immutable Teaching assessment policy. A legal realization is \(\widetilde J=(\widetilde M(\rho),A)\), retaining the same \(A\). Teaching's \(Z_T\) indexes typed measurement definitions, not measurement values. The learner's original answer is interpreted, mathematically verified, and assessed before inference; a plausible interpretation alone does not establish truth or mastery.

### Joint learner belief and educational decision

LearnerTwin holds a coherent joint belief on an initialized typed latent domain, not a product of independently updated mastery scores. The configured Response Model jointly describes observations and latent-state evolution. PD chooses the educational intent and a governed requirement \(Q\); for assessment this contains a joint TargetLaw over legal model-and-scope targets. EA realizes the requirement without reselecting learner-specific intent.

### Workflow and recovery

The workflow commits the exact learner-facing Presentation, model, and recoverable original binding before delivery. Original response acceptance, diagnosis, and authorized LearnerTwin management are distinct. The local bounded implementation uses caller-owned transactions where applicable, with exact-event retry and fail-closed recovery rather than regeneration of an uncertain committed item.

---
## Current mathematical model: joint belief and joint observation

The initialized learner state space \(X_I\) is a typed **joint latent domain** over admitted exact coordinates. LearnerTwin holds an immutable LearnerState containing a coherent belief \(b\in\mathcal P(X_I)\), not independent coordinate-by-coordinate mastery probabilities. Coordinate marginals are derived views and do not authorize factorization.

Teaching's \(Z_T\) is a measurement **index** space, with a typed value domain for each index. An assessment family \(J=(M,A)\) retains the same immutable Teaching policy \(A\) under legal realization \(\widetilde J=(\widetilde M(\rho),A)\).

The configured Response Model \(M_\theta\) supplies a normalized **joint observation and state-evolution kernel**

\[
P_\theta(dd,dx'\mid x),\qquad x,x'\in X_S,\quad d\in D_O.
\]

The original answer passes through semantic interpretation, Knowledge verification, and Teaching measurement to produce the complete response-conditioned \(D\). Actual observation evaluation and inference are

\[
H(D,M_\theta)\to Y_d,\qquad U(b,Y_d)\to\widehat b,
\]

with posterior

\[
\widehat b(dx')=\frac{\int b(dx)\,Y_d(x,dx')}{\int\int b(dx)\,Y_d(x,du)}.
\]

The conditional state transition is derived from the joint law, not applied as a second independent update. Neither the observation kernel nor the posterior proposal is persistent learner memory without an authorized transition.

For assessment, Pedagogical Decision selects a requirement \(Q\) containing a normalized **joint TargetLaw** over typed target points (actual model, exact educational scope, hard constraints). Educational Action realizes the selected requirement; it does not independently reselect learner-specific intent. Non-assessment actions do not require an assessment family.

## Operational architecture in one cycle

An initialized learner acquires one exclusive learning-cycle slot. The workflow binds an authenticated learner snapshot and fixed eligible resource view. PD selects the requirement and EA realizes a legal item. The **first irreversible boundary** is durable adoption of the exact Presentation, model, policy, realization, and recoverable canonical payload **before delivery**.

A genuine original response is accepted only against that committed attempt. Acceptance, diagnosis, and authorized LearnerTwin state/history management are distinct. The bounded local workflow uses caller-owned transactions to couple applicable slot, event, response, and terminal state changes. This does not imply a universal cross-store transaction.

An identical retry recovers the original authenticated event. Uncertain acknowledgment does not authorize regeneration of the item, replacement of the model, reacceptance of changed bytes, or a fabricated default learner state. Missing, incompatible, or corrupt required evidence fails closed.

The [Technical White Paper](./white-paper.md) provides the full operational and mathematical contracts. The bounded implementation is not a claim of population calibration or universal curriculum coverage.
