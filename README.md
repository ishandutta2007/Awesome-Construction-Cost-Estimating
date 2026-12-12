<p align="center">
  <img src="assets/banner.svg" alt="Awesome Construction Cost Estimating — Curated SaaS &amp; Open-Source BOQ, Quantity Takeoff &amp; BIM Costing Tools" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Construction-Cost-Estimating/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Construction-Cost-Estimating?style=for-the-badge&color=F59E0B" alt="GitHub stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🏗️ Awesome Construction Cost Estimating

**Curated List of Construction Cost Estimating Software, SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Bill of Quantities (BOQ) Management, Quantity Takeoff (QTO), 5D BIM Costing & Self-Hosted Estimating Platforms*  
**Last updated: March 2026**

This repository tracks notable **construction cost estimating software**, **SaaS takeoff platforms**, and **open-source GitHub projects** for **construction estimating**. These tools help contractors, quantity surveyors, estimators, and project managers turn 2D drawings and 3D BIM models into priced Bills of Quantities (BOQ)—covering everything from commercial takeoff suites with regional cost libraries to self-hosted open-source platforms for BOQ editing, CAD/BIM takeoff, and AI-assisted estimation.

- **Commercial SaaS Leaders**: Trimble Accubid Classic, Sage Estimating, RSMeans Data Online, PlanSwift, STACK, Contractor Foreman, and Clear Estimates.
- **Open-Source Ecosystem**: **IfcOpenShell**, **OpenConstructionERP**, **YOLOplan**, and **debim** bring IFC/BIM parsing, BOQ management, AI symbol counting, and Git-native QTO onto your own infrastructure without per-seat licensing.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global construction estimating software market is estimated at **$1.7B–$3.07B in 2026** (up from ~$1.5B–$2.35B in 2025), growing at an **8%–12.6% CAGR** driven by cloud adoption and AI-assisted takeoffs. The sector is **moderately fragmented**: while enterprise contracts are concentrated among major ecosystem players (Trimble, Sage, Autodesk, Procore), the SME and trade-specific market remains highly competitive with many specialized and regional vendors.

## ☁️ SaaS / Hosted Platforms

