# SCM Assistant Bot
A Retrieval-Augmented Generation (RAG) chatbot built with Flowise that answers questions about a supplier network using supplier performance data and supply chain governance policy.

---

## Public Chatbot URL
🔗 **https://cloud.flowiseai.com/chatbot/cb7f19e5-5fe7-4373-8475-c6e02fd5edd0**

---

## Tech Stack

| Component | Choice |
|---|---|
| Platform | Flowise Cloud (flowiseai.com) |
| LLM | OpenRouter — meta-llama/llama-3.3-70b-instruct:free |
| Embeddings | HuggingFace Inference — sentence-transformers/all-MiniLM-L6-v2 |
| Vector Store | Qdrant Cloud |
| Agent | Tool Agent (Flowise) |
| Memory | Buffer Memory |

---

## Data Sources

| File | Description |
|---|---|
| supplier_performance_data.csv | 2,000 purchase orders, 116 suppliers, 27 columns |
| SupplyChain_Governance_Policy_v3.2.pdf | 10-section supplier governance policy |
| SCM_Complete_Facts.txt | Precomputed summary facts for reliable retrieval |

---

## Document Store & Chunk Configuration

### Two Chunk Configurations Tested

**Configuration 1 — Policy PDF (SCM_HuggingFace_V2 collection)**
| Setting | Value |
|---|---|
| Loader | PDF File |
| Text Splitter | Recursive Character Text Splitter |
| Chunk Size | 1000 |
| Chunk Overlap | 200 |
| Chunks Generated | 19 |
| Characters | 15,018 |
| Result | Accurate policy section retrieval |

**Configuration 2 — Supplier CSV (SCM_CSV_COLLECTION collection)**
| Setting | Value |
|---|---|
| Loader | CSV File |
| Text Splitter | Recursive Character Text Splitter |
| Chunk Size | 1500 |
| Chunk Overlap | 300 |
| Chunks Generated | 2,000 |
| Characters | 1,256,961 |
| Result | Row-level supplier data retrieval |

---

## Chatflow Architecture

```
HuggingFace Embeddings ──→ Qdrant (SCM_HuggingFace_V2) ──→ Retriever Tool (policy_retriever)
                                                                        ↓
HuggingFace Embeddings ──→ Qdrant (SCM_CSV_COLLECTION)  ──→ Retriever Tool (supplier_data_retriever)
                                                                        ↓
                                                              Tool Agent (LLM: OpenRouter llama-3.3-70b)
                                                                        ↑
                                                              Buffer Memory
```

---

## Sample Questions & Answers

### Q1: Which Tier-3 suppliers have an active disruption flag, and what response level applies per policy?

There are 11 Tier-3 High Risk suppliers with active disruption flags. All trigger a Level 3 Activate response per Policy Section 9.

| # | Supplier Name | Supplier ID | Region |
|---|---|---|---|
| 1 | Bohai Electronics | SUP-010 | APAC (China) |
| 2 | Dravex Components India | SUP-011 | APAC (India) |
| 3 | Sahyadri Alloy Tech | SUP-017 | APAC (India) |
| 4 | DaNang Metal Works | SUP-022 | APAC (Vietnam) |
| 5 | Archipelago PCB Corp | SUP-041 | APAC (Philippines) |
| 6 | Vistula Pack Sp | SUP-075 | EMEA (Poland) |
| 7 | Helios Pack Greece | SUP-079 | EMEA (Greece) |
| 8 | Yucatan Polymer Mfg | SUP-089 | LATAM (Mexico) |
| 9 | Bogota Pack Ltda | SUP-094 | LATAM (Colombia) |
| 10 | Cerromax Mineria | SUP-095 | LATAM (Peru) |
| 11 | Lima Polymer SA | SUP-096 | LATAM (Peru) |

**Level 3 Activate Response Actions (Policy Section 9):**
- Immediate escalation to Chief Procurement Officer (CPO)
- Alternate supplier activated for minimum 40% of volume within 10 business days
- Safety stock adjusted by +50%
- Full Root Cause Analysis (RCA) required within 15 business days

---

### Q2: Which suppliers qualify for the annual Volume Rebate Program and how many are there?

Exactly **5 suppliers** qualify for the annual Volume Rebate Program per Policy Section 4.2.

**Criteria:** Tier-1 + OTD ≥ 93.0% + Defect Rate < 0.5% + Sustainability Score ≥ 85

| # | Supplier Name | OTD Rate | Defect Rate | Sustainability Score |
|---|---|---|---|---|
| 1 | Hokkaido Alloy Tech | 97.1% | 0.28% | 97 |
| 2 | Broken Hill Alloys | 94.5% | 0.47% | 94 |
| 3 | Munich Alloy Technik | 93.9% | 0.42% | 93 |
| 4 | Nordloom Finland Oy | 96.8% | 0.40% | 90 |
| 5 | Crestline Chemical Supply | 93.8% | 0.39% | 92 |

