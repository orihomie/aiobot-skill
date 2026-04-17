# Subscription Flow

Full flow for browsing, selecting, and purchasing a subscription plan.

### tier-select.md

User sees all available tiers. Current tier is marked with 👉.
Optional demo button for eligible users.

→ select tier: go to tier-actions.md
→ [ Try free ]: activate demo, show success alert, stay on tier-select.md

### tier-actions.md

Hub screen for the selected tier. Routes to features or plans.

→ [ Features ]: go to tier-features.md
→ [ Plans ]: go to plan-timespans.md
→ [ Pending payment ]: go to usdt-wait.md (conditional)

### tier-features.md

List of features included in the selected tier.

→ tap feature: go to feature-detail.md
→ [ Back ]: go to tier-actions.md

### feature-detail.md

Title, description, optional media for one feature.

→ [ Back ]: go to tier-features.md

### plan-timespans.md

List of plan durations with prices (1 month / 3 months / 1 year).

→ select plan (same or higher tier): go to payment-method.md
→ select plan (lower tier): go to downgrade-confirm.md
→ select free plan (price = 0): activate directly, show alert, go to tier-select.md

### downgrade-confirm.md

Warning screen showing features that will be lost.

→ [ Continue ]: go to payment-method.md
→ [ Keep current ]: go to plan-timespans.md

### payment-method.md

Choose Stars or USDT. Stars amount shown in button.

→ [ Stars ]: send Telegram invoice → on successful_payment: alert + tier-select.md
→ [ USDT ]: go to usdt-wait.md
→ [ Pending payment ]: go to usdt-wait.md (conditional)

### usdt-wait.md

Wallet address and amount. User manually checks payment status.

→ [ Check: confirmed ]: show success alert, go to tier-select.md
→ [ Check: pending ]: show status toast, stay
→ [ Check: failed ]: show failure alert, go to payment-method.md
→ [ Cancel ]: clear pending, go to payment-method.md

## References

- Dialog: `app/dialog/profile.py`
- StatesGroup: `Profile` (tier_subscription_* states)
- Handlers: `app/handlers/payments.py` (Stars webhook)
