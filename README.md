# eu-azfoundry-scout 🇪🇺🔍

An automated DevOps utility designed to map the shifting compliance footprint of Azure AI Foundry. 

Because Azure's regional model availability and data residency configurations change constantly without real-time upstream visibility, this repository runs a weekly cron workflow against Azure geographies. It dynamically queries, filters, and cross-references active AI models to identify exactly which ones support EU data residency constraints (`DataZoneStandard` SKUs).

### Why this exists
When building enterprise-grade, GDPR-compliant architectures with Bicep, ARM, or Terraform, you cannot afford to guess which model versions are available in European regions. **eu-azfoundry-scout** ensures you always have an up-to-date, verifiable list of deployment targets.

## 📊 Current EU-Compliant Models (Updated Weekly)

<!-- START_TABLE -->

_Last updated: 2026-11-23 15:49:58 UTC._

[Full generated output](docs/eu-compliant-models.md)

| Model | Version | Deprecation Date | Regions |
| --- | --- | --- | --- |
| gpt-4o | 2024-05-13 | 2027-01-14T00:00:00Z | francecentral, germanywestcentral, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-4o | 2024-08-06 | 2027-04-14T00:00:00Z | francecentral, germanywestcentral, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-4o-mini | 2024-07-18 | 2027-04-14T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-4o | 2024-11-20 | 2027-04-14T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-4o-transcribe | 2025-03-20 | 2027-02-26T00:00:00Z | francecentral, swedencentral |
| text-embedding-ada-002 | 2 | 2028-02-09T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| text-embedding-3-small | 1 | 2028-02-09T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| text-embedding-3-large | 1 | 2028-02-09T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| o1 | 2024-12-17 | 2026-11-19T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| o3-mini | 2025-01-31 | 2026-11-19T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| o3 | 2025-04-16 | 2026-11-19T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| model-router | 2025-05-19 | 2027-01-27T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| model-router | 2025-08-07 | 2027-01-27T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| model-router | 2025-11-18 | 2027-05-20T00:00:00Z | francecentral, germanywestcentral, italynorth, northeurope, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| o4-mini | 2025-04-16 | 2026-11-19T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-4.1 | 2025-04-14 | 2027-04-14T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-4.1-mini | 2025-04-14 | 2027-04-14T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-4.1-nano | 2025-04-14 | 2027-04-14T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-5 | 2025-08-07 | 2027-02-09T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-5-nano | 2025-08-07 | 2027-02-09T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-5-mini | 2025-08-07 | 2027-07-13T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-5.1 | 2025-11-13 | 2027-07-13T00:00:00Z | francecentral, swedencentral |
| gpt-realtime-1.5 | 2026-02-23 | 2027-08-24T00:00:00Z | francecentral, swedencentral |
| gpt-5.4 | 2026-03-05 | 2027-09-02T00:00:00Z | francecentral, germanywestcentral, italynorth, northeurope, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-5.4-mini | 2026-03-17 | 2027-09-21T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-5.5 | 2026-04-24 | 2027-10-26T00:00:00Z | francecentral, germanywestcentral, italynorth, northeurope, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-realtime-2.1 | 2026-07-07 | 2027-07-31T00:00:00Z | francecentral, swedencentral |
| gpt-5.6-sol | 2026-07-09 | 2028-01-11T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-5.6-luna | 2026-07-09 | 2028-01-11T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-5.6-terra | 2026-07-09 | 2028-01-11T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-6-astra | 2026-09-03 | 2028-01-11T00:00:00Z | francecentral, germanywestcentral, italynorth, northeurope, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-6-luna | 2026-09-22 | 2028-03-11T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-6-sol | 2026-09-22 | 2028-03-11T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-6.1-sol | 2026-09-29 | 2028-03-11T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-6.1-terra | 2026-10-26 | 2027-10-26T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-6.2-sol | 2026-11-17 | 2027-11-17T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| gpt-6.2-astra | 2026-11-17 | 2027-11-17T00:00:00Z | francecentral, germanywestcentral, italynorth, norwayeast, polandcentral, spaincentral, swedencentral, switzerlandnorth, westeurope |
| Mistral-Large-3 | 1 | 2099-06-03T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| FLUX-1.1-pro | 1 | 2099-06-03T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| FLUX.1-Kontext-pro | 1 | 2099-06-03T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| Cohere-rerank-v4.0-fast | 1 | 2027-09-14T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| Cohere-rerank-v4.0-pro | 1 | 2027-09-14T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| FLUX.2-pro | 1 | 2099-06-03T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| mistral-document-ai-2512 | 1 | 2027-02-15T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| DeepSeek-V4-Flash | 2026-04-23 | 2028-02-20T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| mistral-ocr-4-0 | 1 | 2027-10-01T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| mistral-medium-3-5 | 1 | 2027-10-01T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| Microsoft-Decision-1 | 1 | 2027-02-04T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| Microsoft-Decision-1.1 | 1 | 2099-06-03T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| mistral-large-4-latest | 1 | 2027-10-27T00:00:00Z | francecentral, germanywestcentral, italynorth, polandcentral, spaincentral, swedencentral, westeurope |
| gpt-5.4-nano | 2026-03-17 | 2027-09-21T00:00:00Z | northeurope |
| gpt-image-1.5 | 2025-12-16 | 2027-06-16T00:00:00Z | polandcentral, swedencentral |
<!-- END_TABLE -->
