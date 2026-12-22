# Universal MCP

[![Universal MCP connector](https://glama.ai/mcp/connectors/app.universalmcp/hub/badges/score.svg)](https://glama.ai/mcp/connectors/app.universalmcp/hub)
[![Official MCP Registry](https://img.shields.io/badge/Official%20MCP%20Registry-app.universalmcp%2Fhub-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers/app.universalmcp%2Fhub/versions/latest)
[![Pricing: Free for everyday apps · 14-day ERP trial](https://img.shields.io/badge/Pricing-Free%20for%20everyday%20apps%20%C2%B7%2014--day%20ERP%20trial-16a34a)](https://universalmcp.app/pricing)
[![npm @universalmcp/mcp](https://img.shields.io/npm/v/@universalmcp/mcp)](https://www.npmjs.com/package/@universalmcp/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/LancasterAgentic/universalmcp/blob/main/LICENSE)

> Universal MCP (by Lancaster Agentic LLC) connects 100,000+ business software tools to ChatGPT, Claude, Gemini, and Copilot so teams can query live records, draft orders and invoices, reconcile accounts, and run cross-app reports with per-user read-only defaults, optional writes, and zero stored business records.
**Connect ChatGPT, Claude, Gemini, Claude Code, Cursor, VS Code, Windsurf, and other AI tools to 95,087 clean, deduped business software tools over stateless remote Streamable HTTP MCP.**

Universal MCP gives your AI assistant live, permission-controlled access to your CRM, accounting, ERP, fundraising, helpdesk, ecommerce, project management, HR, and DevOps software in under 60 seconds, with no local runtime to install and zero stored business records.

- **Website & Live Directory (95,087 Tools):** [https://universalmcp.app](https://universalmcp.app)
- **Flagship Hub Endpoint (Streamable HTTP):** `https://api.universalmcp.app/mcp`
- **Dedicated Per-Software Endpoints:** `https://api.universalmcp.app/mcp/<slug>`
- **Public Directory Search MCP (No Login):** `https://universalmcp.app/mcp/directory`
- **CLI Bridge (`npm`):** `npx @universalmcp/mcp login`
- **Authentication & Security:** OAuth 2.0 / 2.1 Dynamic Discovery (`/.well-known/oauth-protected-resource`) with bring-your-own credentials. Zero business records are stored at rest; API keys and OAuth tokens are envelope-encrypted in our vault with view-only defaults and per-user/per-area permissions.
- **Pricing:** **Free for everyday apps · 14-day free trial on ERPs & enterprise systems** (shared company connections, per-user/per-area permissions; see [Pricing](https://universalmcp.app/pricing) & [Terms of Service](https://universalmcp.app/terms)).
- **Operator:** **[Lancaster Agentic LLC](https://lancasteragentic.com/)** (`Sarasota, FL, USA`; `support@universalmcp.app`)

> **Important Compliance Notice (No HIPAA / No BAA):** Universal MCP is **not** HIPAA-compliant, is **not** PCI-DSS certified for payment cardholder data, and **Lancaster Agentic LLC does not execute Business Associate Agreements (BAAs)** for the free Universal MCP service. Do **not** connect clinical EHRs or transmit Protected Health Information (PHI), patient medical records, payment card numbers, or Social Security numbers through Universal MCP.

---

## Browse All 95,087 Software Tools Across 21 Vertical Repositories (392 Shards)

Every single one of the **95,087** deduped software tools is partitioned cleanly across **21 vertical repositories** in fast-loading `40-80 KB` Markdown shards (zero truncation, 1-hop crawlable via `/blob/main/`), plus the full machine-readable TSV at [`catalog/endpoints.tsv`](https://github.com/LancasterAgentic/universalmcp/blob/main/catalog/endpoints.tsv):

| Vertical Repository | Software Tools | Shards | Featured Software |
|---|---:|---:|---|
| **[Business Operations & Specialized Verticals](https://github.com/LancasterAgentic/business-operations-mcp-servers/blob/main/README.md)** | 19,850 | 77 | Optimizely, Microsoft Excel, Microsoft Dynamics NAV, Microsoft Dynamics SL |
| **[Accounting & ERP](https://github.com/LancasterAgentic/accounting-erp-mcp-servers/blob/main/README.md)** | 19,402 | 77 | SAP Business One, Odoo, Sage 100, Epicor Kinetic |
| **[Manufacturing, Inventory & Automotive](https://github.com/LancasterAgentic/manufacturing-inventory-mcp-servers/blob/main/README.md)** | 7,304 | 31 | Fishbowl Inventory, Sonatype Guide, Flexport, NetApp Intelligent Services |
| **[Marketing & Analytics](https://github.com/LancasterAgentic/marketing-analytics-mcp-servers/blob/main/README.md)** | 6,633 | 28 | Pardot, ICE, CleverTap, Rockerbox |
| **[DevOps & IT Security](https://github.com/LancasterAgentic/devops-security-mcp-servers/blob/main/README.md)** | 6,527 | 27 | Datadog, ServiceNow, AWS, Fastly |
| **[E-Commerce & Retail](https://github.com/LancasterAgentic/ecommerce-mcp-servers/blob/main/README.md)** | 6,521 | 27 | Magento 2.X, TimescaleDB, SanerCVEM, Captana |
| **[Legal & Compliance](https://github.com/LancasterAgentic/legal-compliance-mcp-servers/blob/main/README.md)** | 4,515 | 19 | Abbyy, CCH Axcess Proconnect, Amadeus Cytric, NetDocuments |
| **[CRM & Sales](https://github.com/LancasterAgentic/crm-sales-mcp-servers/blob/main/README.md)** | 4,046 | 16 | HubSpot, Salesforce, Infor CRM, Microsoft Dynamics 365 Sales |
| **[Construction & Real Estate](https://github.com/LancasterAgentic/construction-real-estate-mcp-servers/blob/main/README.md)** | 3,770 | 16 | AccuLynx, Procore, Buildertrend, Sage Construction Management (formerly Corecon) |
| **[HR & Payroll](https://github.com/LancasterAgentic/hr-payroll-mcp-servers/blob/main/README.md)** | 3,207 | 13 | Workday, ADP Workforce Now, Zebra Workcloud Communication, Workforce |
| **[Communications & Productivity](https://github.com/LancasterAgentic/communications-productivity-mcp-servers/blob/main/README.md)** | 2,073 | 9 | Creo+ SaaS Product Enhancing Design Collaboration, Xerox DocuShare, DingTalk, iManage |
| **[AI & Automation](https://github.com/LancasterAgentic/ai-automation-mcp-servers/blob/main/README.md)** | 1,992 | 9 | DigiCert, BlackLine, CB Insights, Exponea |
| **[Education & LMS](https://github.com/LancasterAgentic/education-lms-mcp-servers/blob/main/README.md)** | 1,983 | 9 | Instructure, CivicPlus, GoGuardian, ExLibris |
| **[Hospitality & Events](https://github.com/LancasterAgentic/hospitality-events-mcp-servers/blob/main/README.md)** | 1,702 | 7 | Oracle OPERA Cloud PMS, Amadeus Hospitality, Presto, Deem |
| **[Finance & FinTech](https://github.com/LancasterAgentic/finance-fintech-mcp-servers/blob/main/README.md)** | 1,685 | 8 | MasterCard ABU, Checkout.com, Worldpay For Platforms, Airwallex |
| **[Logistics & Supply Chain](https://github.com/LancasterAgentic/logistics-supply-chain-mcp-servers/blob/main/README.md)** | 1,097 | 5 | Samsara, SOTI ONE Platform (Cloud), Oracle Transportation Management (OTM), Fleetio |
| **[Customer Support & Success](https://github.com/LancasterAgentic/customer-support-mcp-servers/blob/main/README.md)** | 742 | 4 | Talkdesk, TruckIT, Calabrio Workforce Management (WFM), Glia Voice |
| **[Field Service & Trades](https://github.com/LancasterAgentic/field-service-mcp-servers/blob/main/README.md)** | 682 | 3 | ServiceTitan, DispatchTrack, BringOz, TrueContext |
| **[Project Management](https://github.com/LancasterAgentic/project-management-mcp-servers/blob/main/README.md)** | 635 | 3 | ProjectWise, Sytex, Therefore, Veset Nimbus |
| **[Data, Analytics & BI](https://github.com/LancasterAgentic/data-analytics-bi-mcp-servers/blob/main/README.md)** | 379 | 2 | Snowflake, Nasdaq Data Link (Time Series and Table data), Talend, eMoney Advisor |
| **[Nonprofit & Civic](https://github.com/LancasterAgentic/nonprofit-mcp-servers/blob/main/README.md)** | 342 | 2 | Blackbaud Tuition Management, govDelivery, EveryAction, GovSense |

---

## Top 30 Featured Software MCP Endpoints

| Software | Category | Remote MCP Endpoint | Setup Guide |
|---|---|---|---|
| [Datadog](https://universalmcp.app/mcp/datadog) | DevOps & IT/Security | `https://api.universalmcp.app/mcp/datadog` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/datadog) |
| [SAP Business One](https://universalmcp.app/mcp/sap-business-one) | ERP & Accounting | `https://api.universalmcp.app/mcp/sap-business-one` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/sap-business-one) |
| [Snowflake](https://universalmcp.app/mcp/snowflake) | AI, Data & Automation | `https://api.universalmcp.app/mcp/snowflake` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/snowflake) |
| [ServiceNow](https://universalmcp.app/mcp/servicenow) | DevOps & IT/Security | `https://api.universalmcp.app/mcp/servicenow` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/servicenow) |
| [HubSpot](https://universalmcp.app/mcp/hubspot) | CRM & Sales | `https://api.universalmcp.app/mcp/hubspot` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/hubspot) |
| [Odoo](https://universalmcp.app/mcp/odoo) | ERP & Accounting | `https://api.universalmcp.app/mcp/odoo` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/odoo) |
| [Salesforce](https://universalmcp.app/mcp/salesforce) | CRM & Sales | `https://api.universalmcp.app/mcp/salesforce` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/salesforce) |
| [Sage 100](https://universalmcp.app/mcp/sage-100) | ERP & Accounting | `https://api.universalmcp.app/mcp/sage-100` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/sage-100) |
| [AWS](https://universalmcp.app/mcp/aws) | DevOps & IT/Security | `https://api.universalmcp.app/mcp/aws` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/aws) |
| [AccuLynx](https://universalmcp.app/mcp/acculynx) | Construction & Real Estate | `https://api.universalmcp.app/mcp/acculynx` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/acculynx) |
| [DigiCert](https://universalmcp.app/mcp/digicert) | AI, Data & Automation | `https://api.universalmcp.app/mcp/digicert` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/digicert) |
| [Workday](https://universalmcp.app/mcp/workday) | HR & Payroll | `https://api.universalmcp.app/mcp/workday` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/workday) |
| [Epicor Kinetic](https://universalmcp.app/mcp/epicor-kinetic) | ERP & Accounting | `https://api.universalmcp.app/mcp/epicor-kinetic` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/epicor-kinetic) |
| [Procore](https://universalmcp.app/mcp/procore) | Construction & Real Estate | `https://api.universalmcp.app/mcp/procore` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/procore) |
| [Samsara](https://universalmcp.app/mcp/samsara) | Logistics & Fleet | `https://api.universalmcp.app/mcp/samsara` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/samsara) |
| [SAP S/4HANA](https://universalmcp.app/mcp/sap) | ERP & Accounting | `https://api.universalmcp.app/mcp/sap` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/sap) |
| [ADP Workforce Now](https://universalmcp.app/mcp/adp) | HR & Payroll | `https://api.universalmcp.app/mcp/adp` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/adp) |
| [Epicor Prophet 21](https://universalmcp.app/mcp/epicor-prophet-21) | ERP & Accounting | `https://api.universalmcp.app/mcp/epicor-prophet-21` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/epicor-prophet-21) |
| [Sage Intacct](https://universalmcp.app/mcp/sage-intacct) | ERP & Accounting | `https://api.universalmcp.app/mcp/sage-intacct` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/sage-intacct) |
| [ServiceTitan](https://universalmcp.app/mcp/servicetitan) | Field Service & Trades | `https://api.universalmcp.app/mcp/servicetitan` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/servicetitan) |
| [Infor CloudSuite](https://universalmcp.app/mcp/infor-cloudsuite) | ERP & Accounting | `https://api.universalmcp.app/mcp/infor-cloudsuite` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/infor-cloudsuite) |
| [Oracle NetSuite](https://universalmcp.app/mcp/netsuite) | ERP & Accounting | `https://api.universalmcp.app/mcp/netsuite` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/netsuite) |
| [Buildertrend](https://universalmcp.app/mcp/buildertrend) | Construction & Real Estate | `https://api.universalmcp.app/mcp/buildertrend` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/buildertrend) |
| [Acumatica Cloud ERP](https://universalmcp.app/mcp/acumatica) | ERP & Accounting | `https://api.universalmcp.app/mcp/acumatica` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/acumatica) |
| [Fishbowl Inventory](https://universalmcp.app/mcp/fishbowl) | Manufacturing & Supply Chain | `https://api.universalmcp.app/mcp/fishbowl` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/fishbowl) |
| [SYSPRO ERP](https://universalmcp.app/mcp/syspro) | ERP & Accounting | `https://api.universalmcp.app/mcp/syspro` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/syspro) |
| [Pardot](https://universalmcp.app/mcp/pardot) | Marketing & Analytics | `https://api.universalmcp.app/mcp/pardot` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/pardot) |
| [MasterCard ABU](https://universalmcp.app/mcp/mastercard-abu) | Finance, FinTech & Insurance | `https://api.universalmcp.app/mcp/mastercard-abu` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/mastercard-abu) |
| [ICE](https://universalmcp.app/mcp/ice) | Marketing & Analytics | `https://api.universalmcp.app/mcp/ice` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/ice) |
| [Abbyy](https://universalmcp.app/mcp/abbyy) | Legal & Compliance | `https://api.universalmcp.app/mcp/abbyy` | [Connect to ChatGPT & Claude](https://universalmcp.app/mcp/abbyy) |

See [`catalog/README.md`](https://github.com/LancasterAgentic/universalmcp/blob/main/catalog/README.md) for the Top 100 index and [`catalog/endpoints.tsv`](https://github.com/LancasterAgentic/universalmcp/blob/main/catalog/endpoints.tsv) for all **95,087** rows.

## Security, Privacy & Governance

- **Operator / Legal Entity:** Lancaster Agentic LLC (`support@universalmcp.app`)
- **Security Architecture & Controls:** [https://universalmcp.app/security](https://universalmcp.app/security)
- **Data Processing Addendum (DPA):** [https://universalmcp.app/dpa](https://universalmcp.app/dpa)
- **Subprocessors List:** [https://universalmcp.app/subprocessors](https://universalmcp.app/subprocessors)
- **Privacy Policy & Terms:** [Privacy](https://universalmcp.app/privacy) | [Terms](https://universalmcp.app/terms)
- **Stateless Pass-Through:** Per-person, per-area Off / Read-Only / Read & Write permissions, envelope-encrypted OAuth/API credentials, zero stored business records, and zero AI model training.

---

## Open Datasets & Mirrors

- **Hugging Face Dataset:** [huggingface.co/datasets/universalmcp/mcp-servers](https://huggingface.co/datasets/universalmcp/mcp-servers)
- **Kaggle Dataset:** [kaggle.com/datasets/alexmyers123/universal-mcp-100,000+-servers](https://www.kaggle.com/datasets/alexmyers123/universal-mcp-100,000+-servers)
- **AI Crawler Index:** [`llms.txt`](https://github.com/LancasterAgentic/universalmcp/blob/main/llms.txt) | [`llms-full.txt`](https://github.com/LancasterAgentic/universalmcp/blob/main/llms-full.txt)
- **Official MCP Registry:** [app.universalmcp/hub](https://registry.modelcontextprotocol.io/v0.1/servers/app.universalmcp%2Fhub/versions/latest)
