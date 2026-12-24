# Inventory

*Developed with AI assistance under the Nuxt Layers development protocol (the *Development protocol* entry in [RESOURCES.md](RESOURCES.md)).*

Inventory gives organisations a reliable account of physical stock: what there is, where it is, who holds it, what is committed and how it got there.

This repository contains the target contract and declarations only, without implementation or release.

## Capabilities

- Stock accounts for bulk, lot-tracked and serialised stock, including consigned and third-party stock.
- Reservations that cannot over-commit, receipts, issues, returns and transfers.
- Stock transformations with traceable genealogy, holds and recall tracing.
- Tags, scanning, blind and cycle counts, corrections with full history.
- Reports, replenishment advice, import and export.
- Native operation by default, with optional verified external stock authority.
- Optional HTTP interface, screens and an Android-compatible operator application over the same operations.

It does not define products, run production or warehouses, ship goods, value stock or decide legal title.

## Requirements and integration

The host supplies PostgreSQL, identity and access, time, identifiers, configuration, audit, diagnostics and event transport, and further providers for the modes it selects. It composes Inventory once through `composeInventory` and, for Nuxt, extends the optional layer. [CONTRACT.md](CONTRACT.md) gives the exports, bindings, settings, operations, permissions and screens, and says how to build against test substitutes. Declared dependencies are in [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json); toolchain versions are in [toolchain.json](toolchain.json).

## More

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [RESOURCES.md](RESOURCES.md) · [CHANGELOG.md](CHANGELOG.md) · [LICENSE](LICENSE)
