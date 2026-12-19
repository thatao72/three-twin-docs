# ThreeTwin Architecture

## A learning system that distinguishes what a student did from what they know

Imagine a student solving a calculus problem. They differentiate a composite function but forget to multiply by the derivative of the inner function.

A conventional learning system might mark the answer wrong and assign another question. But a wrong answer does not tell us, by itself, *why* it was wrong. Did the student misunderstand the chain rule? Did they understand it but make an algebraic slip? Would a different question help distinguish those possibilities?

**ThreeTwin is an architecture for making those distinctions explicit.** It connects educational content, the meaning of a learning activity, and an evolving estimate of a learner's knowledge. It separates what was actually observed from what the system infers, and it separates that inference from decisions about what to do next.

The aim is not to claim that software can read a student's mind. It is to make personalized learning decisions from defined evidence, under explicit mathematical and operational rules.

## 1. Why three Twins?

![Three governed Twins provide distinct information to active Product Capabilities: mathematical truth, teaching policy, and accepted learner belief.](./images/three-twins.svg)

*Figure 1. The Twins are passive sources of governed information; Product Capabilities perform the active work. Arrows show information use, not unrestricted mutation of Twin state.*

ThreeTwin has three complementary bodies of educational memory. A *Twin* is not a chatbot or an independent agent. It is a governed source of information that active software capabilities can use.

| Twin | The question it answers | In our calculus example |
| --- | --- | --- |
| **KnowledgeTwin** | What is mathematically valid, and what knowledge is involved? | It knows the chain rule, the problem's structure, and what counts as a valid derivative. |
| **TeachingTwin** | What are we trying to teach or measure, and what would different responses mean? | It defines the educational objective and which mistakes an assessment can meaningfully distinguish. |
| **LearnerTwin** | What do we currently have reason to believe about this particular learner? | It holds an accepted estimate of the learner's knowledge and the history relevant to that estimate. |

The distinction matters. A mathematical solution is not a teaching objective. A teaching objective is not evidence that an individual learner has mastered it. And an estimate about one learner should not silently redefine the mathematical truth or the assessment policy.

The Twins store these different kinds of information. **Active Product Capabilities** perform the work: selecting an educational action, generating or realizing a task, interpreting an answer, verifying mathematics, measuring the response, and proposing an update to learner belief.

## 2. Follow one learning cycle

![Seven-step learning cycle from pedagogical decision through committed presentation, original response, measurement, inference, and authorized LearnerTwin update.](./images/learning-cycle.svg)

*Figure 2. The exact presentation is committed before delivery. The inferred learner belief is a proposal until an authorized update accepts it.*

Consider the same calculus question, from choosing an activity to deciding what to do next.

1. **Choose the educational purpose.** Pedagogical Decision (PD) uses the accepted learner state and governed Teaching information to choose what kind of learning activity is appropriate. An assessment is one possibility; not every activity needs to be a test.
2. **Realize the activity.** Educational Action (EA) selects and realizes a legal activity that satisfies the chosen requirement. For an assessment, the mathematical problem and its Teaching assessment policy must remain compatible.
3. **Commit what will be shown.** Before delivery, the workflow durably records the exact question, relevant policy, actual response model, and the information needed to recover that presentation. A retry must not quietly substitute a different question.
4. **Receive the student's original response.** The system keeps the response tied to that exact presented activity. It does not treat a later reinterpretation as a new original answer.
5. **Understand and measure the response.** Semantic interpretation identifies what the student expressed. Knowledge verification checks the mathematics. Teaching measurement describes the educationally meaningful result.
6. **Update the estimate, subject to authorization.** A configured statistical Response Model evaluates the measurement and produces a proposed updated learner belief. That proposal becomes accepted LearnerTwin state only through authorized management.
7. **Decide again.** The next learning decision can use the newly accepted state and the available educational resources.

