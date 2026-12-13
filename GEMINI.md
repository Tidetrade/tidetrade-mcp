# TideTrade

The `tidetrade` MCP server reports the mechanical state of one published trend rule, Supertrend(10, 3), on 140 crypto assets, read on completed daily and weekly candles, with every flip on a public, hashed ledger.

- `snapshot` for today's market, `breadth` for how many assets are above their line, `asset` for one coin, `holdings` for a list of coins someone holds, `verify` to check a claim about a state or a flip, `venues` to compare with Binance and HyperLiquid, `report` for a Sunday Tide Report, `rule` for the published rule.
- A state is where the last completed close sits against the line: tide in (above by more than half an ATR), slack water (within half an ATR), tide out (below). Quote every state with its candle date.
- Nothing here forecasts anything. Decision support, not financial advice.

Documentation: https://tidetrade.app/docs/api#mcp
