# A5Indicators

Trading View Indicators

## Morning Bias Institutional Starter

This project turns the logic in [a5Morning.txt](a5Morning.txt) into a cleaner TradingView Pine Script starter indicator.

## What the script does
- Detects a morning breakout or breakdown bias using the previous daily high/low.
- Adds VWAP as an overlay.
- Builds a rolling 4-day high/mid/low anchor using daily range data.
- Tracks a simple accumulation-style score during the pre-blast window.
- Emits a decision-bar signal for bullish or bearish confluence.

## Files
- [a5MorningStarter.pine](a5MorningStarter.pine): Pine Script v5 indicator entry point.
- [AGENTS.md](AGENTS.md): guidance for future agents editing this project.
- [SKILLS.md](SKILLS.md): reference for Pine Script techniques used here.
- [INSTRUCTIONS.md](INSTRUCTIONS.md): step-by-step usage notes.

## How to use
1. Open TradingView Pine Editor.
2. Paste the contents of [a5MorningStarter.pine](a5MorningStarter.pine) into a new script.
3. Save and add the indicator to a chart.
4. Adjust the inputs for volume threshold, lookback, and decision time.

## Notes
This is intentionally a starter project. It preserves the original intent from [a5Morning.txt](a5Morning.txt) while simplifying the implementation for easier extension.

