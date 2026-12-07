# AI-Powered Network Diagnostics & Customer Experience Segmentation

**Cloud Service Customer Behaviour Intelligence and High-Value Customer Targeting**

Python · SQL · Microsoft Fabric · Azure OpenAI · Machine Learning · Power BI

**Status:** Architecture and requirements — in development. Implementation begins January 2027.

## Executive summary
An enterprise Data & AI portfolio solution designed to integrate 300,000 synthetic records from cloud service providers, detect network anomalies, understand customer purchasing behaviour, estimate churn and customer lifetime value (CLV), and prioritize high-value customers for retention and growth.

Inspired by previous professional CRM migration and customer analytics experience. This independent reconstruction does not claim that AI was used in the original engagement.

## Business requirements
- Integrate fragmented CRM, billing, network and support data.
- Identify which customers purchase which cloud services and through which channels.
- Connect network performance and customer experience to revenue exposure.
- Identify high-value customers, churn risks and cross-selling opportunities.
- Deliver evidence-based recommendations to account managers and technical teams.

## Proposed architecture

```mermaid
flowchart TD
 A[CRM / Billing / Network / Support] --> B[Extract and ingest]
 B --> C[Bronze: raw data in OneLake]
 C --> D[Python and SQL transformations]
 D --> E{Data quality gate}
 E -->|Fail| F[Quarantine / log / investigate]
 F --> D
 E -->|Pass| G[Silver: trusted integrated data]
 G --> H[Gold: metrics and ML features]
 H --> I[ML: anomalies / segmentation / churn / CLV]
 I --> J[Persist predictions and apply business rules]
 J --> K[Python API integration]
 K --> L[Azure OpenAI: explanations and recommendations]
 L --> M[Validate and persist outputs]
 M --> N[Power BI and CRM]
 N --> O[High-value customer targeting]
```

Microsoft Fabric orchestrates the proposed workflow. OneLake stores data; notebooks execute Python and SQL. Azure OpenAI receives only relevant authorized findings through an API, not unrestricted database access. Persisted intermediate outputs enable recovery without unnecessary recomputation.

## Dataset design
| Table | Planned records |
|---|---:|
| Customers | 10,000 |
| Cloud services | 50 |
| Subscriptions | 19,950 |
| Transactions | 60,000 |
| Customer interactions | 30,000 |
| Network telemetry | 150,000 |
| Support tickets | 20,000 |
| Sales opportunities | 10,000 |
| **Total** | **300,000** |

All data will be synthetic; no confidential client records will be published. Service categories include managed Wi-Fi, cloud network management, monitoring, remote device management, analytics and diagnostics.

## Data quality and governance
Preserve raw records; filter sensitive information before transfer when required; validate completeness, uniqueness, referential integrity and source-to-target reconciliation. Critical failures block affected downstream stages. Log exceptions, investigate root causes, correct and revalidate. Use secure authentication, access controls, lineage and audit logs.

## Intelligence and business action
| Capability | Business purpose |
|---|---|
| Network anomaly detection | Flag abnormal latency, packet loss and availability |
| Behavioural segmentation | Identify purchasing and usage patterns |
| Churn prediction | Estimate cancellation risk |
| Customer lifetime value | Estimate long-term customer value |
| Generative AI | Explain validated findings and suggest actions |

High-value customers with deteriorating service receive priority review; customers with healthy service and unmet needs may be candidates for cross-selling. Thresholds require stakeholder approval. AI recommendations require validation and do not establish network root cause by themselves.

## Business intelligence
Planned Power BI views: customer segmentation, service revenue, network performance, churn risk, CLV, engagement and conversion funnels, and prioritized actions.

## Verification and success criteria
Reconcile record counts and financial totals; test quality gates and pipeline recovery; evaluate models against held-out data and appropriate baselines; verify generated recommendations against source evidence; assess targeting effectiveness. Actual results will be published after implementation. No performance improvements are claimed for this new solution.

## Roadmap
- [ ] Business requirements and rules
- [ ] Architecture and relational modelling
- [ ] Synthetic dataset generation
- [ ] Fabric ingestion and medallion layers
- [ ] Data validation and orchestration
- [ ] Machine learning and evaluation
- [ ] Azure OpenAI integration
- [ ] Power BI dashboards
- [ ] End-to-end testing and deployment

## Repository structure
See [architecture](architecture/README.md), [business requirements](business_requirements/README.md), [data](data/README.md), [SQL](sql/README.md), [notebooks](notebooks/README.md), [pipelines](pipelines/README.md), [machine learning](machine_learning/README.md), [generative AI](generative_ai/README.md), [Power BI](power_bi/README.md), [tests](tests/README.md) and [documentation](documentation/README.md).

## Author
**Abdulmajeed Abdulraheem** — Data Solutions | Data Engineering | Business Intelligence | Applied AI
