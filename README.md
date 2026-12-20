# Kurt Briceño

AI product builder. I design and ship complete platforms from scratch, building with AI coding tools (Claude, Codex, Cursor and others) from the first idea to production.

Also a photographer, video maker and composer, so I care about how things look and feel, not only how they work.

## Live projects

- **[SignaLines.xyz](https://signalines.xyz)**: a real-time, multi-exchange order-flow trading terminal, built from scratch and alone. Trading runs on Hyperliquid, signed in the browser, while live market data streams from Hyperliquid, Binance, Bybit, OKX and Coinbase.
  - **Order flow:** footprint, delta and CVD, big-trade bubbles, volume profiles and a live absorption detector that spots where large resting orders soak up aggressive flow.
  - **Liquidity:** full order book heatmap within ±3% of price, with recorded history, wall tracking across exchanges, liquidation heatmaps and live liquidations.
  - **Smart money:** top-wallet rankings, a whale tape of live fills, cohort positioning of the top 1,000 traders and one-click copy trading.
  - **Engine:** own chart engine on WebGPU and WebAssembly, a Rust backend with a binary WebSocket protocol, ClickHouse for market history, load-tested at 2,000+ concurrent users. Experimental machine-learning research (trained models and walk-forward backtests) lives in the repository history, currently paused.
  - Its private repository, RUST-HL, holds **3,100+ commits in 10 months**, across 239 days of work: every migration, every production bug and every fix.
- **[Spanish learning platform](https://spanishwithkurt.com)**: a complete Spanish-teaching platform, built from scratch and alone. Live classroom with high-quality real-time audio and video calls, where teacher and student share the same page, cursors and handwritten notes, plus a student area and a teacher panel.
  It runs on its own publishing line, also created from scratch: **40 books from A1 to C2** (grammar, conversation, practice, texts with audio, cultural readings, dialogues, conjugation, DELE exam prep and 7 graded novels), with more than 1,900 lessons. **Almost 480 commits in under six weeks.**
- **[Cátedra ELE](https://catedraele.com)**: training platform for Spanish teachers, built from scratch and alone. A six-course path: initial teacher training (A1–A2), specialisations for B1–B2 and C1–C2, and DELE exam preparation for every level. The initial course alone holds **about 100 hours of narrated, interactive classes**, with quizzes, a final exam and certificates.
  Its teaching material comes from the same publishing line as the Spanish platform, so future teachers learn with the very books they will teach with. Public site, student campus and teacher panel in one Next.js app.

## In development

- **Web3 strategy game for Telegram**: a Mini App set in Latin America and open to players worldwide, who build villages on a hex map of the continent, gather resources, trade in a market and join forces with the Latin American country they play for to raise weekly Wonders, with a football league and national teams on the side. Seasonal rewards in its own token on TON. Rust game server, React Mini App, Telegram bot and admin panel, built from scratch and alone. **More than 400 illustrations, all created by me**, from villages to Wonders. Launch planned for 2027.

## How I work

I build with AI every day: I plan the product, direct the agents, review what they write and fix what breaks in production. My repositories are private; I can give read access during a hiring process.
