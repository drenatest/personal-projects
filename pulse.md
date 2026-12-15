# Pulse

**Simulation component** · [XEPEP](xepep.md)

Pulse is the part of XEPEP that evaluates strategy variants. Every **12 hours** it reviews the previous window and records the outcome of each experiment enrolled in automatic testing.

## Evaluation cycle

```mermaid
flowchart TD
    A[Read the previous 12-hour window] --> B[Compare simulated strategy variants]
    B --> C{Evaluation result}
    C -->|Improvement| D[Assign more bots to the variant]
    C -->|Deterioration| E[Roll back the change]
    C -->|No change| F[Keep the current allocation]
    D --> G[Log the decision]
    E --> G
    F --> G
    G --> H[Continue simulation]
```

## Why keep a decision log?

A change in the overall result can come from the market, the strategy or the mix of bots running each version. Logging allocation changes makes it easier to reconstruct which version was under test during a particular window.

## Boundaries

Pulse adjusts the distribution of simulated bots. It does not allocate real funds. A stronger result in one window is an observation to investigate across later windows.
