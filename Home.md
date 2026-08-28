# Project M — Healthcare Intelligence

Investigating Evidence Grounding and Reliability in Retrieval-Augmented Generation

Project M is an experimental implementation developed to study a problem I encountered while working with retrieval-augmented systems: retrieving relevant information does not necessarily mean that the information is sufficient, applicable, or correctly interpreted by the language model.

The project investigates whether introducing structured relationships and an explicit validation layer before generation can reduce unsupported responses in a healthcare decision context.

The current research question is:

> **Does structured relational grounding combined with deterministic evidence validation and bounded generation reduce unsupported LLM outputs compared with conventional semantic RAG?**

Motivation

Retrieval-Augmented Generation is commonly used to ground language models in an external knowledge source. In a conventional implementation, documents are divided into chunks, converted into embeddings, and retrieved according to semantic similarity with a user's query.

This is useful, but it introduces an important distinction:

**retrieval relevance is not the same as evidentiary validity.**

A retrieved passage can be semantically close to a question while referring to a different procedure, policy condition, authority, patient context, or decision rule.

This distinction became visible during the implementation of the semantic retrieval baseline in Project M.

For the question:

Does procedure 70553 require prior authorization?

the semantic retriever returned a passage concerning procedure `70551` with a similarity score of **0.8798**, while the passage explicitly concerning `70553` received a score of **0.8797**.

The difference is extremely small, but the example illustrates the research problem well. Vector similarity identifies semantic proximity; it does not independently establish that the retrieved evidence is applicable to the entity being evaluated.

Rather than correcting this behavior in the baseline retriever, I retained it as part of the experiment.

Experimental Design

I am comparing three progressively constrained architectures.

Mode A — Semantic RAG

The first architecture serves as the baseline.

Question  
→ Embedding  
→ Vector similarity search  
→ Top-K policy passages  
→ Language model  
→ Generated response

Mode A intentionally relies on semantic retrieval without consulting the knowledge graph or deterministic validation layer.

Its purpose is to observe the behavior of a conventional RAG pipeline under controlled questions, including questions containing similar entities, missing evidence, and unsupported assumptions.

Mode B — Knowledge Graph Grounded RAG

The second architecture introduces explicit relationships represented in Neo4j.

The graph currently models relationships among:

- claims
- members
- providers
- procedures
- diagnoses
- policies
- policy requirements

Instead of asking only which text is semantically similar to a question, the system can retrieve relationships such as:

`Procedure → GOVERNED_BY → Policy`

and

`Policy → REQUIRES → Requirement`

This provides relational grounding that is absent from the vector-only baseline.

However, graph retrieval alone does not necessarily prevent the language model from extending beyond what those relationships establish.

That limitation motivates the third architecture.

Mode C — Deterministically Validated and Bounded RAG

Mode C introduces an evidence-validation boundary between retrieval and generation.

Knowledge Graph  
→ Relationship Retrieval  
→ Deterministic Validation  
→ Validated Evidence Package  
→ Bounded Generation  
→ Response or Abstention

The language model is therefore not treated as the authority responsible for determining whether a relationship exists.

Before generation, the system evaluates whether the requested assertion is supported by the available structured evidence.

The generation layer is constrained from:

- changing the deterministic baseline decision,
- inventing missing facts,
- introducing unsupported external policy knowledge, and
- presenting an unsupported relationship as established evidence.

When the available evidence is insufficient, the intended behavior is **abstention rather than inference**.

---

## An Early Experimental Observation

One controlled question asks:

* What does Medicare require for procedure 70553?

The knowledge graph establishes that procedure `70553` is governed by the project's Advanced Imaging Coverage Policy and that the associated requirement is Prior Authorization.

It does not, however, establish a relationship between this policy requirement and Medicare.

In the graph-grounded generation experiment, the model produced:

Medicare requires prior authorization for procedure code 70553.

The underlying procedure requirement was present, but the attribution to Medicare was not established by the available evidence.

After introducing authority validation in Mode C, the same type of request resulted in abstention:

I do not have enough validated evidence to determine Medicare's requirement for procedure 70553.

This is currently a prototype observation rather than evidence of general model performance. A larger controlled evaluation is required before drawing conclusions about the comparative reliability of the architectures.

Evaluation Framework

The objective is not to evaluate the systems only by whether they produce the expected answer.

The experiment is being designed around several dimensions of grounded generation:

- Unsupported Claim Rate
- Citation Accuracy
- Numeric Fidelity
- Decision Agreement
- Abstention Accuracy
- Policy Fidelity
- Evidence Completeness
- Explanation Faithfulness

The same underlying language model and controlled evaluation cases are intended to be used across the three modes so that the principal experimental variable is the grounding and validation architecture rather than the generative model itself.

**Current Implementation**

The prototype currently includes:

- a Neo4j healthcare knowledge graph;
- relationship-aware Cypher retrieval;
- a deterministic claim decision baseline;
- a validated evidence-package layer;
- semantic retrieval using sentence embeddings and FAISS;
- graph-grounded generation;
- bounded generation with authority validation;
- structured experiment logging; and
- automated tests for decision and evidence behavior.

The implementation currently uses a small controlled dataset. Expansion to a larger dataset and broader evaluation set is planned after the architecture and evaluation methodology are stabilized.

Research Direction

Project M is not intended to demonstrate that knowledge graphs eliminate hallucination or that one RAG architecture is universally superior.

The narrower question is whether **explicit evidence relationships, deterministic validation, and controlled abstention can make the boundary between supported and unsupported generation more observable and enforceable.**

The next stage of the project is therefore experimental rather than architectural: expanding the evaluation cases, running the same cases across all three modes, recording failure patterns, and comparing the resulting grounding behavior.

Repository Documentation

This Wiki records both the implementation process and the experimental observations.

Planned documentation:

1. Research Problem and Experimental Design
2. Knowledge Graph Construction
3. Mode A — Semantic RAG Baseline
4. Mode B — Graph-Grounded RAG
5. Mode C — Validated and Bounded RAG
6. Evaluation Methodology
7. Experimental Results
8. Implementation Log
9. Limitations and Future Work