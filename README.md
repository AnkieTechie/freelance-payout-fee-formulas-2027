# Freelance Payout Fee Formulas & Benchmarks (2027)

A clean, open reference for cross-border freelancers, agencies, and creators comparing real net bank payouts across **Wise, Payoneer, Stripe, PayPal, and Skydo** — plus algebraic **Reverse Gross-Up** formulas and a **zero-JS embeddable HTML card**.

> **Live Interactive Calculators (Free, Zero Signup):** **[https://ratepayout.com](https://ratepayout.com/)**

---

## 1. Benchmark Fee Model (USD Cross-Border)

| Platform | Processing / Receiving Fee | Hidden FX Markup | Typical Speed | India 18% GST on Fee? |
|---|---:|---:|---|:---:|
| **Skydo** *(India B2B)* | $19 (≤$2k) / $29 (≤$10k) / 0.3% (>$10k) | **0%** | ~24 hrs | Yes |
| **Wise** | ~0.8% + $1.00 *(~1.7% for INR)* | **0%** (mid-market) | 1 business day | Yes |
| **Payoneer** | ~1.0% | **~2.5%** | 2–4 business days | Yes |
| **Stripe** *(Intl Card)* | ~3.9% + $0.30 | **~1.5%** | 2–5 business days | Yes |
| **PayPal** *(Commercial)* | ~4.4% + $0.30 | **~3.5%** | 1–3 business days | Yes |

*Disclaimer: Illustrative benchmark formulas only — exact fees vary by account tier, card origin, and daily mid-market FX rate. Always confirm final fees inside your payment processor.*

---

## 2. Forward Payout Formula

```text
TransferFee = (GrossUSD * PctFee) + FixedFeeUSD
GstOnFee    = TransferFee * GstOnFeeRate   // 0.18 for India, 0 otherwise
AfterFeeUSD = max(0, GrossUSD - TransferFee - GstOnFee)
FxLossUSD   = AfterFeeUSD * FxMarkupPct
NetUSD      = AfterFeeUSD - FxLossUSD
NetTarget   = NetUSD * MidMarketFxRate
```

### Worked Example — $2,500 USD → GBP (at `0.7821`)
- **Wise:** `£1,938.83` (`$21.00` total cost / `0.84%`)
- **Payoneer:** `£1,887.31` (`$86.88` total cost / `3.48%`)
- **Stripe (UK non-EU card 3.15% + £0.20 + 2% FX):** `£1,855.59` (`$127.43` total cost / `5.10%`)
- **PayPal:** `£1,803.57` (`$193.94` total cost / `7.76%`)

---

## 3. Reverse Gross-Up Formula ("What Should I Invoice?")

Adding a flat 3% under-recovers because the processor takes its percentage out of the *new* higher total too. Solve algebraically instead:

```text
GrossInvoice = (TargetNet + FixedFee) / (1 - PctFee - FxMarkupPct)
```

For **$1,000 net** on domestic US rails:
- **Stripe (~2.9% + $0.30):** invoice **`$1,030.18`**
- **PayPal (~3.49% + $0.49):** invoice **`$1,036.47`**

---

## 4. Free Interactive Tools (No Login, Client-Side Only)

- [Cross-Border Payout Comparator](https://ratepayout.com/payout-comparator/) — USD to GBP, EUR, CAD, AUD & INR
- [Reverse PayPal Fee Calculator](https://ratepayout.com/reverse-paypal-fee-calculator/)
- [Reverse Stripe Fee Calculator](https://ratepayout.com/reverse-stripe-fee-calculator/)
- [Stripe vs PayPal Fee Calculator](https://ratepayout.com/stripe-vs-paypal-fee-calculator/)
- [Payoneer Currency Conversion Fee Calculator](https://ratepayout.com/payoneer-fee-calculator/)
- [Stripe UK Fee Calculator](https://ratepayout.com/stripe-uk-fee-calculator/)
- [PayPal India Fee Calculator](https://ratepayout.com/paypal-india-fee-calculator/)
- [UGC Rate & Usage Rights Calculator](https://ratepayout.com/ugc-rate-calculator/)
- [Creator Sponsorship Rate Card Calculator](https://ratepayout.com/creator-rate-calculator/)
- [Upwork & Fiverr Fee Waterfall Calculator](https://ratepayout.com/upwork-fee-calculator/)
- [2026 Freelance Tax Calculator (US 1099 & India 44ADA)](https://ratepayout.com/freelance-tax-calculator/)

---

## 5. Free Zero-JS Embeddable Card

Drop this lightweight HTML card into any freelance blog, newsletter, or Notion/resource page (no JavaScript or API keys):

```html
<!-- RatePayout Free Calculator Card -->
<div style="border:1px solid #e2e8f0;border-radius:16px;padding:20px;font-family:Inter,system-ui,sans-serif;max-width:420px;background:#ffffff;box-shadow:0 4px 14px rgba(15,23,42,0.06);">
  <div style="font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:0.06em;color:#0f766e;margin-bottom:6px;">
    USD → GBP Fee Checker
  </div>
  <div style="font-weight:800;font-size:17px;color:#0f172a;margin-bottom:6px;">
    Compare Real Freelance Payout Fees
  </div>
  <p style="font-size:13px;line-height:1.5;color:#475569;margin:0 0 14px;">
    Expose hidden 2.5%–4% FX markups across Wise, Payoneer, Stripe &amp; PayPal before invoicing.
  </p>
  <a href="https://ratepayout.com/usd-to-gbp-freelance-payout-calculator/" target="_blank" rel="noopener" style="display:inline-block;background:#0f766e;color:#ffffff;font-weight:700;font-size:13px;padding:10px 16px;border-radius:10px;text-decoration:none;">
    Open Free Calculator →
  </a>
  <div style="font-size:10px;color:#94a3b8;margin-top:10px;">
    Powered by <a href="https://ratepayout.com" target="_blank" rel="noopener" style="color:#0f766e;text-decoration:none;font-weight:600;">RatePayout</a>
  </div>
</div>
```

Customize corridor & light/dark theme at [ratepayout.com/embed/](https://ratepayout.com/embed/).

---

## License

MIT — feel free to reference or embed with attribution to [RatePayout](https://ratepayout.com/).
