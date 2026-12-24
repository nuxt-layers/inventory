# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

Inventory is the domain capability that owns quantitative physical stock: accounts, identity, position, reservations, movements, counts, genealogy, holds, tags and custody, title and cost evidence. It does not own product definitions, production or warehouse execution, shipment, quality decisions, managed assets, commerce, valuation, identity, access, policy or procedures. The design (entry *Inventory conceptual design* in [RESOURCES.md](RESOURCES.md)) and [CONTRACT.md](CONTRACT.md) are the records from which code is built.

### Contract obligations

- Change [CONTRACT.md](CONTRACT.md) with any public change, and keep [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json) in agreement with it.
- Keep the Booking-facing facet types and method signatures compatible.
- Do not assume a provider export beyond its published contract; reconcile the items listed under *Consumed contracts and reconciliation*.

### Implementation rules

- Keep the core framework-independent; Nuxt HTTP and presentation are optional parts using the same service.
- Exact decimal arithmetic only; no negative position or availability; no in-memory or file substitute for PostgreSQL.
- Commit command, movement, receipt, revision, evidence intent and outbox atomically; report uncertain outcomes as `unknown`.
- Test substitutes stay under `testing` and refuse operational configuration.

### Conventions and verification

Versions are in [toolchain.json](toolchain.json). Use `server/`, `shared/` and `app/`; no `src/`. British English. Verification is defined under *Acceptance and verification* in [CONTRACT.md](CONTRACT.md).