This is a **closed learning loop**, but it is not an automatic “wrong answer means low ability” rule. Each stage has a different responsibility.

## 3. Why observation is not the same as knowledge

Suppose two students give the same incorrect derivative. One may have a persistent misunderstanding of composite functions; the other may know the rule but make a transient mistake.

The visible answer is an **observation**. The student's underlying understanding is **latent**: it cannot be read directly from one response.

ThreeTwin therefore keeps three things distinct:

- **Evidence:** what the student actually submitted and what the governed assessment measured.
- **Inference:** what that evidence suggests about possible learner states, given an explicit statistical model.
- **Accepted learner state:** the coherent estimate that the system has been authorized to retain.

This distinction also prevents a subtle mistake: treating each knowledge coordinate as an isolated mastery percentage. Understanding of different topics may be related. ThreeTwin's learner estimate is a **joint belief** about the relevant latent state. Individual-topic summaries can be derived from it, but the architecture does not assume the topics are independent.

A response may also change the learner's underlying state—for example, the act of answering or receiving an experience may affect learning. The Response Model represents observation and possible state evolution **together**, rather than updating belief and then applying an unrelated second transition.

## 4. How content, measurement, and inference fit together

The architecture uses precise educational coordinates so that content, measurement, and learner inference can refer to the same intended learning responsibilities.

A coordinate pairs an admitted item of **Knowledge** with an observable-performance **Responsibility**. For example, “understands the chain rule” is not automatically interchangeable with “can correctly apply the chain rule to this class of problems.” The admitted pairing is governed, rather than inferred from a loose topic label.

For an assessment, a reusable object combines:

- a **mathematical problem family** owned by KnowledgeTwin; and
- an **assessment policy** owned by TeachingTwin, which defines the intended educational measurements.

A particular problem can be realized from the family without silently changing that assessment policy. Teaching also defines typed measurement indices: they tell the system *what kind of result* is being recorded, rather than being learner scores themselves.

The configured Response Model connects the resulting measurements to a joint learner-state estimate. It must be applicable to the actual assessment and observation; a mathematically well-formed probability model is not automatically appropriate for every question or learner.

## 5. What makes the system governable?

Personalization requires more than a prediction model. It also requires a trustworthy account of what happened.

ThreeTwin distinguishes **selecting an educational intent** from **realizing a concrete activity**. It commits the exact learner-facing presentation before delivery, ties the original answer to that presentation, and keeps response acceptance, diagnosis, and learner-state management separate.

If a request is retried after an uncertain acknowledgment, the workflow recovers the original committed event where possible. It does not invent a new question or a default learner state to make the process appear successful. Missing or conflicting required evidence is rejected rather than guessed.

These are architectural commitments, not a claim that every possible distributed deployment is already implemented. The current bounded workflow uses local transaction guarantees where applicable; it does not assume one transaction can cover every external system.

## 6. What is different from a conventional adaptive quiz?

A simple adaptive quiz can choose the next question from a score or a recent right/wrong result. ThreeTwin aims to preserve the meaning of the steps that connect a response to the next educational decision.

The central differences are **separation of responsibilities**, **measurement before inference**, **joint rather than automatically independent learner belief**, and **traceable educational decisions**. The architecture makes it possible to ask not only “What did the student answer?” but also “What did this activity validly measure?”, “Which inference model was actually used?”, and “Why is the next action justified?”

That does **not** by itself establish that the model is well calibrated, that the selected activity is optimal, or that the system covers an entire curriculum. Those require separate evidence and validation.

## 7. Where to go deeper

This overview describes the conceptual flow without requiring probability notation. The [Technical White Paper](./white-paper.md) develops the formal objects, joint observation/state model, inference equations, decision requirements, and operational recovery rules.

The authoritative architecture contracts remain in [ThreeTwinArchitectureNext](https://github.com/thatao72/three-twin-architecture-next). This site is an explanatory publication, not a separate source of product authority.
