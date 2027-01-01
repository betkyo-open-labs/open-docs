# Bill Benter: the horse-racing model that beat the Hong Kong tote, the 19% take it had to clear, and the $16 million Triple Trio he never cashed

_Source sheet. Written 2026-11-20. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/bill-benter-the-horse-racing-model-that-beat-the-hong-kong-tote-and-the-16-million-triple-trio-he-never-cashed/)._

## The short version

**Bill Benter**, an American former card counter, began betting on Hong Kong Jockey Club races with a computer model in **1985** and described how it worked in a paper presented in **1993** and published in **1994**. A **multinomial logit** model turned handicapping factors into win probabilities; a second stage blended them with the **public’s tote odds**, scoring a fit (pseudo-R²) of **0.1396** over **3,198 races** against **0.1218** for the odds alone; and he bet a conservative **fraction of the Kelly stake**. The track kept **about 19%** of the pools he bet, so a horse was worth backing only if the model rated it more than about **1.23 times** as likely to win as the crowd did (calculation for this article), and the size of the pools capped profit at a realistic **0.25–0.5%** of turnover. He reported **four profitable seasons out of five**. On **6 November 2001** one of the **51,381** lines his program bet hit all nine horses of the Happy Valley **Triple Trio**, an official dividend of **HK$38,577,504**; Bloomberg values his win at about **US$16 million**. He never claimed it. His edge was a share of other bettors’ mistakes; a fixed-edge casino game has no crowd to correct.

## Figures

**The three Triple Trio legs, Happy Valley, 6 November 2001**

| RACE | CLASS | DISTANCE | FIRST THREE |
| --- | --- | --- | --- |
| 5 | Class 5 | 1,200 m | 8, 5, 10 |
| 6 | Class 4 | 1,650 m | 7, 3, 1 |
| 8 | Class 3 | 1,650 m | 8, 3, 4 |

_Horse numbers in finishing order, from the club’s official result pages. The winners were Heavenly Wind, Romantic Venture and Bobo Duck._

**Fit over 3,198 races, by forecast (pseudo-R², from the paper)**

| FORECAST | PSEUDO-R² |
| --- | --- |
| public odds | 0.1218 |
| model alone | 0.1245 |
| combined | 0.1396 |

_Benter wrote that the combined model’s gain of 0.0178 over the public “may appear small”, and that it indicates significant profits could be made._

**The hurdle a bet must clear (calculation for this article)**

| TAKE | MODEL/CROWD | CROWD 10% |
| --- | --- | --- |
| 17% | > 1.205 | > 12.05% |
| 19% | > 1.235 | > 12.35% |

_A horse the crowd rates a 10% chance pays on average only if its true chance is above the last column. The take is given as about 17% (Bloomberg), 18% (The Monthly) and about 19% across the pools Benter bet (his paper); the 14 dividends in the paper’s example race imply 18.9%._

**Two losing win bets make a winning quinella (the paper’s example, 17% take)**

| BET | MODEL | CROWD | RETURN |
| --- | --- | --- | --- |
| win, horse A | .115 | .100 | 0.955 |
| win, horse B | .060 | .050 | 0.996 |
| quinella A-B | .0151 | .0108 | 1.16 |

_Return is the expected payback on $1 at a dividend set by the crowd’s probability after the take. The horses are 1.15 and 1.20 times the crowd’s figure, under the 1.205 hurdle; the pair is 1.40 times. Calculation for this article; it matches the paper’s 1.16._

**Fractions of Kelly on the paper’s example bet (calculation for this article)**

| STAKE | GROWTH KEPT | EVER −50% | EVER −20% |
| --- | --- | --- | --- |
| full Kelly | 100% | 50% | 80% |
| 1/2 Kelly | 76.4% | 12.5% | 51.2% |
| 1/3 Kelly | 57.3% | 3.1% | 32.8% |

_Growth kept is long-run growth as a share of full Kelly’s, exact for this bet; two-thirds Kelly keeps 89.7%. The last two columns are the chance of ever falling to half, or to 80%, of the starting bank, from the approximation x^(2/f − 1) at fraction f of Kelly; a simulation of 2,000 runs of 20,000 bets agreed closely._


