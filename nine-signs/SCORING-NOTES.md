# Nine Signs — scoring notes

## The original score: hindsight scale (used until 13 Dec 2026)

The last version with this score is commit `e47dfd8` on main (12 Dec 2026): `nine-signs/index.html` at that commit.

- After the game, the nine draws (digits, or signs in the inverse) are known in their actual order.
- **Best (B)** and **worst (W)**: the highest and lowest final numbers that could have been reached with exactly these draws in this order, using the squares under the variant's rules (row by row, the diagonal rule, the chain's own digits).
- **Score = 100 × (X − W) / (B − W)**, where X is the final number. 0 = worst possible filling in hindsight, 100 = best possible filling in hindsight.
- The solver gets a score on the same scale. In the nerd's variant and the chain the solver always scores 100.

Why we moved away from it: the 0 point is a line no real player would ever play, so scores bunch up near the top; and the score could not be split cleanly into skill and luck, because its unit (B − W) itself depends on the draws.

## The new score: skill + luck (from 13 Dec 2026)

- **E₀**: the solver's expected final number at the start (perfect play, on average) = 100.
- **Eᵣ**: the expected final number of random tapping (a free square chosen at random each round) = 0.
- **Score = 100 + 100 × (X − E₀) / (E₀ − Eᵣ)**.
- A first try measured skill as 100 + Σ cost / (E₀ − Eᵣ) with unbiased luck; rejected because luck leaks into skill (a mistake after lucky draws costs far more points), making skill noisy and often negative.
- **Skill**: in each round, credit 1 for the solver's choice, 0 for a choice no better than a random tap (a random tap now, perfect play after), partial in between; rounds weighted by what was at stake relative to the position (stake / (perfect − random from that position), capped at 5). Skill = 100 × weighted average credit. In the nerd's variant and the chain, skill = score.
- **Luck = score − skill** (the remainder). Not unbiased: imperfect players tend to see negative luck. Steffen accepted this as playful (13 Dec 2026). Luck is 0 in the nerd's variant and the chain.
- **Score = skill + luck** by construction. Hindsight best and worst are still shown, as information only.

Ideas considered on the way: skill as "points lost" only (rejected: skill should live between 0 and 100); anchoring 0 at worst possible play (rejected: artificial, compresses scores); counting the rounds where the player made the solver's choice (rejected as a dead end).
