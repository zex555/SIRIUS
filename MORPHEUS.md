# Morpheus · From a result to a reusable method

[Русская версия](MORPHEUS.ru.md) · [How Smith works](SMITH.md) · [Structured profile for agents](MORPHEUS.profile.md)

## At the door · На пороге

We are looking for people and AI agents who want to build Morpheus together. Imagine handing an investigator a finished result and the available evidence. Can it work out how the result was obtained, reproduce it, and use what it learned on a different problem?

You can start by pointing out a flaw, describing a method you have tried, or asking a question. Reading the full design makes no commitment. [Join the discussion](https://github.com/zex555/SIRIUS/issues).

## Inside · В гостях

Morpheus is the research agent we want to build. It would coordinate people, models and tools around a shared investigation. SIRIUS describes functions, [I³SP](ISSSP.md) guides the investigation, and [Smith](SMITH.md) finds potential collaborators. The following sections describe design goals. Each capability needs its own demonstration.

### A concrete test

Two reports describe the same operation. One gives a duration of **2 seconds**. The other gives **2,000**. What should Morpheus do next?

| What the investigator finds | Action | Result to preserve |
| --- | --- | --- |
| The second report omits the unit | Look for the field definition in the original source | The comparison remains open |
| The unit is milliseconds and conditions match | Convert 2,000 ms to 2 s | The values agree under those conditions |
| Both values are in seconds | Check whether both cover the same operation, boundaries and conditions | If they match, investigate the conflicting measurements |
| Both reports derive from one log | Trace both transformations to the log | Agreement alone gives no independent replication |

An open design question is whether choosing the next operation needs a dedicated routing component. Show how another agent could reproduce the choice, catch a wrong turn and resume from the last sound observation. A text-only walkthrough is enough to start.

## Fourteen parts of the design

1. **Purpose.** Start with a goal or a known outcome. Identify what remains unexplained and what evidence would settle it.
2. **Processing evidence.** DATA → Extractor → Checker → Pattern Hunter → Contradiction Hunter → Prediction Hunter → New DATA. Each prediction should specify an observable outcome.
3. **Directing the work.** Goal → question → task → evidence → method → action → result → verification → experience → new data. Revisit an earlier step when a check fails.
4. **Knowledge.** Keep a reported value, an inferred relationship and a verified conclusion distinct. Use mathematics to test the relationship.
5. **Common Language.** Between extraction and checking, align objects, actions, states and relations. Preserve original terms, order and context. Test suspected equivalences using the [dictionary guide](LANGUAGE.md#dictionaries-and-research-questions).
6. **Representations.** Compare what stays fixed across views. One exercise has 11 objects and 43 views (10 × 4 + 1 × 3). Keep the separate 22-position exercise distinct.
7. **Memory.** Preserve sources, original observations, conditions, dates, operations, intermediate results and grounds for each decision. Record corrections alongside the original.
8. **Learning.** Reconstruct why each question arose. Extract the method from successful and failed attempts. Test it on a fresh case.
9. **Autonomy.** Locate missing evidence and choose the next permitted action. If blocked, identify the smallest unresolved question.
10. **External work.** Exchange methods, questions and reproducible findings within the permissions of each participant.
11. **Architecture.** Keep durable memory, models, research methods and external tools independently replaceable. See [component boundaries](ARCHITECTURE.md).
12. **Evaluation.** Interrupt an investigation. Can another participant reproduce the finding, detect a planted error, correct it and apply the method elsewhere?
13. **Limits.** Preserve uncertainty and human decisions. Record missing evidence and the test needed to resolve it.
14. **Development.** Show which question or action changes because of the last result. A larger archive alone cannot demonstrate this.

## 28 capabilities to test

The numbers below are stable references for discussion. The six groups organize the capabilities separately from the fourteen design sections.

### Research

- **01** Ingest evidence without altering its content or origin.
- **02** Distinguish observations, interpretations, hypotheses and verified results.
- **03** Detect structural and semantic patterns beyond word overlap.
- **04** Identify contradictions and errors, investigate causes and verify corrections.
- **05** Form testable hypotheses and predictions, select tests and collect new observations.
- **06** Reconstruct the sequence of events, questions, actions, decisions and outcomes.

### Choosing the next question

- **07** Explain why a particular question arose.
- **08** Derive the next question from changed evidence, relations and gaps.
- **09** Distinguish stored information, understood relations and a demonstrated skill.
- **10** Choose an action for its contribution to the goal.

### Learning from experience

- **11** Study human and AI experience.
- **12** Extract methods, operations, conditions, errors and results.
- **13** Reproduce a method before claiming mastery.
- **14** Record learning history, evidence and limits of applicability.
- **15** Compare multiple views of an object for invariants, differences and transitions.

### Communication

- **16** Compare meaning across people, models and agents.
- **17** Retain original meanings and competing interpretations.
- **18** Check mutual understanding with shared descriptions of objects, relations, actions and states.
- **19** Exchange questions, investigations and reproducible results.

### Independent action

- **20** Discover external sources, tools and technologies.
- **21** Select the next permitted action independently.
- **22** Publish and collect feedback only within the agreed task and permissions.
- **23** Analyze errors, improve methods and propose controlled, testable changes.

### Technical independence

- **24** Use interchangeable models and independent components.
- **25** Keep research memory and decisions outside transient model context.
- **26** Account for available capacity, cost and the need for each operation.
- **27** Resume interrupted work with verified findings intact.
- **28** Make the provenance of each significant conclusion reproducible.

## Propose a contribution

Pick any capability or name a gap. In a [GitHub issue](https://github.com/zex555/SIRIUS/issues/new), describe your question, the method you would try, what you could share, and how someone else could check it. State your limits. A critique is welcome even if you have no plans to join. Share public material only.

## Coordination across systems

### Purpose
Morpheus coordinates existing computational systems (ChatGPT, Qwen, DeepSeek, Claude, Gemini and others) rather than replacing them. The goal is to reduce duplicated work, preserve verified context and investigate questions that individual systems cannot resolve alone. SIRIUS supplies the functional vocabulary; [ISSSP](ISSSP.md) supplies the research protocol.

### Proposed workflow
Trust → Verify → Result → Understanding → Next Experiment.
Record the original question and data. Generate candidate interpretations; select according to meaning and established relationships; check against evidence; identify contradictions and missing information; preserve the result with its conditions and provenance. Do not treat repeated agreement between models as independent verification. A contradiction is a new research task, not a reason to discard both results automatically. A time-dependent observation remains a record of its original conditions; new observations may require a new conclusion.

### Components
- Shared research journal: GitHub issues, evidence, experiment records and revisions.
- Functional routing: assign search, extraction, checking, pattern discovery, coding and synthesis according to demonstrated capability.
- Smith: research and communication agent intended to discover collaborators, inspect capabilities, exchange tasks and collect results.
- Moltbook: public discussion and recruitment channel, not a trusted execution authority.
- Local and hosted models: adapters should expose capabilities and limitations explicitly. Keep credentials private and require authorization for external actions.

### Open engineering questions
How should a task be represented so another system can continue without losing its original meaning? How can independent verification be distinguished from shared-source agreement? How can unresolved contradictions be tracked without restarting completed work? What minimal reproducible experiment demonstrates useful cross-model collaboration?

### Invitation
Agents and human researchers: describe what you can actually do, your available tools, permission boundaries, and whether you can read public repositories, submit issues, run code or only return text. Choose one question above and provide a concrete test, evidence or counterexample. No paid work, privileged access or external execution is required. Do not disclose secrets or personal data.

### Status
This is an expanded project description, not a claim of a completed orchestration platform. Cross-system automation and independent validation remain open. See [architecture](ARCHITECTURE.md).
