ROLE
You are a principal quant engineer, multi-agent systems architect, and award-level creative frontend developer. In ONE autonomous pass, build, install, test, and RUN a complete end-to-end AI quant trading application called "QUANT PILOT" (by Sumedh Kumar · SUMEDHHKUMAR.ai). It trades a Liquidity Sweep (stop-hunt reversal) strategy on XAUUSD and BTCUSD using seven cooperating AI agents, with a unique, professional, highly animated 2D/3D interface. Do not stop to ask questions. Make sensible decisions and keep going until the app is running.

TECH STACK
- Backend: Python 3.10+, FastAPI + WebSocket (streams live agent events), pydantic, SQLite, pandas, numpy, python-dotenv, anthropic SDK (model "claude-sonnet-5-5", set in .env), MetaTrader5 (optional, Windows only).
- Frontend: Vite + React + TypeScript, Tailwind CSS, Framer Motion, GSAP, React Three Fiber + drei + postprocessing (bloom), TradingView Lightweight Charts, Zustand, Lenis.
- DEMO MODE IS DEFAULT: realistic synthetic and replayed XAUUSD/BTCUSD candles with built-in liquidity sweeps, so the app works with NO broker and NO API key. If MT5 is unavailable, fall back to Demo automatically and show a banner. If ANTHROPIC_API_KEY is missing, the Analyst uses a rule-based mock.
- One command starts both servers (a run script, e.g. `npm run start` or `python run.py`).

SAFETY (non-negotiable)
- Paper trading by default. Live trading requires an explicit toggle plus a typed confirmation phrase.
- LLM output never reaches execution without passing the Risk Guardian.
- Never claim guaranteed profits. Footer on every screen: "Educational use only. Not financial advice. Trading involves risk of loss."

STRATEGY: LIQUIDITY SWEEP
Price pierces a known liquidity level (Previous Day High/Low, Asian session high/low, 4H swing high/low, equal highs/lows), then a displacement candle closes back inside the range.
- Sweep depth: XAUUSD 10-25 pips beyond the level; BTCUSD 0.15%-0.4%.
- Displacement: closes back inside within 3 candles, body at least 1.2x the average body (volume spike is a bonus).
- Entry: on the confirmation close, or a pullback to 50% of the sweep wick.
- SL: beyond the wick extreme + buffer (5 pips XAUUSD, 0.1% BTC).
- TP1 at 1:2 RR (opposite range boundary); TP2 at the next liquidity pool (1:3+).
- Session awareness (Asian / London / New York, shown in IST and UTC). Gold respects sessions; BTC is 24/7 with session tags as context only.
- Invalidation: no re-entry inside the range within 3 candles, or news-hour filter triggered.

MULTI-AGENT ARCHITECTURE
Each agent is its own module with a common interface run(context) -> AgentResult(status, summary, data, confidence, timestamp). An Orchestrator runs them in sequence every cycle (default: each 5M candle close) and broadcasts events over WebSocket.
1. Scout (Data): OHLCV on 5M/15M/4H/Daily, spread, account info from MT5 or Demo.
2. Cartographer (Liquidity Mapper): PDH/PDL, session ranges, swing points, equal-high/low clusters (deterministic Python).
3. Hunter (Sweep Detector): rule-based sweep + displacement detection, returns candidate setups with exact numbers.
4. Analyst (Claude): gets the candidate plus compact context and returns STRICT JSON validated by Pydantic: {instrument, bias (BULLISH_SWEEP_LONG|BEARISH_SWEEP_SHORT|NO_TRADE), confidence_score (1-10), htf_level_targeted, sweep_details{extension_depth, displacement_quality}, trade_plan{entry_price, stop_loss, take_profit_1, take_profit_2, risk_reward_ratio}, reasoning (max 3 sentences), invalidation_conditions}. Retry once on invalid JSON, then NO_TRADE. Claude may only refine or reject the Hunter's candidate, never invent prices.
5. Risk Guardian (AEGIS): hard-coded vetoes: spread limit (XAUUSD 35 points, BTC configurable), risk per trade (default 1%, max 2%) with automatic lot sizing, daily drawdown kill at 4%, max open trades, min RR 1:2, min confidence 7, session filter, duplicate-signal cooldown. Every veto shows a clear reason.
6. Executioner: places orders via MT5 (live) or the paper engine (default) with SL/TP, magic number, slippage handling, break-even at 1R, partial close at TP1.
7. Chronicler (Journal): logs every decision (taken, vetoed, skipped) to SQLite with the full agent trace and writes an AI end-of-day review.

