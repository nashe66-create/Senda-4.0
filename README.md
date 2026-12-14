# Senda 4.0

**Institutional payment coordination for cross-border payments.**

Senda is a proposed B2B software layer that helps payment providers coordinate payments to institutions — starting with **UK-to-Zimbabwe private-school fees**.

> **Status: Prototype / proof of concept.** This repository contains a local demonstration. There are no live remittance-provider, bank or school integrations, and Senda is not ready to process real payments.

---

## The idea in one picture

A payment provider already has the payer, handles onboarding and moves the money. Senda is designed to connect that provider to the receiving institution's records, so payments can be identified, matched and followed through.

```mermaid
flowchart LR
    A["Payer<br/>Parent in UK"] -->|"Starts payment"| B["Payment provider<br/>MTO / bank / fintech"]
    B -->|"Requests validation"| C["Senda"]
    C <-->|"School · student<br/>amount due · pay code"| D["Receiving institution<br/>School in Zimbabwe"]
    C -->|"Instructions +<br/>unique reference"| B
    B -->|"Executes transfer<br/>on its own rails"| D
    B -->|"Partner confirmation"| C
    D -.->|"Receipt / allocation<br/>confirmation (intended)"| C
```

**The boundary matters:** the provider executes the payment and handles its payment activity. Senda coordinates the information, references, status and reconciliation around it. Senda is not designed to hold customer funds or replace payment rails.

## The problem

Sending money to an organisation does not automatically mean it can identify and allocate the payment.

For a school-fee payment, the process needs to establish:

- Which school and student the payment is for.
- Which fee or amount due is being settled.
- Which payout destination and reference should be used.
- Whether the provider sent the payment.
- Whether the institution received and allocated it correctly.

Today, parts of this process may rely on references, spreadsheets, manual checks and follow-up. Senda is exploring whether a shared software workflow can make it more structured and traceable.

## How the proposed workflow works

```mermaid
flowchart TD
    A["1 · School is onboarded"] --> B["2 · Student and fee records added"]
    B --> C["3 · Parent starts payment with provider"]
    C --> D["4 · Provider asks Senda to validate"]
    D --> E{"School, student and<br/>amount valid?"}
    E -- No --> F["Return issue for review"]
    E -- Yes --> G["5 · Senda returns payout details<br/>and unique reference"]
    G --> H["6 · Provider collects and sends funds"]
    H --> I["7 · Provider reports transaction"]
    I --> J["8 · Senda matches payment<br/>to the obligation"]
    J --> K["9 · School reviews receipt<br/>and allocation"]
```

A provider's confirmation that it sent a payment is **not independent proof** that the institution's bank account was credited or that the school allocated funds to the correct student. The prototype does not yet establish those independent confirmations.

## Who does what?

| Payment provider | Senda | Receiving institution |
| --- | --- | --- |
| Payer relationship and KYC | Institution and payment-reference data | Beneficiary and fee records |
| Collection and FX | Validation and payment instructions | Verified payout details |
| Executes settlement | Tracking and exception visibility | Receipt and allocation review |

The final regulatory position depends on actual activities, contracts and jurisdictions. This proposed division of responsibilities is not a regulatory determination.

## Product surfaces

```mermaid
flowchart TB
    S["Senda 4.0"]
    S --> C["Connect"]
    S --> B["Biller"]
    S --> P["Pilot"]
    S --> T["Test loop"]
    C --- C1["Partner API<br/>Validation · instructions · references"]
    B --- B1["Institution workspace<br/>Details · beneficiaries · amounts due"]
    P --- P1["Guided demonstration<br/>End-to-end journey"]
    T --- T1["Simulated testing<br/>Happy path · mismatches"]
```

| Surface | Intended user | Purpose |
| --- | --- | --- |
| **Connect** | MTOs, banks and fintechs | API for validation, instructions, references and partner confirmations |
| **Biller** | Schools and other institutions | Manage details, payout destinations, beneficiaries and amounts due |
| **Pilot** | Reviewers and pilot participants | Walk through the proposed payment journey |
| **Test loop** | Product and engineering | Simulate payment journeys and exception scenarios |

