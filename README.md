# Mint Money — EMI Planner

A responsive React loan EMI calculator built for the Credit Samadhaan sample assignment. Enter a loan amount, annual interest rate, and tenure to estimate the monthly EMI, total interest, and total repayment.

## Live demos

- [Vercel](https://emi-calculator-six-phi.vercel.app/)
- [GitHub Pages](https://thepranav7.github.io/emi-calculator/)

## Project files

- [`emi-calculator-project.zip`](./emi-calculator-project.zip) — downloadable React/Vite source project, including its README and GitHub Pages workflow.
- The HTML, JavaScript, CSS, and favicon in this repository's root are the published static build served by GitHub Pages from the `main` branch.

## Run the source project locally

Requires Node.js 20.19+ or 22.12+. Extract the ZIP, open the extracted project folder, then run:

```bash
npm install
npm run dev
```

Create a production build with `npm run build`. The source project also includes a GitHub Actions workflow for deploying its build from the source checkout. No environment variables are needed.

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
