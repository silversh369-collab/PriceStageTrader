PriceStageTrader

PriceStageTrader is a modular Expert Advisor (EA) for MetaTrader 5, written in MQL5.

The first version is designed to track price movement in configurable step intervals, trigger at most one market entry when stage C is reached, and monitor the resulting position for take-profit (TP) and stop-loss (SL) proximity alerts.

«Important: This project is under development. It does not guarantee profits and must be tested in the Strategy Tester and on a demo account before any live use.»

Current scope (v1.0)

- Track price stages A, B, and C from a configurable start price and step distance.
- Use the direction that triggers stage C to select the configured upward-C or downward-C trade scenario.
- Submit no more than one entry order per cycle.
- Use absolute TP and SL price levels configured for the selected scenario.
- Stop stage tracking once stage C is triggered. Stages D, E, and F are not processed in v1.0.
- Continue monitoring an open position for TP/SL proximity alerts after stage tracking stops.
- Do not close or modify a position merely because a proximity alert is emitted.
- Require a manual reset after the position is fully closed before starting another cycle.

Platform

- Execution: MetaTrader 5 desktop terminal or a Windows VPS running MT5.
- Language: MQL5.
- Development and compilation: MetaEditor on desktop MT5.
- Mobile: MT5 for Android can be used to monitor the account and receive configured notifications. The Android app does not host Expert Advisors or the Strategy Tester.

Repository layout

PriceStageTrader/
├── Documentation/
│   ├── Requirements.md
│   └── Architecture.md
├── Tests/
│   └── TestPlan.md
└── .github/
    └── workflows/
        └── chatgpt-review.yml

The MQL5 source and include modules will be added as implementation progresses.

Documentation

- "Requirements" (Documentation/Requirements.md) — functional rules, inputs, cycle behavior, and scope.
- "Architecture" (Documentation/Architecture.md) — module responsibilities and state transitions.
- "Test Plan" (Tests/TestPlan.md) — validation, stage, trade, alert, recovery, and acceptance tests.

Safety and testing

1. Compile the EA in MetaEditor and resolve all errors and warnings.
2. Run the documented scenarios in the MT5 Strategy Tester.
3. Verify broker-specific volume, tick-size, stop-level, and execution behavior.
4. Test notifications and restart/recovery behavior.
5. Run on a demo account before considering any live deployment.

Trading involves risk. The EA is software automation, not investment advice or a guarantee of performance.