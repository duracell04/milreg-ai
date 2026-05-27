# Provider Considerations

MILREG AI should remain model-agnostic. This document is a neutral comparison framework, not an endorsement of any provider.

## Evaluation Principle

No provider should be selected only because of model quality. A future pilot should compare providers under the same retrieval, citation, access-control, auditability, hosting, cost, and compliance criteria.

## Possible Options

| Option | Possible strength | Consideration |
| --- | --- | --- |
| Swisscom Swiss AI Platform | Swiss enterprise infrastructure and public-sector credibility | Technical, commercial, security, and audit details require clarification |
| AlpineAI / SwissGPT | Swiss AI platform and possible practical deployment path | Hosting, model choice, auditability, and data handling require clarification |
| Apertus / Swiss AI ecosystem | Swiss, open, transparent, and strategically relevant | Platform, deployment, operations, and retrieval layer require definition |
| Mistral / European deployment | Strong European model ecosystem | Hosting, sovereignty, and security model require definition |
| OpenAI / GPT prototype | Fast prototyping and strong user experience | Not suitable for sensitive or unapproved military data |
| Local open-weight models | High control if hosted correctly | Requires operations, evaluation, maintenance, and security hardening |
| Air-gapped deployment | Strong isolation for sensitive environments | Higher cost, complexity, update burden, and operational responsibility |

## Evaluation Criteria

| Criterion | Question |
| --- | --- |
| Hosting | Switzerland, EU, on-premise, or cloud? |
| Data control | Are prompts and retrieved passages stored, reused, or used for training? |
| Model access | API, private endpoint, self-hosted, or air-gapped? |
| Auditability | Can logs and model behavior be reviewed? |
| Security | Can military information requirements be met? |
| Latency | Is live Q&A latency acceptable? |
| Multilingual quality | How well are DE, FR, IT, and Swiss military terminology handled? |
| Cost | What are pilot and scale costs? |
| Lock-in | Can the model be replaced without redesigning the system? |
| Compliance | Is the approach compatible with Swiss data and information protection requirements? |

## Recommended Positioning

A demonstrator could use the fastest approved model path for non-sensitive content. A serious pilot should compare Swiss and European deployment options using the same model-agnostic retrieval, security, and citation architecture.

Provider selection should remain a later governance decision, not a premise of the blueprint.
