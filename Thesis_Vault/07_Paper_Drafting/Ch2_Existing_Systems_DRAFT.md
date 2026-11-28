---
type: draft
title: "DRAFT - Chapter 2.3 Existing Systems"
tags: [thesis, chapter-2, draft]
status: draft
last_updated: 2026-11-28
---

# DRAFT: 2.3 Existing Systems

> **DRAFT for team and adviser review. Not final text.** Built from the competitor and vendor notes and the 2026-11-28 source checks. Re-open every link before citing. Back to [[Chapter_Outline]].

## 2.3.1 Scope of the review

The adviser named Snowflake and Databricks as the competitors. Both are general-purpose data platforms. To the best of our search, neither sells a finished anti-fake-booking or food-delivery fraud product, and we found no customer story from either about fake orders or Cash-on-Delivery (COD) fraud. They supply building blocks from which such a system could be assembled.

## 2.3.2 Databricks

Databricks published a real-time credit-card fraud accelerator on 19 May 2026. It scores transactions from weighted signals and routes them to approve, flag or block, with a vendor-reported P99 latency of 215 to 392 ms ([Databricks, 2026](https://databricks.com/blog/how-build-real-time-fraud-detection-using-spark-real-time-mode-and-lakebase), accessed 2026-11-15). For entity resolution, it offers a customer entity resolution accelerator built on Zingg, which is licensed under AGPL v3 ([repository](https://github.com/databricks-industry-solutions/customer-er), accessed 2026-11-15). GraphFrames can group accounts that share identifiers ([documentation](https://docs.databricks.com/aws/integrations/graphframes), search summary only, accessed 2026-11-15).

The accelerator's routing pattern resembles the deflection idea in this study, but it addresses card transactions, not COD orders or duplicate identities.

For students, Databricks Free Edition is free but limited to non-commercial use. It is serverless only, has one 2X-Small SQL warehouse and at most five concurrent job tasks, excludes online tables and clean rooms, carries no service-level agreement, and shuts down compute when the quota is exceeded ([Free Edition limitations](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations), page updated 2026-11-16, accessed 2026-11-28).

## 2.3.3 Snowflake

Snowflake publishes developer guides for real-time fraud detection with XGBoost and for a fraud, waste and abuse platform with Cortex AI ([guide 1](https://www.snowflake.com/en/developers/guides/build-real-time-fraud-detection-model-with-natural-language-in-snowflake-ml/), [guide 2](https://www.snowflake.com/en/developers/guides/build-fwa-detection-platform-cortex-ai/); search summaries only, accessed 2026-11-15). Snowflake ML provides a feature store, model registry and explainability ([documentation](https://docs.snowflake.com/en/developer-guide/snowflake-ml/overview), accessed 2026-11-15). Its anomaly detection function works on time series only ([documentation](https://docs.snowflake.com/en/user-guide/ml-functions/anomaly-detection), accessed 2026-11-15), so it does not directly fit duplicate-account detection. The identity resolution applications we found on its marketplace are mainly oriented to marketing identity (search summaries only, accessed 2026-11-15; for example [LiveRamp](https://snowflake.com/blog/liveramp-identity-foundation-with-snowflake-native-apps) and [Redpoint](https://www.redpointglobal.com/press-releases/redpoint-launches-identity-studio-on-snowflake-marketplace/)); their coverage of Philippine data is unverified.

## 2.3.4 Cost and access

Both platforms bill by usage.

| Item | Published figure | Source (accessed 2026-11-28) |
|---|---|---|
| Snowflake on-demand credit, AWS Singapore: Standard / Enterprise / Business Critical | US$2.50 / 3.70 / 5.00 | [Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf), effective 2026-11-20 |
| Snowflake on-demand storage, AWS Singapore | US$25 per TB per month | same |
| Azure Databricks Premium, per DBU, Southeast Asia: Jobs / All-purpose / Serverless SQL | US$0.30 / 0.55 / 0.88 | [Azure Retail Prices API](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Azure%20Databricks%27%20and%20armRegionName%20eq%20%27southeastasia%27) |

A Snowflake credit and a Databricks Unit (DBU) are different units, so these rates cannot be compared without running the same workload on both. The Databricks rows are Microsoft's prices for Azure Databricks; AWS and Google Cloud list prices were not retrieved.

## 2.3.5 Use in food delivery

Deliveroo ([Snowflake blog](https://www.snowflake.com/en/blog/deliveroo-supports-rapid-growth-seamless-scalability/)) and DoorDash ([partner story](https://www.sigmacomputing.com/customer-stories/doordash-logs-a-30-increase-in-queries-while-keeping-the-snowflake-cost-constant-with-sigma)) are reported Snowflake users, and Grab is a Databricks user ([customer story](https://www.databricks.com/customers/grab), accessed 2026-11-15). The Deliveroo and DoorDash links were accessed 2026-11-15; treat both as search-level checks until re-opened. In a 2023 announcement, Snowflake also named Rappi as a customer (reprinted by [Estamos en Línea, 2023-12-06](https://www.estamosenlinea.co/2023/12/06/snowflake-entra-oficialmente-al-mercado-colombiano/), accessed 2026-11-28). None of these sources concerns fake bookings.

## 2.3.6 Commercial fraud vendors

According to their own marketing (not independently tested; retrieved 2026-11-15):

- Device intelligence: [Fingerprint](https://fingerprint.com/pricing/), [Incognia](https://www.incognia.com/blog/how-to-detect-multiple-accounts-in-food-delivery-apps) (targets multiple accounts in food delivery) and [Sardine](https://www.sardine.ai/identity-fraud).
- Fraud scoring with email and phone footprint checks: [SEON](https://seon.io/pricing/).
- Regional: [GrabDefence](https://www.grab.com/inside-grab/stories/grabdefence-anti-fraud-technology-for-southeast-asias-digital-age/), from Grab's own fraud technology.
- Chargeback guarantee or card-oriented services such as Forter ([roundup](https://www.chargeback.io/blog/kount-alternatives)), Riskified ([Vertice](https://www.vertice.one/vendors/riskified)) and Signifyd ([Redo comparison](https://redo.com/resources/articles/comparisons/fraud-platform-pricing)); these are third-party pages. Because COD has no card chargeback, we infer that these fit it poorly.

## 2.3.7 Comparison with the proposed study

| Capability | Databricks | Snowflake | Proposed (not yet built) |
|---|---|---|---|
| Entity resolution | Open-source libraries (Zingg, Splink) | Marketplace applications | Filipino-aware matching |
| Fraud reference | Card transactions | Developer guides | COD fake bookings |
| Action on risk | Approve / flag / block in the accelerator | Not verified | Allow / OTP / prepay / review / block |
| Philippine naming rules | None found | None found | Planned |

The proposed column states design intentions, not results. See [[Gap_Analysis_and_Positioning]].
