# Mint Money — EMI Planner

A responsive React loan EMI calculator built for the Credit Samadhaan sample assignment. Change the loan amount, annual interest rate, and tenure to estimate the monthly EMI, total interest, principal share, and total repayment.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
```

Create a production build with `npm run build`. The finished site is a static Vite app. GitHub Pages deployment is configured in `.github/workflows/deploy-pages.yml`: set the repository's Pages source to **GitHub Actions**, then each push to `main` builds and publishes `dist`. The project also works on Vercel with build command `npm run build` and output directory `dist`. No environment variables are needed.

The repository includes a downloadable source archive at [`emi-calculator-project.zip`](./emi-calculator-project.zip).

## Calculation

For principal `P`, monthly interest rate `r` (annual rate divided by 12), and `n` monthly payments:

```text
EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)
```

At 0% interest, EMI is `P / n`. The calculator accepts ₹1,000–₹10 crore, 0%–36% annual interest, and 1–30 whole years. Figures are estimates; a lender's actual terms may differ.

## Stack

- React
- Vite
- Plain CSS (no component or chart dependencies)
