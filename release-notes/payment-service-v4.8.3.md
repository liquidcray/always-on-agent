# payment-service v4.8.3

- **Released:** 2026-05-20T09:05:00Z
- **Released by:** tom.bryce@bts-synthetic.example
- **Previous version:** v4.8.2

## Fixes
- Guest checkout: `processCharge` no longer crashes when the customer has no saved payment method.
  It now falls back to the payment-method token sent with the checkout request. This restores checkout
  for tenants with guest checkout enabled.

## Changes
- Added a regression test covering the guest checkout charge path.
- Added a metric `checkout_guest_fallback_total` to track how often the fallback is used.
