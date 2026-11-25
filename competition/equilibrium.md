# The Equilibrium, Solved and Read

## 1. Why I used the alternative approach

I used Professor Hatch's fixed-rival-price alternative because my Week 12 data cannot support a trustworthy two-firm equilibrium. My second survey had only **two eligible respondents**, and only one had positive willingness to pay. The fitted cross-price coefficients were **d_A = -0.0125** and **d_B = -0.0200**. Those negative values do not describe the substitution effect expected between competing wallets. The fitted Secrid own-price coefficient was also **b_B = 0**, which is not a believable basis for predicting its best response. I cannot honestly calculate where two reliable best-response curves intersect.

Instead, I hold the **Secrid Cardprotector at its observed price of approximately $49** and calculate the price that maximizes Ohsnap's modeled profit using my Milestone II own-price demand curve. That curve came from **39 eligible willingness-to-pay responses**. Because it does not measure how Secrid's price affects Ohsnap demand, this is an **own-price calculation with the rival price held fixed**, not a true competitive equilibrium. I do not treat the unreliable capped results in my Week 12 `system.md` as equilibrium predictions.

## 2. Bounded price calculation

I searched Ohsnap prices from **$0 to $100**, in **$0.01 steps**, using the same observed willingness-to-pay range as Milestone II. For each price, I counted the respondents willing to pay at least that amount and projected quantity using the earlier reachable-population assumption of **124 people**:

- **Quantity:** `q(p) = 124 × n(p) / 39`, where `n(p)` is the number of eligible respondents whose stated willingness to pay is at least `p`.
- **Low variable cost:** `c_low(p) = 13.69 + 0.029p` per wallet.
- **High variable cost:** `c_high(p) = 22.85 + 0.029p` per wallet.
- **Profit:** `π(p) = q(p) × [p − c(p)] − f`, using fixed-cost scenarios of **$500** and **$3,000**.

These are modeled annual quantities based on stated willingness to pay, **not actual purchases**. The 124-person projection also assumes the pooled survey respondents represent that reachable group, which has not been verified. The fixed costs are planning scenarios rather than confirmed business expenses.

| Variable-cost case | Fixed cost | Best Ohsnap price | Modeled annual quantity | Modeled profit | Reading |
| --- | ---: | ---: | ---: | ---: | --- |
| Low | $500 | **$45.00** | **50.87** | **+$1,026.41** | Robust in Milestone II |
| High | $500 | **$55.00** | **34.97** | **+$568.64** | Robust in Milestone II |
| Low | $3,000 | **$45.00** | **50.87** | **−$1,473.59** | Impossible in Milestone II |
| High | $3,000 | **$55.00** | **34.97** | **−$1,931.36** | Impossible in Milestone II |

At **$45**, 16 of the 39 respondents stated they would pay at least that much, producing a projected quantity of `124 × 16 / 39 = 50.87` wallets. At **$55**, 11 respondents met the threshold, giving `124 × 11 / 39 = 34.97` wallets. The best price changes with the cost assumption, but not with the fixed-cost assumption. I cannot report credible Secrid quantity or profit because I do not have a defensible Secrid demand curve or its actual fixed costs.

## 3. Convergence, reality check, and rival cost

**Convergence result: neither failure mode applies.** I did not run two-firm best-response iteration because the substitution estimates are unusable. Therefore, I cannot claim a converged equilibrium, a numerical price war, or a converged but unrealistic equilibrium price. The bounded Ohsnap-only search found profit maxima at **$45** and **$55**; those are **not** equilibrium prices.

Secrid actually charges approximately **$49**, based on my earlier rival research. In this alternative, $49 is an **input**, not a predicted price, so matching it would not validate the model. The inability to predict Secrid's price is best explained by **insufficient and mis-estimated survey data**. I do not have evidence that Secrid is failing to optimize or that I chose the wrong rival.

My Week 7 estimate of Secrid's unit cost was **$10–$20**. Holding its price at $49 and using an Ohsnap demand curve with no rival-cost variable gives the **same Ohsnap results at both ends** of that range. This does not mean Secrid's costs are unimportant in real competition; the restricted model simply cannot capture their effect on Secrid's response.

## 4. What changed from Milestone II?

| | Milestone II: Ohsnap alone | This week: Secrid fixed at about $49 |
| --- | --- | --- |
| Best Ohsnap price, low/high variable cost | $45 / $55 | $45 / $55 |
| Profit with $500 fixed cost, low/high variable cost | +$1,026.41 / +$568.64 | +$1,026.41 / +$568.64 |
| Reading with $500 fixed cost | Robust / Robust | Same modeled result; **competitive robustness unproven** |
| Profit with $3,000 fixed cost, low/high variable cost | −$1,473.59 / −$1,931.36 | −$1,473.59 / −$1,931.36 |
| Reading with $3,000 fixed cost | Impossible / Impossible | Still impossible under these assumptions |

**The numbers did not change because the usable demand curve does not include a measured effect from Secrid's price—not because competition has no effect.** I cannot say Ohsnap's profit survives a competitive intersection, because I do not have a credible intersection to test. The $500 scenarios look promising within the standalone model, but actual customer acquisition costs, conversion, and rivalry could weaken them. The $3,000 scenarios are unprofitable even before those uncertainties.

**Which factor moved my price most?** I cannot rank the effects of unit cost, product appeal (`a_A`), and price sensitivity (`b_A`) in a valid competitive system. In the scenario comparison I *can* make, moving from the low- to high-variable-cost assumption raises Ohsnap's best price from **$45 to $55**. That is a **$10 change**. The survey's willingness-to-pay pattern also determines those prices, so I cannot claim cost is more influential than appeal or sensitivity overall.

**Am I more replaceable than Secrid?** The data cannot tell me reliably. Week 12 estimated `b_A = 0.010` and `b_B = 0`, but with only two respondents and unusable cross-price effects, those figures cannot establish which wallet faces greater price sensitivity. If Ohsnap is easier to replace, its price and profit margin could be pushed down as Secrid responds. That is an important competitive risk, but I cannot measure its size from this survey.

## 5. Conclusion and next step

My best available model shows possible positive profit with a **$500 fixed commitment**, but losses with a **$3,000 commitment**. It does **not** prove that Ohsnap can remain profitable when Secrid responds strategically. Before making a large inventory commitment, I would test actual purchases or preorders, recruit more qualified respondents for a clearer side-by-side price survey, and verify unit costs and acquisition costs. A limited test is more defensible than treating the Week 12 coefficients as a real competitive equilibrium.
