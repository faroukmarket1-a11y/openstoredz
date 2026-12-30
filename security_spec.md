# Firestore Security Specification

## 1. Core Data Invariants

1. **Admin Authority**: Only verified users (`request.auth.token.email_verified == true`) whose email is the bootstrapped owner (`omardjourdem@gmail.com`) or whose UID exists in `/admin_users/{uid}` (or who claim first-time ownership before `/meta/store_claim` exists, or redeem an owner-issued `/admin_invites/{inviteId}`) hold admin privileges.
2. **PII Isolation**:
   - `/orders`, `/order_items`, `/blocked_phones`, `/newsletter_subscribers`, and `/admin_invites` are never listable by shoppers or unauthenticated callers.
   - Public order tracking reads `/order_tracking/{tokenId}` by exact 36-character UUID v4 `get` only (`allow list: if isAdmin()`), with masked customer contact details.
3. **Catalog & Moderation Integrity**:
   - Unauthenticated shoppers can only read `published` products, `is_active == true` brands/categories/variants/zones, and `is_approved == true` reviews.
   - Shoppers submitting a review must set `is_approved == false` and a valid integer rating `1..5`; only admins may approve or delete reviews.
4. **Order State & Temporal Integrity**:
   - Shopper-created orders must start in `status == 'pending'`, include valid line items referencing an order written in the same batch (`existsAfter`), and stamp `created_at == request.time`.
   - Terminal order states (`delivered`, `refused`, `cancelled`, `returned`) are locked against non-admin mutations and immutable fields (`public_token`, `subtotal`, `total`, `created_at`) are protected.
5. **Strict Key & Size Guards**:
   - All single-document paths enforce `isValidId()` (`^[a-zA-Z0-9_\-]+$`, `1..128` chars), `keys().hasAll(...)`, `keys().hasOnly(...)`, and explicit string/list bounds.

## 2. Adversarial "Dirty Dozen" Payloads (Expected: `PERMISSION_DENIED`)

1. **Shadow Admin Self-Promotion**: Unverified or non-owner user writes `/admin_users/{uid}` with `role: "owner"` after `/meta/store_claim` exists.
2. **Email Spoofing Without Verification**: Caller sets email claim without `email_verified == true` and attempts admin read on `/orders`.
3. **Blanket PII List Scraping**: Unauthenticated or customer user runs `list` on `/orders`, `/newsletter_subscribers`, or `/blocked_phones`.
4. **Auto-Approved Review Injection**: Shopper creates `/reviews/{id}` with `is_approved: true`.
5. **Out-of-Bounds Rating & Giant Payload**: Shopper creates `/reviews/{id}` with `rating: 99` or a 10KB `comment`.
6. **Pre-Confirmed Order Bypass**: Buyer creates `/orders/{id}` with `status: "delivered"` or `total: -500`.
7. **Orphaned Order Item**: Attacker creates `/order_items/{id}` pointing to a non-existent `order_id`.
8. **Shadow Field Injection on Order**: Buyer creates `/orders/{id}` with extra field `isPaid: true` or `adminOverride: true`.
9. **Path ID Poisoning**: Attacker targets `/products/../../evil` or a 500-char document ID.
10. **Timestamp Backdating**: Buyer creates `/orders/{id}` or `/reviews/{id}` with forged client timestamp instead of `request.time`.
11. **Draft Product Leak**: Anonymous shopper reads `/products/{draftId}` where `status == "draft"`.
12. **Self-Deletion Lockout / Invite Hijack**: Staff user tries to write `/admin_invites/{id}` or delete `/admin_users/{ownerUid}`.
