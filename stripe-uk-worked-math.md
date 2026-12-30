# Stripe UK International Card & FX Conversion Fees (2027)

Exact worked math for a **UK Stripe account** charging a **US (non-European) card** in USD and settling to GBP (`1 USD = £0.7821 GBP`):

- Card processing fee: **3.15% + £0.20**
- Currency conversion fee: **+2.0%**
- Wise local bank benchmark: **~0.7% + $0.80** (`0%` FX markup)

| Invoice (USD) | Stripe Card Fee | Stripe 2% FX Fee | Effective % | Stripe UK Net (GBP) | Wise Net (GBP) | Save w/ Wise |
|---:|---:|---:|---:|---:|---:|---:|
| $500 | $16.01 | $9.68 | 5.14% | £370.96 | **£387.69** | £16.73 |
| $1,000 | $31.76 | $19.36 | 5.11% | £742.12 | **£776.00** | £33.88 |
| $2,500 | $79.01 | $48.42 | 5.10% | £1,855.59 | **£1,940.94** | £85.35 |
| $5,000 | $157.76 | $96.84 | 5.09% | £3,711.38 | **£3,882.50** | £171.12 |
| $10,000 | $315.26 | $193.69 | 5.09% | £7,422.95 | **£7,765.63** | £342.68 |

Live interactive calculator (free, zero signup): [Stripe UK Fee Calculator — RatePayout](https://ratepayout.com/stripe-uk-fee-calculator/)
