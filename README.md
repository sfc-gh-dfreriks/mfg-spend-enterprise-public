# Spend Enterprise — public demo

A static, no-login build of the **Spend Enterprise** app (manufacturing use case 15), deployed to GitHub Pages:

**https://sfc-gh-dfreriks.github.io/mfg-spend-enterprise-public/**

Across every entity and ERP, what do we buy and from whom, how much is on contract, where do buyers go off-contract or skip the PO,
where does the same supplier charge entities different prices, do awarded savings reach the PO price, which contracts are about to
expire, and which concentrated suppliers are getting riskier? The live version runs on Snowflake (dbt on Snowflake, dynamic tables, a
semantic view and a Cortex Agent). This site is a read-only snapshot of it. **All data is synthetic.**

## Landscape

Apex Flow Technologies, five company codes, group currency USD. Two SAP instances feed one canonical model; each slot can be switched
between SAP ECC, SAP S/4HANA and SAP Business Data Cloud (BDC data products, optional).

| Slot | In this snapshot | Company codes | Main tables |
|---|---|---|---|
| SAP B | S/4HANA group system | US01 Houston (USD), DE01 Stuttgart (EUR), MX01 Monterrey (MXN) | EKKO/EKPO, EKKN, RBKP/RSEG, ACDOCA, LFA1/LFB1, BUT000, MARA/MAKT, T023/T023T, T001/T024E |
| SAP A | ECC 6.0 of the acquired Fortaleza group | BR01 Campinas (BRL), CA01 Toronto (CAD) | EKKO/EKPO, EKKN, RBKP/RSEG, BKPF/BSEG, LFA1/LFB1, MARA/MAKT, T023/T023T, T001/T024E |

**Augmentation sources** (vendor examples; every feed is synthetic): a procurement suite (SAP Ariba / Coupa style: sourcing events,
awarded savings, category taxonomy), supplier risk (EcoVadis / D&B / Interos style: financial, ESG, cyber, sanctions, diversity) and FX rates.

## Pages

Executive Overview, Spend Cube, Categories, Suppliers, Tail Spend, Contracts & Renewals, Off-Contract Spend, Price Harmonization,
Savings Realization, Sourcing Pipeline, Non-PO Spend, Supplier Risk, ESG & Diversity, plus Data Sources, Field Mapping, SAP Metadata,
Sources & Lineage, Pipeline in 3D and Ask Cortex (pre-generated answers).

## What the data shows (last 12 months to Oct 2026)

- Precision Bearings charges DE01 about 23% above the best price it gives any entity for the same bearings.
- MX01 bypasses available contracts on 42% of its contract-available PO spend.
- BR01 buys from 250 suppliers, more than twice US01's on a third of the spend.
- Allied Castings carries 48% of castings spend while its financial risk rose 33 points in six months.
- 29 of 85 contracts expire in Q1 2027, carrying USD 49M of spend; 23 have no sourcing event.
- The 9% steel awards realised under 30% of the promised savings in PO prices.
- CA01 books two thirds of its indirect spend without a purchase order.
- One supplier carries a sanctions hit; diverse spend is 4% against an 8% target.

In this static build, filters, Apply (dbt rebuild) and free-text Cortex questions are disabled; every page and the suggested questions work.
