# IFRS Connect · IFRS 16 lease calculator

[Calculate a lease for free](https://ifrsconnect.com/ifrs16calculator) · [See the sample Excel workbook](https://ifrsconnect.com/ifrs-16-excel) · [Check the worked examples](https://ifrsconnect.com/proof)

[![IFRS Connect lease calculator](https://ifrsconnect.com/assets/share/ifrs16calculator.6438839341.jpg)](https://ifrsconnect.com/ifrs16calculator)

Enter your lease dates, rent, payment timing and discount rate. See the full lease liability schedule as you type, or the expense schedule for an exempt lease. You can switch between calendar month ends and lease periods without creating an account.

## Try a three-year lease

Use a lease from 1 January 2026 to 31 December 2028. Enter US$1,000 a month in arrears, a 6% effective annual discount rate, no ownership transfer and no other adjustments.

| First month | USD |
| --- | ---: |
| Opening lease liability | 32,948.96 |
| Interest | 160.38 |
| Payment | (1,000.00) |
| Closing lease liability | 32,109.34 |

For a guided walkthrough, [follow an office lease from commencement to the final payment](https://ifrsconnect.com/ifrs-16-example-office-lease). You can also model rent reviews, incentives, rent-free periods and changes to an existing lease. Check the [methodology and limits](https://ifrsconnect.com/methodology) before applying the results to your contract.

## When you need the Excel workbook

| Option | What you get | Price in USD |
| --- | --- | ---: |
| Calculator | Full on-screen schedule and previews of applicable journals and asset figures | Free |
| One workbook | Schedules, month-end journals and checks for your lease. No subscription or account required. | $19 once |
| Pro | A workbook for every lease you calculate | $29/month |
| Premium | Pro plus saved leases, version history, a disclosure note and year-end reporting | $39/month |

[Compare plans](https://ifrsconnect.com/pricing) · [Explore the working papers](https://ifrsconnect.com/ifrs-16-working-papers)

## Calculators by country

Each page works through a lease in local money. A finished Excel workbook in the same currency is [free to download](https://ifrsconnect.com/ifrs-16-excel).

| Country | Standard | Page |
| --- | --- | --- |
| Australia | AASB 16 | [AASB 16 calculator](https://ifrsconnect.com/aasb-16-calculator) |
| New Zealand | NZ IFRS 16 | [NZ IFRS 16 calculator](https://ifrsconnect.com/nz-ifrs-16-calculator) |
| United Kingdom and Ireland | FRS 102, Section 20 | [FRS 102 lease calculator](https://ifrsconnect.com/frs-102-lease-calculator) and [transition example](https://ifrsconnect.com/frs-102-lease-transition) |
| India | Ind AS 116 | [Ind AS 116 calculator](https://ifrsconnect.com/ind-as-116-calculator) |
| Singapore | FRS 116 and SFRS(I) 16 | [FRS 116 calculator](https://ifrsconnect.com/frs-116-lease-calculator) |
| Hong Kong | HKFRS 16 | [HKFRS 16 calculator](https://ifrsconnect.com/hkfrs-16-calculator) |
| Malaysia | MFRS 16 | [MFRS 16 calculator](https://ifrsconnect.com/mfrs-16-calculator) |

Somewhere else? [See IFRS 16 around the world and the currencies you can use](https://ifrsconnect.com/ifrs-16-around-the-world).

## Guides with worked figures

- [Lease liability](https://ifrsconnect.com/ifrs-16-lease-liability): the formula, step by step
- [Discount rate](https://ifrsconnect.com/ifrs-16-discount-rate): how to arrive at an incremental borrowing rate
- [Journal entries](https://ifrsconnect.com/ifrs-16-journal-entries): from the first day to the last payment
- [Lease modifications](https://ifrsconnect.com/ifrs-16-modifications): what changes, and the journals
- [Disclosure checklist](https://ifrsconnect.com/ifrs-16-disclosure-checklist): what goes in the lease note

## In this repository

- [A finished example workbook](downloads/IFRS-Connect-Example-Audit-Pack.xlsx) ([what is in it](downloads/README.md))
- [Recent changes to the calculator](CHANGELOG.md), with a link to the full history
- [Exchange rates](fx/ecb-snapshot.json) from the European Central Bank

## About this repository

This public repository contains supporting resources for IFRS Connect. The application, calculation engine, Excel export code and validation suite are proprietary. IFRS Connect provides calculation tools for lessees. Review the assumptions and results with your adviser where needed.

## Exchange rate data

`fx/ecb-snapshot.json` is a snapshot of the European Central Bank euro foreign-exchange reference rates, used by the calculator's optional presentation-currency (IAS 21) translation feature. Source: European Central Bank (https://www.ecb.europa.eu), freely reusable with attribution; rates are mid-market reference rates. Regenerated daily by a GitHub Action; served over jsDelivr for the app.
