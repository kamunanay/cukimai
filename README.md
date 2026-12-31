# CUKIMAI

**World Financial Galaxy**

A financial dashboard for monitoring Forex, Crypto, and Gold — all in one view.

Built with Next.js 15, TypeScript, and Three.js.

<br>

![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs)
![License](https://img.shields.io/github/license/kamunanay/cukimai?style=for-the-badge)

<img src="docs/banner.png" width="100%" alt="CUKIMAI banner"/>

---

## Demo

<img src="docs/demo.gif" width="100%" alt="CUKIMAI demo"/>

---

## Screenshots

**Home**

<img src="docs/home.png" width="100%" alt="Home"/>

**Forex**

<img src="docs/forex.png" width="100%" alt="Forex"/>

**Crypto**

<img src="docs/crypto.png" width="100%" alt="Crypto"/>

**Gold**

<img src="docs/gold.png" width="100%" alt="Gold"/>

---

## Features

**Live market data**

- Forex rates from ExchangeRate API
- Cryptocurrency prices from CoinGecko
- Gold price (XAU/USD) from GoldAPI

**Interactive UI**

- 3D coin galaxy rendered with Three.js and React Three Fiber
- TradingView charts for each market
- USD currency converter

**General**

- Responsive layout, from mobile to wide desktop
- Dark theme throughout

---

## Tech Stack

| Area | Tools |
|------|-------|
| Framework | Next.js 15 |
| Language | TypeScript, JavaScript |
| Styling | Tailwind CSS |
| 3D | Three.js, React Three Fiber |
| Animation | Framer Motion, GSAP |

---

## APIs

| Market | Provider | Key Required |
|--------|----------|--------------|
| Forex | [ExchangeRate API](https://exchangerate.host) | No |
| Crypto | [CoinGecko](https://www.coingecko.com/en/api) | No (free tier) |
| Gold | [GoldAPI](https://www.goldapi.io) | Yes |

The GoldAPI key can be added to a `.env` file. The other two work without one on their free tiers.

---

## Getting Started

```bash
git clone https://github.com/kamunanay/cukimai.git
cd cukimai
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

---

## Build

```bash
npm run build
npm start
```

Verified to run on Vercel, Cloudflare Pages, and Ubuntu / Debian VPS.

---

## License

[MIT](LICENSE)

---

<p align="center"><sub>CUKIMAI</sub></p>
