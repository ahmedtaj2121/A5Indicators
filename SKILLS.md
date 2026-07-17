# Pine Script Skills Reference

This file captures the core skills needed to extend the starter indicator.

## Core concepts
- Use `indicator()` to define the script and its chart behavior.
- Use `input.*()` for user-configurable parameters.
- Use `request.security()` for multi-timeframe or cross-session context.
- Use `var` for persistent values across bars.
- Use `plot()`, `plotshape()`, `label.new()`, and `table.new()` for visuals.
- Use `alertcondition()` to trigger TradingView alerts.

## Helpful patterns
- Rolling range: track daily high/low with `ta.change(time("D"))` and arrays.
- Momentum: use `ta.mom()` or `ta.rsi()` for simple bias confirmation.
- Volume: compare current volume against a moving-average baseline.
- Session timing: combine `hour` and `minute` logic for intraday windows.

## Recommended next steps
- Add a configurable session start and end time.
- Add optional confirmation from VWAP or EMA.
- Add a robust dashboard with more metrics.
