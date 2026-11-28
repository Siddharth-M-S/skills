# Purchase Interview

Purchase Interview helps you work out what to buy, then checks whether the exact product and seller deserve your money.

## Use the skill

Load [SKILL.md](SKILL.md) in your agent, or point your agent to it in a checkout of this repository. Listing audits need web or browser access for current prices, stock, and seller terms.

| What you want | Example prompt |
| --- | --- |
| Figure out what fits | “Use Purchase Interview. I need a Windows laptop for full-stack development under ₹1 lakh. I want replaceable RAM and expect to keep it for years.” |
| Check a product | “Use Purchase Interview to audit this listing. Verify the exact model, factory RAM layout, storage expansion, warranty, and return terms.” |
| Find the best seller | “Use Purchase Interview to compare this exact model on Amazon India, Flipkart, the official store, and authorized retailers. Show the lowest all-in price and which offer you would buy.” |

## What you get

- A short interview about how you actually use the product, what you already own, and which requirements matter most.
- An exact-model check that identifies confirmed details, conflicting claims, and anything still unverified. For example, two RAM slots tell you what a laptop can support. The installed stick count tells you whether one is free.
- A comparison of the offers checked, including price, seller, shipping, warranty, and return terms. Conditional discounts are shown separately.
- A clear decision to buy, verify first, skip, repair, or wait, with the next check that could change the call.

## Test or improve the skill

The [buyer stress test](buyer-stress-test.md) defines two skeptical shoppers and the conditions their answers must meet. To run it, ask “Use Purchase Interview and run the buyer stress test. Revise the skill where the feedback exposes a repeatable gap, then retest.”
