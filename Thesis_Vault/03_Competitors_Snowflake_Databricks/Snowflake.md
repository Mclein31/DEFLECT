---
type: competitor-research
title: Snowflake - offerings relevant to anti-fake-booking thesis
tags: [thesis, competitor, snowflake, entity-resolution, fraud]
last_updated: 2026-11-28
---
# Snowflake (competitor / benchmark)

Legend: [P] fetched primary; [S] search snippet only; [3P] third party. UNVERIFIED = not confirmed.

## 1. Fraud references / quickstarts
- **Build Real-Time Fraud Detection Model with Natural Language in Snowflake ML**: synthetic fraud data via prompts (Cortex Code), XGBoost, live REST endpoint on Snowpark Container Services [S]. https://www.snowflake.com/en/developers/guides/build-real-time-fraud-detection-model-with-natural-language-in-snowflake-ml/ (webinar dated 2026-04-14: https://www.snowflake.com/en/webinars/demo/from-prompt-to-production-build-a-real-time-fraud-detection-model-in-snowflake-2026-04-14/)
- **Build FWA (fraud/waste/abuse) detection platform with Cortex AI**: SQL anomaly detection + classification + SQL graph analysis for fraud rings [S; page returned HTTP 403 on direct fetch]. https://www.snowflake.com/en/developers/guides/build-fwa-detection-platform-cortex-ai/
- **Custom model for anomaly detection quickstart** [S]. https://quickstarts.snowflake.com/guide/building_a_custom_model_for_anomaly_detection/index.html
- Neo4j + Snowflake graph (weakly connected components for account linking) - Medium, [3P]. https://medium.com/snowflake/neo4j-and-snowflake-unlocking-the-power-of-graph-databases-to-transform-data-insights-a-true-d6831912bc8f

## 2. ML capability (current names)
- **Snowflake ML** (successor branding of Snowpark ML): Container Runtime, Feature Store (batch + online), ML Jobs, Experiments, Model Registry (+ serving on Snowpark Container Services), ML Observability, Explainability (Shapley), Lineage; "Snowflake CoCo/Cortex Code" agentic ML [P]. https://docs.snowflake.com/en/developer-guide/snowflake-ml/overview
- **ML Functions (Cortex)**: anomaly detection is **time-series only** (timestamp + target; >=12 rows/series; unsupervised or supervised; single/multi-series) [P]. https://docs.snowflake.com/en/user-guide/ml-functions/anomaly-detection . Implication: poorly matched to per-order/per-account duplicate detection; classification function (non-time-series) was Public Preview Apr 2024, current status UNVERIFIED. https://quickstarts.snowflake.com/guide/getting-started-with-snowflake-cortex-ml-forecasting-and-classification
- Dynamic Tables, Snowpipe Streaming, Snowflake Postgres: not fetched - UNVERIFIED details; cite docs.snowflake.com before use.

## 3. Identity / entity resolution
- Marketplace Native Apps for identity resolution exist, mainly **marketing/ad identity** (LiveRamp, Redpoint Identity Studio, Verato, Verisk, FullContact, Adstra; Experian/TransUnion mentioned by Snowflake author, details thin) [S]. https://snowflake.com/blog/liveramp-identity-foundation-with-snowflake-native-apps ; https://www.redpointglobal.com/press-releases/redpoint-launches-identity-studio-on-snowflake-marketplace/ ; https://medium.com/snowflake/snowflake-one-platform-for-first-party-and-partner-identity-resolution-8ed134b56cc5
- **Senzing**: no Snowflake native app found; Senzing is on AWS Marketplace (2026-01-12) [S]. https://resources.senzing.com/reinvent-amazon-marketplace . Quantexa, Amperity on Snowflake: UNVERIFIED.
- Data Clean Rooms: Samba TV example [S]; no food-delivery use verified.
- These apps target consumer-marketing identity graphs (US-centric data assets); coverage of Philippine consumer data is UNVERIFIED and likely poor.

