# Final AI supervision log

## What I asked and what came back

I used AI to help assemble the earlier demand, profit and competition work, check arithmetic, and draft the four thresholds using the proposed packaging change. The draft used 16 of 39 respondents at $45, N = 124, a $21.455 unit cost and a $500 commitment. The arithmetic gives 50.871795 projected sales and $697.78 profit. These figures agree with the December 2 your-move.md calculations.

## What AI could not do

The clearest dead end was the competitive model. My second survey had two eligible responses and only one positive WTP. The fitted cross-price coefficients were -0.0125 and -0.0200. A tool could still produce a numerical equilibrium from those inputs, but it could not make them credible measures of substitution. I used the fixed-rival-price alternative instead. The unchanged profit figures were a consequence of the own-price model having no rival-price term, not evidence that Secrid could not affect my sales. For the final, the tool could calculate a 58.26% sales-loss threshold but could not identify a Secrid price that would cause it.

A second issue was the difference between a precise cost estimate and an actual cost. The proposed $2.70 packaging savings came from $2.86 minus $0.16. AI could calculate the new profit but could not establish that a mailer protects the product, that the quoted cost is attainable, or that customers will buy. The decision to test packaging and purchases before recommending commitment is a judgment, not an output of the model.

## A specific mistake I caught in Milestone II

My Milestone II supervision log records that AI initially reported $49.99 as the best price for both cost scenarios. It assumed all 16 people willing to pay $45 would also pay $49.99, even though only 13 were willing to pay $50. I supplied the original response file and the individual answers showed that three people entered exactly $45. The corrected cent-grid search gave $45 for the low-cost case and $55 for the high-cost case. That taught me that a precise-looking answer is not the same as a verified answer.

For this final assignment, AI helped reconstruct the revised price band from the published curve.md and compare the $697.78 result with the December 2 packaging analysis. The raw CSV was not independently reopened for this final reconstruction. I chose LOOP and the 30-paid-order bar rather than letting AI make the decision. The model can calculate the margin at 30 orders, but it cannot decide whether the evidence is worth risking money on, verify the actual supplier costs, or turn survey answers into real sales.
