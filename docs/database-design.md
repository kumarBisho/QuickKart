# QuickKart database design

## Core decisions

- PostgreSQL is the source of truth.
- UUIDs are used for internal identifiers; human-readable order numbers are separate.
- Monetary values use `Decimal(12,2)`. Quantity uses `Decimal(12,3)` to support weight-based groceries.
- `OrderItem` stores product name, SKU, unit and price snapshots so historical invoices remain stable if a product changes.
- `Inventory` separates `onHand` from `reserved`; available stock is `onHand - reserved`.
- `InventoryTransaction` records stock movements for auditability.
- `OrderStatusHistory` records every lifecycle transition.
- `Payment` supports multiple attempts and idempotency keys.
- Shop access must be checked against shop ownership or `ShopMember` membership in service/guard logic.

## Important implementation rules

1. Create an order in a database transaction. Validate that all cart products belong to the same shop, are active, and have sufficient available stock.
2. Do not trust product prices sent by the browser. Read current prices from the database and calculate totals on the server.
3. Reserve inventory atomically when the shop accepts the order. Use conditional updates or row locks to prevent overselling.
4. Release reservations on rejection or cancellation. Record each movement in `InventoryTransaction`.
5. When the shopkeeper adjusts quantities during packing, persist final quantities and recalculate the invoice from server-side product/pricing rules.
6. Mark an order completed only after the required payment state is confirmed and pickup is verified.
7. A QR code should contain an opaque, expiring pickup token, not customer PII or a guessable order ID.
8. Validate legal order-status transitions in the backend; do not allow arbitrary status updates.
9. Payment provider webhooks must be signature-verified and idempotent.
10. Apply shop-scoped authorization to every shopkeeper query and mutation.

## Notes for the first implementation

- `Cart.customerId` is unique to enforce one active cart per customer. The cart's `shopId` ensures a cart belongs to one shop at a time.
- `Product` is shop-specific, allowing different shops to sell the same category/product at different prices.
- `ShopMember` supports multiple staff members per shop.
- `Category` supports parent/child categories.
- Add PostgreSQL check constraints in a later SQL migration for positive prices, non-negative inventory, valid ratings (1-5), and `reserved <= onHand`.
- Consider adding a dedicated `PickupToken` model with token hash, expiry and consumed timestamp before production pickup flows.
