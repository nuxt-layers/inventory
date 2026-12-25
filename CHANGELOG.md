# Changelog

## 2026-12-25 - Adopt the published Product contract

- Require Product `product-query`, compatibility 1, in place of the unpublished `product-definition`.
- Map unit conversions, classification, expiry and kit components, which Product now publishes; no facts remain unresolvable.
- Document the target only; nothing is implemented or released.

## 2026-12-24 - Make reservation duration operator and user defined

- Remove the fixed seven-day limit on `inventory.reservation-max-seconds` and `inventory.reservation-default-seconds`, and allow them at installation, tenant and account level.
- Add the optional operator cap `inventory.reservation-ceiling-seconds`.
- Document the target only; this is not an implementation or a release.

## 2026-12-24 - Complete the target public contract

- Extend [CONTRACT.md](CONTRACT.md) from the Booking-facing facet to the whole Inventory capability. The facet types and method signatures are unchanged.
- State that a `Context` comes from `contextFor` and name permissions in `resource:action` form.
- Map each port and consumer exchange to the published provider and consumer contracts. Product facts for unit conversion, classification and components remain unpublished.
- Add capability, infrastructure and toolchain declarations, resource index, instructions and shared repository files.
- Document the target only; this is not an implementation or a release.
