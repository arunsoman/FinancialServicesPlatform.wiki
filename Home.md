# MiSME Master Product Blueprint v1.0

This wiki documents the **MiSME Master Product Blueprint v1.0** — the authoritative specification for the MiSME configurable, multi-tenant business and financial services platform. It is the reference model for the **FSP Admin Portal** blueprint, capability, and onboarding architecture.

> **Unified SME Operating System with Embedded Financial Services**
> To provide businesses and individuals with a single digital platform to manage business operations, financial transactions, payments, collections, credit and access to financial services.

MiSME is a configurable, multi-tenant business and financial services platform. Each organisation receives a dedicated workspace configured according to its business nature, operational requirements, and enabled features. The platform integrates with PSPs, EMIs, banks, payment gateways, lending institutions, insurance companies, and other service providers — orchestrating financial services without acting as a lender or underwriter itself.

---

## The Blueprint Model

In this platform, **one blueprint = one persona**. A blueprint is a preconfigured package of capabilities, roles, entities, rules, modules and KPIs assigned to an organisation at onboarding time. See [[Blueprint-Naming|Blueprint = Persona]] for the full terminology and composition chain.

### Customer Categories

- **Category A — Individual / B2C Customers:** Individuals onboarded through the PSP/EMI ecosystem, who use MiSME to access financial services and transact with participating businesses (§11 — a customer-facing persona, not a back-office blueprint).
- **Category B — Business / B2B Customers:** Organisations onboarded through MiSME's central back office. Each organisation is assigned a business persona and receives the relevant features and capabilities.

### The 5 Preconfigured Blueprints (Personas)

| # | Persona | Capabilities |
|---|---------|--------------|
| 1 | Manufacturer | [[Capabilities-Manufacturer|§6 — 82 items]] |
| 2 | Dealer / Distributor / Wholesaler | [[Capabilities-DealerDistributor|§7 — 72 items]] |
| 3 | Truck Sales Agent / Commercial Vehicle Dealer | [[Capabilities-TruckSalesAgent|§8 — 53 items]] |
| 4 | Retail Shop | [[Capabilities-RetailShop|§9 — 48 items]] |
| 5 | Street Vendor / Micro Merchant | [[Capabilities-StreetVendor|§10 — 33 items]] |

> The architecture must support additional business personas without fundamental changes to the platform.

### Blueprint Composition

Every organisation's resolved capability set is composed from three layers:

```
Universal (§3–§5)  ⊕  Blueprint Persona (§6–§10)  ⊕  Country Pack (§18)  →  Resolved Capabilities
```

The universal core (286 line items) is documented in [[Capabilities-Universal]]. The full specification spans **914 line items** across all sections — see [[Item-Counts]] for the complete breakdown.

---

## Reader's Guide

Start with [[Blueprint-Naming|Blueprint = Persona]] for the data model, then browse the capability sections in the sidebar. The platform chapters cover:

- **[[Capabilities-Universal|Universal capabilities]]** — §3 back-office, §4 financial services, §5 business modules
- **[[Capabilities-EmbeddedFinancialServices|Embedded financial services]]** — §13 lending, §14 insurance (orchestration only)
- **[[Security-Compliance|Security & compliance]]** — §17, 23 mandatory controls
- **[[Country-Configuration|Country packs]]** — §18 multi-country configuration
- **[[Technical-Architecture|Technical architecture]]** — §21 services and implementation principles
- **[[Release-Priorities|Release priorities]]** — §22, Releases 1–4
- **[[Persona-Feature-Matrix|Persona × feature matrix]]** — §20, configurable availability

*Source: MiSME Master Product Blueprint v1.0 (PDF), 28 pages, 914 specification line items.*
