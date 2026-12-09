<h1 align="center">Kairos</h1>

<p align="center">
  <img src="https://img.shields.io/badge/status-prototype-8E44AD?style=flat-square" alt="Status: prototype">
  <img src="https://img.shields.io/badge/React-18-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 6">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4">
  <img src="https://img.shields.io/badge/built_with-Figma_Make-F24E1E?style=flat-square&logo=figma&logoColor=white" alt="Built with Figma Make">
  <img src="https://img.shields.io/badge/deploy-Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Deployed on Vercel">
</p>

<p align="center">
  <b>Mobile app prototype</b> · Helps young adults catch impulse spending before it happens
</p>

<p align="center">
  <a href="https://kairos-one-gamma.vercel.app"><img src="https://img.shields.io/badge/%E2%96%B6%20Live%20demo-Open%20the%20app-818CF8?style=for-the-badge" alt="Open the live demo"></a>
  <a href="#features"><img src="https://img.shields.io/badge/%E2%9C%A8%20Features-What's%20inside-2B2D42?style=for-the-badge" alt="Features"></a>
</p>

<p align="center">
  <a href="https://kairos-one-gamma.vercel.app"><img src="docs/images/screens.webp" alt="Kairos home, banking and weekly report screens" width="900"></a>
</p>

**Kairos** is a concept for a personal-finance app that steps in right when a purchase is about to happen. It brings bank accounts, buy-now-pay-later instalments and subscriptions into one place, and its assistant, Lucy, warns you when a purchase would push you over budget.

> **About this project.** Kairos is a clickable product-design prototype, not a production app. The interface was built with [Figma Make](https://www.figma.com/make/), Figma's AI prototyping tool, and runs as a React app inside a phone frame. All data is mock data in `src/app/data/mockData.ts`: there is no backend, no real bank connection and no AI model behind the assistant.

## Features

| Screen | What it shows |
|---|---|
| **Home** | Total balance across linked accounts, money saved this month, a plant that grows with your habit score, and alerts such as food about to expire or a spending pattern (more delivery orders after long TikTok sessions). |
| **Food** | A recipe finder that starts from what is in your fridge, digital receipts, and a simulated Glovo checkout where Kairos steps in and suggests an alternative. |
| **Banking** | Account cards, a monthly budget plan, active BNPL instalments (Klarna, Scalapay), recurring subscriptions, and a simulated Amazon checkout where Lucy flags a purchase that breaks the budget. |
| **Profile** | Profiling questionnaire, goals, total saved, and the spending patterns still to fix or already fixed. |
| **Report** | A weekly briefing with a behaviour score across five areas (finance, food, social, savings, habits), achievements, and a chat with the assistant. |

## Tech stack

- [React 18](https://react.dev/) and TypeScript, bundled with [Vite 6](https://vite.dev/)
- [Tailwind CSS 4](https://tailwindcss.com/)
- [Recharts](https://recharts.org/) for the charts and [Lucide](https://lucide.dev/) for the icons
- Hosted on [Vercel](https://vercel.com/)

## Running locally

Requires **Node.js 18** or later.

```bash
git clone https://github.com/camillonicoletti/KAIROS.git
cd KAIROS
npm install
npm run dev
```

Then open http://localhost:5173.

## Project structure

```
src/
├── main.tsx                   # Entry point
├── app/
│   ├── App.tsx                # Phone frame, tab state and overlays
│   ├── components/BottomNav.tsx
│   ├── screens/               # One file per tab, plus the Glovo and Amazon simulations
│   └── data/mockData.ts       # All the demo data
└── styles/                    # Tailwind setup and theme
public/loghi/                  # Subscription logos
docs/images/                   # README screenshot
```

---

Designed by **Camillo Nicoletti** · [LinkedIn](https://www.linkedin.com/in/camillonicoletti)
