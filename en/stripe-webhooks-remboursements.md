<!-- Labo mission: stripe · Skool module 3 -->
# Stripe webhooks and refunds: never deliver twice, always revoke access
1. The webhook is the source of truth: checkout.session.completed delivers, charge.refunded revokes.
2. Verify the signature (Stripe-Signature header, whsec_ secret) and reject timestamps older than 5 minutes.
3. Stripe may resend the same event: store the session id with a unique constraint, so a 2nd delivery creates nothing.
4. Answer 200 fast and do heavy work afterwards, otherwise Stripe retries.
5. Refund: mark the purchase as refunded and block the download or access.
6. Dispute (charge.dispute.created): flag the purchase and gather delivery proof (date, downloads).
7. In test mode, trigger each event from the dashboard or the Stripe CLI and check your database.
Success check: a test payment delivered exactly once, then refunded, with access revoked.
