`partner-targets.md` generated at `/tmp/field-force/partner-targets.md`.

Key calls:

- **Revenue-share is the headline.** For a sub-$30/mo tool, partner payouts can outweigh subscription margin. Top 4 targets all carry affiliate or embedded rev-share.
- **P0 = Stripe Connect + QuickBooks + Twilio.** Stripe Connect is the strongest lever: a **+0.4–0.5% platform application fee** on transactions can yield **~$60/mo per customer** at $15k/mo processed — 2–4× typical ARPU, and a true second revenue line, not a bounty.
- **Affiliate bounties** (QuickBooks ~$55–110/sale, **Gusto $100+/activation**, Square referral) are low-effort upside — wired in as referral links during onboarding, not deep integrations first.
- **Mapbox over Google Maps** for routing — Google's 2025 per-API caps (~10k/mo) are tighter and pricier than Mapbox's ~50k loads / ~100k geocoding free tier.
- **Don't build Stripe and Square deeply in v1** — pick Stripe for the Connect rev-share, keep Square as a P1 alternative.

Sequencing: Sprint 1 = Stripe + Twilio (track → notify → get paid); Sprint 2 = QuickBooks + Gusto bounties; Sprint 3 = Mapbox + Calendar UX.

Note: market data came through empty (`{}`), so free-tier figures and payout amounts are from domain knowledge and should be re-verified against each partner's current program terms before they're committed to a contract or pricing model.