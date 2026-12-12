# Awesome-Construction-Cost-Estimating

## Top Construction Cost Estimating Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on BOQ Management, BIM Takeoff & Self-Hosted Estimating Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Construction Cost Estimating**. These tools help contractors, estimators, and project managers turn drawings and models into priced bills of quantities—covering everything from commercial takeoff suites with regional cost libraries to open-source platforms that bring BOQ editing, CAD/BIM takeoff, and AI-assisted estimation onto your own infrastructure.

**Examples** include Sage Estimating, PlanSwift, STACK, RSMeans Data Online, Trimble Accubid, OpenConstructionERP, and debim (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted construction estimating, open-source takeoff, and community-driven BOQ tooling—ideal for contractors and developers seeking to avoid per-seat annual subscriptions that compound across estimating teams. The open-source landscape is genuinely functional: **OpenConstructionERP** provides a complete BOQ editor with CAD/BIM takeoff and 120,000+ cost items , and **debim** offers a Git-native, AI-agent-ready QTO and costing engine .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## Sector Overview & Market Dynamics

The global construction estimating software market is estimated at **$1.7B–$3.07B in 2026** (up from ~$1.5B–$2.35B in 2025), growing at an **8%–12.6% CAGR** driven by cloud adoption and AI-assisted takeoffs. The sector is **moderately fragmented**: while enterprise contracts are concentrated among major ecosystem players (Trimble, Sage, Autodesk, Procore), the SME and trade-specific market remains highly competitive with many specialized and regional vendors.

## SaaS/Hosted Platforms

| Product | Company Size (Revenue / Valuation) | Pricing | Free Tier / Trial Limits | Overview |
| :--- | :--- | :--- | :--- | :--- |
| **[Trimble Accubid Classic](https://www.trimble.com/)** | **$3.59B** FY2025 revenue (Trimble Inc.) | **$2,000** one-time flat rate | No public self-serve free trial; sales-provisioned evaluation/demo on request | Electrical contractor estimating with 40,000+ items, 9,500 assemblies, and live bi-directional link to Trimble LiveCount graphical takeoff. |
| **[Sage Estimating](https://www.sage.com/)** | **~$3.3B** (£2.51B FY2025 revenue, The Sage Group) | **$365/user/month** | No self-serve free trial; guided test drives & demos via sales/partners | Enterprise standard for construction estimating with regional material and labor rate databases. |
| **[RSMeans Data Online](https://www.rsmeans.com/)** | **Fortive subsidiary** (Gordian; powers $391B+ estimated project volume) | **$346.80/year** (Core); **$891.65/year** (Complete); **$5,077.05/year** (Complete Plus) | **30-day free trial** (unit costs, assemblies, location adjustments; export downloads restricted) | Industry-standard construction cost database with assemblies, square foot models, and ML-powered predictive costs. |
| **[PlanSwift](https://www.planswift.com/)** | **~$120M–$195M** est. parent revenue (ConstructConnect; acquired for $632M) | **$2,000/year** per seat (Essential; $1,500 for 2+ seats); **$3,000/year** (Core) | **14-day free trial** (full Essential/Core features, no credit card) | Takeoff and estimating in one desktop tool with Auto Takeoff AI for fast first-pass takeoffs. |
| **[STACK](https://stackct.com/)** | **~$30M–$45M** est. ARR ($9.3M venture funding) | **$299/user/month** annual (Premium); **$349/user/month** (Pro) | **Free forever**: 1 active project/month, 300 plan pages, 50 measurements | Cloud-native takeoff and estimating with AI Takeoffs, STACK IQ, BNI cost library, and ERP connectors. |
| **[Contractor Foreman](https://contractorforeman.com/)** | **Private** (thousands of active subscribers) | **$49/month** (Basic, 1 user); **$105/mo** (Standard, 3); **$166/mo** (Plus, 8); **$221/mo** (Pro, 15); **$332/mo** (Unlimited) | **30-day free trial** + 100-day money-back guarantee (full tier access) | All-in-one construction management with built-in estimating, job costing, scheduling, and QuickBooks integration. |
| **[Clear Estimates](https://www.clearestimates.com/)** | **Private** (bootstrapped SMB SaaS) | **$59/month** annual ($79/mo monthly, Standard); **$99/mo** annual ($119/mo monthly, Pro) | **30-day free trial** (full access, no contract) | Remodeling-focused estimating with AI-assisted custom parts and RSMeans-backed regional pricing. |

## Open-Source GitHub Projects

- **[OpenConstructionERP](https://github.com/datadrivenconstruction/OpenConstructionERP)**  
  **The most complete open-source construction estimating platform.** **AGPL-3.0**, **free forever**—no subscriptions, no per-seat fees, no vendor lock-in . **Self-hosted** with an embedded PostgreSQL database—`pip install openconstructionerp` and one command starts the server [citation:1]. **BOQ editor**: hierarchical structure with assemblies, formulas, multi-currency, and drag-and-drop reordering . **CAD/BIM takeoff** from RVT, IFC, DWG, and DGN files with linked geometry preview . **AI estimation**: describe a project in plain text, upload a photo, or paste a PDF—AI generates a complete BOQ with quantities and market rates [citation:15]. **120,000+ cost items** across nine cost bases covering 40+ markets (global CWICR plus China, Turkey, Brazil, Spain, Italy, Greece, Vietnam, Indonesia) [citation:15]. **30+ regional standards** including DIN 276, NRM, GAEB, MasterFormat, and GB/T 50500 . **Best for contractors and developers wanting a full estimating platform** they can self-host and extend without per-seat licensing.

- **[debim](https://pypi.org/project/debim/)**  
  **The most AI-agent-ready open-source QTO and costing engine.** **Python**, Git-native and declarative—building models are YAML manifests, not opaque binary files [citation:2]. **`debim qto`** computes deterministic quantities (concrete volume, formwork area, rebar kg, structural steel, timber, masonry) [citation:2]. **`debim cost`** maps quantities against unit prices, calculates total project cost, and optionally exports BOQ to CSV [citation:2]. **MCP server** exposes `debim_qto` and `debim_cost` tools to AI agents (Claude Desktop, Cursor, Cline) for hallucination-free estimating via function calling [citation:2]. **3D WebGL viewer generator** and **Thai CGD ว480 BOQ** support (ปร.4/ปร.5) with Factor F and steel density [citation:2]. **Best for developers and AI-forward estimators** wanting deterministic, scriptable QTO with agent integration.

- **[YOLOplan](https://github.com/topics/construction-estimating)**  
  **Open-source symbol detection and counting for MEP drawings.** **Python**, uses **YOLO11** object detection on PDF, images, and CAD files [citation:14]. **Automates takeoff for electrical, HVAC, and other MEP trades**—fast and production-ready [citation:14]. **Best for MEP estimators** wanting to automate symbol counting rather than manual annotation.

### Additional Strong Open-Source Options

- **PDF Takeoff (Browser)** — **Free, open-source PDF takeoff that runs entirely in your browser**—open a plan, set the scale, trace areas with one-click room detection, add waste %, and export quantities. **Drawings never upload**—local-first by design [citation:14]. Best for flooring and general trades wanting zero-install takeoff.
- **OpenConstructionERP Desktop App** — **No Python, no pip, no Docker**—download the desktop app and everything runs locally [citation:15]. Best for non-technical estimators who want OpenConstructionERP's features without command-line setup.
- **DXF Takeoff CLI** — **Free Python CLI and library for quantity takeoff from DXF drawings**—total length by layer, polyline/hatch areas, block counts by attribute, priced BOQ/MTO to Excel/CSV/JSON. **No AutoCAD needed** [citation:14]. Best for developers wanting scriptable DXF extraction.

**Frameworks for building custom systems**: Choose **OpenConstructionERP** for a complete self-hosted BOQ + takeoff + cost platform, **debim** for AI-agent-driven QTO and costing, and **YOLOplan** for automated symbol counting in MEP drawings. For browser-only PDF takeoff, the open-source PDF takeoff tool provides zero-install measurement.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Construction estimating tools handle project costs, supplier pricing, and bid data; validate calculations against your own cost databases and regional standards before relying on AI-generated estimates for commercial bids.
- **Pricing in this category is per-seat and compounds across estimating teams.** **Sage Estimating at $365/user/month** with no free trial is among the most expensive entry points [citation:4]. **PlanSwift requires $2,000–$3,000/year per seat** with no perpetual option [citation:5]. **STACK's free tier is genuinely useful** (1 project/month) but Premium jumps to **$299/user/month** for unlimited projects [citation:6]. **RSMeans is a cost database, not an estimating platform**—it feeds data into your process [citation:9]. **Open-source alternatives are genuinely functional**: OpenConstructionERP is AGPL-3.0 with no per-seat fees and includes 120,000+ cost items across 40+ markets [citation:15], while debim provides deterministic QTO with MCP agent integration [citation:2]. **Validate whether you need managed regional cost libraries (Sage, RSMeans) or a self-hosted platform (OpenConstructionERP, debim)** before committing.

---

**Made for contractors, estimators, and developers building construction cost infrastructure.**  
Let's make construction cost estimating more open, accurate, and accessible.
