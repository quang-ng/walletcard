# WalletCard

Your on-chain identity, beautifully summarized.

Paste a wallet address → get a shareable profile card showing your on-chain history, activity labels, and wallet score.

> Think: GitHub profile README, but for your wallet.

**Live:** [walletcard.xyz](https://walletcard.xyz) *(coming soon)*

---

## What it looks like

```
walletcard.xyz/vitalik.eth
walletcard.xyz/0x123...abc
```

```
┌─────────────────────────────────────┐
│  vitalik.eth                        │
│  0xd8dA...6045                      │
│                                     │
│  First seen: Nov 2015               │
│  Last active: Jun 2026              │
│                                     │
│  Chains:  ETH · Base · Arbitrum     │
│  Txns:    1,256                     │
│  Volume:  $95,000                   │
│                                     │
│  🏷  OG Wallet · DeFi User          │
│      NFT Holder · DAO Member        │
│                                     │
│  Score: 87 / 100                    │
│                                     │
│  [Share]  [Download PNG]            │
└─────────────────────────────────────┘
```

---

## Features

- **ENS resolution** — works with `vitalik.eth` or raw `0x...` address
- **Multi-chain activity** — Ethereum, Base, Arbitrum, Optimism, Polygon
- **Auto-detected labels** — DeFi User, NFT Holder, DAO Member, Whale, OG Wallet
- **Wallet score 0–100** — transparent, open algorithm
- **Shareable link** — `walletcard.xyz/0x123`
- **Downloadable PNG** — share on Twitter/Farcaster

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| On-chain data | viem + Alchemy SDK |
| UI | Tailwind CSS + shadcn/ui |
| Hosting | Vercel (free tier) |

---

## Project Structure

```
walletcard/
├── app/
│   ├── page.tsx              # Landing page with search input
│   ├── [address]/
│   │   └── page.tsx          # Wallet profile page
│   └── api/
│       └── profile/
│           └── [address]/
│               └── route.ts  # REST API endpoint
├── components/
│   ├── WalletCard.tsx        # Main card component
│   ├── ScoreBar.tsx          # Score visualization
│   ├── LabelBadge.tsx        # Label chips (DeFi User, Whale, etc.)
│   └── ChainBadge.tsx        # Chain icons
├── lib/
│   ├── alchemy.ts            # Alchemy SDK wrapper
│   ├── score.ts              # Wallet scoring logic
│   ├── labels.ts             # Label detection logic
│   └── utils.ts              # Helpers (format address, USD, etc.)
├── types/
│   └── wallet.ts             # WalletProfile type
└── public/
    └── chains/               # Chain logo assets
```

---

## API

WalletCard exposes a public JSON API — free, no auth required.

### Get wallet profile

```
GET /api/profile/:address
```

**Example:**

```bash
curl https://walletcard.xyz/api/profile/vitalik.eth
```

**Response:**

```json
{
  "address": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045",
  "ens": "vitalik.eth",
  "first_seen": "2015-11-14",
  "last_active": "2026-06-20",
  "chains": ["ethereum", "base", "optimism"],
  "transaction_count": 1256,
  "volume_usd": 95000,
  "nft_count": 42,
  "labels": ["og_wallet", "defi_user", "nft_holder", "dao_member"],
  "score": 87
}
```

---

## How the Score Works

Score is 0–100, calculated from on-chain signals:

| Signal | Weight | Details |
|---|---|---|
| Wallet age | 20% | Max score at 3+ years old |
| Transaction count | 20% | Max at 500+ txns |
| Volume (USD) | 20% | Max at $50K+ lifetime volume |
| Chain diversity | 15% | More chains = higher score |
| DeFi interactions | 15% | Uniswap, Aave, Compound, etc. |
| NFT activity | 10% | Holding or trading NFTs |

Full algorithm is open — see [`lib/score.ts`](lib/score.ts).

---

## Wallet Labels

Labels are auto-assigned based on on-chain behavior. One wallet can have multiple labels.

| Label | Criteria |
|---|---|
| 🏺 OG Wallet | First transaction before Jan 2020 |
| 🐋 Whale | Lifetime volume > $100,000 |
| 🦄 DeFi User | Interacted with Uniswap, Aave, Compound, Curve, etc. |
| 🖼 NFT Holder | Currently holds at least 1 NFT |
| 🗳 DAO Member | Voted on Snapshot or on-chain governance |
| 🌱 New Wallet | Wallet age < 30 days |

---

## Getting Started

### Prerequisites

- Node.js 18+
- Alchemy API key → [alchemy.com](https://alchemy.com) (free tier is enough to start)

### Install

```bash
git clone https://github.com/yourusername/walletcard
cd walletcard
npm install
```

### Environment variables

```bash
cp .env.example .env.local
```

```env
ALCHEMY_API_KEY=your_key_here
```

### Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Roadmap

### Week 1
- [ ] Ethereum wallet profile (Alchemy SDK)
- [ ] ENS resolution
- [ ] Wallet score algorithm
- [ ] Label detection
- [ ] Card UI

### Week 2
- [ ] Shareable link (`/0x123`)
- [ ] REST API (`/api/profile/:address`)
- [ ] Download as PNG
- [ ] Deploy to Vercel

### Later
- [ ] Multi-chain support (Base, Arbitrum, Optimism, Polygon)
- [ ] Farcaster Frame integration
- [ ] Embeddable badge for project websites
- [ ] Segmentation API (filter wallets by rules)

---

## Contributing

Open source, MIT licensed. PRs welcome.

Areas where help is most useful:
- Additional chain integrations
- Improving score algorithm
- UI/design improvements
- ENS + Lens Protocol identity

Please open an issue before starting large changes.

---

## License

MIT — free for personal and commercial use.

---

*Built from the idea that your wallet tells a story. WalletCard just makes it readable.*
