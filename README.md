# Senda 4.0

**Senda is a proposed B2B cross-border payment infrastructure platform that helps payment providers facilitate payments to institutions and verify how those payments are identified, received and reconciled.**

The first product use case is **UK-to-Zimbabwe private-school fees**. The broader ambition is to support other institutional payment categories and African markets once the initial use case has been validated.

> **Project status:** Prototype / proof of concept. The repository contains a working local demonstration of the core workflow. It is not a production payment service: there are no live remittance-provider, bank or school integrations, and the security and operational work required for a real-money pilot remains outstanding.

---

## 1. The problem Senda is exploring

Sending money internationally does not always mean that the intended organisation can identify and allocate the payment correctly.

For example, a parent in the UK may send school fees to Zimbabwe. The money may reach the school's bank account, but the school still needs to establish:

- Which school and student the payment is for.
- Which fee or amount due is being settled.
- Whether the amount and currency match the expected obligation.
- Whether the funds reached the school's account.
- Whether the payment was allocated to the correct student account.

These steps can involve payment references, spreadsheets, manual checks and follow-up between the payer, payment provider and receiving institution.

Senda is exploring whether a shared software layer can make this process more structured and traceable.

## 2. What Senda does

Senda is designed to sit between **payment providers** (such as remittance companies, banks or fintechs) and **receiving institutions** (initially schools).

The proposed division of responsibility is:

| Payment provider | Senda | Receiving institution |
| --- | --- | --- |
| Owns the payer relationship | Maintains institution and payment-reference data | Maintains its beneficiaries and amounts due |
| Performs customer onboarding and KYC | Validates the organisation, beneficiary and obligation | Confirms institution and payout-account details |
| Collects funds and handles FX | Issues payment instructions and a unique reference | Reviews incoming payments |
| Executes settlement using its existing payment rails | Tracks partner confirmations and reconciliation exceptions | Confirms receipt and allocation |

**Senda is not designed to hold customer funds, perform FX or replace the payment provider's settlement rails.** The payment provider executes the payment to the institution's verified payout destination. Senda coordinates the information and workflow around that payment.

The actual regulatory position will depend on the final product, contracts, activities and jurisdictions; this design intention is not a regulatory determination.

## 3. Example: paying school fees from the UK to Zimbabwe

1. A school is onboarded and its payout destination is recorded and checked.
2. The school provides its student roster and fee information, creating student pay codes and amounts due.
3. A parent starts a school-fee payment in a participating payment provider's app.
4. The provider asks Senda to validate the school, student, amount due and payment details.
5. Senda returns payment instructions, including a unique payment reference and the relevant payout-destination details.
6. The provider collects the funds and executes the transfer using its own payment rails.
7. The provider sends Senda a transaction confirmation.
8. The payment is matched against the obligation. Any mismatch is flagged for review.
9. The school reviews the payment and confirms receipt and allocation. The system is intended to retain the relevant status and evidence.

An important distinction in the design is that **a provider's confirmation that it has sent a payment is not, by itself, independent proof that the bank has credited the institution or that the institution has allocated the funds to the correct beneficiary**. The prototype does not yet establish those independent confirmations.

## 4. Product surfaces

| Surface | Intended user | Purpose |
| --- | --- | --- |
| **Connect** | Remittance companies, banks and fintech partners | API for validation, payment instructions, references and partner confirmations |
| **Biller** | Schools and other receiving institutions | Manage institution details, payout destinations, beneficiaries, amounts due and payment visibility |
| **Pilot** | Product reviewers and pilot participants | Guided demonstration of the proposed end-to-end workflow |
| **Test loop** | Product and engineering team | Run a simulated payment journey, including mismatch scenarios, without a live payment partner |

The current code includes these demonstration surfaces. They should not be interpreted as evidence of live integrations or production readiness.

## 5. Current scope and design decisions

The initial prototype is deliberately narrow:

- **Initial corridor:** UK to Zimbabwe.
- **Initial institution type:** Private schools.
- **Initial payment purpose:** USD-denominated school fees.
- **Settlement destinations modelled:** School-owned USD bank accounts and school-owned EcoCash destinations.
- **Payment execution:** The participating payment provider settles directly to the institution; Senda does not act as the payer.
- **Institution data:** Senda models beneficiaries, pay codes and amounts due. It is not intended to replace a school's full accounting or ERP system.
- **Other markets and biller categories:** Potential future extensions, not part of the initial live scope.

The product and research documents explain the reasoning behind these decisions and the areas that remain open.

## 6. What is implemented today

The repository contains a local prototype of the core payment workflow:

- Institution and payout-destination records.
- Beneficiary records and pay codes.
- Amount-due / obligation records.
- Connect API routes for validation, payment instruction and partner confirmation.
- Unique payment references and retry-key handling.
- Biller-facing screens for payment visibility and proof handoff.
- A guided pilot walkthrough and simulated test loop.
- A PostgreSQL data model managed with Prisma.
- A set of product, research, testing and audit documents.

### What is not implemented

The current prototype does **not** include:

- A live integration with a remittance provider, bank or payment aggregator.
- Live collection, FX conversion, settlement or payout.
- Independent bank-credit verification.
- A live school's confirmation that funds have been allocated to a student's account.
- Production-grade authentication, authorisation and operational controls.
- Production-grade evidence storage and a complete exception-management operation.
- A completed regulatory, legal or compliance assessment for operating the proposed service.

A repository audit dated **23 November 2026** documented security, data-integrity and evidence-lifecycle issues that must be addressed before any real-money or real-customer pilot. See [the audit documentation](docs/senda-4.0/audits/). The prototype should be used only with synthetic demonstration data.

