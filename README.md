# CUKIMAI

**World Financial Galaxy**

A financial dashboard for tracking Forex, Crypto, and Gold — live rates, 3D visualization, and charts in one place.

Built with Next.js 15, TypeScript, Tailwind CSS, and Three.js.

<p>
<img src="https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=nextdotjs">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
<img src="https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white">
<img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs">
<img src="https://img.shields.io/github/license/kamunanay/cukimai?style=for-the-badge">
</p>

<img src="docs/banner.png" width="100%" alt="CUKIMAI banner"/>

---

## Contents

- [Preview](#preview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [APIs](#apis)
- [Getting Started](#getting-started)
- [Build & Deploy](#build--deploy)
- [License](#license)

---

## Preview

**Demo**

<img src="docs/demo.gif" width="100%" alt="CUKIMAI demo"/>

**Home**

<img src="docs/home.png" width="100%" alt="Home"/>

**Forex** · **Crypto** · **Gold**

<img src="docs/forex.png" width="32%" alt="Forex"/> <img src="docs/crypto.png" width="32%" alt="Crypto"/> <img src="docs/gold.png" width="32%" alt="Gold"/>

---

## Features

### Market Data

- **Forex** — live currency exchange rates via ExchangeRate API
- **Crypto** — real-time prices from CoinGecko
- **Gold** — XAU/USD price from GoldAPI

### Interface

- **3D Coin Galaxy** — interactive scene rendered with Three.js and React Three Fiber
- **TradingView Charts** — embedded per market for technical analysis
- **Currency Converter** — quick USD conversion
- **Responsive Design** — consistent layout from mobile to ultrawide
- **Dark Theme** — built for extended screen time

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 15 |
| Language | TypeScript, JavaScript |
| Styling | Tailwind CSS |
| 3D Rendering | Three.js, React Three Fiber |
| Animation | Framer Motion, GSAP |

---

## APIs

| Market | Provider | Key Required |
|--------|----------|:------------:|
| Forex | [ExchangeRate API](https://exchangerate.host) | No |
| Crypto | [CoinGecko](https://www.coingecko.com/en/api) | No (free tier) |
| Gold | [GoldAPI](https://www.goldapi.io) | Yes |

> The GoldAPI key goes into a `.env` file. Forex and Crypto work out of the box on their free tiers.

---

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm (or pnpm / yarn)

### Install

```bash
git clone https://github.com/kamunanay/cukimai.git
cd cukimai
npm install
```

### Configure

Create a `.env` file in the project root:

```env
GOLD_API_KEY=your_key_here
```

### Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## Build & Deploy

```bash
npm run build
npm start
```

Confirmed to run on:

- **Vercel** — zero-config
- **Cloudflare Pages** — set build output to `.next`
- **Ubuntu / Debian VPS** — run behind nginx or similar

---

## License

Released under the [MIT License](LICENSE).

---

<p align="center"><sub>Built by CUKIMAI</sub></p>
