# Governance Considerations

MILREG AI would require clear governance before any real development or deployment. This document lists decision points for stakeholders.

## Ownership

The following responsibilities should be assigned before real work begins:

- document ownership and approval;
- information security ownership;
- data protection review;
- system ownership;
- operational support;
- incident response;
- model and provider evaluation;
- user training and acceptable-use guidance.

## Document Governance

A future system should only ingest documents through an approved process. Document owners should define what is allowed, which versions are valid, which languages apply, and which classifications or access rules are required.

The repository should not become a parallel archive for real military documents.

## Citation Governance

Every substantive answer should be traceable to approved sources. A citation verifier should confirm that:

- the cited document exists;
- the cited paragraph or section exists;
- the cited version is current or clearly marked as historical;
- the cited passage supports the answer.

If verification fails, the system should not pretend certainty.

## Analytics Governance

Anonymised analytics could be strategically valuable because they may show where militia members struggle with regulations or training documents.

Anonymised frequently asked questions, unanswered queries, unclear source passages, and topic clusters could help identify recurring friction points in the militia system. Used carefully, this could make training, documentation, leadership preparation, and regulation clarification smarter without turning the system into individual monitoring.

Before collecting real usage data, stakeholders should define:

- what may be logged;
- what must be anonymised;
- retention periods;
- access rights;
- review process;
- deletion process;
- whether query text may contain sensitive information;
- who may review aggregated analytics;
- how insights may feed back into training or document improvement.

## Related public research

Elias Schneider’s [2026 *stratos* study](https://www.vtg.admin.ch/dam/de/sd-web/uji651MxL5mW/stratos_zeitschrift_2_26.pdf#page=43) ([author’s summary](https://www.linkedin.com/posts/elias-schneider-95b757164_stratos-2-27-forschung-schneider-eo-ugcPost-7538565088304136193-Wuhf/)) reports an association between entrepreneurial orientation and perceived unit performance among 217 survey respondents (r = 0.614). The cross-sectional, self-reported study is organisational context only: it does not evaluate MILREG AI, access to regulations, or the effects of analytics.

## Military Decision Points

Formal decisions are required before:

- using real official documents;
- connecting to LMS or another official source;
- integrating identity systems;
- selecting a provider for non-public data;
- running a pilot with real users;
- collecting audit logs;
- using internal or classified material;
- moving from demonstration to official operation.

## Public Repository Rule

This repository should remain public-safe. It should contain only blueprint material and synthetic examples unless the responsible authorities approve a different scope in writing.
