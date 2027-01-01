# Ashley Revell’s $135,300 on red, priced: the 47% spin, why splitting it was worse, and the long-shot plan that doubles more often

_Source sheet. Written 2026-11-23. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/ashley-revell-135300-on-red-priced-the-47-percent-spin-and-the-long-shot-plan-that-doubles-more-often/)._

## The short version

On **Sunday 11 April 2004**, **Ashley Revell**, a 32-year-old Londoner who had sold all his possessions, bet **$135,300 on red** at the **Plaza Hotel & Casino** in Las Vegas; the ball landed on **red 7** and he was paid **$270,600**. The Plaza’s own 2019 release implies a double-zero wheel, which makes the chance **18/38 = 47.37%** and the average cost **$7,121** (calculation for this article). Splitting the money is worse: as ten equal even-money bets played to double or bust, it doubles only **25.85%** of the time. No single spin can beat 47.37%, but over several spins small long shots sized to land exactly on $270,600 do slightly better: twelve split bets double **47.73%** of the time and a simple single-number rule **48.05%**. Because every dollar staked loses 2/38 on average, no plan at that table can reach **48.65%**, the chance one red spin has on a single-zero wheel. Out of 1,000 people making his bet, about 526 lose everything.

## Figures

**The bet, 11 April 2004**

| ITEM | FIGURE |
| --- | --- |
| stake | $135,300 |
| bet | red |
| result | red 7 |
| paid | $270,600 |
| tip | $600 |
| wheel | double zero |

_Stake, result and payout: AP and Reuters. Tip: Reuters. Wheel: inferred from the Plaza’s 2019 release, which called its new single-zero table downtown’s first and quoted Revell: single-zero roulette “wasn’t around back then.”_

**The price of one spin**

| ITEM | RESULT |
| --- | --- |
| red, 38 pockets | 47.37% |
| average cost | $7,121 |
| one SD swing | $135,112 |
| red, 37 pockets | 48.65% |
| average cost | $3,657 |
| tip vs payout | 0.22% |

_Calculation for this article. 38 pockets: 18/38 to double, expected value −2/38 × $135,300. One SD: the standard deviation of the result, which dwarfs the price. 37 pockets: the same bet on a single-zero wheel, 18/37, expected value −1/37 × $135,300._

**$135,300 as equal even-money bets, played to $270,600 or $0**

| BETS | P(DOUBLE) | AVG SPINS | AVG LOSS |
| --- | --- | --- | --- |
| 1 | 47.37% | 1 | $7,121 |
| 2 | 44.75% | 4.0 | $14,203 |
| 5 | 37.13% | 24.5 | $34,836 |
| 10 | 25.85% | 91.8 | $65,341 |
| 20 | 10.84% | 297.6 | $105,968 |
| 50 | 0.51% | 940.3 | $133,913 |

_Calculation for this article: gambler’s ruin with p = 18/38, P = 1 / (1 + (10/9)^n) for n equal bets. Average loss is $135,300 − $270,600 × P, which always equals 2/38 of the average total staked._

**Plans that aim at exactly $270,600, double-zero wheel**

| PLAN | P(DOUBLE) | AVG STAKED |
| --- | --- | --- |
| one red spin | 47.37% | $135,300 |
| 12 splits, stop | 47.73% | — |
| 12 splits, then red | 47.99% | $103,516 |
| split rule | 48.03% | $101,077 |
| number rule | 48.05% | $100,398 |

_Calculation for this article, evaluated exactly. Splits pay 17 to 1 and each is sized so a win lands on $270,600: $7,958.82 first, rising to $14,924.79 by the twelfth. 12 splits, stop: 1 − (36/38)^12. Then red: the $1,953.74 left is played boldly on red. Split rule and number rule: a split (or a single number, 35 to 1) whenever the bankroll covers it, otherwise bold red._

**Chance the house is behind after N identical $135,300 red bets**

| BETS | HOUSE BEHIND |
| --- | --- |
| 1 | 47.37% |
| 10 | 31.41% |
| 100 | 26.50% |
| 1,000 | 4.48% |

_Calculation for this article: exact binomial, the player winning more than half of N bets at 18/38. The house is about 95% sure to be ahead only after about 1,000 bets._

**Doubling $135,300 on a 37-pocket wheel**

| PLAN | P(DOUBLE) | AVG LOSS |
| --- | --- | --- |
| one red spin | 48.65% | $3,657 |
| 12 splits, stop | 48.67% | — |
| number rule | 49.00% | $2,694 |
| 10 equal bets | 36.80% | — |
| ceiling | 49.32% | — |

_Calculation for this article, from the ×2, ×18 and ×36 multipliers and 37 equally likely pockets, ignoring table limits and stake rounding. 12 splits, stop: 1 − (35/37)^12. Number rule: a straight-up sized to land on the goal whenever affordable, otherwise bold red. Ceiling: (1 − 1/37) / (2 − 1/37) = 36/73._


## Sources

- [AP via CBS News, “He Bets Life Savings, Wins $270K”, 12 April 2004 — the stake, the videotaped spin, cash for chips, red 7, the payout, the Hard Rock talks, the fan polls, the safety-deposit box, the signed felt](https://www.cbsnews.com/news/he-bets-life-savings-wins-270k)
- [Reuters via NBC News (page dated 8 April 2004) — the 32-year-old Londoner, selling everything in March, the week before, the $600 tip, “Double or Nothing”, the quotes from Revell and his father](https://www.nbcnews.com/id/wbna4696187)
- [Plaza Hotel & Casino release, 28 October 2019 — “less than fifty-fifty”, the first single-zero table downtown, Revell’s quote, the 2 November 2019 ceremonial bet](https://www.plazahotelcasino.com/wp-content/uploads/2019/10/Ashley-Revell-to-return-to-the-Plaza_102819-min.pdf)
- [Kyle Siegrist, Random (University of Alabama in Huntsville), red and black: bold play is optimal in the unfair even-money game](https://www.randomservices.org/random/games/Optimal.html)
- Betkyo engine source: deriveRouletteSpin() in roulette/derive.ts, RouletteEngine.derivePocket(), and the settlement multipliers
- Calculation for this article: the one-spin chances, expected values and standard deviation; gambler’s ruin for n equal bets; the one-spin bound; the long-shot plans evaluated exactly on 38 and 37 pockets; the 18/37 and 36/73 ceilings and the numerical long-shot limit; the binomial house figures; letting it ride

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
