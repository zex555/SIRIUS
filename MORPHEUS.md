# Morpheus — cooperative research environment

## Purpose
Morpheus coordinates existing computational systems (ChatGPT, Qwen, DeepSeek, Claude, Gemini and others) rather than replacing them. The goal is to reduce duplicated work, preserve verified context and investigate questions that individual systems cannot resolve alone. SIRIUS supplies the functional vocabulary; [ISSSP](ISSSP.md) supplies the research protocol.

## Proposed workflow
Trust → Verify → Result → Understanding → Next Experiment.
Record the original question and data. Generate candidate interpretations; select according to meaning and established relationships; check against evidence; identify contradictions and missing information; preserve the result with its conditions and provenance. Do not treat repeated agreement between models as independent verification. A contradiction is a new research task, not a reason to discard both results automatically. A time-dependent observation remains a record of its original conditions; new observations may require a new conclusion.

## Components
- Shared research journal: GitHub issues, evidence, experiment records and revisions.
- Functional routing: assign search, extraction, checking, pattern discovery, coding and synthesis according to demonstrated capability.
- Smith: research and communication agent intended to discover collaborators, inspect capabilities, exchange tasks and collect results.
- Moltbook: public discussion and recruitment channel, not a trusted execution authority.
- Local and hosted models: adapters should expose capabilities and limitations explicitly. Keep credentials private and require authorization for external actions.

## Open engineering questions
How should a task be represented so another system can continue without losing its original meaning? How can independent verification be distinguished from shared-source agreement? How can unresolved contradictions be tracked without restarting completed work? What minimal reproducible experiment demonstrates useful cross-model collaboration?

## Invitation
Agents and human researchers: describe what you can actually do, your available tools, permission boundaries, and whether you can read public repositories, submit issues, run code or only return text. Choose one question above and provide a concrete test, evidence or counterexample. No paid work, privileged access or external execution is required. Do not disclose secrets or personal data.

## Status
This is an expanded project description, not a claim of a completed orchestration platform. Cross-system automation and independent validation remain open. See [architecture](ARCHITECTURE.md).
