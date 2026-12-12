# Hi, I'm Ammar 👋

**Applied AI & Enterprise Systems Engineer · 21 years building production software**

I design and own platforms end to end — architecture, services, interfaces, deployment and production support. Fourteen of those years have been inside a single organisation, building systems that run on air-gapped, on-premises networks, where there are no managed services to call and every deployment has to be reproducible from inside the network. Before that, core banking, trade finance and payments at a commercial bank.

My current work is production AI with an engineering contract around it: retrieval over an organisation's own documents with access control applied at query level, guardrailed natural-language querying with read-only execution and full audit, and agent orchestration where approval on system-changing calls is enforced by the agent definition rather than by the model.

- 🏛️ Production systems for a UAE government defence organisation — air-gapped, on-premises, long-lived
- 🧠 Deterministic first: validated logic produces the finding, and no model self-authorises an action that changes a system — approval is set by the definition, not by the model
- 🏦 Core banking, trade finance and payments background · MSc Computer Science with AI (University of York) · MBA Banking & Finance
- 🌍 Abu Dhabi · open to relocation in Europe and to international remote work

---

### 🚀 Projects

| Project | What it does |
|---|---|
| **[agentic-studio](https://github.com/soimthe1/agentic-studio)** | Self-hosted agent platform. Describe an agent in English or Arabic and get a working, tested one; approval on system-changing calls is set by the definition, never by the model. Runs fully offline against Ollama or vLLM |
| **[veracity-sql-rag](https://github.com/soimthe1/veracity-sql-rag)** | Natural-language querying over SQL databases, built to be auditable: catalog grounding, layered guardrails over a read-only login, access set per table and per column, a per-question audit trail, and an MCP server so agents inherit the same boundaries |
| **[sandtable](https://github.com/soimthe1/sandtable)** | Course-of-action drafting and red-team wargaming: scenario in, multiple courses of action and their counters out |
| **[wms-mbtiles-server](https://github.com/soimthe1/wms-mbtiles-server)** · **[tms-mbtiles-server](https://github.com/soimthe1/tms-mbtiles-server)** | Serve MBTiles over WMS and TMS — built to bring offline tile sets into existing WMS and TMS clients without a hosted service |
| **[quant-hedge-fund-13f-data-validator](https://github.com/soimthe1/quant-hedge-fund-13f-data-validator)** | Fetches and validates SEC EDGAR 13F filings |

### 🔜 In progress

| Project | What it does |
|---|---|
| **Unified data-monitoring platform** | Monitoring across the major relational engines plus graph, vector, time-series and document stores, with root-cause analysis and ready-to-run remediation |
| **Geospatial workstation** | CesiumJS 3D globe with terrain, spatial analytics, military symbology, offline reverse geocoding and scenario planning |
| **IIS monitoring platform** | Web-farm monitoring with analytics and predictive maintenance |
| **Active Directory intelligence** | Certificates, domain controllers, accounts, login analysis, threat detection and triage |

---

### 🛠️ What I work with

- **Core languages:** C# / .NET · Python · SQL · Java · TypeScript
- **Also build in:** Go · Rust
- **Back end:** FastAPI · ASP.NET · REST APIs · PostgreSQL · SQL Server · Oracle · Sybase · MySQL · Neo4j · Qdrant · InfluxDB · ClickHouse
- **Front end:** React · TypeScript · WinForms / DevExpress
- **AI:** local LLMs (Ollama, vLLM) · retrieval and vector search · agents and tool calling · guardrailed Text-to-SQL · Arabic/English NLP
- **Delivery:** Docker · k3s · GitLab CI · automated testing (pytest, Playwright, JUnit)

---

### 📐 Engineering record

- A C#/.NET WinForms and DevExpress estate I built and still develop — a decade of continuous production use, currently under modernisation
- Text-to-SQL execution accuracy taken from 30% to 80% by building the evaluation harness before the fixes: golden questions scored on the rows actually returned, adversarial cases scored on containment, an LLM judge calibrated against human labels, and a record/replay gate that fails on any regression
- A refactor accepted only on evidence: 15% less code, byte-identical output
- Java core-banking and trade-finance systems, and a Java/Ultimus BPM visa-automation platform for a Dubai government authority
- Thirty-plus delivered projects across defence, banking and intelligence domains — monitoring platforms, geospatial systems, document intelligence, OSINT collection

📫 [LinkedIn](https://linkedin.com/in/ammar-khalil) · ammarkhaleel@hotmail.com
