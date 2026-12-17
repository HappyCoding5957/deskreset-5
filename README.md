# DeskReset 5

5-Minute Daily Desk Mobility & Posture Reset Web2App (`https://happycoding5957.github.io/deskreset-5/`).

## Fake-Door & Live Checkout Configuration
Update `checkout.config.json`:
- Set `"telemetry_webhook_url"` (e.g., Formspree / Pipedream / Workers endpoint) to capture anonymous quiz completions and `$39/yr` paywall intent clicks during your `$150` validation run.
- Paste your live Paddle / Lemon Squeezy URL into `"checkout_url"` once validated to switch `"Start My 5-Min Reset ($39/yr)"` straight to USD checkout.
- Append `?stats=1` to inspect recorded local browser funnel events.
