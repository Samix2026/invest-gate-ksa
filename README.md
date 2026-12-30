![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Languages](https://img.shields.io/badge/Languages-Arabic%20%7C%20English-green.svg)
![Health Checks](https://img.shields.io/badge/Health%20Checks-196%2F196-brightgreen.svg)<!--badge:health_checks-->
![Datasets](https://img.shields.io/badge/Datasets-11-blue.svg)<!--badge:datasets-->
![Fees](https://img.shields.io/badge/Fee%20Entries-22-blue.svg)<!--badge:fees-->
![Sources](https://img.shields.io/badge/Sources-17-green.svg)<!--badge:sources_total-->
![MCP Ready](https://img.shields.io/badge/MCP-Ready-8A2BE2.svg)
![AI Ready](https://img.shields.io/badge/AI-Ready-FF6B35.svg)
![Last Updated](https://img.shields.io/badge/Updated-December%202026-orange.svg)

# Invest Gate KSA

## Architecture

> How a question becomes a verified answer

### Interactive System Map

Explore how an investor question moves through the MCP tools, bilingual datasets,
verification layer, and source-linked response.

[![Open Interactive Guide](https://img.shields.io/badge/Open-Interactive_System_Map-37D39A?style=for-the-badge&logo=github)](https://samix2026.github.io/invest-gate-ksa/)

> The interactive guide is deployed through GitHub Pages. You can also
> [view its source](assets/interactive/repo-explainer.html).

The investor asks in Arabic or English → Claude Desktop routes through <!--count:mcp_tools-->10<!--/count--> MCP tools →
the server queries <!--count:datasets-->11<!--/count--> bilingual datasets → every response carries a source to check
and a verification status (✓ verified from an official source / ⚠ draft pending verification).

<p align="center">
  <img src="assets/images/repo-cover.png" alt="Invest Gate KSA: investment rules in Saudi Arabia, with sources and verification status. Independent, unofficial project." width="100%">
</p>

**A bilingual, open-source knowledge infrastructure for understanding investment, company setup, licensing, and business operations in Saudi Arabia.**

---

> **Disclaimer**
> **This is an independent, unofficial project. It does not represent the Ministry of Investment or any government entity.**
>
> This repository contains general educational information only. It is **not legal, financial, regulatory, or tax advice**. Laws, fees, and procedures in Saudi Arabia change — always verify information directly with official government sources and consult qualified practitioners before making any decision.

---

## The Problem

Saudi Arabia has opened significantly to foreign investment. But for an investor arriving from outside the Kingdom, the path is genuinely hard to navigate: information is scattered across a dozen government portals, often in Arabic only, frequently outdated on third-party sites, and rarely organized around the questions investors actually ask.

The result is that many foreign investors rely on expensive consultants for information that should be freely accessible — or worse, proceed on misinformation.

---

## What This Is

Invest Gate KSA is a structured, community-maintained knowledge repository that organizes publicly available information about investing in Saudi Arabia into clear, source-linked, bilingual documentation — and exposes it through a working MCP server for conversational AI querying.

It is not a consultancy. It is not a legal service. It is a **reference framework** — designed to be accurate, traceable, and queryable.

---

## Quick Start

#### Option A — Query the datasets directly (CLI)

```bash
# Clone
git clone https://github.com/Samix2026/invest-gate-ksa.git
cd invest-gate-ksa

# Install
pip3 install -r scripts/requirements.txt

# Query fee schedule
python3 scripts/query-dataset.py --dataset fees --lang en --list

# Query sectors (Arabic)
python3 scripts/query-dataset.py --dataset sectors --lang ar --list

# Query Special Economic Zones
python3 scripts/query-dataset.py --dataset sezs --lang en --list

# Search across all datasets
python3 scripts/query-dataset.py --dataset all --keyword "MISA" --lang en
```

#### Option B — Connect to Claude Desktop (MCP)

```bash
pip3 install -r mcp/requirements.txt
```

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "invest-gate-ksa": {
      "command": "python3",
      "args": ["/absolute/path/to/invest-gate-ksa/mcp/invest_gate_mcp.py"]
    }
  }
}
```

Restart Claude Desktop. Then ask:
- "What are the steps to register a company in Saudi Arabia as a foreign investor?"
- "ما مستندات تسجيل الاستثمار؟"
- "What are the tax obligations for a foreign company in Saudi Arabia?"

#### Option C — Use the data directly in your project

```python
import json

with open('data/fees.en.json') as f:
    fees = json.load(f)

for entry in fees['data']:
    if entry.get('verification_status') == 'verified' and entry.get('amount_sar', 0) != 0:
        print(f"{entry['id']}: SAR {entry['amount_sar']} ({entry.get('frequency', '')})")
```

---

## Example Output

**Fee schedule query** (`--dataset fees --lang en --list`) currently returns:

```
fees  (en)  —  22 entries
11 verified · 11 draft
```

**Sector query, Arabic** (`--dataset sectors --lang ar --list`):

```
sectors  (ar)  —  16 entries
────────────────────────────────────────────────────────────────────────────────
  ID                                NAME                          STATUS
────────────────────────────────────────────────────────────────────────────────
  technology                        التقنية                       draft
  consulting                        الاستشارات والخدمات المهنية   draft
  ecommerce                         التجارة الإلكترونية           draft
  food_and_beverage                 الأغذية والمشروبات            draft
  real_estate                       العقارات                      draft
  education                         التعليم                       draft
  healthcare                        الرعاية الصحية                draft
  fintech                           التقنية المالية (فينتك)       draft
  manufacturing                     التصنيع                       draft
  industrial_services               الخدمات الصناعية              draft
  mining                            التعدين والموارد المعدنية     draft
  tourism_and_hospitality           السياحة والضيافة              draft
  media_and_content                 الإعلام والمحتوى              draft
  hajj_umrah_services               خدمات الحج والعمرة            draft
  entertainment_and_events          الترفيه والفعاليات            draft
  vision2030_macro                  رؤية 2030 — الأهداف الاقتصاد… draft
────────────────────────────────────────────────────────────────────────────────
  16 entry/entries
```

**SEZ query** (`--dataset sezs --lang en --list`):

```
sezs  (en)  —  5 entries
────────────────────────────────────────────────────────────────────────────────
  ID                                NAME                          STATUS
────────────────────────────────────────────────────────────────────────────────
  kaec_sez                          King Abdullah Economic City … draft
  jazan_sez                         Jazan Special Economic Zone   draft
  ras_al_khair_sez                  Ras Al-Khair Special Economi… draft
  cloud_computing_sez               Cloud Computing Special Econ… verified
  silz                              Special Integrated Logistics… draft
────────────────────────────────────────────────────────────────────────────────
  5 entry/entries
```

---

## Who This Is For

| Audience | How they use it |
|---|---|
| Foreign entrepreneurs and investors | Understand the regulatory landscape before engaging advisors |
| Business setup consultants | Reference and share structured process guides |
| Researchers and academics | Source-linked overview of the Saudi investment framework |
| Developers | Knowledge base for building investment-related tools and AI assistants |
| Translators and bilingual professionals | Arabic-English alignment of business and regulatory terminology |

---

## Use Cases

**For developers:**
- Build an investment guidance chatbot for Saudi Arabia
- Power an AI agent with structured regulatory data
- Integrate via MCP with Claude Desktop or any MCP-compatible client

**For founders and investors:**
- Understand the full regulatory path before engaging consultants
- Compare business structures (LLC vs Branch vs RHQ)
- Verify fee estimates against official sources

**For researchers:**
- Structured, bilingual, source-linked regulatory dataset
- Tracks data gaps explicitly — <!--count:source_gaps-->20<!--/count--> source gaps documented
- Versioned via Git with full change history

**For AI/LLM builders:**
- <!--count:datasets-->11<!--/count--> JSON datasets with strict schema (Draft-07)
- Bilingual EN/AR with ID parity enforcement
- MCP server with <!--count:mcp_tools-->10<!--/count--> tools — plug into any MCP-compatible agent
- System prompt included for out-of-the-box AI assistant deployment

---

## What's Inside

| Directory / File | Contents |
|---|---|
| `data/` | <!--count:datasets-->11<!--/count--> structured bilingual JSON datasets (EN + AR) |
| `data/sectors` | <!--count:sectors-->16<!--/count--> investment sectors with Vision 2030 alignment |
| `data/sources` | <!--count:sources_total-->17<!--/count--> source registry entries — <!--count:sources_verified-->4<!--/count--> verified, <!--count:sources_draft-->13<!--/count--> draft |
| `data/source-gaps` | <!--count:source_gaps-->20<!--/count--> tracked data gaps awaiting verification |
| `data/fees` | <!--count:fees-->22<!--/count--> fee entries — <!--count:fees_verified-->11<!--/count--> verified, <!--count:fees_draft-->11<!--/count--> draft |
| `data/timelines` | <!--count:timelines-->12<!--/count--> processing time entries — <!--count:timelines_verified-->4<!--/count--> verified, <!--count:timelines_draft-->8<!--/count--> draft |
| `data/sezs` | <!--count:sezs-->5<!--/count--> Special Economic Zones (KAEC, Jazan, Ras Al-Khair, Cloud, SILZ) |
| `data/economic-activities` | <!--count:economic_activities-->21<!--/count--> economic activities — <!--count:economic_activities_verified-->1<!--/count--> verified, <!--count:economic_activities_draft-->20<!--/count--> draft |
| `data/setup-flows` | <!--count:setup_flows-->4<!--/count--> registration flows by scenario (consulting, e-commerce, manufacturing, fintech) |
| `data/business-structures` | <!--count:business_structures-->4<!--/count--> entity types (LLC, JSC, Branch Office, Representative Office) |
| `data/authority-relationships` | <!--count:authority_relationships-->12<!--/count--> regulatory authority relationship mappings |
| `data/investment-licenses` | <!--count:investment_licenses-->5<!--/count--> registration and licensing concepts in setup sequence |
| `schemas/` | JSON Schema Draft-07 — strict typing, additionalProperties: false |
| `docs/en/` | English guides: registration, tax, SEZs, Vision 2030, structures |
| `docs/ar/` | Arabic mirrors (RTL) — full bilingual parity enforced |
| `mcp/` | FastMCP server — <!--count:mcp_tools-->10<!--/count--> query tools for Claude Desktop integration |
| `.claude/commands/` | <!--count:commands-->6<!--/count--> slash commands for daily repository operations |
| `prompts/` | AI system prompt (bilingual, citation rules, legal disclaimer) |
| `scripts/` | <!--count:health_checks-->196<!--/count-->-check validation suite (JSON, schema, parity, cross-refs) |
| `sources/` | Registry of official sources |
| `templates/` | LLC, branch, MISA document, and source-review checklists |
| `.github/workflows/` | CI/CD — validation on every push and PR |

---

## Core Coverage

- Full regulatory path: MISA → CR → Chamber of Commerce → ZATCA → GOSI → Qiwa → Muqeem
- Registration types: Standard Investment Registration, RHQ, Entrepreneurial
- Tax framework: CIT 20% (foreign), Zakat 2.5% (Saudi/GCC), VAT 15%, WHT 5–20% (the CIT and Zakat entries are still draft)
- Special Economic Zones: KAEC, Jazan, Ras Al-Khair, Cloud Computing, SILZ (terms differ by zone)
- Vision 2030 sector alignment: <!--count:sectors-->16<!--/count--> entries covering sectors and economic targets, with supervising entities (draft, not yet reviewed)
- Fee schedules and processing timelines — each entry marked verified or draft
- 2025 regulatory updates: new CR Law (April 2025), Investment Law (August 2024)

---

## Project Status

| Phase | Progress | Status | Description |
|---|---|---|---|
| Phase 1 — Foundation | ██████████ | Complete | Schemas, CI/CD, <!--count:health_checks-->196<!--/count-->-check validation suite |
| Phase 2 — Knowledge Base | ████████░░ | Active | <!--count:datasets-->11<!--/count--> datasets, bilingual guides, SEZs, V2030 |
| Phase 3 — AI Workflows | ██████████ | Complete | System prompt, <!--count:mcp_tools-->10<!--/count--> MCP tools |
| Phase 4 — MCP Integration | ██████████ | Complete | Claude Desktop ready (stdio) |
| Phase 5 — Product Layer | ██████░░░░ | Active | Interactive system map published on GitHub Pages |

**Repository snapshot (2026-12-30):**
- ✅ Updated to the MISA Investor Guide 13th Edition, 04-2026: registration documents, conditions by activity, post-registration services and processing times
- ✅ Corrected and verified from official texts (December 2026): commercial registration fees, Chamber of Commerce subscription, withholding tax rates, VAT filing deadlines, SILZ tax terms
- ⚠️ Moved to draft: activity entries that relied on the approved and excluded lists in the 12th Edition, because the 13th Edition publishes no such lists; the RHQ and entrepreneurial timelines, because their sources are commercial
- ➖ Out of scope: MISA fee amounts. The guide publishes none, so amounts taken from commercial sources were removed
- ✅ Individual investors: standard registration is for legal entities and Premium Residency holders, per the documents the guide requires
- ⚠️ Back to draft until an official page is recorded: iqama and exit visa charges, Qiwa registration, CIT and Zakat entries, and qualifying activities in the economic zones
- 📋 Next: confirm the excluded activities list and the recruitment conditions with MISA; record official sources for iqama, work permit and expatriate levy costs; review Saudization rates and Vision 2030 figures

See [roadmap.md](roadmap.md) for the full task breakdown.

---

## MCP Server — Claude Desktop Integration

Connect Claude Desktop directly to this knowledge base for conversational querying.

**Install:**
```bash
pip3 install -r mcp/requirements.txt
```

**Configure** (`~/Library/Application Support/Claude/claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "invest-gate-ksa": {
      "command": "python3",
      "args": ["/absolute/path/to/invest-gate-ksa/mcp/invest_gate_mcp.py"]
    }
  }
}
```

**Available tools:**
`query_sectors` · `query_authorities` · `query_setup_flows` · `query_fees` · `query_timelines` · `query_sezs` · `query_activities` · `query_structures` · `get_investor_path` · `search_knowledge_base`

See [mcp/README.md](mcp/README.md) for full setup instructions.

---

## Verification Methodology

Every data entry carries an explicit verification status: **verified** (confirmed from an official .gov.sa source or Official Gazette), **draft** (from credible sources but not officially confirmed), or **placeholder** (gap acknowledged, not yet researched). Unverified entries are never presented as fact — they carry a disclaimer and a `verify_at` link. See [docs/en/source-verification.md](docs/en/source-verification.md) for the full workflow.

---

## Contributing

This project grows through the knowledge of people with direct, documented experience. We welcome contributions from consultants, lawyers, researchers, investors, and developers.

**What we need most:**
- Verified fee amounts from official sources (other than MISA fees, which the guide does not publish)
- Verification of the <!--count:economic_activities_draft-->20<!--/count--> draft economic activity entries
- Additional investor scenarios and checklist coverage
- Corrections to any outdated information

Every piece of content must cite an official source. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Run Health Checks

```bash
python3 scripts/check.py
```

Runs <!--count:health_checks-->196<!--/count--> checks: required files, JSON validity, schema validation, alias integrity, cross-reference integrity, bilingual parity. Exits `0` on full pass.

---

## Browse the Docs

- [English Documentation →](docs/en/README.md)
- [الوثائق العربية →](docs/ar/README.md)
- [Registration Types →](docs/en/registration-types.md)
- [Special Economic Zones →](docs/en/special-economic-zones.md)
- [Vision 2030 Sector Guide →](docs/en/vision2030-sectors.md)
- [Company Setup Overview →](docs/en/company-setup-overview.md)
- [Saudization (Nitaqat) Guide →](docs/en/nitaqat-saudization.md)
- [Corporate Banking Guide →](docs/en/corporate-banking.md)
- [Tax Compliance Guide →](docs/en/tax-compliance.md)
- [Source Verification →](docs/en/source-verification.md)
- [Sources Index →](sources/index.md)

---

## License

[MIT License](LICENSE) — free to use, adapt, and distribute with attribution.

The content (guides, data, templates) is educational, not advisory. See [LICENSE](LICENSE) for the full disclaimer.
