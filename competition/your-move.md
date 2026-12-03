# My Structural Move

## The decision

I would test replacing the cardboard shipping box in my high-cost scenario with a padded mailer. I have received products in padded mailers myself, so I think this could work for a small wallet. I would first test whether the mailer fits and protects the wallet and its mechanism without changing the customer's experience. I do not know what Ohsnap actually uses today.

My Week 6 `cost-structure.md` used a $2.86 cardboard box and a $0.16 padded mailer as packaging benchmarks. The difference is $2.70 per wallet. These are rounded historical supplier benchmarks, not a negotiated quote. I would confirm currency, delivered price, fit and protection before purchasing.

- [ODBOX small mailer box](https://odbox.com/product/small-product-white/)
- [Packaging Supply Depot padded mailer](https://www.packagingsupplydepot.com/polybubblemailer-000-4x7.25.aspx)

## What changes in the model

I reduce the high-cost variable-cost equation from `c(p) = 22.85 + 0.029p` to `c(p) = 20.15 + 0.029p`. I leave demand unchanged on the assumption that protection and customer experience remain the same. I do not reduce the low-cost case again because it already includes the padded mailer. Secrid stays fixed at $49.

I use the original 39 eligible Q8 responses, with `q(p) = 124 × n(p)/39`, where n(p) counts respondents willing to pay at least p. I search $0–$100 in one-cent steps and calculate `profit = q(p) × [p − c(p)] − f − K`, where K is any additional one-time implementation expense.

| High-cost case | Before | After, before K |
|---|---:|---:|
| Best price | $55 | $45 |
| Modeled quantity | 34.97 | 50.87 |
| Profit, f = $500 | $568.64 | $697.78 |
| Profit, f = $3,000 | -$1,931.36 | -$1,802.22 |

At $45, 16 respondents qualify. The new contribution per wallet is `0.971 × 45 − 20.15 = $23.545`. Multiplying by `124 × 16/39` gives $1,197.78 before fixed costs. The old maximum contribution was $1,068.64 at $55. The increase is $129.13 using unrounded numbers. The lower cost changes the best price, not just the margin.

## What the move costs and when it stops being worth it

The original mailer benchmark requires a 500-unit case, approximately $80 at the rounded unit price. This is an inventory purchase, not an additional $80 fixed expense on top of the mailers already counted per sale. At the new projected quantity, about $8.14 of mailers would be consumed, leaving about $71.86 tied up in unused packaging if the entire case is purchased. That cash exposure matters even though the remaining mailers may be usable later.

I do not have a testing or setup quote. As a planning ceiling, I would allow at most $50 in additional testing/setup expense, not because I know that is the actual cost but because it leaves room below the modeled savings. At that ceiling, profit becomes $647.78 in the $500 case and -$1,852.22 in the $3,000 case. The net improvement is $79.13. If unused mailers have no value within the decision period, charging the additional $71.86 against that improvement leaves only about $7.27. I would prefer a small sample order before buying a full case.

The flip price for additional implementation expense is $129.13 (approximately $57.27 if all unused mailers are written off). Above that amount the move is worse than the original model. I would only proceed if actual testing and delivered packaging costs support the savings. This move does not rescue the $3,000 fixed-cost scenario.