Rebate: 2.5% of total annual invoice value, assessed every January.

---

### Q3: Which region has the highest total PO value, and does it breach the concentration limit?

**APAC** has the highest total PO value at **$131,620,356.14** — 37.0% of total spend ($356,045,248.18). This does NOT breach the 45% regional concentration cap per Policy Section 5.3. No Diversification Plan required.

| Region | Total PO Value | % of Spend | Breach? |
|---|---|---|---|
| APAC | $131,620,356.14 | 37.0% | No |
| EMEA | $94,122,434.32 | 26.4% | No |
| LATAM | $83,971,664.94 | 23.6% | No |
| NA | $46,330,792.78 | 13.0% | No |

---

### Q4: Which suppliers are on Supplier Watch List (SWL) status and what does it restrict?

**11 suppliers** are on SWL status (Compliance Score ≤ 60). Per Policy Section 3.4, SWL restricts new PO issuance to 20% of prior quarter volume. SWL suppliers cannot be activated as alternate suppliers.

| # | Supplier Name | Supplier ID | Compliance Score |
|---|---|---|---|
| 1 | Deccan Polymer Mfg | SUP-014 | 57 |
| 2 | Sahyadri Alloy Tech | SUP-017 | 52 |
| 3 | MeKong Pack Co | SUP-020 | 52 |
| 4 | DaNang Metal Works | SUP-022 | 54 |
| 5 | Visayas Textile Co | SUP-042 | 60 |
| 6 | Varna Electronics EAD | SUP-078 | 58 |
| 7 | Helios Pack Greece | SUP-079 | 60 |
| 8 | Yucatan Polymer Mfg | SUP-089 | 53 |
| 9 | Buenos Aires Pack | SUP-092 | 54 |
| 10 | Cerromax Mineria | SUP-095 | 53 |
| 11 | Lima Polymer SA | SUP-096 | 52 |

---

### Q5: Which product category has the highest average defect rate and does it exceed the Tier-2 limit?

**Packaging Materials** has the highest average defect rate at **1.91%** across 429 POs. This does NOT exceed the Tier-2 limit of 2.50% per Policy Section 3.2. No breach, no penalty applies.

| Rank | Product Category | Avg Defect Rate | PO Count |
|---|---|---|---|
| 1 | Packaging Materials | 1.91% | 429 |
| 2 | Mechanical Components | 1.89% | 329 |
| 3 | Raw Materials | 1.71% | 360 |
| 4 | Industrial Textiles | 1.71% | 275 |
| 5 | Specialty Alloys | 1.61% | 327 |
| 6 | Electronic Components | 1.59% | 280 |

---

## What I'd Improve

1. **Replace CSV RAG with a SQL/Pandas tool** — RAG on tabular data is fundamentally limited for aggregation and filtering queries. A Code Execution tool that runs pandas queries directly on the CSV would give 100% accurate answers for all numerical questions.

2. **Use a larger embedding model** — all-MiniLM-L6-v2 (384 dimensions) is fast but loses semantic nuance. Upgrading to `BAAI/bge-large-en-v1.5` (1024 dimensions) would improve retrieval accuracy especially for supplier name matching.

3. **Add metadata filtering to Qdrant** — filter chunks by Supplier_ID, Tier, Region at query time instead of relying purely on semantic similarity. This would ensure Tier-3 queries only retrieve Tier-3 rows.

4. **Increase LLM model size** — smaller models (Mistral 7B) hallucinate when retrieved context conflicts with training data. Using GPT-4o or Claude Sonnet would eliminate hallucination issues entirely.

5. **Add a reranker** — adding a cross-encoder reranker between retrieval and generation would improve chunk selection quality, especially for multi-supplier questions requiring exhaustive scanning.

6. **Pre-aggregate CSV data** — precompute supplier-level summaries (one row per supplier instead of one row per PO) before embedding. This reduces chunk count from 2000 to 116 and dramatically improves retrieval completeness.

---

## Repository Structure

```
scm-assistant-bot/
├── scm_assistant.json        # Exported Flowise chatflow
├── README.md                 # This file
├── .gitignore                # Excludes .env and API keys
└── screenshots/
    ├── 01_document_store.png
    ├── 02_csv_upsert.png
    ├── 03_pdf_upsert.png
    ├── 04_chatflow.png
    ├── 05_share_chatbot.png
    └── 06_sample_answers.png
```

---

## .gitignore
```
.env
*.env
api_keys.txt
secrets.json
node_modules/
.DS_Store
```

---

*Submitted for Trinamix INC — Junior AI Engineer Hiring Task (Ref: TX-JrAI-003)*
