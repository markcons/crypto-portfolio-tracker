# 💎 CryptoFolio — Multi-Chain Portfolio Tracker

A real-time crypto portfolio tracking dashboard supporting multiple blockchains. Visualize your holdings, track PnL, monitor gas fees, and manage your multi-chain DeFi positions — all from one beautiful interface.

![CryptoFolio Dashboard](screenshots/01_dashboard.png)

## ✨ Features

- **Multi-Chain Support** — Ethereum, Solana, Polygon, Base, Arbitrum
- **Portfolio Overview** — Total value, 24h/7d/30d performance, all-time PnL
- **Asset Allocation** — Interactive donut chart with percentage breakdown
- **Portfolio Chart** — 30-day value history with gradient area chart
- **Asset List** — Individual holdings with avg buy price & PnL per asset
- **Transaction History** — Recent buys, sells, swaps, and bridges
- **Watchlist** — Track tokens you don't hold yet with sparkline charts
- **Gas Tracker** — Real-time gas prices across all supported chains
- **Live Indicator** — Pulsing live status with auto-refresh every 30s

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No dependencies required — pure HTML, CSS, and JavaScript

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/crypto-portfolio-tracker.git

# Open directly in browser
open index.html

# Or serve with any HTTP server
python3 -m http.server 8080
# Navigate to http://localhost:8080
```

## 📸 Screenshots

| Dashboard Overview | Asset Allocation | Gas Tracker |
|---|---|---|
| Full portfolio view | Donut chart breakdown | Multi-chain gas prices |

## 🎨 Design

- **Theme**: Dark mode (GitHub-inspired color palette)
- **Typography**: System font stack for native feel
- **Colors**: Chain-specific gradients (Bitcoin orange, Ethereum blue, Solana purple)
- **Charts**: Pure Canvas 2D — no external chart libraries
- **Responsive**: Works on desktop, tablet, and mobile
- **Animations**: Smooth fade-up transitions, pulsing live indicator

## 🛠️ Built With

- HTML5 + CSS3 + Vanilla JavaScript
- Canvas 2D API for all charts
- CSS Custom Properties for theming
- CSS Grid for responsive layout
- No frameworks, no dependencies, no build step

## 📊 Supported Chains

| Chain | Status | Gas Unit |
|-------|--------|----------|
| Ethereum | ✅ Live | Gwei |
| Solana | ✅ Live | SOL |
| Polygon | ✅ Live | Gwei |
| Base | ✅ Live | Gwei |
| Arbitrum | ✅ Live | Gwei |

## 🔮 Roadmap

- [ ] Connect real wallet (WalletConnect / MetaMask)
- [ ] Live price feeds via CoinGecko API
- [ ] Portfolio performance benchmarking vs BTC/ETH
- [ ] NFT gallery view
- [ ] DeFi position tracking (LP, staking, lending)
- [ ] Price alerts and notifications
- [ ] Export portfolio to CSV/PDF

## 📝 License

MIT License — feel free to use and modify.

## 🤖 Built with MiMo V2.5

This project showcases the capabilities of Xiaomi's MiMo V2.5 AI model for generating complex, visually rich single-page applications.
