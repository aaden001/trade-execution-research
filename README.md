# Trade Execution Research

Public, research-only specification for comparing reusable entry, exit, position-management and risk models across independent strategy signals. No live order submission, investment advice, claim of profitability or account data. Version 0.1, 2026-12-30.

## Architecture
Strategy/profile emits an immutable opportunity (direction, time, instrument, known levels, invalidation and expiry). Entry policy decides when to simulate a fill. Protective risk policy sizes and caps exposure. Exit policy manages a filled position. Portfolio risk policy may veto all policies. Simulation emits a deterministic decision and fill log. Economics are assessed separately from detection and fill correctness.

- [Research and evidence](research.md)
- [Entry model catalog](models/entry.md)
- [Exit model catalog](models/exit.md)
- [Dynamic policy and scaling](models/dynamic.md)
- [Risk and execution contract](risk-and-execution.md)
- [Experiment design and promotion criteria](validation.md)
- [Model registry and parameter defaults](model-registry.json)

This project contains original research specifications and proposed parameters only. Generic models may be reused with compatible signals; never assume a successful model on one profile transfers to another. No data or results have been generated yet. No open-source license has been selected; publication is not a blanket grant to redistribute.