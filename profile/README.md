<a href="https://adlega.com/?utm_source=github">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img alt="Adlega: financial planning for SaaS founders, without the spreadsheets." src="assets/header-light.svg" width="100%">
  </picture>
</a>

# Adlega

**Financial planning for SaaS founders, without the spreadsheets.**

Answer a few questions about your business and Adlega builds an operating model:
36 months of MRR, costs, cash and runway, plus the metrics investors ask about.

[Start free](https://adlega.com/?utm_source=github) · Free plan, no credit card required

## What it does

- **Cash and runway.** P&L, cash flow and a runway countdown that update with every edit.
- **MRR waterfall.** New, expansion, contraction and churned MRR, month by month.
- **Hiring plan.** Roles, salaries and start dates flow into burn, runway and the P&L,
  so you see what each hire really costs.
- **Scenarios and goal seek.** Compare hiring, pricing and churn scenarios side by side,
  or set a target and let Adlega solve for the driver that gets you there.
- **AI CFO.** Describe your business in plain words and it turns that into assumptions
  and a full forecast. It answers finance questions from your own model.

## Who it is for

SaaS founders who are not finance people. Pre-seed: your first real model.
Seed: track burn multiple, NRR and CAC payback the way your next round will judge them.

## Free tools

Free SaaS calculators on adlega.com, no sign-up:

- [Runway](https://adlega.com/blog/tools/runway/?utm_source=github)
- [Burn multiple and investor update](https://adlega.com/blog/tools/investor-update/?utm_source=github)
- [How much to raise](https://adlega.com/blog/tools/how-much-to-raise/?utm_source=github)
- [Churn rate](https://adlega.com/blog/tools/churn-rate/?utm_source=github)
- [NRR and GRR](https://adlega.com/blog/tools/nrr-grr/?utm_source=github)
- [LTV:CAC](https://adlega.com/blog/tools/ltv-cac/?utm_source=github)
- [CAC payback](https://adlega.com/blog/tools/cac-payback/?utm_source=github)
- [Rule of 40](https://adlega.com/blog/tools/rule-of-40/?utm_source=github)
- [Scenario planner](https://adlega.com/blog/tools/scenario/?utm_source=github)

[All calculators](https://adlega.com/blog/tools/?utm_source=github)

### saas-metrics (open source)

[![npm](https://img.shields.io/npm/v/@adlega/saas-metrics)](https://www.npmjs.com/package/@adlega/saas-metrics)

[saas-metrics](https://github.com/adlega/saas-metrics): zero-dependency TypeScript functions
for core SaaS metrics: churn, NRR and GRR, LTV, CAC payback, burn, runway, burn multiple,
magic number, quick ratio and Rule of 40. Each function uses the same formula as the
matching calculator. MIT licence.

```sh
npm install @adlega/saas-metrics
```

```js
const { burnRate, runway, cacPayback, revenueRetention } = require('@adlega/saas-metrics');
const { net } = burnRate(80000, 30000);              // 50000 per month
console.log(runway(400000, net));                    // 8 months
console.log(cacPayback(1200, 120, 0.8));             // 12.5 months
console.log(revenueRetention(100000, 10000, 3000, 2000)); // { nrr: 1.05, grr: 0.95, ... }
```

## Links

- Website: [adlega.com](https://adlega.com/?utm_source=github)
- Blog: [adlega.com/blog](https://adlega.com/blog/?utm_source=github)
- Comparisons: [adlega.com/compare](https://adlega.com/compare/?utm_source=github)
- npm: [@adlega/saas-metrics](https://www.npmjs.com/package/@adlega/saas-metrics)
- Contact: hi@adlega.com
