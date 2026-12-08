# Free n8n Templates for B2B Leads, European Public Tenders, Pharma Clinical Trials & Hiring Signals (Zero-Proxy Apify APIs)

[![Apify Studio](https://img.shields.io/badge/Apify%20Studio-Korbenus%20(15%20APIs)-00C853?style=flat-square)](https://apify.com/korbenus)
[![n8n Ready](https://img.shields.io/badge/n8n-100%25%20Native%20Nodes-EA4B71?style=flat-square)](#included-n8n-workflow-templates)
[![Zero Proxies](https://img.shields.io/badge/Infrastructure-Zero%20Proxies%20%C2%B7%20256%20MB-1E88E5?style=flat-square)](#full-15-api-korbenus-catalog)
[![MCP Ready](https://img.shields.io/badge/MCP%20Server-Claude%20%C2%B7%20Cursor%20%C2%B7%20n8n-7C4DFF?style=flat-square)](#use-with-claude--cursor-via-apify-mcp-server)

Production-ready, **100% free n8n workflow templates** for **B2B lead generation**, **Pappers / BODACC / BOAMP API automation**, **EU TED & US Federal Government tenders**, **ClinicalTrials.gov pharma leads**, **SEC Form D & Y Combinator startups**, and **French / European job boards enriched with official INSEE SIRENE data**.

Every workflow uses **100% built-in n8n nodes** (zero community nodes to install), **zero hardcoded secrets**, and connects to lightweight **`256 MB`, zero-proxy [Korbenus Apify Actors](https://apify.com/korbenus)** running on official open APIs and structured public endpoints.

---

## Included n8n Workflow Templates

Import any JSON file directly into **n8n** (`Workflows → Import from File`), add your free Apify API token (`HTTP Header Auth`: `Authorization: Bearer YOUR_APIFY_TOKEN`), connect Google Sheets & Slack, and activate.

| # | Workflow Template (JSON) | Best For / Use Case | Powered By |
| :-: | :--- | :--- | :--- |
| **1** | [`01_funded_us_startups_sec_yc_crm.json`](./workflows/01_funded_us_startups_sec_yc_crm.json) | **Weekly US Funded Startups & Hiring YC Leads → CRM & Slack** | [SEC Form D Funded Startups](https://apify.com/korbenus/us-funded-startups-sec-form-d-scraper) · [Y Combinator Startups & Contacts](https://apify.com/korbenus/yc-startups-leads-contacts-scraper) |
| **2** | [`02_eu_us_public_tenders_govcon_radar.json`](./workflows/02_eu_us_public_tenders_govcon_radar.json) | **Daily EU TED (27 Countries) & US Federal Contracts Radar → CRM & Slack** | [EU TED Public Tenders API v3](https://apify.com/korbenus/eu-ted-public-tenders-scraper) · [US Federal Contracts (USAspending.gov)](https://apify.com/korbenus/us-federal-contracts-usaspending-scraper) |
| **3** | [`03_clinical_trials_pharma_sponsor_leads.json`](./workflows/03_clinical_trials_pharma_sponsor_leads.json) | **Weekly ClinicalTrials.gov Pharma & Biotech Leads (Tier A/B Scoring, Direct Emails)** | [ClinicalTrials.gov Pharma Leads API](https://apify.com/korbenus/clinical-trials-pharma-leads-scraper) |
| **4** | [`04_france_b2b_bodacc_boamp_sirene_crm.json`](./workflows/04_france_b2b_bodacc_boamp_sirene_crm.json) | **Pappers API Alternative: Daily France BODACC Creations/M&A + BOAMP Tenders + INSEE SIRENE** | [Pappers, BODACC & BOAMP Scraper (France B2B)](https://apify.com/korbenus/france-b2b-leads-legal-signals) |
| **5** | [`05_france_hiring_signals_wttj_hellowork_sirene_crm.json`](./workflows/05_france_hiring_signals_wttj_hellowork_sirene_crm.json) | **Daily France Hiring Signals + INSEE SIREN, VAT & Executives (3 Job Boards in Parallel)** | [Welcome to the Jungle](https://apify.com/korbenus/welcome-to-the-jungle-jobs-scraper) · [HelloWork](https://apify.com/korbenus/hellowork-jobs-scraper) · [France Travail](https://apify.com/korbenus/france-travail-jobs-scraper) |
| **6** | [`06_eu_einvoice_facturx_zugferd_ap_automation.json`](./workflows/06_eu_einvoice_facturx_zugferd_ap_automation.json) | **EU E-Invoice Compliance & AP Pipeline (Factur-X / ZUGFeRD / Peppol UBL 2.1, Zero LLM Cost)** | [EuroInvoice API (RapidAPI)](https://rapidapi.com/korbenusfr/api/euroinvoice-api-factur-x-zugferd-ubl1) |
| **7** | [`07_france_real_estate_dvf_dpe_risks_enrichment.json`](./workflows/07_france_real_estate_dvf_dpe_risks_enrichment.json) | **French Real Estate Due Diligence (IGN BAN + Geo-DVF Prices/m² + Géorisques + ADEME DPE)** | [FranceImmo360 API (RapidAPI)](https://rapidapi.com/korbenusfr/api/franceimmo360-api-real-estate-dvf-risks-dpe) |

---

## 3-Minute Setup Guide

1. **Get a free Apify API Token:** Create a free account at [apify.com](https://apify.com/korbenus) ($5/month free credits included) and copy your token from `Settings → Integrations`.
2. **Create 1 n8n Credential (`HTTP Header Auth`):**
   - **Name:** `Authorization`
   - **Value:** `Bearer YOUR_APIFY_API_TOKEN`
3. **Import a JSON file from `./workflows/`** into n8n, select your Google Sheet & Slack channel, customize the parameters in the **Set Filters** node, and run!

> **Pay-Per-Event transparency:** All Korbenus Actors run at `256 MB` with **zero proxy fees** (`$0.90–$4.00 / 1,000 records`, plus optional `$12 / 1,000` contact enrichment billed **only** when a real website/email/LinkedIn is found).

---

## Use with Claude / Cursor via Apify MCP Server

All 15 Korbenus Actors work out-of-the-box as **MCP tools** inside **Claude Desktop**, **Cursor**, **Windsurf**, and **n8n AI Agents** via the official [Apify MCP Server](https://mcp.apify.com):

```json
{
  "mcpServers": {
    "apify-korbenus": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "korbenus/france-b2b-leads-legal-signals,korbenus/eu-ted-public-tenders-scraper,korbenus/us-federal-contracts-usaspending-scraper,korbenus/clinical-trials-pharma-leads-scraper,korbenus/welcome-to-the-jungle-jobs-scraper"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

---

## Full 15-API Korbenus Catalog

Explore the complete catalog on **[apify.com/korbenus](https://apify.com/korbenus)**:

### B2B Registries, Startups & Buying Signals
* **France B2B — Pappers, BODACC & BOAMP Alternative (`INSEE SIRENE`, VAT `FR...`, RGE/Qualiopi, Dirigeants):** [apify.com/korbenus/france-b2b-leads-legal-signals](https://apify.com/korbenus/france-b2b-leads-legal-signals)
* **UK Companies House Scraper (Officers, SIC Codes, Incorporations & Contacts):** [apify.com/korbenus/uk-companies-house-scraper](https://apify.com/korbenus/uk-companies-house-scraper)
* **US Funded Startups — SEC EDGAR Form D VC Filings & Emails:** [apify.com/korbenus/us-funded-startups-sec-form-d-scraper](https://apify.com/korbenus/us-funded-startups-sec-form-d-scraper)
* **Y Combinator Startups & Direct Website Contacts:** [apify.com/korbenus/yc-startups-leads-contacts-scraper](https://apify.com/korbenus/yc-startups-leads-contacts-scraper)

### Government Tenders, Pharma & App Intelligence
* **EU TED Public Tenders Scraper (27 EU Countries — Official API v3):** [apify.com/korbenus/eu-ted-public-tenders-scraper](https://apify.com/korbenus/eu-ted-public-tenders-scraper)
* **US Federal Contracts & Awards — USAspending.gov API v2 (+ Contractor Contacts):** [apify.com/korbenus/us-federal-contracts-usaspending-scraper](https://apify.com/korbenus/us-federal-contracts-usaspending-scraper)
* **ClinicalTrials.gov Pharma & Biotech Leads (Direct Sponsor Emails & Phones):** [apify.com/korbenus/clinical-trials-pharma-leads-scraper](https://apify.com/korbenus/clinical-trials-pharma-leads-scraper)
* **Apple App Store Apps, Top Charts & 1–5★ Reviews API:** [apify.com/korbenus/apple-app-store-apps-reviews-scraper](https://apify.com/korbenus/apple-app-store-apps-reviews-scraper)

### European & Global Job Boards (B2B Hiring Signals)
* **Welcome to the Jungle (WTTJ) Jobs + INSEE SIRENE Enrichment:** [apify.com/korbenus/welcome-to-the-jungle-jobs-scraper](https://apify.com/korbenus/welcome-to-the-jungle-jobs-scraper)
* **HelloWork France Jobs, Salaries + INSEE SIRENE Enrichment:** [apify.com/korbenus/hellowork-jobs-scraper](https://apify.com/korbenus/hellowork-jobs-scraper)
* **France Travail (Pôle Emploi) Jobs + INSEE SIRENE Enrichment:** [apify.com/korbenus/france-travail-jobs-scraper](https://apify.com/korbenus/france-travail-jobs-scraper)
* **StepStone Germany (DE) Jobs & Salaries Scraper:** [apify.com/korbenus/stepstone-germany-jobs-scraper](https://apify.com/korbenus/stepstone-germany-jobs-scraper)
* **Switzerland & Austria Jobs Scraper (Jobs.ch + Karriere.at):** [apify.com/korbenus/switzerland-austria-jobs-scraper](https://apify.com/korbenus/switzerland-austria-jobs-scraper)
* **InfoJobs Spain (ES) Jobs & EUR Salaries Scraper:** [apify.com/korbenus/infojobs-spain-jobs-scraper](https://apify.com/korbenus/infojobs-spain-jobs-scraper)
* **Global Remote Tech Jobs 5-in-1 API (RemoteOK, Remotive, Himalayas, Jobicy, Arbeitnow):** [apify.com/korbenus/global-remote-tech-jobs-api](https://apify.com/korbenus/global-remote-tech-jobs-api)

### RapidAPI Edge APIs (European E-Invoicing & French Real Estate Open Data)
* **EuroInvoice API — Factur-X, ZUGFeRD & Peppol UBL 2.1 (EN 16931 Extract, Validate, Generate PDF/XML & Convert):** [rapidapi.com/korbenusfr/api/euroinvoice-api-factur-x-zugferd-ubl1](https://rapidapi.com/korbenusfr/api/euroinvoice-api-factur-x-zugferd-ubl1)
* **FranceImmo360 API — French Real Estate Open Data (IGN BAN Geocoding, Geo-DVF Prices/m², Géorisques Hazards & ADEME DPE):** [rapidapi.com/korbenusfr/api/franceimmo360-api-real-estate-dvf-risks-dpe](https://rapidapi.com/korbenusfr/api/franceimmo360-api-real-estate-dvf-risks-dpe)

---

## License

MIT License — feel free to import, modify, and use these n8n workflows for internal or client projects.
