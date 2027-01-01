# Just-Dice, 2013–2014: the Bitcoin dice site where players were the house, a 63,000 BTC bankroll, and the Kelly math behind its 0.5% cap

_Source sheet. Written 2026-12-09. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/just-dice-2013-the-bitcoin-dice-site-where-players-were-the-house-a-63000-btc-bankroll-and-the-kelly-math-of-its-cap/)._

## The short version

Just-Dice went live on **20 June 2013**: a Bitcoin dice game with a **1% house edge** (a 50% roll paid 1.98×) and one new idea, a “Be the Bank!” tab where any player could move coins into the house bankroll and take a pro-rata share of every bet, win or lose. Within a week investors had put in over **9,000 BTC**; the highest weekly total the operator published was **63,000.11 BTC**, on 13 October 2013. A player’s profit on one bet was capped at **1%** of the bankroll at launch and **0.5%** by October 2013. That 1% is exactly the Kelly fraction for the house at every win chance, so the cut was a move to half Kelly, which lowers the chance of the bankroll ever halving under max bets from about **50%** to about **12.5%**. The edge was real and still not enough on its own: in one September 2013 weekend a whale called Nakowa won close to **11,000 BTC**, and the site went from about 7,000 BTC of profit to about 2,000 BTC in the red. Just-Dice stopped taking bitcoin bets on **23 June 2014**, citing Canada’s new rules (calculations for this article).

## Figures

**The site’s own FAQ example: one 500 BTC profit cap, three bets (archived just-dice.com, 6 Oct 2013; profit check is a calculation for this article)**

| Chance | Pays | Largest bet | Profit if it wins |
| --- | --- | --- | --- |
| 49.5% | 2× | 500 BTC | 500 BTC |
| 1.94% | 51× | 10 BTC | 500 BTC |
| 98% | 1.0102× | 49,000 BTC | 499.8 BTC |

**Investor bankroll on selected Sundays (operator’s published lists)**

| Date | Bankroll |
| --- | --- |
| First week, June 2013 | over 9,000 BTC |
| 7 July 2013 | 28,634.81 BTC |
| 5 August 2013 | 39,320.16 BTC |
| 15 September 2013 | 52,879.67 BTC |
| 22 September 2013 | 42,931.88 BTC |
| 13 October 2013 | 63,000.11 BTC (highest published) |
| 8 December 2013 | 33,077.28 BTC |
| 22 June 2014 | 53,279.65 BTC (last bitcoin report) |

_Until October 2013 the lists show base amounts, which dooglus warned can overstate real holdings after a large house loss; the September figures are upper bounds and mix losses with withdrawals. Only Sunday totals were published, so 63,000.11 BTC is the highest published figure, not necessarily the all-time high._

**What one max-size bet at 49.5% does to the bankroll, by cap (calculations for this article)**

| Cap (× Kelly) | Average gain per bet | Typical growth per bet | Max bets to double |
| --- | --- | --- | --- |
| 0.25% (0.25×) | +0.0025% | +0.0022% | 31,687 |
| 0.5% (0.5×, from Oct 2013) | +0.005% | +0.00375% | 18,484 |
| 1% (1×, launch) | +0.01% | +0.005% | 13,863 |
| 2% (2×) | +0.02% | about 0 | never |
| 5% (5×) | +0.05% | −0.075% | never (shrinks) |

_Typical growth is the average of the logarithm, the rate at which a typical bankroll compounds. It assumes every bet is a max bet, the worst case for swings._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- Speculation that he cheated, was an insider or was playing others’ money was never confirmed, and he was never identified.

## Sources

- [Archived just-dice.com, 26 June 2013 (investing rules, 1% max profit, 1% commission)](https://web.archive.org/web/20130626095204/https://just-dice.com/)
- [Archived just-dice.com, 6 October 2013 (0.5% max profit, 10% commission, the FAQ examples)](https://web.archive.org/web/20131006073438/https://just-dice.com/)
- [Archived just-dice.com, 2 August 2014 (same rules, investor-set risk still unbuilt)](https://web.archive.org/web/20140802104909/https://just-dice.com/)
- [Archived just-dice.com, 7 March 2015 (offsite investment, the CLAM era)](https://web.archive.org/web/20150307194522/https://just-dice.com/)
- [Investors thread on bitcointalk, opened 25 June 2013 (archived topic 242962, weekly lists to October 2013)](https://web.archive.org/web/20140413070405/https://bitcointalk.org/index.php?topic=242962.0)
- [Just-Dice blog, Investment Amounts, 13 October 2013 (63,000.11 BTC)](https://just-dice.blogspot.com/2013/10/investment-amounts.html)
- [Just-Dice blog, Investment Amounts, 8 December 2013](https://just-dice.blogspot.com/2013/12/investment-amounts-8-december-2013.html)
- [Just-Dice blog, Investment Amounts, 22 June 2014 (53,279.65 BTC)](https://just-dice.blogspot.com/2014/06/investment-amounts-22-june-2014.html)
- [Just-Dice blog, One billion bets, 7 April 2014](https://just-dice.blogspot.com/2014/04/one-billion-bets.html)
- [Just-Dice blog, Nakowa’s loss, December 2013 (reposted forum account)](https://just-dice.blogspot.com/2013/12/nakowas-loss-copied-without-permission-p.html)
- [Just-Dice blog, Betting and depositing disabled, 23 June 2014](https://just-dice.blogspot.com/2014/06/betting-and-depositing-disabled-on-jd.html)
- [CoinDesk, 19 July 2013 — launch date, first-month volume and the 1,300 BTC incident (archived)](https://web.archive.org/web/20130725024231/http://www.coindesk.com:80/bitcoin-gambler-cheats-satoshidice-competitor-just-dice-out-of-1300-btc/)
- [Bitcoin Magazine, 3 August 2013 — the Bitcoin gambling diaspora](https://bitcoinmagazine.com/culture/the-bitcoin-gambling-diaspora-1375548799)
- [The Daily Dot, 23 September 2013 — Nakowa’s weekend](https://dailydot.com/biggest-bitcoin-win-gambling-history-nakowa)
- [SiliconANGLE, 25 September 2013 — Bitcoin weekly](https://siliconangle.com/2013/09/25/bitcoin-weekly-2013-september-25-lucky-gambler-makes-11k-btc-coinsetter-to-launch-soon-coinkite-brings-pos-solution/)
- [Parliament of Canada, LEGISinfo, Bill C-31 (41st Parliament, 2nd session)](https://www.parl.ca/legisinfo/en/bill/41-2/c-31)
- [Cointelegraph — Canada signs first official law regulating bitcoin](https://cointelegraph.com/news/canada-signs-first-ever-official-law-regulating-bitcoin)
- Calculation for this article: payouts, the Kelly share at every chance, growth and doubling per max bet, drawdown odds and simulation, chance of being behind, the whale swing against the expected edge, the bankroll implied by Nakowa’s max bets

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
