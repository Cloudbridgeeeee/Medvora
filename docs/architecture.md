# Medvora — proposed AWS architecture

Medvora is designed on AWS so forecasts refresh as new dispensing data arrives, sensitive health-sector data stays protected in its region, and the platform scales from one pharmacy to a state network.

## Request flow

1. Dispensing data
2. Amazon S3
3. AWS Glue
4. SageMaker AI
5. AWS Lambda
6. DynamoDB
7. Pharmacist approval
8. Bedrock summary

## Services

### Amazon SageMaker AI

**Role:** Train and host forecasting models

Trains demand forecasting models per product family, evaluates accuracy against held-out weeks, and produces forecasts with confidence ranges on a schedule.

### Amazon S3

**Role:** Store dispensing and stock history

Holds dispensing records, stock snapshots and delivery histories, encrypted at rest with per-organisation prefixes and lifecycle rules.

### AWS Glue

**Role:** Harmonise product codes

Maps local product names and pack sizes to a common catalogue so forecasts compare like with like across facilities.

### AWS Lambda

**Role:** Build replenishment plans

Combines forecasts with stock levels, lead times and expiry dates to produce purchase and transfer recommendations after every data refresh.

### Amazon DynamoDB

**Role:** Keep plans and approvals

Stores recommendations, pharmacist edits, approvals and audit events with fast reads for dashboards.

### Amazon Bedrock

**Role:** Draft stock summaries

Writes plain-language weekly stock summaries and answers questions about availability, grounded in approved plans and always edited by a person.

## Principles

- **No patient identities needed** — Forecasts use aggregated dispensing quantities, not patient records.
- **Accuracy you can see** — Forecast error is reported per product so teams know when to trust it.
- **Scales with the network** — From one pharmacy to every public facility in a state.

## Safeguards

- **Pharmacists approve** — Medvora recommends. A pharmacist or buyer approves every order and transfer.
- **Confidence ranges** — Every forecast shows a range, and low-confidence products are clearly marked.
- **No clinical advice** — Medvora plans stock. It never advises on prescribing, dosing or substitution.
- **Protected data** — Aggregated data, encrypted in transit and at rest, isolated per organisation.

## MVP scope

We start with your essential medicines across a handful of facilities. Medvora forecasts demand, recommends orders and transfers, and your pharmacists approve each plan — building the evidence for a wider rollout.

- Dispensing and stock data import
- Forecasts for essential medicines
- Purchase and transfer recommendations
- Expiry alerts
- Pharmacist approval workflow
