# Awesome-Price-Optimization-Revenue-Management

# Top Price Optimization & Revenue Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Dynamic Pricing, Revenue Management & Self-Hosted Pricing Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Price Optimization & Revenue Management**. These tools help organizations set prices dynamically, forecast demand, analyze competitor positioning, and optimize revenue—replacing static price lists and spreadsheet heuristics with data-driven pricing decisions.

**Examples** include SAP Pricing and Commercial Planning, PROS, Pricefx, Zilliant, Vendavo, Vistaar, Competera, Prisync, Paddle, DealHub, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **nascent but growing open-source presence**, concentrated in **research simulators, RL libraries, and narrow pricing agents** rather than full revenue management suites. **Dynamic Pricing Lab** is the most complete open-source simulator for demand learning and forward-looking customers . **decisionrl** provides nine applied environments including dynamic pricing with classical OR baselines . **Flexprice** handles usage-based metering and billing (pricing *execution*, not optimization) . Retail repricing pipelines and MCP-based competitor agents demonstrate narrow workflows . The gap versus SaaS is enterprise scale: no open-source project matches PROS's AI-driven price optimization at scale or Pricefx's full pricing lifecycle management.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[PROS](https://www.pros.com/)**  
  AI-powered price optimization and revenue management platform for B2B and travel; uses machine learning to forecast demand and recommend prices at scale. The enterprise benchmark for dynamic pricing.

- **[Pricefx](https://www.pricefx.com/)**  
  Pricing management platform covering price setting, optimization, and execution; positioned for manufacturers, distributors, and services firms wanting end-to-end pricing control.

- **[Zilliant](https://www.zilliant.com/)**  
  AI-driven pricing and sales guidance platform; focuses on B2B price optimization and deal guidance using transaction data.

- **[Vendavo](https://www.vendavo.com/)**  
  B2B pricing and profitability management platform; combines price optimization with margin analytics and sales guidance.

- **[Vistaar](https://www.vistaar.com/)**  
  Pricing analytics and optimization for manufacturers and distributors; focuses on price realization and margin improvement.

- **[Competera](https://competera.net/)**  
  AI-powered retail pricing platform with competitor monitoring and dynamic repricing; positioned for e-commerce and retail.

- **[Prisync](https://prisync.com/)**  
  Competitor price tracking and dynamic pricing for e-commerce; automates repricing based on competitor and stock signals.

- **[SAP Pricing and Commercial Planning](https://www.sap.com/)**  
  Pricing capabilities within SAP's ERP and commercial suite; integrates price setting with sales and revenue management workflows.

- **[Paddle](https://www.paddle.com/)**  
  Merchant of record with pricing and subscription management; handles global tax compliance alongside billing. Not a price optimization engine—pricing execution and compliance.

- **[DealHub](https://dealhub.io/)**  
  CPQ (Configure, Price, Quote) platform with pricing guidance and approval workflows; positioned for B2B sales teams.

## Open-Source GitHub Projects

- **[Dynamic Pricing Lab](https://pypi.org/project/dynamic-pricing-lab/)**  
  Open-source (MIT) interactive simulator for **dynamic pricing with demand learning** . Models a monopolist learning unknown demand via Thompson sampling while **forward-looking customers strategically wait for lower prices** and a one-time advertising effort lifts willingness-to-pay before fading. Features scenario lab (myopic vs. forward-looking customers), optimal advertising sweep, patience×advertising heatmap, and learning policy comparisons. Core simulator has no dependencies beyond NumPy; dashboard runs entirely in the browser via WebAssembly . **Best for**: researchers and analysts studying dynamic pricing theory, demand learning, and strategic customer behavior—not production pricing execution.

- **[decisionrl](https://github.com/DrobyshevDev/decisionrl)**  
  Open-source (MIT) reinforcement learning library for operational decisions with **classical OR baselines** . Includes **nine applied environments** modeling canonical decisions (inventory management, dynamic pricing, energy arbitrage, queueing control, supply chain coordination). Provides 32 RL algorithms (tabular, value-based, actor-critic, model-based, offline, evolutionary, RLHF) with uniform interface. Findings: on stationary problems RL matches but does not exceed dynamic-programming optimum; on non-stationary, coupled, or partially observable problems RL outperforms best classical heuristic by **14–79%** . NumPy-only core; ONNX/FastAPI production deployment . **Best for**: teams wanting to benchmark RL pricing policies against classical baselines before committing to an approach.

- **[Flexprice](https://pkg.go.dev/github.com/flexprice/flexprice)**  
  Open-source (AGPLv3 core) **usage-based metering and billing** platform for developers . Handles usage-based, credit-based, and hybrid pricing models—ingest usage events, define meters, generate invoices with proration, overages, and credit application. Composable with existing payment processors (Stripe, Chargebee) rather than replacing them. Includes credit grants, per-customer plan overrides, and real-time usage dashboards . **Scope limitation**: Pricing *execution* (metering and billing), not price *optimization*—it calculates what customers owe based on defined prices, not what prices to set. **Best for**: SaaS and API businesses needing self-hosted usage-based billing infrastructure.

- **[Retail Price Tracking & Repricing Decision System](https://github.com/Rudrajit12/Retail-Price-Tracking-Decision-System)**  
  Open-source automated pricing intelligence pipeline for retail (demonstrated with Reliance Digital vs. Amazon/Flipkart). Scrapes competitor prices and stock, compares against internal prices, generates repricing recommendations (market minimum detection, price gap calculation, stock-based opportunities), and updates a Google Sheets dashboard. Playwright-based scraping for JS-heavy sites; Pandas/NumPy processing . **Best for**: retail analysts wanting a working competitor-monitoring and repricing-reference pipeline; scraping requires local execution to avoid bot blocking.

- **[Competitive Repricing Agent (MCP-Powered)](https://github.com/ajeetraina/competitive-repricing-agent-mcp)**  
  Open-source AI-powered competitive repricing system using **Docker MCP Toolkit** (Firecrawl, Stripe, SQLite, GitHub, Sequential Thinking). Monitors competitor prices, applies an "undercut" strategy (price 1% below lowest competitor), updates Stripe product prices automatically, and logs decisions to SQLite for audit trail. Demo: MacBook Air M3 repriced from $549.99 to $504.99 to beat Best Buy by 1% . **Best for**: developers wanting a reference implementation of MCP-orchestrated competitive repricing with audit logging; demo-grade, not enterprise-hardened.

- **[Agentic AI Decision Engine](https://github.com/rusmadrigal/agentic-ai)**  
  Open-source (MIT) LLM-powered decision engine for e-commerce pricing. Ingests product data and competitor benchmarks, then returns pricing recommendations with strategy, recommended price, promotion guidance, inventory advice, reasoning, and confidence score. Works with OpenAI API for LLM reasoning or deterministic rules in simulated mode (same JSON shape) . **Best for**: demos and workshops showing how AI structures pricing inputs into business-ready outputs; explicitly **not a replacement for ERP or enterprise pricing platforms**.

- **[RevNest](https://github.com/JayceeWU/nvidia-hackathon-revnest)**  
  Open-source (MIT-0) AI-assisted revenue management platform for Airbnb hosts and small hotels. Combines a host-facing dashboard, mock hotel PMS, and a pricing agent (Revy) with a **safety boundary**: agent can research, recommend, and create pending pricing tasks, but **live price changes require human approval** . The agent cannot directly mutate PMS prices—WebApp's approval flow owns live sync . **Best for**: small hospitality operators wanting AI-assisted pricing with human-in-the-loop governance.

- **[AI-Powered Hotel Revenue Optimization System (AWS Sample)](https://github.com/aws-samples/sample-ai-hotel-revenue-management-system)**  
  Open-source (MIT-0) multi-agent system using **Amazon Bedrock AgentCore and CrewAI** for hotel room pricing optimization. Specialized agents for demand forecasting, pricing optimization, and market analysis; analyzes competitor pricing, demand patterns, local events, and historical booking data. Flask-based web UI with AWS Cognito auth, ECS Fargate deployment . **Best for**: hotel operators on AWS wanting a production-ready reference architecture for AI-assisted revenue management.

### Additional Strong Open-Source Options

- **Dynamic Pricing Optimization Engine (TypeScript)** — Reference architecture (Level 3) for travel/hospitality revenue management: demand forecasts, competitive rate shopping, inventory constraints, and business rules feed a pricing agent that recommends price bands; human revenue managers approve material moves . **Best for**: architects designing agent-based revenue management systems.
- **SwiftCPQ** — Open-source, vendor-agnostic CPQ proposal tool positioned as an alternative to ConnectWise CPQ, Kaseya Quote Manager, and Scalepad Quoter . **Best for**: MSPs and service providers wanting CPQ without proprietary lock-in.
- **Product Configurator (CPQ) Module** — Rule-based product configurator (spec-only, draft) for engineered/made-to-order products: admin authors a versioned model (features, rules, formulas, BOM), sales rep configures from a quote, net price built from catalog prices . **Best for**: teams selling configurable products where price depends on computed quantities of parts.

**Frameworks for building custom systems**: For **dynamic pricing research and demand learning simulation**, **Dynamic Pricing Lab** provides the most complete interactive environment . For **benchmarking RL pricing policies against classical baselines**, **decisionrl** offers nine environments with 38 algorithms . For **usage-based pricing execution** (metering and billing), **Flexprice** handles the billing infrastructure—not optimization . For **retail competitor monitoring and repricing recommendations**, the **Retail Price Tracking** pipeline demonstrates the full workflow . For **MCP-orchestrated competitive repricing**, the **Competitive Repricing Agent** provides a reference implementation . For **AI-assisted hospitality revenue management with human approval**, **RevNest** (safety-boundary demo) and the **AWS Hotel Revenue sample** (production-ready multi-agent architecture) cover different maturity levels . None of these match PROS's enterprise-scale AI optimization or Pricefx's full pricing lifecycle management.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Price optimization vs. pricing execution vs. billing**: PROS, Pricefx, and Zilliant are **optimization engines** that recommend what prices to set. **Flexprice** is **billing infrastructure** that calculates what customers owe based on defined prices . **Dynamic Pricing Lab** and **decisionrl** are **research simulators** for studying pricing theory. These solve different problems and are not interchangeable.
- **Open-source pricing optimization is research-grade, not enterprise-grade**: Dynamic Pricing Lab and decisionrl are excellent for understanding algorithms, but neither provides the production hardening, data connectors, or scale of PROS or Pricefx. Retail repricing pipelines and MCP agents are reference implementations, not turnkey platforms.
- **AI pricing agents require governance**: RevNest explicitly enforces a **human approval boundary**—the agent cannot push live price changes without WebApp approval . The Agentic AI Decision Engine is a **demo, not a replacement for ERP or enterprise pricing platforms** . Evaluate AI pricing tools against audit, approval, and rollback requirements before trusting them with live prices.
- **Research findings matter**: decisionrl reports that on **stationary problems RL matches but does not exceed dynamic-programming optimum**, while on non-stationary, coupled, or partially observable problems RL outperforms classical heuristics by **14–79%** . This suggests RL pricing is most valuable when market conditions are complex and changing—not as a universal replacement for simpler methods.

---

**Made for pricing analysts, revenue managers, and developers evaluating price optimization and revenue management infrastructure.**  
Let's be honest about the gap between enterprise pricing suites and open-source research tools.
