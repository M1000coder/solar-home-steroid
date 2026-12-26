# ☀️ Solar Home Steroid

**Panels, battery and payback sized to your roof.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for homeowners and energy tinkerers who want the number now, not another account.

![Solar Home Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/solar-home-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Panels needed** (panels)
- **Roof area needed** (m²)
- **Yearly yield** (kWh/year)
- **Self-consumption value** (€/year)
- **Export value** (€/year)
- **Payback years** (years)
- **Battery size guide** (kWh)
- **Battery runtime** (hours)
- **CO2 avoided** (kg/year)
- **Inverter sizing** (kW)
- **Charge EV from solar** (km/day)
- **Degradation output** (kWh in year N)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
