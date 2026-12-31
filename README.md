# CUKIMAI

**World Financial Galaxy** — a dashboard for keeping an eye on Forex, Crypto, and Gold in one place.

Built with Next.js 15, TypeScript, and a bit of Three.js for the 3D coin galaxy.

![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs)
![License](https://img.shields.io/github/license/kamunanay/cukimai?style=for-the-badge)

<img src="docs/banner.png" width="100%" alt="CUKIMAI banner"/>

---

## See It in Action

<img src="docs/demo.gif" width="100%" alt="CUKIMAI demo"/>

---

## Screenshots

**Home**

<img src="docs/home.png" width="100%" alt="Home page"/>

**Forex** &nbsp;·&nbsp; **Crypto**

<img src="docs/forex.png" width="49%" alt="Forex page"/> <img src="docs/crypto.png" width="49%" alt="Crypto page"/>

**Gold**

<img src="docs/gold.png" width="100%" alt="Gold page"/>

---

## What You Get

- Live Forex rates pulled from ExchangeRate API
- Crypto prices from CoinGecko, updated in real-time
- Gold price in XAU/USD via GoldAPI
- A 3D coin galaxy you can spin around (Three.js + React Three Fiber)
- USD currency converter
- TradingView charts embedded for each market
- Layout that works from phone to ultrawide
- Dark theme, because staring at charts all day shouldn't hurt

---

## Stack

| Purpose | Tech |
|---------|------|
| Framework | Next.js 15 |
| Language | TypeScript + JavaScript |
| Styling | Tailwind CSS |
| 3D scene | Three.js, React Three Fiber |
| Motion | Framer Motion, GSAP |

---

## APIs Used

| Market | Source | Notes |
|--------|--------|-------|
| Forex | [ExchangeRate API](https://exchangerate.host) | Free tier available |
| Crypto | [CoinGecko](https://www.coingecko.com/en/api) | No key needed for basic endpoints |
| Gold | [GoldAPI](https://www.goldapi.io) | Requires API key |

---

## Running Locally

```bash
git clone https://github.com/kamunanay/cukimai.git
cd cukimai
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

If you plan to use the gold price feature, drop your GoldAPI key into a `.env` file. The other two services work without a key on their free tiers.

---

## Building for Production

```bash
npm run build
npm start
```

Tested on:

- Vercel
- Cloudflare Pages
- Ubuntu / Debian VPS

---

## License

[MIT](LICENSE) — use it, fork it, ship it.

---

<p align="center"><sub>Built by CUKIMAI</sub></p>
