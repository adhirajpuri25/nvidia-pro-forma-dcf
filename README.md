# NVIDIA Corporation — Pro Forma Model & DCF Valuation

A five-year pro forma income statement and two-stage DCF valuation of
NVIDIA (NASDAQ: NVDA), built as a group project for Northeastern's
FINA 4370 (Financial Modeling).

**Team:** Diego Bedoya, Patrick LaRoche, Yaseen Ahmad, Max Paulus, and
Adhiraj Puri.

## Bottom line

- **DCF-implied value: $104.10/share** vs. a market price of $206.32
  (as of Jul 21, 2026) — a ~49.5% implied downside.
- The gap is driven by two deliberately conservative modeling choices:
  a high beta (2.21) pushing WACC to 14.47%, and a growth path that
  fades from NVIDIA's current 35% pace down to 15% by FY2031E rather
  than extrapolating recent hypergrowth forward.
- Trading comps show the same story from a different angle: NVIDIA
  trades at a **premium** to peers (AMD, Broadcom, Qualcomm, Intel) on
  EV/Sales (+20.1%), but at a **discount** on every profit- and
  cash-based multiple (EV/EBITDA −39.2%, EV/EBIT −47.3%, EV/FCF −28.1%)
  — consistent with the DCF finding that the market price already
  bakes in a lot of continued hypergrowth.

## Files

- **`NVIDIA_PRO_FORMA_MODEL.xlsx`** — the full model: five-year pro
  forma income statement (FY2022–FY2026 actual, FY2027E–FY2031E
  forecast), WACC build (CAPM), unlevered FCF and DCF, WACC/terminal-growth
  sensitivity table, and trading comps analysis.
- **`NVIDIA_Pro_Forma_Presentation.pdf`** — the presentation deck walking
  through company overview, five-year historical trends, forecast
  assumptions, the DCF output, sensitivity analysis, trading comparables,
  and the final recommendation.

## Methodology

- **Forecast drivers:** revenue growth, gross margin, SG&A/R&D as % of
  revenue, tax rate, and capex/revenue — each modeled explicitly by
  year rather than held at a flat CAGR, since NVIDIA's own 5-year
  historical CAGR has ranged from ~2% to over 90% depending on the
  window chosen.
- **WACC:** CAPM cost of equity (10-yr Treasury + beta × ERP) blended
  with after-tax cost of debt, weighted by NVIDIA's actual capital
  structure (~99.7% equity, given its minimal leverage relative to a
  ~$5T market cap).
- **DCF:** mid-year discounting convention, Gordon Growth terminal
  value at a 3.5% long-run growth rate.
- **Sensitivity:** full WACC × terminal growth grid, showing the
  valuation is far more sensitive to WACC than to the terminal growth
  assumption.
- **Comps:** EV/Sales, EV/EBITDA, EV/EBIT, and EV/FCF against AMD,
  Broadcom, Qualcomm, and Intel.

## Skills demonstrated

Multi-driver financial statement forecasting, WACC construction via
CAPM, two-stage DCF with mid-year discounting, sensitivity analysis,
and comparable company analysis — plus translating a valuation gap
into a clear, defensible investment conclusion.
