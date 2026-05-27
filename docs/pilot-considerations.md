# Pilot Considerations

This document outlines possible development stages for discussion. It does not approve or initiate development.

## Stage 0: Demonstrator

Purpose: show the idea with minimal risk.

Possible scope:

- synthetic or approved open documents only;
- small corpus;
- manual upload or static examples;
- no sensitive data;
- no production claim.

Possible output:

- working-style demonstration of Q&A behavior;
- visible citations;
- documented failure modes;
- stakeholder feedback.

Approval required before using any real official source material.

## Stage 1: Secure MVP

Purpose: prove whether the architecture could work under controlled conditions.

MVP goal: prove that MILREG AI could answer natural-language questions from a limited approved regulation corpus with precise, verified citations, and could refuse cleanly when no verified source is available.

Possible scope:

- one approved document family;
- controlled ingestion;
- source citations;
- basic access control;
- audit logging concept;
- Swiss/EU model endpoint or controlled provider comparison.

Possible success criteria:

- users can ask natural-language questions;
- the system can find the relevant regulation passage;
- the answer is understandable and useful for military training or leadership context;
- every substantive answer includes a verifiable source;
- refusal when no verified source exists;
- acceptable latency;
- no sensitive data leakage.

Approval required before real users, real documents, audit logging, or provider access to non-public content.

## Stage 2: Controlled Pilot

Purpose: test with selected authorised users after security and governance review.

Possible scope:

- selected AdA, Kader, or Ausbildner;
- approved corpus;
- feedback mechanism;
- anonymised analytics;
- security review.

Possible success criteria:

- time saved in regulation lookup;
- user trust;
- citation accuracy;
- safe refusal behavior;
- training-gap insights.

Approval required for participant selection, corpus selection, logging, support process, and incident handling.

## Stage 3: Production Option

Purpose: evaluate whether an official system should exist.

Possible scope:

- approved identity integration;
- official document sync;
- classification-aware access;
- approved hosting;
- monitoring;
- red-team testing;
- incident process;
- long-term governance.

This stage should not be treated as automatic. It would require a formal military decision, security acceptance, data protection review, operational ownership, and funding.

## Possible First Corpus

A realistic first corpus should be narrow and approved. A leadership-regulation family could be evaluated because it may be coherent, relevant to training, and useful for citation demonstrations.

An illustrative candidate corpus for discussion is `50.000 Führungsreglemente der Armee`.

Possible candidate documents include:

- 50.010 Militärstrategische Führung 17;
- 50.020 Operative Führung 17;
- 50.030 Taktische Führung 17;
- 50.040 Führung und Stabsorganisation 17;
- 50.040.01 Auszug FSO 17 für Zugführer;
- 50.041 Begriffe Führungsreglemente der Armee 17.

These references are candidate examples only. They require formal approval before any ingestion, indexing, pilot use, or provider processing.

No real corpus should be added to this repository.