## 4. Customers
| Company | Verdict | Source |
|---|---|---|
| **Deliveroo** | VERIFIED first-party blog (uses Snowflake since ~2017, scalability) | https://www.snowflake.com/en/blog/deliveroo-supports-rapid-growth-seamless-scalability/ |
| **DoorDash** | VERIFIED via partner (Sigma story: 30% more queries, constant Snowflake cost) and Snowflake webinar (customer 360, marketing analytics) | https://www.sigmacomputing.com/customer-stories/doordash-logs-a-30-increase-in-queries-while-keeping-the-snowflake-cost-constant-with-sigma ; https://www.snowflake.com/webinar/building-a-customer-360-with-doordash/ |
| **Instacart** | Customer relationship reported, secondary read: [The Register, 2023-08-31](https://www.theregister.com/2023/08/31/snowflake_instacart_payments/) (accessed 2026-11-28) quotes the S-1: payments of about US$13M (2020), $28M (2021), $51M (2022) for cloud data warehousing; it also reports Snowflake's reply giving usage of $28M (2021), $28M (2022), $11M (H1 2023). Payments are not usage. The [S-1](https://www.sec.gov/Archives/edgar/data/1579091/000119312523221345/d55348ds1.htm) loaded but the passage was NOT reached, so the primary text is still unread (a direct download from SEC returned HTTP 403) | see cell |
| **Rappi** | Vendor-announced: reprints of Snowflake's Colombia announcement say Rappi uses Snowflake as the single source of truth for marketing and transactional data (accessed 2026-11-28). Snowflake's [original release](https://www.snowflake.com/en/news/press-releases/snowflake-launches-in-colombia/) returned HTTP 403. Cite as a 2023 vendor claim | [Estamos en Línea, 2023-12-06](https://www.estamosenlinea.co/2023/12/06/snowflake-entra-oficialmente-al-mercado-colombiano/) ; [Noticias y Respuestas, 2023-12-04](https://noticiasyrespuestas.com/2023/12/04/snowflake-entra-oficialmente-al-mercado-en-colombia-ya-opera-en-19-paises/) ; [Rakam vendor blog](https://rakam.io/blog/rappi-case-study-real-time-customer-analytics-on-snowflake/) (weak) |
| Grab | No evidence found for Snowflake (Grab verified on Databricks) | - |
| Wolt | geospatial case study (not requested) | https://snowflake.com/en/customers/all-customers/case-study/wolt |
No customer story found on fake-order / COD fraud.

## 5. Pricing and access (checked 2026-11-28)
Official [Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf), effective 2026-11-20, text extracted from the PDF (accessed 2026-11-28). On-demand, per credit, USD:

| Region | Standard | Enterprise | Business Critical |
|---|---|---|---|
| AWS US East (N. Virginia) | 2.00 | 3.00 | 4.00 |
| AWS AP Singapore | 2.50 | 3.70 | 5.00 |
| Azure Southeast Asia (Singapore) | 2.50 | 3.70 | 5.00 |

- Standard storage, on demand: US$25/TB/month in AWS Singapore (same table); US$23 in AWS US East ([pricing guide](https://www.snowflake.com/pricing/pricing-guide/), accessed 2026-11-28).
- Free trial: 30 days / US$400 credits - **search summary only** of Snowflake's [trial page](https://www.snowflake.com/en/snowflake-trial/); verify at sign-up.
- **Student programme: exists.** [Snowflake release, 2025-01-13](https://investors.snowflake.com/news/news-details/2025/Snowflake-Launches-One-Million-Minds--One-Platform-Program-Investing-20-Million-Toward-AI-Upskilling/default.aspx) (accessed 2026-11-28): "providing students with free access to Snowflake software, training materials" and curriculum; ASEAN is among the target markets. The release states no eligibility rules, trial length or credit amount. Current terms are UNVERIFIED (academia pages could not be fetched).