These are prototype surfaces, not live partner integrations.

## Initial scope

| | Current focus |
| --- | --- |
| Corridor | UK → Zimbabwe |
| Institution | Private schools |
| Payment purpose | USD-denominated school fees |
| Destinations modelled | School-owned USD bank accounts and school-owned EcoCash destinations |

The prototype models beneficiaries, pay codes and amounts due. It is not intended to replace a school's full accounting or ERP system. Other markets and biller categories are future possibilities, not part of the initial scope.

## What exists — and what does not

| In the local prototype | Not yet implemented |
| --- | --- |
| Institution and payout-destination records | Live provider, bank or school integrations |
| Beneficiaries, pay codes and obligations | Live collection, FX, settlement or payout |
| Connect validation, instruction and confirmation routes | Independent bank-credit verification |
| Unique payment references and retry-key handling | Verified school allocation of funds |
| Biller screens, guided pilot and simulated test loop | Production-grade security and operations |
| PostgreSQL data model with Prisma | Complete evidence storage and exception operations |

**Prototype only. Use synthetic demonstration data.**

A repository audit dated **23 November 2026** identified security, data-integrity and evidence-lifecycle issues that must be resolved before a real-customer or real-money pilot. See [audit documentation](docs/senda-4.0/audits/).

## Technology

`Next.js 15` · `React 19` · `TypeScript` · `PostgreSQL 16` · `Prisma 6` · `Zod 4` · `Docker Compose`

The web application lives in `apps/web`.

## Run locally

**Prerequisites:** Node.js 20+, npm, and Docker Compose (or PostgreSQL 16).

```bash
# From the repository root
docker compose up -d postgres

# Start the web application
cd apps/web
cp .env.example .env
npm install
npx prisma migrate dev
npm run db:seed
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

| Route | Demonstration |
| --- | --- |
| `/` | Home |
| `/pilot` | Guided payment journey |
| `/dogfood` | Simulated happy path and mismatch scenarios |
| `/biller` | Institution payment view |
| `/login` | Demo institution login |

Seed data and demo credentials are for local use only. Do not reuse them in a deployed environment. See the [web-app README](apps/web/README.md) and [Connect sandbox guide](docs/senda-4.0/product/connect-partner-sandbox.md) for API examples and local demo details.

## Repository map

```text
apps/web/                 Next.js application, API routes and Prisma data model
docs/senda-4.0/product/   Product workflows, concepts and partner sandbox guide
docs/senda-4.0/research/  Market, corridor and infrastructure research
docs/senda-4.0/testing/   Test scenarios and validation tools
docs/senda-4.0/audits/    Technical and security audit findings
docs/senda-4.0/context/   Project context and decisions
senda/docs/               Earlier reference notes
```

Start with the [Senda 4.0 documentation index](docs/senda-4.0/README.md).

## What needs to happen next

1. Resolve high-priority security and data-integrity findings.
2. Define credible evidence for provider confirmation, bank credit and institutional allocation as separate events.
3. Validate the workflow with prospective payment providers and schools.
4. Establish the commercial buyer, measurable pain point and willingness to pay.
5. Only then scope a controlled pilot with one provider, one institution and one corridor.

No commercial partnership, live deployment or production transaction volume is claimed.

## Why Senda 4.0?

Senda began as a consumer remittance comparison concept. Senda 4.0 shifts the focus from the individual sender to the workflow between payment providers and receiving institutions.

The question being tested is whether Senda can make purpose-specific institutional payments easier to validate, identify, reconcile and evidence — starting with school fees.

Read the [Senda 4.0 pivot](docs/senda-4.0/pivot.md) for the background and rationale.

---

*This repository describes a product prototype and working project. It is not an offer of payment services and does not represent that Senda is ready to process real funds.*
