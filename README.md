# Trade Execution Research

Public, research-only specification for comparing reusable entry, exit, position-management and risk models across independent strategy signals. No live order submission, investment advice, claim of profitability or account data. Version 0.2, 2026-12-30.

## Execution-only research (current)

Start with [v0.2 execution-only research](research/execution-v2/README.md): fixed-parent order mechanics, execution scheduling, order book fills, independently supplied position management, transaction cost analysis, venue capabilities, and matched experiments. The [v0.2 candidate catalog](research/execution-v2/catalog.json) is the current primary execution-only specification. No signal generation or strategy-specific entry pattern is in scope. Test identical order intent or initial fill before combining layers.

## Architecture (v0.1 background)
Strategy/profile emits an immutable opportunity (direction, time, instrument, known levels, invalidation and expiry). Entry policy decides when to simulate a fill. Protective risk policy sizes and caps exposure. Exit policy manages a filled position. Portfolio risk policy may veto all policies. Simulation emits a deterministic decision and fill log. Economics are assessed separately from detection and fill correctness.

The v0.1 documents below preserve earlier research proposals; price-pattern confirmation and directional selection are not strict execution models and are excluded from v0.2 unless supplied as immutable external input.

- [Research and evidence](research.md)
- [Entry model catalog](models/entry.md)
- [Exit model catalog](models/exit.md)
- [Dynamic policy and scaling](models/dynamic.md)
- [Risk and execution contract](risk-and-execution.md)
- [Experiment design and promotion criteria](validation.md)
- [Model registry and parameter defaults](model-registry.json)

This project contains original research specifications and proposed parameters only. Generic models may be reused with compatible signals; never assume a successful model on one profile transfers to another. No data or results have been generated yet. No open-source license has been selected; publication is not a blanket grant to redistribute.