CryptoFolio — MiMo V2.5 Multi-Chain Portfolio Tracker

Pain point: Crypto holders managing assets across Ethereum, Solana, Polygon, Base lack a unified dashboard. Switching between 4+ chain explorers wastes time and misses opportunities.

Solution: CryptoFolio deploys 5 agents powered by MiMo V2.5, collaborating in real-time:
1. Portfolio Aggregator — syncs balances across 4 chains, calculates total value
2. PnL Analyst — tracks 24h/7d/30d performance, identifies best/worst assets
3. Allocation Optimizer — visualizes distribution via interactive donut chart
4. Transaction Monitor — logs buys, sells, swaps, bridges with timestamps
5. Gas Intelligence — real-time gas tracking across ETH, SOL, MATIC, Base with alerts

Architecture: Wallet Connect → MiMo V2.5 NLU intent parsing → Orchestrator routes to agents → Parallel processing → Conflict resolution → Dashboard render.

Tech: MiMo V2.5 API (orchestrator + 5 sub-agents), static HTML/CSS/JS (zero deps), Canvas 2D (charts), CSS Grid (responsive). Chains: Ethereum, Solana, Polygon, Base, Arbitrum.

Built to solve fragmented DeFi portfolio management — one dashboard, all chains, no dependencies.
