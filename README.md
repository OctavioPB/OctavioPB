<div align="center">

<img src="assets/opb-linkedin-banner.png" alt="Octavio Pérez Bravo — Data &amp; AI Strategy Architect" width="100%" />

<h1 align="center">Octavio Pérez Bravo</h1>

<p align="center"><strong>Data &amp; AI Strategy Architect</strong> · Senior Data Science Engineer · Tijuana–San Diego · Remote</p>

<p align="center">Data engineering, machine learning, agentic AI and People Analytics: from pipeline to decision.</p>


<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=18&amp;pause=1500&amp;color=C8982A&amp;center=true&amp;vCenter=true&amp;width=640&amp;lines=OPB+%C2%B7+From+Pipeline+to+Decision;Data+products+and+platforms+that+decide" alt="OPB — From Pipeline to Decision" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-operezbravo-003366?style=flat-square&amp;logo=linkedin&amp;logoColor=white)](https://www.linkedin.com/in/operezbravo/)
[![Email](https://img.shields.io/badge/Email-octavio.perezbravo%40gmail.com-003366?style=flat-square&amp;logo=gmail&amp;logoColor=white)](mailto:octavio.perezbravo@gmail.com)
[![HackerRank](https://img.shields.io/badge/HackerRank-octavio__perezbr1-003366?style=flat-square&amp;logo=hackerrank&amp;logoColor=white)](https://www.hackerrank.com/octavio_perezbr1)
[![AI Lounge](https://img.shields.io/badge/AI%20Lounge-%40octaviopb-003366?style=flat-square)](https://ai.lounge.ai/@octaviopb)

</div>

<br/>

## Positioning

I transform complex business challenges into scalable data products and platforms, from pipeline to decision.

My work sits where deep engineering meets business strategy. I cover the full data value chain: data engineering, data science, AI development, and the architecture and strategy that connect them to an executive decision.

Senior Data Science Engineer at **Teradata**. Based in the Tijuana–San Diego corridor, working remotely on the Pacific time zone.

<br/>

## From Pipeline to Decision

```text
 PIPELINE           MODEL             SEMANTIC LAYER       DECISION
 ─────────────      ─────────────     ────────────────     ─────────────────
 Kafka · ETL        MLOps · ML        Data marts           Executive dashboards
 Airflow · JAMS     Agents · RAG      Governed metrics     Budget and headcount
 Data lake          Evaluation        Power BI · HTML      Operational action
```

Every project in this profile maps to at least one stage of this chain.

<br/>

## Selected results

| Result | Context |
|---|---|
| **~20 %** lower cloud compute spend | Redesign and migration of terabyte-scale ETL, with jobs running every 2 hours, weekly and monthly |
| **~5,000 employees** | Built the Certified Knowledge Base (CKB) views that AI systems, Claude skills and Power BI reports use for governed answers in Human Capital Management, Product Behavior and Customer Success. Data is certified by each area's VP and reconciled daily against the source systems |
| **164 executive users** | People Analytics dashboard used by the Executive Suite, VPs and Managers for headcount, hiring and organizational health |
| **65 % → 94 %** model accuracy | Four iterations of a production model that estimates organizational impact when people leave a team (7 months in production) |
| **57 users, including the CFO and CTO** | Built end to end the report that compares real product consumption against contract commitments for account managers, VPs and executives (Kafka ingestion, CKB views, HTML report with DirectQuery) |
| **1 week → 1 day** | Onboarding time for a 7-person data team, using a Claude skill that reads project wikis, documentation, CKB views and developer notes. It answers about 70 questions per week |
| **7 interns in 2 years** | Teradata–ITESM university relations: interviewed candidates (about 1 in 6 selected) and mentored the interns. All 7 received offers and 4 joined |
| **Days → minutes** | Detection time for silent data errors, using an MCP server and skill for data validation |
| **3 weeks → 2 days** | Time to decide on warm leads, using a K-Means credit-risk score across 200+ commercial solar projects (as developer on the team) |

Results are self-reported. Exact figures covered by NDA are not published here.

## Flagship project: Legal\_AI\_Assistant

A legal research assistant for law firms in Mexico and the United States, built so it cannot assert law it did not retrieve. Every legal claim carries a citation that code checks against the retrieved text. When the sources don't support an answer, the system refuses, and the refusal is written by the system, not by the model. Built with Claude Code as a programming assistant.

* **Corpus:** 207 statutory documents with their legal structure: Mexican federal law across eight branches, 16 Mexican states, 4 municipalities (Monterrey, Mérida, Tijuana, León), US federal law and 7 US states. Case law is not loaded.
* **The contract, enforced by code:** a validator rejects any cited ID the model wasn't shown, quoted statute text must be verbatim, and a threshold refuses before any model call when evidence is weak. A jurisdiction never leaks into another, and one firm never sees another firm's data (PostgreSQL row-level security, tested with two firms holding overlapping content).
* **The product:** three workspaces (answers with follow-ups, structured research files, and sparring against opposing counsel), a brief verifier that checks every citation for existence, vigor and verbatim match, a reform watcher that loads amended laws as new versions, matters as case files, firm documents with OCR, and a verification receipt that also states what code does not verify.
* **Lawyers grade answers inside the product:** three closed questions per answer, so agreement between reviewers can be measured.
* **Stack:** Next.js 16 and TypeScript, FastAPI on Python 3.12, PostgreSQL 16 with pgvector and full-text search in one security perimeter, local models through Ollama (Gemma by default), Claude as an opt-in remote profile. Spanish and English.
* **Engineering record:** 94 architecture decisions with options and measurements, a three-edition academic review (31 pages in the latest), and CI that runs lint, strict types, the full backend suite on a real PostgreSQL, a production build and browser checks (accessibility, keyboard, CSP, both languages), plus a daily check of official sources.
* **Measured on an internal main suite (Gemma, 2026-11-30):** citation precision 54 of 54, jurisdiction leakage 0 of 25, correct refusals 4 of 4, recall 20 of 21, median 31 seconds per answer. Seven suites in total, reported with exact intervals.
* **Status and limits:** a demo-stage project with no user pilot. The evaluation cases were drafted with AI and no lawyer has reviewed them, so intervals are wide and no grade from a lawyer exists yet. Citation precision is 100 % by construction: it proves provenance, not that the cited article governs the case. The remote Claude profile is not measured. Not legal advice.
[Repository](https://github.com/OctavioPB/Legal_AI_Assistant)

## Focus areas

**Data and AI Architecture.** Semantic layers, data marts, governed metrics, certified data for AI consumers, and platform selection.

**Agentic AI and GenAI.** Claude skills, MCP servers, RAG, and local models with evaluation and guardrails.

**People Analytics.** Workforce decision support, organizational networks, and retention modeling.

**Regulatory and Compliance AI.** Cross-border (MX–US) legal and regulatory analysis with traceable citations.

**AI in Marketing.** Campaign simulation, competitive intelligence, and account-level signals.

<br/>

## Projects

Portfolio projects and prototypes, grouped by focus area. Each links to its repository.

**People Analytics**

| Project | Purpose | Stack |
|---|---|---|
| [Employee_Impact_Budget_Optimizer](https://github.com/OctavioPB/Employee_Impact_Budget_Optimizer) | Headcount budget decisions: network analysis, retention simulation, SHAP-calibrated turnover risk | Python, ILP, SHAP |
| [HR_Organization_Synapse](https://github.com/OctavioPB/HR_Organization_Synapse) | Graph platform that detects knowledge silos and single points of failure | Airflow, Kafka, Neo4j |
| [Socio_Technical_Alignment_Simulator](https://github.com/OctavioPB/Socio_Technical_Alignment_Simulator) | Predicts how a candidate changes a team's knowledge flow (network analysis and Monte Carlo) | TypeScript |
| [Burnout_and_Cognitive_Load_Guardrail](https://github.com/OctavioPB/Burnout_and_Cognitive_Load_Guardrail) | Real-time monitoring to predict team burnout | Random Forest, ETL |
| [Trust_Signal_AI](https://github.com/OctavioPB/Trust_Signal_AI) | Authenticity assessment of interviews from audio and transcripts (streaming and batch) | NLP |
| [Agentic_Orchestation_Fingerprint](https://github.com/OctavioPB/Agentic_Orchestation_Fingerprint) | Leadership assessment of how a candidate reasons alongside AI | Python |

**AI in Marketing and Sales**

| Project | Purpose | Stack |
|---|---|---|
| [Competitive_Intelligence_Suite](https://github.com/OctavioPB/Competitive_Intelligence_Suite) | Reviews, social and news scraping with an NLP intelligence pipeline | Python, NLP |
| [Synthetic_Persona_Sandbox](https://github.com/OctavioPB/Synthetic_Persona_Sandbox) | Tests campaigns against digital twins of customer segments | Python, LLMs |
| [Hidden_Opportunities_Agent](https://github.com/OctavioPB/Hidden_Opportunities_Agent) | Autonomous upsell and cross-sell agent for a digital marketing agency | Python, agents |
| [B2B_Account_Fatigue](https://github.com/OctavioPB/B2B_Account_Fatigue) | Multi-tenant platform for fatigue, intent and churn signals per B2B account | Python |
| [Trend_Arbitrage_-_Zero-Day_Response](https://github.com/OctavioPB/Trend_Arbitrage_-_Zero-Day_Response) | Detects demand spikes and prepares audiences in response | Airflow, Kafka |
| [Brand_Hallucination-Monitor](https://github.com/OctavioPB/Brand_Hallucination-Monitor) | Monitors how LLMs represent a brand | Python, LLMs |

**Compliance, Legal and Risk**

| Project | Purpose | Stack |
|---|---|---|
| [Legal_AI_Assistant](https://github.com/OctavioPB/Legal_AI_Assistant) | 	Legal research assistant for Mexico and the US: code-checked citations, system-written refusals, multi-firm isolation | RAG, Python, Ollama |
| [Regulatory_Change_Analyzer](https://github.com/OctavioPB/Regulatory_Change_Analyzer) | Tracks CNBV and SEC publications and maps changes to internal processes | Python, LLMs |
| [Ethical_Sales_Oracle](https://github.com/OctavioPB/Ethical_Sales_Oracle) | Real-time compliance checks on financial sales calls | Rules, Claude |
| [Shadow_Data_and_PII_Ghost_Hunter](https://github.com/OctavioPB/Shadow_Data_and_PII_Ghost_Hunter) | Data governance: finds forgotten copies of PII in data lakes (GDPR) | Kafka, Python |
| [Fraud_Immunity_Lab](https://github.com/OctavioPB/Fraud_Immunity_Lab) | Stress-tests fraud detection with synthetic attacks and an "Immunity Score" | Python |

**Data Engineering and Tooling**

| Project | Purpose | Stack |
|---|---|---|
| [pbix2html](https://github.com/OctavioPB/pbix2html) | Converts Power BI reports to HTML without a license | Python |
| [MDLib-RAG](https://github.com/OctavioPB/MDLib-RAG) | Fully local search, tutor and writing assistant over ~2,250 notes | Local LLMs, RAG |
| [Markdown-Conversor](https://github.com/OctavioPB/Markdown-Conversor) | Converts PDF, EPUB and Wikipedia pages to Markdown | Python |
| [CSV_to_Postgres](https://github.com/OctavioPB/CSV_to_Postgres) | CSV-to-Postgres ETL loader with scheduled jobs | Flask, Postgres |
| [Solar-CSI](https://github.com/OctavioPB/Solar-CSI) | Dashboard of ~23,500 installations from the California Solar Initiative | Python, BI |

**Optimization, Applied ML and Research**

| Project | Purpose | Stack |
|---|---|---|
| [Allocation_Model](https://github.com/OctavioPB/Allocation_Model) | Assigns investment projects to investor portfolios | Combinatorial optimization |
| [TableTop_Oracle](https://github.com/OctavioPB/TableTop_Oracle) | Agents that learn board games by reading the rules in natural language | RAG, ChromaDB, RL |
| [Contador_de_celulas_automatico](https://github.com/OctavioPB/Contador_de_celulas_automatico) | Desktop app that counts muscle fibers and measures their orientation in microscopy | Mask R-CNN |
| [Orientador_De_Fibras_RL](https://github.com/OctavioPB/Orientador_De_Fibras_RL) / [_CNN](https://github.com/OctavioPB/Orientador_De_Fibras_CNN) | Fiber orientation estimation using reinforcement learning and a regression CNN | RL, CNN |

## OPB Reference Series

A personal knowledge base of technical reference guides, written in Markdown. It spans ML and AI, mathematics and statistics, data engineering and architecture, framework engineering, system design, and AI engineering with n8n. The goal is conceptual depth that carries over into applied work.

<br/>

## Toolbox

![Python](https://img.shields.io/badge/Python-003366?style=flat-square&amp;logo=python&amp;logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003366?style=flat-square&amp;logo=postgresql&amp;logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-003366?style=flat-square&amp;logo=typescript&amp;logoColor=white)
![Teradata](https://img.shields.io/badge/Teradata-003366?style=flat-square&amp;logo=teradata&amp;logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-003366?style=flat-square&amp;logo=apachekafka&amp;logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-003366?style=flat-square&amp;logo=apacheairflow&amp;logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-003366?style=flat-square&amp;logo=neo4j&amp;logoColor=white)
![AWS](https://img.shields.io/badge/AWS-003366?style=flat-square&amp;logo=amazonwebservices&amp;logoColor=white)
![Azure](https://img.shields.io/badge/Azure-003366?style=flat-square&amp;logo=microsoftazure&amp;logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-003366?style=flat-square&amp;logo=kubernetes&amp;logoColor=white)
![Claude](https://img.shields.io/badge/Claude%20%C2%B7%20MCP-C8982A?style=flat-square&amp;logo=anthropic&amp;logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-C8982A?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-C8982A?style=flat-square&amp;logo=n8n&amp;logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-C8982A?style=flat-square&amp;logo=ollama&amp;logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-003366?style=flat-square&amp;logo=powerbi&amp;logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-003366?style=flat-square&amp;logo=tableau&amp;logoColor=white)
![React](https://img.shields.io/badge/React-003366?style=flat-square&amp;logo=react&amp;logoColor=white)

<br/>

## Education and credentials

- **M.S. in Artificial Intelligence**, UNIR (completed, degree in process)
- **M.S. in Data Analysis and Visualization of Massive Data**, UNIR (with honors)
- **B.S. in Mechatronics Engineering**, Tec de Monterrey
- **ITESM robotics team** (control and computer vision): Robolympics Mx, second place in 2012
- **Microsoft PL-300**, Power BI Data Analyst Associate (active through November 2027)
- **HackerRank**, SQL (Advanced), with gold badges in SQL and Python
- **Teradata**, AgentBuilder, MCP Server, VantageCloud Lake
- **Toastmasters**, Persuasive Influence, Certificate of Proficiency

Languages: Spanish (native), English (fluent), French (intermediate), Japanese (beginner).

<br/>

<div align="center">

**OPB** · *From Pipeline to Decision*

</div>
