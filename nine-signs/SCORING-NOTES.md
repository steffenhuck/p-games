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
- Each round: the draw moves the best expected final number (luck); the choice then gives up some of it relative to the solver's choice (cost ≤ 0). Exactly: X = E₀ + Σ luck + Σ cost.
- **Skill = 100 + 100 × Σ cost / (E₀ − Eᵣ)**: 100 = always the solver's choice, 0 = no better than random on average.
- **Luck = 100 × Σ luck / (E₀ − Eᵣ)**: positive or negative, zero on average; exactly 0 in the nerd's variant and the chain.
- **Score = skill + luck** exactly. Hindsight best and worst are still shown, as information only.

Ideas considered on the way: skill as "points lost" only (rejected: skill should live between 0 and 100); skill as a share of the stakes per round (rejected: unrelated to the score); anchoring 0 at worst possible play (rejected: artificial, compresses scores).
