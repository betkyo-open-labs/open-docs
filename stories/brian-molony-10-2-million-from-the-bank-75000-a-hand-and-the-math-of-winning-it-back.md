# Brian Molony: C$10.2 million from the bank, $75,000 a hand, and the math of winning it back

_Source sheet. Written 2026-11-17. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/brian-molony-10-2-million-from-the-bank-75000-a-hand-and-the-math-of-winning-it-back/)._

## The short version

Between 1980 and 1982 **Brian Molony**, an assistant manager at a CIBC branch in Toronto, wrote false loans to real and invented businesses and gambled the money in Atlantic City and Las Vegas. He took about C$16–17 million, repaid about C$6 million and left the bank **C$10.2 million** short (about US$8.3 million), which UPI called Canada’s largest one-person bank fraud. Time reported that he lost **more than US$7 million** at Caesars’ Atlantic City casino (then branded the Boardwalk Regency), betting up to **$75,000 a hand** at baccarat. Police wiretaps in an unrelated investigation exposed him in 1982; he was sentenced to **six years** and served 30 months, and New Jersey later closed the casino for **24 hours**. The arithmetic: the edge is a fee on every dollar bet, so at Banker’s **1.06%** the house needs about **$660 million** of bets to take $7 million on average (calculation for this article). One bad night is luck; a year of that betting is arithmetic, and chasing a hole only adds the volume the edge feeds on.

## Figures

**The bank’s side of the ledger**

| ITEM | AMOUNT |
| --- | --- |
| taken | C$16–17M |
| repaid | ≈ C$6M |
| bank short | C$10.2M |
| in US$ | ≈ $8.3M |

_C$ means Canadian dollars; casino figures in this article are US dollars. Taken and repaid: The Globe and Mail and the Canadian Book Review Annual’s review of Stung. Bank short and its US$ value: UPI, whose conversion implies about US$0.81 per Canadian dollar._

**Bets the house needs, on average, to take each loss**

| SOURCE | LOSS | BANKER | PLAYER |
| --- | --- | --- | --- |
| Time | > $7M | $662M | $567M |
| bank claim | $4.732M | $447M | $383M |

_Calculation for this article: average bets = loss ÷ edge, on an eight-deck shoe (Banker 1.0579%, Player 1.2351%). No source says which side he backed. These are what the edge needs on average, not a measurement of what he bet._

**Chance of losing $2 million or more: flat $75,000 Banker bets, 60 hands an hour**

| HOURS | HANDS | AVG LOSS | CHANCE |
| --- | --- | --- | --- |
| 8 | 480 | $381k | 14.2% |
| 12 | 720 | $571k | 22.3% |
| 16 | 960 | $762k | 28.2% |
| 24 | 1,440 | $1.14M | 37.3% |

_Calculation for this article: exact multinomial over Banker wins at 0.95 to 1, Player wins and ties on an eight-deck shoe. Hours are hours of play in total across the two days, an assumption; no source records them._

**Chance of being ahead after the betting that makes $7 million the average loss**

| BET | HANDS | AHEAD |
| --- | --- | --- |
| $10,000 | ≈ 66,200 | 0.17% |
| $25,000 | ≈ 26,500 | 3.17% |
| $75,000 | ≈ 8,800 | 14.2% |

_Calculation for this article: flat Banker bets on an eight-deck shoe, hands = $7M ÷ (bet × 1.0579%), normal approximation._

**Chance of doubling a bankroll on Player before losing it, by how many bets it holds**

| BETS HELD | BET SIZE | CHANCE | AVG LOSS |
| --- | --- | --- | --- |
| 1 (all in) | 100% | 49.32% | 1.4% |
| 4 | 25% | 47.27% | 5.5% |
| 20 | 5% | 36.7% | 26.6% |
| 40 | 2.5% | 25.1% | 49.8% |
| 100 | 1% | 6.1% | 87.8% |
| 280 | 0.36% | 0.05% | 99.9% |

_Calculation for this article: gambler’s ruin on Player bets at 1 to 1 on an eight-deck shoe, ties re-bet, a decided hand won 49.32% of the time. Bet size and average loss are shares of the starting bankroll. At 280 bets the attempt lasts about 22,650 hands on average._


## Sources

- [Time, October 1985 — more than $7 million lost at Caesars’ Atlantic City casino in 1981–82, bets of up to $75,000 a hand, $2 million in two days in April 1982, the comps, the 24-hour closure and its cost, the six-year term](https://time.com/archive/6704971/atlantic-city-caesars-unlucky-day/)
- [UPI, 28 January 1988 — the false loans, C$10.2 million (US$8.3 million), Atlantic City and Las Vegas, the 1983 conviction, 30 months served, the commission’s finding and fines, the 1986 settlement, the back-tax claim](https://www.upi.com/Archives/1988/01/28/Canada-tries-to-collect-back-taxes-from-gambler/3770570344400/)
- [The Globe and Mail (2002) — assistant manager of credit, false names and real customers’ accounts, C$16 million taken and about C$6 million repaid, bank rules tightened](https://www.theglobeandmail.com/news/national/bank-manager-charged-in-15-million-fraud/article25303018/)
- [Canadian Book Review Annual, review of Stung — the wiretaps, no suspicion at the bank, a total take nearer C$17 million, thefts covering thefts](https://cbra.library.utoronto.ca/items/show/34393)
- [Penguin Random House, Stung: The Incredible Obsession of Brian Molony by Gary Stephen Ross — the Bay and Richmond branch, the interviews, the Arthur Ellis Award, no gambling since the arrest, the film](https://penguinrandomhouse.com/books/157667/stung-by-gary-stephen-ross)
- [Wikipedia, “Brian Molony” — citing the Philadelphia Inquirer (15 May 1986) for the bank’s claim and suit, the Associated Press (1 December 1985) for the closure agreement and its cost, and W. N. Thompson’s Gambling in America (2001) for the plea and the terms of release](https://en.wikipedia.org/wiki/Brian_Molony)
- [Wikipedia, “Caesars Atlantic City” — the Boardwalk Regency name, 1979 to 1987](https://en.wikipedia.org/wiki/Caesars_Atlantic_City)
- [Wikipedia, “Owning Mahowny” (2003)](https://en.wikipedia.org/wiki/Owning_Mahowny)
- Betkyo engine source: SPOT_PAYOUT and demoDeal() in baccarat/baccaratApi.ts (Player 1:1, Banker 0.95:1, Tie 8:1, standard third-card rules, independent card draws)
- Calculations for this article: exact eight-deck punto banco enumeration, average bets = loss ÷ edge with a two-standard-deviation band, exact multinomial for the two-day table, normal approximation for the chance of being ahead, gambler’s ruin and bold play for the chase figures, and the demo deal’s edges

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
