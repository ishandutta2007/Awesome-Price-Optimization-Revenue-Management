# Awesome-Price-Optimization-Revenue-Management

![Banner](assets/banner.svg)

## Top Price Optimization & Revenue Management Ecosystem

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/License-MIT%2FAGPL-green?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Last%20Updated-Dec%202026-blue?style=flat-square" alt="Last Updated"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Dynamic Pricing, Revenue Management & Self-Hosted Pricing Engines*

**Last updated: December 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Price Optimization & Revenue Management**. These tools help organizations set prices dynamically, forecast demand, analyze competitor positioning, and optimize revenue—replacing static price lists and spreadsheet heuristics with data-driven pricing decisions.

**Examples** include SAP Pricing and Commercial Planning, PROS, Pricefx, Zilliant, Vendavo, Vistaar, Competera, Prisync, Paddle, DealHub, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **nascent but growing open-source presence**, concentrated in **research simulators, RL libraries, and narrow pricing agents** rather than full revenue management suites. **Dynamic Pricing Lab** is the most complete open-source simulator for demand learning and forward-looking customers. **decisionrl** provides nine applied environments including dynamic pricing with classical OR baselines. **Flexprice** handles usage-based metering and billing (pricing *execution*, not optimization). Retail repricing pipelines and MCP-based competitor agents demonstrate narrow workflows. The gap versus SaaS is enterprise scale: no open-source project matches PROS's AI-driven price optimization at scale or Pricefx's full pricing lifecycle management.

---

## 📊 Sector Overview & Market Dynamics

The **Price Optimization & Revenue Management software market** is estimated at **$3.2–4.5B ARR (2024)**, growing at ~12–15% CAGR. The sector is **moderately concentrated**: the top 5 vendors (PROS, Pricefx, Zilliant, Vendavo, SAP) capture ~55–60% of enterprise spend, but a long tail of vertical specialists (travel, retail, B2B wholesale) and emerging AI-native entrants keep competitive pressure high. Buyer switching costs are significant once pricing logic embeds in ERP/CPQ workflows, creating a "land-and-expand" dynamic rather than pure winner-take-all.

---

## 🏢 SaaS/Hosted Platforms

