<!-- Skool BEARZ Lab · Module 3 -->
# Stripe: test a payment safely before opening it to customers
1. Switch the Stripe dashboard to Test mode: nothing is really charged.
2. Create a restricted key with the minimum rights (e.g. Checkout Sessions: write), never the full secret key.
3. The key lives in a server-side secret (environment variable), never in HTML or Git.
4. Pay with Stripe's official test cards (Stripe docs, Testing page): one that succeeds, then one that is declined.
5. Never deliver based on the return page alone: re-check the session with the Stripe API (payment_status = paid, right amount).
6. Webhooks: verify the Stripe-Signature header and process each event only once (Stripe may resend it).
7. Test a refund: access must be revoked automatically.
8. Everything green? Only then switch to a restricted live key, same procedure.
