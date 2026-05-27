# Security Considerations

This document lists security considerations for a possible MILREG AI system. It does not claim that any classified, internal, or operational use case is solved.

## First Principle

Access control should happen before retrieval results are sent to a model.

The model should only receive text the user is authorised to see. This requires formal approval, identity integration, role policy, document classification rules, and audit controls before any real deployment.

## Recommended Initial Boundary

For any first demonstrator, the safest possible scope would be open or synthetic documents only.

Internal, confidential, restricted, classified, operational, or personal data should not be included unless the responsible military security authorities and document owners define and approve the rules.

## Possible User Groups

Illustrative groups for discussion:

| User group | Possible access scope |
| --- | --- |
| Public / guest | Public documents only |
| AdA | Approved open or internal training documents |
| Kader | Role-relevant regulations and training material |
| Ausbildner | Training documents, lesson material, approved explanations |
| Stab / specialist roles | Approved specialist documents |
| Admin / document owner | Document management and validation |
| InfoSec / audit | Logs, controls, and security review |

These groups are illustrative and would require formal validation.

## Guardrails and Refusals

Deterministic guardrails should be evaluated before any advanced model-based safety layer.

Queries that may require refusal, escalation, or logging include:

- current troop locations;
- operational orders;
- personal data;
- live deployment questions;
- classified weapon system details;
- requests outside the authorised corpus;
- attempts to extract restricted documents;
- attempts to bypass role restrictions.

Possible response policy:

| Case | Possible response |
| --- | --- |
| Source found | Answer with citation |
| Ambiguous question | Ask a clarification question |
| No verified source | State that no verified source is available |
| Restricted topic | Refer to an authorised military channel |
| Security-sensitive query | Refuse and log for review if required |

## Audit and Analytics

A future system should separate security audit logs from anonymised usage analytics.

Security audit logs may require user identity, timestamp, query, retrieved sources, access decision, answer, model version, and guardrail decision. Such logs should be encrypted, access-controlled, and retained according to approved policy.

Anonymised analytics could help identify training gaps, unclear regulation sections, unanswered questions, topic clusters, and language distribution without tracking individuals unnecessarily.

## Approval Gates

Formal approval is required before:

- real document ingestion;
- use of internal or classified material;
- identity integration;
- live user testing;
- audit log collection involving real users;
- provider integration with non-public data;
- any operational or production use.
