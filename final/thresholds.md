# Four thresholds

## Structure

I use the Milestone II empirical staircase q(p) = 124 × n(p)/39 and the Milestone III proposed packaging change. Revised high cost c(p) = 20.15 + 0.029p; fixed commitment f = $500. At $45, n = 16, q = 50.871795, cost = $21.455, margin = $23.545 and profit = $697.78. These are conditional annual projections, not observed sales. Each threshold varies one input at a time.

| Threshold | Number | Profit at boundary / interpretation |
|---|---:|---|
| Price | $28.12–$80.00 | Revised positive-profit cent-price band reconstructed from the published empirical staircase; original band $31.64–$80.00. |
| Penetration | 17.13% | 21.2359 wallets / 124; zero profit at continuous break-even; at least 22 whole sales needed. |
| Unit cost / commitment | $35.17137 / $1,197.77641 | Zero profit at either boundary, holding the other inputs fixed at $45. |
| Rival move | 58.26% loss of modeled Ohsnap sales | Zero profit if sales fall to 21.2359. This is a conditional demand-loss threshold, not a measured Secrid price threshold. |

## Price

Milestone II's verified high-cost band was $31.64–$80.00, width 48.37%, classified robust under the course's 28% rule. Using the observed thresholds listed in Milestone I's curve.md, I reconstructed the staircase by assigning each price the count at the next observed threshold (no linear interpolation). The revised positive-profit band is $28.12–$80.00, or 51.89% of the $0–$100 range using the same cent-grid convention. Between $25 and $30, 22 respondents qualify, so break-even is (20.15 + 500/(124 × 22/39))/0.971 = $28.11338. At $28.11 profit is about -$0.23; at $28.12 it is about $0.45. Above $80 only two respondents qualify, and even $100 cannot cover fixed cost. This reconstruction relies on curve.md's statement that it lists all observed thresholds; I did not independently reopen the raw CSV. The revised band is robust by the course's 28% rule, conditional on the model assumptions.

## Penetration

500 / 23.545 = 21.2359 sales, or 17.13% of 124. At 21 sales profit is -$5.56; at 22 it is $17.99. Modeled penetration is 16/39 = 41.03%. This follows the Week 6 break-even approach with updated cost.

## Cost and commitment

At the modeled quantity, maximum unit cost is 45 - 500/50.871795 = $35.17137, or $13.71637 above the proposed cost. Maximum fixed commitment is 50.871795 × 23.545 = $1,197.77641. At $3,000 fixed commitment, profit at this price is -$1,802.22. This updates Milestone II's sensitivity calculation at the chosen price rather than reoptimizing across prices.

## Competition

Week 12 gave d_A = -0.0125 and d_B = -0.0200 from only two eligible responses. I used the permitted fixed-rival-price alternative in Week 13 and Milestone III. I cannot convert a Secrid price cut into a credible Ohsnap sales loss. If a rival move reduces Ohsnap quantity by 1 - 21.2359/50.871795 = 58.26%, profit reaches zero. Losing 30 of the roughly 51 modeled sales would leave about 21 sales and a loss. A numerical rival-price threshold is not identified; treating it as infinite would falsely imply immunity to competition.

## Which is nearest?

Using proportional changes from the working point, the revised lower price boundary is 37.53% below $45; the cost threshold is 63.93% above $21.455; commitment can rise 139.56%; penetration can fall 58.26%. Price is the nearest quantified stress on these comparisons, but the rival-price boundary remains unknown. My practical concern is penetration: the model assumes stated WTP converts to sales, and I have not measured that conversion. I cannot establish a definitive ranking against an unidentified rival-price threshold.

Sources: Milestone II profit-model.md and sensitivity.md; Week 13 equilibrium; Milestone III position.md and your-move.md. The revised band is reconstructed from the published Milestone I staircase, not independently from the raw CSV.