## Sources

- [William Benter, “Computer Based Horse Race Handicapping and Wagering Systems: A Report”, in D. B. Hausch, V. S. Y. Lo and W. T. Ziemba (eds.), Efficiency of Racetrack Betting Markets (1994; World Scientific reissue 2008, chapter 19, pp. 183–198) — the 1 November 1993 Phoenix presentation, the Bolton–Chapman model, the 3,198 races and 32,877 horses, the bias of the fundamental model, the second-stage logit, the pseudo-R² comparisons, the example race, the quinella example and the Harville warning, the Kelly fraction and its three cautions, the $100,000 pool example, the profit ceiling, the five-season results and the wealth chart, the “golden age”](https://doi.org/10.1142/9789812819192_0019)
- Ruth N. Bolton and Randall G. Chapman, “Searching for Positive Returns at the Track: A Multinomial Logit Model for Handicapping Horse Races”, Management Science 32(8), August 1986
- J. L. Kelly Jr., “A New Interpretation of Information Rate”, Bell System Technical Journal 35(4), July 1956
- [Kit Chellel, “The Gambler Who Cracked the Horse-Racing Code”, Bloomberg Businessweek (3 May 2018) — Benter’s background and Las Vegas years, the Griffin Book, the UNLV library, the 1985 arrival, the first season and the split, the 1988 return, the public-odds breakthrough and the 1990–91 season, the Big CIT, the market context, the 1996–97 season and the June 1997 suspension, the 6 November 2001 Triple Trio (51,381 bets, HK$1.6 million, 36 lines, three slips, about $16 million, the decision not to claim, the columnist’s HK$118 million), the scale estimates, later life](https://www.bloomberg.com/news/features/2018-05-03/the-gambler-who-cracked-the-horse-racing-code)
- [Hong Kong Jockey Club, local results, Happy Valley, 6 November 2001, Races 5, 6 and 8 — the three legs, the finishing orders and the Triple Trio dividend of HK$38,577,504](https://racing.hkjc.com/racing/information/English/Racing/LocalResults.aspx?RaceDate=2001/11/06&Racecourse=HV&RaceNo=8)
- [Legislative Council, Bills Committee on the Betting Duty (Amendment) Bill 2006, LC Paper No. CB(2)2306/05-06(01) (June 2006) — unclaimed dividends and rebates donated to the Hong Kong Jockey Club Charities Trust “in line with the existing arrangement”](https://www.legco.gov.hk/yr05-06/english/bc/bc53/papers/bc530608cb2-2306-1e.pdf)
- Asiaweek, “The Winning Edge” (3 November 2000) — 750,000 lines of code, about 1,000 horses, the $10.7 billion circuit, no phone betting “since 1996”, the magazine’s $37 million a year, the legality remark
- [Tony Wilson, “Mr Huge”, The Monthly (December 2005–January 2006) — Woods’ account: the early losses, the 1987 winning season and the split, the 18% rake, two-thirds Kelly](https://www.themonthly.com.au/december-2005-january-2006/essays/mr-huge)
- Betkyo engine source: OriginalBaseDiceService.kt (9,999 equally likely results, the multiplier formula, ×1.98 on “over 50.00”, a 1.0% edge)
- Calculation for this article: the take hurdle 1 ÷ (1 − take) at 17% and 19%; the take implied by the example race’s 14 dividends (18.9%); the quinella reconstruction under Harville; the information gain against the take (0.0178 × ln 10.28 ≈ 0.0415 nats a race, against 0.186–0.211); the $100,000 pool example ($415.9 for $39.61; 89.6% at two-thirds); the Kelly fraction (1.053%), growth kept at fractions of Kelly, the 2.06 factor and the drawdown chances x^(2/f − 1) with a simulation check; the noise figure (standard deviation 4.75 times the stake; 2,167 bets for a 20% edge); the chart reading (≈ 3.7, ≈ 40×, ≈ 35% dip); profits as shares of turnover; the Triple Trio combinations (220³ = 10,648,000), coverage, cost a line and units

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