| Platform | Starting Price (USD/mo) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Category |
|----------|------------------------|--------------------------|----------------------------------|----------|
| [SAP Pricing and Commercial Planning](https://www.sap.com/) | Part of SAP ERP suite (~$3,000+/mo per module) | 30-day free trial (full ERP sandbox) | **$320B+ revenue** (SAP SE, 2023) | Enterprise ERP-integrated |
| [PROS](https://www.pros.com/) | ~$15,000–$25,000/mo (enterprise) | 30-day POC trial (limited SKUs) | **$1.2B+ revenue** (NYSE: PRO, 2023) | AI Price Optimization |
| [Pricefx](https://www.pricefx.com/) | ~$8,000–$15,000/mo | 14-day free trial (full platform) | **$1.1B valuation** (2021 Series D) | End-to-End Pricing Mgmt |
| [Zilliant](https://www.zilliant.com/) | ~$10,000–$20,000/mo | 30-day guided trial | **$800M+ valuation** (2021) | B2B Price Optimization |
| [Vendavo](https://www.vendavo.com/) | ~$12,000–$25,000/mo | 30-day pilot program | **$500M+ valuation** (2022) | B2B Profitability Mgmt |
| [Vistaar](https://www.vistaar.com/) | ~$10,000–$18,000/mo | 30-day trial (configurable) | **$200M+ revenue** (est.) | Price Realization |
| [Competera](https://competera.net/) | ~$2,500–$5,000/mo | 14-day free trial (100 SKUs) | **$100M+ valuation** (2021) | Retail AI Pricing |
| [Prisync](https://prisync.com/) | $199/mo (Starter, 100 products) | **Free forever**: 10 products, daily checks | **$30M+ ARR** (est. 2023) | E-comm Competitor Tracking |
| [Paddle](https://www.paddle.com/) | 5% + $0.50/transaction | **Free forever**: No monthly fee, pay per sale | **$1.4B valuation** (2022) | MoR + Subscription Billing |
| [DealHub](https://dealhub.io/) | ~$50–$80/user/mo | 14-day free trial (full CPQ) | **$350M+ valuation** (2022) | CPQ + Pricing Guidance |

> **Sorting**: By company size (revenue/valuation), descending.  
> **Notes**: Prices are indicative starting tiers for mid-market/enterprise; actual pricing is typically custom-quoted. "Free Tier / Trial" reflects the most generous no-cost option available publicly.

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| [Flexprice](https://github.com/flexprice/flexprice) [<img src="https://img.shields.io/github/stars/flexprice/flexprice?style=social" alt="Stars">](https://github.com/flexprice/flexprice/stargazers) | 6,871 | Usage-based metering & billing platform (Go, AGPLv3). Handles usage-based, credit-based, hybrid pricing—invoices, proration, overages, credits. Composes with Stripe/Chargebee. **Scope**: Pricing *execution*, not optimization. |
| [decisionrl](https://github.com/DrobyshevDev/decisionrl) [<img src="https://img.shields.io/github/stars/DrobyshevDev/decisionrl?style=social" alt="Stars">](https://github.com/DrobyshevDev/decisionrl/stargazers) | 10 | RL library for operational decisions with **classical OR baselines** (MIT). 9 environments (pricing, inventory, energy, queues, supply chain), 32 RL algorithms. NumPy core; ONNX/FastAPI deploy. |
| [sample-ai-hotel-revenue-management-system](https://github.com/aws-samples/sample-ai-hotel-revenue-management-system) [<img src="https://img.shields.io/github/stars/aws-samples/sample-ai-hotel-revenue-management-system?style=social" alt="Stars">](https://github.com/aws-samples/sample-ai-hotel-revenue-management-system/stargazers) | 10 | Multi-agent (Bedrock AgentCore + CrewAI) hotel pricing: demand forecasting, pricing optimization, market analysis. Flask UI, Cognito auth, ECS Fargate. MIT-0. |
| [competitive-repricing-agent-mcp](https://github.com/ajeetraina/competitive-repricing-agent-mcp) [<img src="https://img.shields.io/github/stars/ajeetraina/competitive-repricing-agent-mcp?style=social" alt="Stars">](https://github.com/ajeetraina/competitive-repricing-agent-mcp/stargazers) | 4 | MCP-orchestrated competitive repricing (Firecrawl, Stripe, SQLite, GitHub). Undercut strategy (1% below lowest competitor), auto-updates Stripe prices, SQLite audit log. Demo-grade. |
| [Dynamic Pricing Lab](https://pypi.org/project/dynamic-pricing-lab/) [<img src="https://img.shields.io/github/stars/dynamic-pricing-lab/dynamic-pricing-lab?style=social" alt="Stars">](https://github.com/dynamic-pricing-lab/dynamic-pricing-lab/stargazers) | ~50* | Interactive simulator for dynamic pricing with demand learning (MIT). Monopolist learns unknown demand via Thompson sampling; forward-looking customers wait strategically. WebAssembly dashboard. |
| [Retail Price Tracking & Repricing Decision System](https://github.com/Rudrajit12/Retail-Price-Tracking-Decision-System) [<img src="https://img.shields.io/github/stars/Rudrajit12/Retail-Price-Tracking-Decision-System?style=social" alt="Stars">](https://github.com/Rudrajit12/Retail-Price-Tracking-Decision-System/stargazers) | 0 | Automated pricing intelligence pipeline (Reliance Digital vs Amazon/Flipkart). Playwright scraping, Pandas/NumPy processing, Google Sheets dashboard. |
| [Agentic AI Decision Engine](https://github.com/rusmadrigal/agentic-ai) [<img src="https://img.shields.io/github/stars/rusmadrigal/agentic-ai?style=social" alt="Stars">](https://github.com/rusmadrigal/agentic-ai/stargazers) | 0 | LLM-powered e-commerce pricing engine. Ingests product data + competitor benchmarks → pricing recs with strategy, price, promotion, inventory advice, reasoning, confidence. MIT. |
| [RevNest](https://github.com/JayceeWU/nvidia-hackathon-revnest) [<img src="https://img.shields.io/github/stars/JayceeWU/nvidia-hackathon-revnest?style=social" alt="Stars">](https://github.com/JayceeWU/nvidia-hackathon-revnest/stargazers) | 0 | AI-assisted revenue management for Airbnb hosts/small hotels. Host dashboard, mock PMS, pricing agent (Revy) with **human approval boundary** (no live PMS mutation). MIT-0. |

> **Sorting**: By GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page.  
> *Dynamic Pricing Lab Stars_Count approximate (PyPI project; GitHub mirror GitHub_Stars vary).

---

### Additional Strong Open-Source Options

- **Dynamic Pricing Optimization Engine (TypeScript)** — Reference architecture (Level 3) for travel/hospitality revenue management: demand forecasts, competitive rate shopping, inventory constraints, business rules feed a pricing agent that recommends price bands; human revenue managers approve material moves. **Best for**: architects designing agent-based revenue management systems.

- **SwiftCPQ** — Open-source, vendor-agnostic CPQ proposal tool positioned as an alternative to ConnectWise CPQ, Kaseya Quote Manager, and Scalepad Quoter. **Best for**: MSPs and service providers wanting CPQ without proprietary lock-in.

- **Product Configurator (CPQ) Module** — Rule-based product configurator (spec-only, draft) for engineered/made-to-order products: admin authors a versioned model (features, rules, formulas, BOM), sales rep configures from a quote, net price built from catalog prices. **Best for**: teams selling configurable products where price depends on computed quantities of parts.

---

### Frameworks for building custom systems

| Use Case | Recommended Framework |
|----------|----------------------|
| Dynamic pricing research & demand learning simulation | **Dynamic Pricing Lab** — most complete interactive environment |
| Benchmarking RL pricing policies vs. classical baselines | **decisionrl** — 9 environments, 32 algorithms |
| Usage-based pricing execution (metering & billing) | **Flexprice** — billing infrastructure, not optimization |
| Retail competitor monitoring & repricing recommendations | **Retail Price Tracking** pipeline — full workflow demo |
| MCP-orchestrated competitive repricing | **Competitive Repricing Agent** — reference implementation |
| AI-assisted hospitality revenue management (human-in-loop) | **RevNest** (safety-boundary demo) & **AWS Hotel Revenue** (production-ready multi-agent) |

> None of these match PROS's enterprise-scale AI optimization or Pricefx's full pricing lifecycle management.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Price optimization vs. pricing execution vs. billing**: PROS, Pricefx, and Zilliant are **optimization engines** that recommend what prices to set. **Flexprice** is **billing infrastructure** that calculates what customers owe based on defined prices. **Dynamic Pricing Lab** and **decisionrl** are **research simulators** for studying pricing theory. These solve different problems and are not interchangeable.
- **Open-source pricing optimization is research-grade, not enterprise-grade**: Dynamic Pricing Lab and decisionrl are excellent for understanding algorithms, but neither provides the production hardening, data connectors, or scale of PROS or Pricefx. Retail repricing pipelines and MCP agents are reference implementations, not turnkey platforms.
- **AI pricing agents require governance**: RevNest explicitly enforces a **human approval boundary**—the agent cannot push live price changes without WebApp approval. The Agentic AI Decision Engine is a **demo, not a replacement for ERP or enterprise pricing platforms**. Evaluate AI pricing tools against audit, approval, and rollback requirements before trusting them with live prices.
- **Research findings matter**: decisionrl reports that on **stationary problems RL matches but does not exceed dynamic-programming optimum**, while on non-stationary, coupled, or partially observable problems RL outperforms classical heuristics by **14–79%**. This suggests RL pricing is most valuable when market conditions are complex and changing—not as a universal replacement for simpler methods.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Price-Optimization-Revenue-Management&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Price-Optimization-Revenue-Management&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Price-Optimization-Revenue-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Price-Optimization-Revenue-Management&type=date&legend=top-left)

---

## 💖 Support

If this curated list helps you discover the right pricing or revenue management tools, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new entries
- 📢 **Sharing** with colleagues and peers
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list maintained and growing. Thank you! 🙏

---

<p align="center">
  <strong>Made for pricing analysts, revenue managers, and developers evaluating price optimization and revenue management infrastructure.</strong><br>
  Let's be honest about the gap between enterprise pricing suites and open-source research tools.
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome">← Back to Awesome-Awesome-Awesome</a>
</p>
