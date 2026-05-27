# Vision and Scope

This document translates the current MILREG AI vision into an English stakeholder blueprint. It is a proposal for discussion only and does not approve development, deployment, document ingestion, or pilot operation.

## Vision

MILREG AI could become the secure, citable regulations companion for the Swiss militia army.

The vision is not another chatbot, but a trustworthy knowledge interface between official regulations, training, and military practice. Authorised members of the armed forces, cadre, and instructors could ask regulation questions in natural language and receive understandable answers that are grounded in verified sources.

MILREG AI should support the militia army where knowledge is often difficult to access in daily practice: recruit school, refresher courses, training preparation, leadership questions, and quick lookup of responsibilities, terminology, and procedures.

The core principle remains:

> No verified source, no substantive answer.

MILREG AI would not replace the chain of command, commanders, instructors, military judgement, official instruction, or legal responsibility. It should support, explain, refer, and reduce friction.

Longer term, and only after formal approval, MILREG AI could become more than a regulations Q&A concept. It could evolve into a secure training and leadership assistance layer that connects regulations, explanations, lessons, exercise scenarios, decision-making, and communication skills. Anonymised analysis of frequent questions and unanswered topics could help show where recurring uncertainty appears in the militia system.

## In Scope for a Possible First Pilot

The first pilot should remain narrow, secure, and demonstrable.

Possible in-scope areas:

- approved, unclassified official regulations and training documents;
- natural-language questions as they arise in service practice;
- source-bound answers with regulation, paragraph, section, version, and language where available;
- controlled retrieval-augmented generation instead of training a model on sensitive documents;
- a role and access concept, even if the first pilot starts with open documents only;
- Swiss or European deployment options evaluated in a model-agnostic way;
- auditability of answers, sources, and system decisions;
- anonymised improvement insights showing which regulation areas are often unclear.

The official document should remain the source of truth. MILREG AI should be treated as a possible retrieval, citation, and explanation layer on top of approved sources.

## Out of Scope for a Possible First Pilot

The following should remain outside the first pilot:

- classified, confidential, internal, or restricted documents without formal approval;
- personal data;
- operational live data;
- current troop locations;
- deployment orders or situation information;
- free web browsing as a knowledge source;
- uncontrolled user uploads;
- automatic military decisions;
- replacement of commanders, instructors, official channels, legal responsibility, or the chain of command;
- fine-tuning a model on sensitive military content as a first step.

Internal or classified use would require a separate security decision by the responsible authorities.

## MVP Goal

A possible MVP should prove one narrow capability: MILREG AI can answer natural-language questions from a limited approved regulation corpus with precise, verified citations, and can refuse cleanly when no verified source is available.

No sensitive data should be processed in the MVP.

## Candidate MVP Corpus

An illustrative candidate corpus for discussion is:

```text
50.000 Führungsreglemente der Armee
```

Possible candidate documents include:

- 50.010 Militärstrategische Führung 17
- 50.020 Operative Führung 17
- 50.030 Taktische Führung 17
- 50.040 Führung und Stabsorganisation 17
- 50.040.01 Auszug FSO 17 für Zugführer
- 50.041 Begriffe Führungsreglemente der Armee 17

These references are candidate examples only. They are not included in this repository and should not be ingested, mirrored, indexed, or used in a pilot without formal approval.

## One-Sentence Scope

MILREG AI could start as a secure, source-bound RAG pilot over approved Swiss Army regulations and later, if formally approved, be extended into a role-based, auditable training and leadership assistance concept for the militia army.
