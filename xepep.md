# XEPEP

**Simulation only** · Strategy testing across centralized and decentralized crypto markets

A trading signal can look promising until fees, slippage and limited liquidity enter the calculation. I built XEPEP to compare different entry and exit rules under the same market conditions.

## How the simulation works

Bots discover trading pairs, detect rule-based setups and manage virtual positions. Several configurations can process the same signal in parallel. That makes it possible to compare their behavior without collecting data from different market windows.

The simulator covers spot and futures scenarios, scalping, breakouts and retests, range trading and low-capitalization tokens.

## Experiment snapshot

One complete evaluation snapshot included **280 simulated bots**. The reporting layer breaks results down by bot, configuration and strategy.

| Report field | Why I track it |
| --- | --- |
| Entries and closed positions | How often a rule triggered and how much of the sample has resolved |
| Win rate | How frequently a closed position had a positive outcome |
| Net simulated P&L | How gains, losses and modeled costs combined over the window |

A higher win rate can still coincide with a lower net result if losses and execution costs outweigh the gains. The reports keep those measures separate.

[Pulse](pulse.md) reviews enabled experiments every 12 hours and records decisions about which versions to test next. All positions and results described here are simulated.
