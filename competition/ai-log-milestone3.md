# AI Supervision Log — Milestone III

## Choosing the move

I used ChatGPT to help identify a move that could be evaluated using my earlier assignments. It suggested reducing costs rather than guessing how much advertising or a new feature would change customer behavior. It recovered my Week 6 packaging benchmarks of $2.86 for a cardboard mailer and $0.16 for a padded mailer.

My contribution was deciding that a padded mailer seemed realistic because I have received products in padded mailers myself. That experience does not prove the wallet will be protected, so the proposal is conditional on testing. The $2.70 reduction comes from my earlier benchmarks, not a claim that Ohsnap actually pays those prices. Delivered costs, currency and fit still need confirmation.

## Checking the calculation

The initial AI example used a hypothetical $3 manufacturing saving and $100 setup expense. Those were examples, not evidence, and I did not use them as my final inputs. The next calculation held the old $55 price constant and showed about $94.43 in packaging savings. That was useful as a preview, but it did not establish the new best price.

The original raw survey was needed to rerun the full price search. A CSV from the second survey was supplied first, but it was not the correct demand dataset. The correct file, `responses(4).csv`, contained 42 submissions. AI screened for Yes on all three eligibility questions and retained 39 numeric Q8 responses. It evaluated prices from $0 to $100 in one-cent steps. The baseline calculation reproduced the earlier $45 low-cost and $55 high-cost optima and profits of $1,026.41 and $568.64 with $500 fixed costs. With the new high-cost equation, the best price changed to $45 and profit increased to $697.78 before setup expense.

A check I can reproduce is `124 × 16/39 × (0.971 × 45 − 20.15) − 500 = $697.78` after rounding. The difference between the unrounded old and new maxima is $129.13. The low-cost model already includes the mailer, so applying the savings there would double-count the change.

## Assumptions and limits

AI proposed a $50 additional setup/testing ceiling as a planning scenario, not a supplier quote or a cost I have verified. I need to decide whether that ceiling is practical before spending anything. The 500-mailer purchase is inventory, so the model counts only mailers consumed in variable cost and separately considers the cash tied up in unused stock. If that stock has no value, the benefit is much smaller.

I kept Professor Hatch's alternative approach because my Week 12 cross-price coefficients were negative and based on only two eligible respondents. AI cannot fix that problem by inventing substitution effects or Secrid profits. The rival response and credibility tests are therefore qualitative, with a clearly labeled own-demand stress test rather than a predicted competitive outcome.

The main lesson is that a precise calculation is only useful if the parameter change is defensible. I can evaluate the packaging benchmark as a conditional scenario, but I still need actual packaging tests and quotes before treating the savings as real.
