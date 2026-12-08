# MSP CSP Profit Calculator

A free, single-page calculator for Managed Service Providers (MSPs). It estimates how much licensing margin an MSP could earn by owning its customers' Microsoft 365 licensing through a CSP (Cloud Solution Provider) distributor.

**Live demo:** `https://<your-github-username>.github.io/msp-csp-profit-calculator/`

Built with GitHub Copilot.

## Features

- Customer base inputs: number of customers, average users per customer and yearly seat growth
- Editable licence mix with default Microsoft 365 list prices (US, per user per month, annual commitment, November 2026)
- Side-by-side comparison of "today" and "with a CSP distributor": margin, incentives and optional bundled services
- Year-1 results, a 3-year outlook chart and a breakdown by product
- **Shareable scenarios:** every input is saved in the link
- **"Copy summary for LinkedIn"** button that writes a ready-to-post summary
- Print or save as PDF, dark mode, a mobile-friendly layout and keyboard-accessible controls
- No backend, cookies or tracking. Everything runs in the browser.

## Quick start

1. Create a **public** GitHub repository named `msp-csp-profit-calculator`.
2. Upload `index.html` and `README.md` to the root of the repository.
3. Open the `CONFIG` block near the top of the `<script>` in `index.html` and fill it in:
   ```js
   var CONFIG = {
     ownerName: "Nick Watson",
     linkedinUrl: "https://www.linkedin.com/in/<your-profile>",
     bookingUrl: "https://outlook.office.com/bookwithme/...",   // or a Microsoft Forms link
     currency: "USD",
     locale: "en-US"
   };
   ```
4. Go to **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)**, then save.
5. After about a minute your site is live at `https://<username>.github.io/msp-csp-profit-calculator/`.

## How the maths works

| Item | Formula |
|---|---|
| Users (year *n*) | customers × avg. users × (1 + growth)^(n−1) |
| Avg. licence value per user | Σ (price × % of users) |
| Annual licence spend | users × avg. licence value × 12 |
| Profit today | spend × today's margin % |
| Profit with distributor | spend × (distributor margin % + incentives %) + users × bundled services × 12 |
| Uplift | profit with distributor − profit today |

All default margins and incentives are **illustrative**. Edit them to match the programme you're comparing against.

## Improve it with GitHub Copilot

Open the repository in VS Code or a Codespace, switch Copilot Chat to **Agent mode** and try these prompts:

- "Add a currency selector (USD, EUR, GBP, CAD) that converts the default prices and updates all number formatting."
- "Add a 'Monthly vs annual billing' toggle that applies a 20% premium for monthly Business plans and shows the difference."
- "Add Open Graph image tags and create a 1200×630 social preview image so the LinkedIn link preview looks great."
- "Add a 'Seat true-up' input that shows savings from removing X% of inactive licences."
- "Write Playwright tests that check the default scenario shows $28,800 year-1 uplift."
- "Add a GitHub Actions workflow that validates the HTML and runs the tests on every pull request."

## Before you publish

- [ ] Get approval from marketing or legal before using any company name, logo or "official" wording
- [ ] Use only public list prices and illustrative margins. Never publish internal, confidential or partner-programme rates.
- [ ] Commit no API keys, customer names or internal links
- [ ] Point the booking link at an approved channel, such as Microsoft Bookings or Microsoft Forms

## Disclaimer

This tool gives illustrative estimates only. It is not a quote or financial advice. Microsoft prices change and vary by country, currency and billing term. Actual partner margins and incentives depend on your distributor agreement and Microsoft programme eligibility.

## License

MIT. Fork it, improve it and share it.
