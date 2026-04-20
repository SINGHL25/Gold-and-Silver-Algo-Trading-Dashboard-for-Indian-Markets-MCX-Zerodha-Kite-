# Gold-and-Silver-Algo-Trading-Dashboard-for-Indian-Markets-MCX-Zerodha-Kite-
Gold and Silver Algo Trading Dashboard for Indian Markets (MCX / Zerodha Kite)
Overview — Live-style simulated MCX Gold & Silver prices (updating every 2 seconds), 1H charts with EMA20/50/200 overlays, a signal dashboard showing BUY/SELL/HOLD/WAIT per asset, and the key macro drivers (DXY, VIX, USDINR) with visual gauges.
Strategies — Side-by-side breakdown of all 3 strategies (Trend Follow, Breakout, Mean Reversion) with their exact rules. The Regime Selector lets you click your current market regime (Risk-Off, Reflation, Stagflation, Tightening) and instantly get a tailored allocation and strategy recommendation.
Position Simulator — Fully interactive sliders for capital (₹1L–50L), risk %, entry price, and ATR. It calculates stop loss, TP1, TP2, lot size, and R:R in real time using the exact MCX lot value formula from your playbook. The risk guard monitors your daily P&L and open exposure against limits.
Trading Workflow — The 7-step trading process with the interactive pre-trade checklist (tick each box before you place any order). MCX session hours are highlighted — the 5:30–11:30 PM IST London+NY overlap window is your sweet spot.
System Architecture — The full TradingView → Webhook → Kite pipeline visualised, the multi-timeframe rules (Daily/4H/1H), and a reference table of all Indian investment vehicles (SGB, GOLDBEES, SILVERBEES, MCX Futures, Digital Gold).
Performance — Simulated equity curve, win/loss distribution, and the full KPI tracker with your targets vs actuals.
The most important rule from your playbook is already baked into the simulator: no trade gets sized without passing the 1% risk and 1:2 R:R gates first.