## 7. Repository structure

The repository is organised into the runnable web application and the supporting product documentation.

```text
Senda-4.0/
├── README.md
├── docker-compose.yml
│
├── apps/
│   └── web/                         # Next.js web application
│       ├── src/
│       │   ├── app/                 # Pages, user interfaces and API routes
│       │   │   ├── api/             # Connect and other API endpoints
│       │   │   ├── biller/          # Institution-facing experience
│       │   │   ├── dogfood/         # Simulated test workflow
│       │   │   ├── login/           # Biller login screen
│       │   │   └── pilot/           # Guided product walkthrough
│       │   └── lib/                 # Application logic and shared services
│       ├── prisma/
│       │   ├── migrations/          # Database migrations
│       │   ├── schema.prisma        # Database schema
│       │   └── seed.ts              # Synthetic demo data
│       ├── proofs/                  # Local proof-storage prototype
│       ├── public/                  # Static assets
│       ├── .env.example             # Local environment-variable template
│       ├── package.json
│       └── README.md                # Web-app setup and API examples
│
├── docs/
│   ├── project-context.md
│   ├── senda-4-work-plan.md
│   └── senda-4.0/
│       ├── README.md                # Documentation index
│       ├── pivot.md                 # Explanation of the Senda 4.0 pivot
│       ├── work-plan.md             # Product and delivery plan
│       ├── context/                 # Project context and decisions
│       ├── product/                 # Product specification and workflows
│       ├── research/                # Market, corridor and infrastructure research
│       ├── testing/                 # Test scenarios, fixtures and validation tools
│       └── audits/                  # Repository and security audit findings
│
└── senda/
    └── docs/                        # Earlier reference notes
```

### Where to start in the documentation

| If you want to understand... | Read |
| --- | --- |
| The overall project and documentation map | [Senda 4.0 documentation index](docs/senda-4.0/README.md) |
| Why the project moved from Senda 3.0 to Senda 4.0 | [Pivot document](docs/senda-4.0/pivot.md) |
| The product, users and end-to-end workflow | [How the system works](docs/senda-4.0/product/how-it-works.md) |
| The meaning of product and API terminology | [Connect concepts](docs/senda-4.0/product/connect-concepts.md) |
| The partner API and sandbox requests | [Connect partner sandbox guide](docs/senda-4.0/product/connect-partner-sandbox.md) |
| How to run the guided demonstration | [Pilot runbook](docs/senda-4.0/product/pilot-runbook.md) |
| Research behind the market and product choices | [Research folder](docs/senda-4.0/research/) |
| Known technical and security issues | [Audit folder](docs/senda-4.0/audits/) |

## 8. Technology stack

The current web prototype uses:

- **Next.js 15** — application framework and App Router.
- **React 19** — user interface.
- **TypeScript** — application language.
- **PostgreSQL 16** — relational database.
- **Prisma 6** — database schema, migrations and client.
- **Zod 4** — request and data validation.
- **Docker Compose** — local PostgreSQL service.

The application is located in `apps/web`. The root `docker-compose.yml` provides the local database service.

## 9. Run the prototype locally

### Prerequisites

- Node.js 20 or later.
- Docker with Docker Compose, or an existing PostgreSQL 16 database.
- npm.

### Start PostgreSQL

From the repository root:

```bash
docker compose up -d postgres
```

### Configure and start the application

```bash
cd apps/web
cp .env.example .env
npm install
npx prisma migrate dev
npm run db:seed
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The seed command creates synthetic demonstration records. The local credentials and sandbox API key are for the prototype only and must not be reused in a deployed or production environment.

### Explore the prototype

| Surface | Local route | What to look at |
| --- | --- | --- |
| Home | `/` | Entry point |
| Pilot | `/pilot` | Guided partner-to-biller payment journey |
| Test loop | `/dogfood` | Simulated happy path and mismatch scenarios |
| Biller | `/biller` | Institution payment view |
| Login | `/login` | Demo institution login |

Demo Biller login: `bursar@heritage-demo.zw` / `pilot`.

For API request examples, sandbox credentials, fixture identifiers and expected responses, use the [web application README](apps/web/README.md) and [Connect sandbox guide](docs/senda-4.0/product/connect-partner-sandbox.md).

## 10. Development status and next steps

The work so far has focused on translating the product concept into a demonstrable workflow. The next stage is not simply to add more features. It is to address the prototype's security and evidence gaps, validate the problem with payment providers and receiving institutions, and establish whether there is a viable commercial use case.

The broad next steps are:

1. Resolve the high-priority security and data-integrity findings in the audit.
2. Define reliable evidence for the separate stages of partner confirmation, bank credit and institutional allocation.
3. Validate the workflow with prospective payment-provider and school partners.
4. Confirm the commercial buyer, measurable pain point and willingness to pay.
5. Only then plan a controlled pilot with one partner, one institution and one corridor.

No commercial partnership, live deployment or production transaction volume is claimed by this repository.

---

## 11. Project background

Senda originally explored a consumer remittance proposition: helping individuals compare and make cross-border transfers. Senda 4.0 represents a change in direction from the individual sender to the infrastructure needed by payment providers and receiving institutions to process purpose-specific payments.

The current focus is therefore not to build another consumer money-transfer app. It is to test whether Senda can provide useful connectivity, payment validation, references, reconciliation and evidence around cross-border institutional payments.

For the history and rationale behind that change, see [the Senda 4.0 pivot document](docs/senda-4.0/pivot.md).

---

**This repository is a product prototype and working project record, not an offer of payment services or a representation that the platform is ready to process real funds.**
