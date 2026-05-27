# Possible Architecture

This document describes a possible architecture for MILREG AI as a blueprint only. It is not final, approved, deployed, or procurement-ready.

## Conceptual Flow

```text
User
  -> Identity / Login
  -> Role and Access Policy
  -> MILREG AI Interface
  -> Query Router
  -> Approved Document Index
  -> Hybrid Retrieval
  -> Citation Verification
  -> Model-Agnostic Answer Layer
  -> Answer with Source / Clarification / Refusal
  -> Audit Log + Anonymised Usage Analytics
```

The official document environment should remain the source of truth. MILREG AI could become a secure retrieval, citation, and explanation layer on top of approved sources.

## Source of Truth

A future system should not become an uncontrolled parallel archive. Source documents should come from an approved official environment or controlled mirror, subject to document-owner approval.

Illustrative synthetic metadata:

```yaml
regulation_number: "SYN-50.040"
title: "Synthetic Leadership Regulation Example"
language: "de"
version_date: "2026-01-01"
valid_from: "2026-01-01"
classification: "synthetic-example"
document_type: "example"
source_system: "synthetic source"
owner: "example owner"
```

## Ingestion Considerations

Document ingestion could be more important than model choice. Regulations should not be split into arbitrary text chunks if a structured parser is available.

A possible parser could preserve:

- regulation number;
- chapter;
- section;
- paragraph;
- subsection;
- tables;
- appendices;
- version and language;
- classification and access metadata.

Important open questions include OCR quality, table extraction, multilingual alignment, version tracking, classification tagging, and citation map creation.

## Retrieval Considerations

A future architecture should evaluate hybrid retrieval instead of relying only on vector search.

Possible retrieval methods:

| Method | Purpose |
| --- | --- |
| Keyword search | Exact terms, abbreviations, regulation numbers |
| Vector search | Natural-language meaning |
| Metadata filtering | Language, version, document class, access rights |
| Reranking | Selection of the most relevant passages |
| Citation verification | Confirmation that sources exist and support the answer |

Access control should happen before retrieved text is sent to any model.

## Answer Layer

The answer layer should remain model-agnostic. A prototype could use one provider for speed, while a serious pilot should compare providers under the same retrieval, security, citation, and audit architecture.

The answer layer should be constrained by the retrieved authorised passages. If citation verification fails, the system should not claim certainty.

## Non-Final Decisions

The following decisions require formal review before implementation:

- approved source systems;
- document classifications and allowed corpora;
- identity integration;
- hosting model;
- model provider or on-premise deployment;
- audit retention policy;
- security review and red-team process;
- operational ownership.
