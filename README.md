# MILREG AI

## Blueprint for a Secure, Source-Verified Regulations Companion

MILREG AI is a concept, blueprint, and thinking document for discussion. It explores how authorised users could ask questions about official Swiss military regulations and training documents in natural language, while receiving answers grounded in verified sources and exact citations.

This repository is not an approved military system, not a procurement specification, and not a working product. It is intended to support stakeholder discussion, security review, governance planning, and possible pilot scoping before any decision to develop.

## Vision

MILREG AI could become a secure, citable regulations companion for the Swiss militia army. The vision is not another chatbot, but a trusted knowledge interface between official regulations, training, and military practice.

Authorised members of the armed forces, cadre, and instructors could ask regulation questions in natural language and receive understandable answers that remain tied to verified sources.

MILREG AI should support areas where regulation knowledge is often hard to access in daily service: recruit school, refresher courses, training preparation, leadership questions, and quick lookup of responsibilities, concepts, and procedures.

MILREG AI would not replace the chain of command, commanders, instructors, military judgement, official orders, or legal responsibility. It should support, explain, refer, and reduce friction.

Longer term, and only with formal approval, MILREG AI could become more than a regulation Q&A concept: a secure training and leadership assistance layer that connects regulations, explanations, lessons, exercise scenarios, decision-making, and communication skills. Anonymised insight into frequent questions and unanswered topics could help identify recurring training gaps without tracking individuals unnecessarily.

## Core Principle

No verified source, no substantive answer.

A future MILREG AI system should not answer regulation questions from general model knowledge. It should retrieve authorised passages, verify citations, and either answer with sources, ask for clarification, or state that no verified source is available.

## Public Repository Boundary

This repository contains blueprint documentation only.

It does not include:

- real military regulations or PDFs;
- LMS exports;
- classified, internal, restricted, or operational material;
- personal data;
- real user queries from service, training, WK, or military operations;
- application code, APIs, indexes, prompts, or deployment configuration.

Any examples in this repository should be synthetic and illustrative only.

## Approval Requirement

No real development, real document ingestion, live pilot, internal deployment, classified use, or operational use should proceed without formal approval from the responsible military authorities, document owners, information security functions, and data protection stakeholders.

Open or public documents could be considered for a demonstrator only after the relevant approval path is clarified.

## Blueprint Topics

- [Vision and Scope](docs/vision-and-scope.md)
- [Brandbook Blueprint](docs/brandbook.md)
- [Possible Architecture](docs/architecture.md)
- [Security Considerations](docs/security-considerations.md)
- [Pilot Considerations](docs/pilot-considerations.md)
- [Provider Considerations](docs/provider-considerations.md)
- [Governance Considerations](docs/governance-considerations.md)

## Positioning

MILREG AI should remain model-agnostic. Swisscom, AlpineAI, Apertus, Mistral, OpenAI, on-premise open-weight models, air-gapped deployments, and future model options should be evaluated under the same retrieval, security, citation, hosting, auditability, cost, and compliance criteria.

The long-term value would not come from one model provider alone. It would come from controlled ingestion, access control, retrieval quality, citation verification, auditability, military user experience, and feedback loops that help improve training and regulation clarity.

## One-Sentence Description

MILREG AI is a proposed secure, source-verified, and model-agnostic regulations companion for the Swiss militia army: official documents remain the source of truth, access should be controlled before retrieval, answers should cite verified sources, and anonymised insights could help improve training and regulation clarity.