| Product | Company Size (Revenue / Valuation) | Pricing | Free Tier / Trial Limits | Overview |
| :--- | :--- | :--- | :--- | :--- |
| **[Trimble Accubid Classic](https://www.trimble.com/)** | **$3.59B** FY2025 revenue (Trimble Inc.) | **$2,000** one-time flat rate | No public self-serve free trial; sales-provisioned evaluation/demo on request | Electrical contractor estimating with 40,000+ items, 9,500 assemblies, and live bi-directional link to Trimble LiveCount graphical takeoff. |
| **[Sage Estimating](https://www.sage.com/)** | **~$3.3B** (£2.51B FY2025 revenue, The Sage Group) | **$365/user/month** | No self-serve free trial; guided test drives & demos via sales/partners | Enterprise standard for construction estimating with regional material and labor rate databases. |
| **[RSMeans Data Online](https://www.rsmeans.com/)** | **Fortive subsidiary** (Gordian; powers $391B+ estimated project volume) | **$346.80/year** (Core); **$891.65/year** (Complete); **$5,077.05/year** (Complete Plus) | **30-day free trial** (unit costs, assemblies, location adjustments; export downloads restricted) | Industry-standard construction cost database with assemblies, square foot models, and ML-powered predictive costs. |
| **[PlanSwift](https://www.planswift.com/)** | **~$120M–$195M** est. parent revenue (ConstructConnect; acquired for $632M) | **$2,000/year** per seat (Essential; $1,500 for 2+ seats); **$3,000/year** (Core) | **14-day free trial** (full Essential/Core features, no credit card) | Takeoff and estimating in one desktop tool with Auto Takeoff AI for fast first-pass takeoffs. |
| **[STACK](https://stackct.com/)** | **~$30M–$45M** est. ARR ($9.3M venture funding) | **$299/user/month** annual (Premium); **$349/user/month** (Pro) | **Free forever**: 1 active project/month, 300 plan pages, 50 measurements | Cloud-native takeoff and estimating with AI Takeoffs, STACK IQ, BNI cost library, and ERP connectors. |
| **[Contractor Foreman](https://contractorforeman.com/)** | **Private** (thousands of active subscribers) | **$49/month** (Basic, 1 user); **$105/mo** (Standard, 3); **$166/mo** (Plus, 8); **$221/mo** (Pro, 15); **$332/mo** (Unlimited) | **30-day free trial** + 100-day money-back guarantee (full tier access) | All-in-one construction management with built-in estimating, job costing, scheduling, and QuickBooks integration. |
| **[Clear Estimates](https://www.clearestimates.com/)** | **Private** (bootstrapped SMB SaaS) | **$59/month** annual ($79/mo monthly, Standard); **$99/mo** annual ($119/mo monthly, Pro) | **30-day free trial** (full access, no contract) | Remodeling-focused estimating with AI-assisted custom parts and RSMeans-backed regional pricing. |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub stars (descending):

- **[IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell)** [![GitHub stars](https://img.shields.io/github/stars/IfcOpenShell/IfcOpenShell?style=social&color=white)](https://github.com/IfcOpenShell/IfcOpenShell/stargazers)  
  **The foundational open-source IFC toolkit and 5D BIM engine (with Bonsai / BlenderBIM).** **LGPL-3.0**, Python & C++. Enables automated quantity takeoff (QTO), cost scheduling, and 5D BIM workflows directly from open IFC models without proprietary CAD licenses.

- **[OpenConstructionERP](https://github.com/datadrivenconstruction/OpenConstructionERP)** [![GitHub stars](https://img.shields.io/github/stars/datadrivenconstruction/OpenConstructionERP?style=social&color=white)](https://github.com/datadrivenconstruction/OpenConstructionERP/stargazers)  
  **Complete self-hosted open-source construction estimating & BOQ platform.** **AGPL-3.0**, **free forever**. Includes an embedded PostgreSQL database (`pip install openconstructionerp`), hierarchical BOQ editor, CAD/BIM takeoff (RVT, IFC, DWG, DGN), AI estimation, **120,000+ cost items** across 40+ markets, and **30+ regional standards** (DIN 276, NRM, GAEB, MasterFormat, GB/T 50500).

- **[YOLOplan](https://github.com/DynMEP/YOLOplan)** [![GitHub stars](https://img.shields.io/github/stars/DynMEP/YOLOplan?style=social&color=white)](https://github.com/DynMEP/YOLOplan/stargazers)  
  **Open-source symbol detection and counting for MEP drawings.** **Python**, uses **YOLO11** object detection on PDF, images, and CAD files to automate quantity takeoff for electrical, HVAC, and other MEP trades.

- **[debim](https://github.com/PRIDA-TAKON/debim)** [![GitHub stars](https://img.shields.io/github/stars/PRIDA-TAKON/debim?style=social&color=white)](https://github.com/PRIDA-TAKON/debim/stargazers)  
  **Git-native, AI-agent-ready declarative QTO and costing engine.** **Python**, uses YAML manifests (`project.debim`) to compute deterministic quantities (`debim qto`), map unit prices (`debim cost`), and expose `debim_qto` / `debim_cost` via an **MCP server** for AI agents.

### 🧩 Additional Open-Source & CLI Options

- **PDF Takeoff (Browser)** — **Free, open-source PDF takeoff that runs entirely in your browser**: open a plan, set the scale, trace areas with one-click room detection, add waste %, and export quantities locally.
- **OpenConstructionERP Desktop App** — **No Python, pip, or Docker required**: download the desktop app for local BOQ editing and takeoff.
- **DXF Takeoff CLI** — **Free Python CLI and library for quantity takeoff from DXF drawings**: extract lengths by layer, polyline/hatch areas, and block counts to Excel/CSV/JSON without AutoCAD.

## 🤝 How to Contribute

1. Fork the repo.
2. Add or edit entries in `README.md` (follow the existing table/list format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a Pull Request with a short explanation.

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Construction estimating tools handle project costs, supplier pricing, and bid data; always validate calculations against your own cost databases and regional standards before relying on automated or AI-generated estimates for commercial bids.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Construction-Cost-Estimating&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Construction-Cost-Estimating&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Construction Cost Estimating**! If you found this list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with fellow estimators, contractors, and AEC developers
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for contractors, estimators, and developers building construction cost infrastructure.**  
Let's make construction cost estimating more open, accurate, and accessible.
