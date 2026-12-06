# Ledger & Curve — free tax and finance calculators (2026)

Source for **https://ledgercurve.github.io/** — free, browser-only calculators. No sign-up, nothing stored.

| Calculator | What it does |
|---|---|
| [UK Take-Home Pay Calculator 2026/27 (英国税后工资计算器)](https://ledgercurve.github.io/uk-take-home-pay-calculator/) | Salary → income tax (England/Wales/NI or Scotland), National Insurance, student loan, pension, monthly take-home pay. English and 中文 |
| [IFTA Fuel Tax Calculator 2026](https://ledgercurve.github.io/ifta-calculator/) | Miles and gallons by state → taxable gallons, tax due or credit per state, net IFTA amount (4Q 2026 diesel rates) |
| [UK Side Hustle Tax Calculator 2026/27](https://ledgercurve.github.io/uk-side-hustle-tax-calculator/) | Salary + side income → extra income tax and Class 4 NI, £1,000 trading allowance vs expenses, % to set aside |
| [State Corporate Income Tax Calculator 2026](https://ledgercurve.github.io/state-corporate-tax-calculator/) | Federal 21% + any state's 2026 brackets, combined effective rate, 50-state + DC ranking |
| [Bond DV01, Duration & Convexity Calculator](https://ledgercurve.github.io/bond-dv01-duration-calculator/) | Price from yield, Macaulay / modified duration, DV01, convexity |

Sources and update schedule: [About & methodology](https://ledgercurve.github.io/about/). Spreadsheet versions: [ledgercurve.gumroad.com](https://ledgercurve.gumroad.com/).

## Open-source code (MIT, tested, no dependencies)

- [ifta-fuel-tax](https://github.com/LedgerCurve/ifta-fuel-tax) — IFTA fleet MPG, taxable gallons, tax due, credits and net by state
- [uk-side-hustle-tax](https://github.com/LedgerCurve/uk-side-hustle-tax) — UK 2026/27 extra income tax, Class 4 NI, trading allowance
- [uk-take-home-pay](https://github.com/LedgerCurve/uk-take-home-pay) — UK 2026/27 take-home pay: income tax incl. Scotland, NI, student loan, pension
- [bond-math](https://github.com/LedgerCurve/bond-math) — bond price/yield, duration, DV01, convexity
- [state-corporate-tax](https://github.com/LedgerCurve/state-corporate-tax) — 2026 state corporate income tax brackets (50 states + DC) as JSON, plus calculator

*Estimates only — not tax, legal, accounting or financial advice.*
