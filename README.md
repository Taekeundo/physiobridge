# PhysioBridge
*Open Coordination Layer for Decentralized Physiotherapy Access*

![PhysioBridge Concept Overview](docs/physiobridge-concept-overview.png)

---

## What is this project

PhysioBridge is an open-source, non-invasive coordination layer for improving access to physiotherapy appointments in fragmented healthcare environments.

Instead of replacing existing Praxis software or forcing providers into a new booking platform, PhysioBridge works alongside current systems. It aggregates minimal appointment availability from multiple physiotherapy practices using lightweight formats such as CSV export, iCal/ICS feeds, or external calendar synchronization.

The goal is to help patients discover available physiotherapy appointment opportunities more easily, while allowing each Praxis to keep full control over final appointment confirmation.

---

## Why this project

In Germany, physiotherapy access often involves waiting times of several weeks, fragmented provider environments, and heterogeneous scheduling workflows. Patients frequently contact multiple Praxis manually by phone or email to identify available appointments, creating administrative burden for providers and access barriers for patients.

This problem is not only caused by limited treatment capacity. It is also shaped by:

### 1. Fragmented scheduling
Each Praxis manages appointments independently, often using different tools and workflows.

### 2. Lack of interoperability
Availability information is rarely shared across providers in a lightweight, open, and reusable way.

### 3. Access barriers
Elderly citizens, publicly insured patients, and digitally underserved groups may struggle with app-centric or proprietary booking systems.

As a result, locally available treatment capacity can remain difficult to discover. This challenge remains difficult for purely commercial platforms to solve because of fragmented workflows, low integration incentives, and strong privacy and accessibility requirements.

---

## What this project proposes

PhysioBridge introduces a **non-invasive coordination layer** that:

- collects minimal appointment availability from participating Praxis
- supports CSV, iCal/ICS, and calendar synchronization
- aggregates distributed availability into regional appointment opportunities
- provides accessible web/SMS-based appointment discovery
- routes appointment requests to Praxis without directly controlling bookings

PhysioBridge does **not** replace existing scheduling systems.

It connects:

→ existing Praxis systems  
→ minimal availability data  
→ slot orchestration  
→ accessible discovery  
→ Praxis-controlled confirmation

Citizens can discover available physiotherapy appointment opportunities across participating local Praxis without contacting each provider individually, while final appointment confirmation always remains with the Praxis.

---

## Positioning

PhysioBridge is not intended to be a commercial booking platform or a replacement for Praxis management software.

Instead, it acts as a **vendor-neutral public coordination layer** on top of existing infrastructures.

The project focuses on:

- interoperability
- accessibility
- data minimization
- low adoption barriers
- Praxis autonomy
- open-source reuse

PhysioBridge is designed as a **public-interest coordination layer rather than a marketplace platform**. The project aims to improve discoverability of decentralized care capacity while remaining compatible with existing healthcare realities. In decentralized healthcare environments, a single centralized platform is difficult to impose across independent providers with different workflows, tools, and incentives. PhysioBridge therefore focuses on interoperability and low-barrier coordination rather than institutional replacement.

---

## How it works

```text
[ Praxis A ] CSV export
[ Praxis B ] iCal / ICS feed
[ Praxis C ] calendar synchronization
        ↓
[ Ingestion Layer ]
        ↓
[ Slot Orchestration Engine ]
        ↓
[ REST API Layer ]
        ↓
[ Web / SMS Interface ]
        ↓
[ Appointment Request ]
        ↓
[ Praxis Final Confirmation ]
```

The system processes availability data, normalizes heterogeneous inputs, and calculates valid appointment opportunities while keeping providers in control of scheduling decisions.

---

## Target users

PhysioBridge focuses on improving access for:

- patients searching for physiotherapy appointments
- elderly citizens
- publicly insured patients
- digitally underserved groups
- people who cannot easily use app-based platforms

For Praxis, PhysioBridge aims to reduce repetitive appointment inquiries while preserving existing scheduling workflows and final decision-making authority.

---

## Key principles

- **Non-invasive integration**  
  Existing Praxis software and workflows remain unchanged.

- **Interoperability-first**  
  Availability can be shared through CSV, iCal/ICS, or calendar synchronization.

- **Accessibility-first**  
  Patients can use lightweight web/SMS interfaces without app installation.

- **Privacy-preserving by design**  
  PhysioBridge avoids storing medical histories or treatment-related information. Authentication is planned through lightweight one-time SMS verification and minimal data retention principles.

- **Data minimization**  
  Only minimal appointment availability information is processed.

- **Praxis autonomy**  
  Final appointment confirmation always remains with the provider.

- **Open source**  
  The prototype is planned under AGPLv3.

---

## Technical direction

Planned stack:

- TypeScript
- Node.js
- Fastify
- Redis
- REST API
- SMS OTP authentication

Planned core components:

- schedule ingestion layer
- CSV/ICS parsers
- slot orchestration engine
- request-routing module
- accessible web/SMS interface
- public API documentation

Future exploration may include compatibility with healthcare scheduling standards such as **FHIR Scheduling**, where appropriate.

---

## Project scope

The initial prototype aims to deliver:

- CSV/iCal(ICS)-based schedule ingestion
- slot orchestration and availability calculation
- request-based appointment routing
- lightweight web/SMS user interface
- public technical documentation
- reusable deployment structure

The goal is to demonstrate a reusable and low-barrier coordination model for decentralized physiotherapy access rather than launch a commercial healthcare platform.

---

## Status

This project is currently in an **early concept / pre-prototype phase**.

Completed:

- problem analysis
- field-oriented workflow research
- initial system concept
- integration approach
- proposal-stage architecture planning

Early understanding has been informed by field-oriented observations of physiotherapy workflows and exploratory conversations regarding scheduling practices, interoperability constraints, and digital maturity across Praxis environments.

Next steps:

- implement schedule ingestion
- build the slot orchestration engine
- prototype request routing
- develop accessible web/SMS interfaces
- validate assumptions with local physiotherapy Praxis
- publish technical documentation

---

## Documentation

Planned documentation structure:

```text
docs/
  01-problem-and-context.md
  02-system-concept.md
  03-architecture.md
  04-slot-orchestration.md
  05-data-minimization.md
  06-accessibility.md
  07-pilot-validation.md
  08-roadmap.md
```

---

## Open Source Approach

PhysioBridge aims to be developed as open-source software.

Planned licensing:

- Backend: **AGPLv3**
- Public API specifications and documentation: permissive license

The goal is to make the coordination model transparent, reusable, and adaptable by local actors, open-source contributors, and future public-interest deployments.

---

## Project goal

To demonstrate a reusable, non-invasive coordination model for decentralized physiotherapy access.

PhysioBridge aims to help fragmented local care systems become:

- more interoperable
- easier to access
- less dependent on proprietary platforms
- more inclusive for underserved users
- compatible with existing healthcare realities

---

## Repository status

This repository currently documents the public technical direction of PhysioBridge during funding preparation and prototype planning.

Contributions, feedback, and interoperability-related discussions are welcome.

---

## Contact

Project inquiries: <br>
**pleasepose@gmail.com**