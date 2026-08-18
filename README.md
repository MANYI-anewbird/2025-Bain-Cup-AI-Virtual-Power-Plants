# 2025 Bain Cup — AI Virtual Power Plants

**The question:** If you are a new operator or investor in China’s virtual power plant (VPP) market, what do you actually buy first — a full control stack, a plug-in, or a pilot — and what has to be true in the data before AI is worth paying for?

Team **Xcel** (University of Hong Kong). **Top 4** and **Outstanding Research Award**, 2025 Bain Cup (Bain Greater China & PKU Consulting Association), May 2025.

This is a market-entry case, not a model zoo. The official prompt sat in **AI × ESG**; the recommendation is an **ESG-first VPP product line** for China’s renewables / storage / dispatch mess.

**How we built that:** a go-to-market that starts with low-friction pilots, then a **unified data platform** (pipeline + semantic labeling) so unstructured dispatch logs can become reusable training assets — then SaaS, API, and a one-stop operator stack as the client matures.

Certificates: [`docs/top-4-certificate.pdf`](docs/top-4-certificate.pdf) · [`docs/outstanding-research-certificate.pdf`](docs/outstanding-research-certificate.pdf)

---

## Decision this supports

China’s VPP market is growing faster than the data layer. Over **60%** of renewable / storage data in the scenes we cited was still unstandardized; **~70%** of dispatch logs were unstructured. That is why “add AI” stalls: the model cannot travel.

Two decisions the work is built for:

1. **What to sell, in what order** — free/low-friction modules (load forecast, ESG panel) → paid dispatch optimization → API inside incumbent VPP systems → later one-stop + ecosystem bids.
2. **What to build so the second client is cheaper than the first** — one data platform, not a custom notebook per site.

---

## What we recommended

**Product path (three grades of buyer):**

| Offer | Who it is for |
|---|---|
| **SaaS control center** | New or small operators who need to log in and run |
| **Plug-and-play APIs** | Incumbents who already have a system and need modular forecast / optimize |
| **One-stop AI VPP** | Capital with upstream/downstream access that wants to monetize without standing up ops |

**Go-to-market:** start with pilots that solve (generation forecast), not a slide that sells. Convert with in-product ROI (“subscribe to dispatch optimization and the system shows an estimated daily saving”). Distribute APIs through system integrators who already sell into VPPs, with revenue share so they push the plugin.

**Four engines, in sequence:** (1) unified data platform + self-learning loop, (2) plug-and-play modules by client maturity, (3) ESG-first carbon-asset / green-finance layer, (4) SOE and local-government delivery for policy-heavy sites.

**What we would not claim:** this repo is the team’s recommendation, not a production VPP, and not Bain’s confidential case packet.

---

## Awards

| | |
|---|---|
| Placement | Top 4 team, 2025 Bain Cup |
| Research | Outstanding Research Award |
| Team | Xcel · University of Hong Kong |
| Member | Manyi Hong (洪曼仪) |

---

## Repo layout

| Path | |
|---|---|
| [`docs/top-4-certificate.pdf`](docs/top-4-certificate.pdf) | Top 4 certificate |
| [`docs/outstanding-research-certificate.pdf`](docs/outstanding-research-certificate.pdf) | Outstanding Research certificate |

The live final deck is not in git (size + case-material hygiene). Ask if you need a walkthrough.

---

## License

Write-up © 2025 team Xcel. Competition rules and any organizer brief remain with Bain Greater China / PKU Consulting Association.