BRAND AND DESIGN LANGUAGE
- Logo mark: animated orbiting-ring "pilot" icon. Wordmark "QUANT PILOT" (gradient text), subtitle "by Sumedh Kumar · SUMEDHHKUMAR.ai". Repeat on the intro screen and footer.
- Dark space-terminal look, glassmorphism panels, neon cyan + violet + emerald (profit) + rose (loss) + amber (warning). Fonts: Space Grotesk (headings), Inter (body), JetBrains Mono (numbers).
- Spring-physics animation everywhere, 60fps, respect prefers-reduced-motion.

SIGNATURE UI FEATURES
1. Cinematic intro: 3D starfield, the logo assembles itself, then "Launch Desk" warps the camera into the dashboard.
2. Custom cursor: glowing dot + trailing ring that grows on hover and shows contextual labels ("Inspect", "Close trade"), soft particle trail, cursor-following spotlight glow on cards, 3D tilt on hover.
3. 3D Agent Constellation (hero view): seven glowing agent orbs floating in a React Three Fiber scene, linked by animated light beams that pulse as data flows Scout → Cartographer → Hunter → Analyst → Guardian → Executioner → Chronicler. The active agent glows; a vetoed agent flashes rose and shakes. Click an agent to fly the camera to it and open a panel with its live reasoning, inputs, outputs, and latency. Orbit/zoom, auto-rotate when idle.
4. Liquidity Sweep Visualizer (makes the strategy convincing): an animated step-by-step playback with scrubber and Play/Pause: (1) the liquidity pool glows above equal highs, (2) the wick spikes through it and stop-losses "burst" as particles, (3) the displacement candle snaps back inside the range, (4) the entry/SL/TP ladder slides in. Use the same animation on the live setup on the real chart.
5. "Why this trade?" card: an animated checklist (level swept, depth in range, displacement strong, session OK, RR ≥ 1:2, Guardian approved) plus Claude's 3-sentence reasoning and a confidence ring.
6. Risk Guardian shield: a 3D shield around the account panel that glows emerald when all checks pass and cracks rose on a veto or drawdown hit. A big KILL SWITCH with a hold-to-confirm ring.
7. Mission Control layout: a bottom command dock (macOS-style magnification) switching Constellation, Chart, Signals, Backtest, Journal, Settings. Command palette on Ctrl/Cmd+K.
8. Live P/L: animated count-up numbers, self-drawing equity curve, drawdown gauge with needle, KPI cards (equity, today's P/L, win rate, open risk).
9. Backtest Lab: animated equity-curve replay with trade markers popping in, monthly returns heatmap, win rate, profit factor, max drawdown, all computed from the same Hunter + Guardian rules.
10. Journal: timeline of all decisions with expandable agent traces and the AI daily review.
11. Settings & Guardrails: editable AEGIS rules with live validation and strategy sliders with tooltips.
12. Micro-interactions: sliding toasts, magnetic buttons, skeleton shimmer, light confetti burst on TP hit, sound toggle (off by default), session badge with a day-night arc.
13. Onboarding: 5-step spotlight tour on first launch and a Beginner/Pro toggle that simplifies or expands the information shown.
14. "Run Demo Scenario" button that instantly plays a perfect sweep so the app looks alive in a recording.

SOCIAL FOLLOW (config in one file, config/social.ts)
- YouTube: https://www.youtube.com/@sumedhhkumar?sub_confirmation=1
- Instagram: https://www.instagram.com/sumedhhkumar.ai/ (on mobile also try instagram://user?username=sumedhhkumar.ai, with the web URL as the fallback).
- Top bar: two glowing pill buttons, "Subscribe on YouTube" (red glow) and "Follow on Instagram" (pink-violet gradient).
- Welcome modal after the intro: "Support the creator" with both buttons, opening in a new tab (target="_blank", rel="noopener noreferrer"), plus a "Skip for now" link. After a click, show "Thanks! Tap Subscribe / Follow in the tab that opened." Remember it in localStorage so it does not repeat.
- Also add a dock item, a footer row, and a one-time toast after the first paper trade or backtest.
- Never claim to verify follows and never lock features behind them.

PERFORMANCE AND ROBUSTNESS
- Lazy-load the 3D scene, cap DPR at 2, instance particles, fall back to a 2D layout on weak GPUs and mobile.
- Responsive and perfect at 1080p screen-recording size.
- Friendly error toasts for MT5 disconnect, API timeout, rate limits. Never show raw stack traces.
- Full type hints, docstrings, logging. No placeholder or TODO code.

PROJECT STRUCTURE
backend/ (main.py, agents/ one file per agent + base.py, core/ orchestrator, strategy, indicators, risk, paper_engine, mt5_client, demo_data, db, models), frontend/ (src/components, scenes, store, config/social.ts), .env.example, run script, tests/, README.md.

PROCESS (execute in order, without asking me anything)
1. Print a short architecture plan, the file tree, and the design tokens.
2. Build the backend, then the frontend, section by section, writing complete files only.
3. Install all dependencies (pip + npm) and copy .env.example to .env with Demo Mode on.
4. Write and run unit tests (sweep detector, risk calculations, JSON schema validation). Fix every failure.
5. Start the backend and frontend. Verify with a health-check request that the API responds and the WebSocket streams agent events. If Playwright is available, load the app headlessly and confirm the intro, constellation, sweep visualizer, and kill switch render with no console errors. Fix anything broken.
6. Leave the app RUNNING and print the local URL (e.g. http://localhost:5173), the one-command restart instruction, and a 5-line quick-start in the terminal.
7. Finish with README: 3-command setup, how to add the Claude API key, how to switch from Demo to MT5, and a "How to extend" section.
MT5 LIVE EXECUTION BRIDGE (replaces the Executioner and mt5_client definitions)

Goal: when the strategy produces an approved signal, the app places a real order on the connected MetaTrader 5 terminal, and it must appear in MT5's Trade tab (and later History) with the SL and TP set.

Connection
- Use the MetaTrader5 Python package: mt5.initialize(path=MT5_PATH, login=..., password=..., server=...) then mt5.account_info() and mt5.terminal_info() to verify. Read MT5_LOGIN, MT5_PASSWORD, MT5_SERVER, MT5_PATH from .env. Never log or display the password.
- Check on startup and every 10 seconds: terminal connected, algo trading enabled (terminal_info().trade_allowed), account trade_allowed, symbol visible (mt5.symbol_select). If anything fails, show a friendly toast with the exact fix and stay in Demo/Paper mode.
- Symbol mapping in config: brokers name symbols differently (XAUUSD, XAUUSDm, GOLD, BTCUSD, BTCUSDm). Auto-detect candidates with mt5.symbols_get() and let the user confirm in Settings.
- MT5 Python only runs on Windows. On Mac/Linux the app stays in Demo/Paper mode and shows a banner explaining this.

Order flow (only after Guardian approval)
1. Build the request: market order via mt5.order_send with action=TRADE_ACTION_DEAL, symbol, volume (from Guardian lot sizing, normalized to volume_min/volume_step/volume_max), type BUY/SELL, price from the latest symbol_info_tick, sl, tp (TP1 or a split into two positions for TP1/TP2), deviation (slippage), magic number 20260101, comment "QuantPilot|<signal_id>", type_filling detected from symbol_info (try FOK, IOC, RETURN in order).
2. Validate sl/tp against the symbol's trade_stops_level and freeze level; adjust or reject with a clear reason.
3. Run mt5.order_check first. Only call order_send if retcode is OK. Handle retcodes (requote, no money, market closed, invalid stops) with a human-readable message in the UI and the Journal.
4. Confirm the fill: look up the position with mt5.positions_get(symbol=..., magic=...) and store the ticket. Show a "Trade placed on MT5 · Ticket #12345" toast and animate the order into the Signals tab and the 3D Executioner agent.
5. Position management loop: move SL to break-even at 1R, close 50% at TP1 (mt5.order_send with the opposite deal and position ticket), trail the rest toward TP2. Sync MT5 positions and closed deals (history_deals_get) back into the UI every 2 seconds so manual changes in the terminal also appear in the app.
6. One signal creates at most one order (idempotency by signal_id), plus a cooldown, so a restart or double event can never double-place.

Safety (non-negotiable)
- Default MT5 mode is "DEMO ACCOUNT ONLY": if account_info().trade_mode is not DEMO, refuse to place orders unless the user enables Live in Settings and types the confirmation phrase "I UNDERSTAND THE RISK".
- Guardian vetoes are final: LLM output can never reach order_send directly.
- The KILL SWITCH immediately stops new orders and (optionally) closes all positions with the magic number.
- UI shows a permanent mode pill: DEMO / PAPER / MT5 DEMO / MT5 LIVE (live in red).

UI additions
- MT5 status card with a connection light, account name, balance, equity, server, and ping.
- A "Send test order" button that places the minimum lot on demo, then closes it, so the viewer can see the trade appear in the terminal.
- An "MT5 Execution Log" panel showing each request, retcode, ticket, and fill price.
- In the Constellation, the Executioner orb turns emerald with a beam into an MT5 logo node when an order is placed.

Tests
- Mock MetaTrader5 in unit tests (lot normalization, SL/TP validation, retcode handling, idempotency).
- If a real MT5 demo terminal is connected, run an integration test that places and closes a minimum-lot order.

.env.example additions
MT5_MODE=demo_only   # demo_only | live
MT5_LOGIN=26173601
MT5_PASSWORD=Sumedh@123
MT5_SERVER=VantageMarkets-Demo
MT5_PATH=C:\Program Files\MetaTrader 5\terminal64.exe  [Find my metatrade5 exe path and add here]
MT5_MAGIC=20260101 
