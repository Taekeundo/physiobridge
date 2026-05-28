# PhysioBridge System Overview

## Overview

PhysioBridge is designed as a lightweight coordination layer for decentralized physiotherapy access.

The system does not replace existing Praxis scheduling systems. Instead, it interoperates with existing workflows by ingesting appointment availability from lightweight data sources and coordinating appointment opportunities across participating providers.

The architecture is intentionally non-invasive and vendor-neutral.

---

## Data Sources

Participating Praxis may expose appointment availability through:

- CSV exports
- ICS / iCal calendar feeds
- Calendar synchronization
- Lightweight scheduling adapters (future)

---

## Coordination Flow

1. Availability ingestion  
2. Data normalization  
3. Slot orchestration and aggregation  
4. Appointment request routing  
5. Praxis confirmation  
6. Citizen access via Web or SMS

Final appointment confirmation always remains with the Praxis.

---

## Privacy & Security

PhysioBridge follows a minimal-data architecture.

The system does not require medical records or health data exchange.

Only minimal scheduling metadata required for coordination is processed.

Communication is expected to be encrypted (TLS), with lightweight authentication such as SMS OTP.

---

## Open Infrastructure

PhysioBridge is designed as reusable public-interest digital infrastructure.

The orchestration layer is planned to be released under AGPLv3 to support interoperability, transparency, and reuse.