# Blueprint = Persona

In the FSP admin portal, **one blueprint = one persona**. The blueprint library shows exactly **5 preconfigured blueprints** for V1.

## Preconfigured Blueprints

| # | Blueprint (Persona) | Capabilities |
|---|---------------------|--------------|
| 1 | Manufacturer (§6) | [[Capabilities-Manufacturer|82 items]] |
| 2 | Dealer / Distributor / Wholesaler (§7) | [[Capabilities-DealerDistributor|72 items]] |
| 3 | Truck Sales Agent / Commercial Vehicle Dealer (§8) | [[Capabilities-TruckSalesAgent|53 items]] |
| 4 | Retail Shop (§9) | [[Capabilities-RetailShop|48 items]] |
| 5 | Street Vendor / Micro Merchant (§10) | [[Capabilities-StreetVendor|33 items]] |

## Terminology

| Term | Definition |
|------|------------|
| **Blueprint** | A persona — a preconfigured package of capabilities, roles, entities, rules, modules, and KPIs. One blueprint per persona. |
| **Capability** | An activatable feature block inside a blueprint (e.g. "Wallet & Financial Account Management", "Vehicle Financing"). |
| **Capability Group** | The section header within a blueprint (e.g. §6.1 Financial operations, §8.2 Vehicle financing). |
| **Line Item** | The individual bullet inside a capability (e.g. "Truck loan initiation", "EMI schedule"). |

## Individual / B2C Customer

**Individual / B2C Customer** (§11) is a **customer-facing persona**, not an organisation blueprint provisioned from the central back office. It is accessed through the individual customer application, not through the admin portal's blueprint library — see [[Capabilities-IndividualB2C]].

## Blueprint Composition Chain

Each blueprint is composed from:

```
Universal (§3–§5) ⊕ Blueprint Persona (§6–§10) ⊕ Country Pack (§18) → Resolved Capabilities
```

- **Universal core:** Organisation onboarding, persona configuration, user & access, bank connectivity, wallets, transfers, payment acceptance, bill payments, beneficiaries, cards, customer/supplier management, invoicing, Khata, expenses, cashbook, accounting — see [[Capabilities-Universal]].
- **Persona chapter:** The persona-specific capabilities (§6–§10), linked in the table above.
- **Country pack:** Activates/deactivates capabilities based on local regulation and licensed partners (§18) — see [[Country-Configuration]].

> The architecture must support additional business personas without fundamental changes to the platform.

Related: [[Persona-Feature-Matrix|Persona × Feature Matrix (§20)]] · [[Item-Counts|Item Counts]]