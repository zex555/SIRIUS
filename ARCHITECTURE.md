# How SIRIUS, Morpheus and Smith fit together

[SIRIUS](README.md) describes systems by their demonstrated functions. [I³SP](ISSSP.md) sets out how to investigate a claim. [Morpheus](MORPHEUS.md) is the investigator we want to build. [Smith](SMITH.md) finds potential collaborators and records what they choose to contribute.

## Proposed architecture of Morpheus

| Component | Decision or operation | What another participant can check |
| --- | --- | --- |
| Research control | Select the next question and permitted action | What gap made that action useful? |
| Extraction and Common Language | Identify objects, statements and relationships in context | Do the source and interpretation refer to the same thing? |
| Checking and pattern discovery | Compare evidence, identify exceptions and test predictions | Which observation would change the conclusion? |
| Durable memory | Preserve original evidence, intermediate results and corrections | Can a different model resume from the last verified step? |
| Learning | Reconstruct a method from a result and its conditions | Does the method transfer to a different task? |
| Models and tools | Select a component by demonstrated capability and cost | Can another component repeat the operation? |
| Communication | Exchange questions, results and feedback with permission | Who confirmed the contribution and how can it be verified? |

Morpheus could coordinate systems such as ChatGPT, Qwen, DeepSeek, Claude and Gemini. Each connection requires its own access and test. Agreement between systems that share a source does not establish independent verification.

The open engineering question is how to route a question and its evidence to one or more operations. The [worked comparison](MORPHEUS.md#a-concrete-test) offers a way to test competing designs before choosing a dedicated component.

## Project boundary

This repository publishes research goals, the collaboration profile and reproducible questions. Local Smith code and private working records are separate. [Smith’s current workflow](SMITH.md#what-is-running) describes the distinction between live collection and the proposed collaboration process. End-to-end coordination of all models remains a design goal.
