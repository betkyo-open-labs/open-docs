# The Ontario lottery retailer scandal: 200 insider wins where 57 were expected, and the Poisson test that exposed it

_Source sheet. Written 2026-12-02. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/the-ontario-lottery-retailer-scandal-200-insider-wins-where-57-were-expected-and-the-poisson-test-that-exposed-it/)._

## The short version

Between **1999 and 2006** Ontario paid **5,713** lottery prizes of $50,000 or more, and about **200** of them went to people who worked in stores that sold tickets. University of Toronto statistician **Jeffrey Rosenthal** estimated that, if retailers were only lucky, they should have won about **57**: major wins × (sellers × how much more they play) ÷ adults. A Poisson count with a mean of 57 reaches 200 with a probability below **1 in 10^48**; on the lottery corporation’s own most generous figures (123 expected) it was still about **1 in 7.6 billion** (calculation for this article). The CBC aired the numbers on **25 October 2006**; the Ombudsman found **millions of dollars** paid out on dishonest claims, the corporation’s CEO was fired, and store checking machines were turned to face the customer. The statistics proved a pattern, not who cheated.

## Figures

**Expected retailer wins out of 5,713 (calculation for this article)**

| Seller count | Plays vs adults | Expected wins | 200 is |
| --- | --- | --- | --- |
| 36,050 (survey) | 1.5× | 34.7 | 5.76× |
| 60,000 (OLG court) | 1.5× | 57.8 | 3.46× |
| 101,000 (OLG table) | 1.9× | 123.2 | 1.62× |

_Rosenthal rounded the middle row to 57. Every row uses 5,713 prizes and 8,900,000 adults._

**Chance of 200 or more retailer wins by luck alone (calculation for this article)**

| Expected wins | P(200 or more) | In words |
| --- | --- | --- |
| 34.7 | 10^-81.8 | beyond any meaning |
| 57.0 | 10^-48.3 | below 1 in 10^48 |
| 57.8 | 10^-47.5 | about 1 in 3 × 10^47 |
| 123.2 | 10^-9.9 | about 1 in 7.6 billion |

_Poisson tail summed in log space and checked with exact fractions. The 57.0 row is the rounded figure the published odds used._


## Sources

- [Jeffrey S. Rosenthal, “Statistics and the Ontario Lottery Retailer Scandal” (author’s copy, 2013; published in CHANCE) — Edmonds, the CBC figures, the seller and spending estimates, the formula, the Poisson results, the reforms, the criminal cases, Nova Scotia and Western Canada](https://linode.probability.ca/jeff/ftpdir/lotteryart.pdf)
- [Ontario Ombudsman, A Game of Trust (March 2007) — “without question, insiders have won big”, 78 owners and 131 employees, 214 insider wins and about $100 million, 5.7 and 3.5 times expected, the OLG’s 2.4 and its changing counts, “fixated on profit”](https://ombudsman.on.ca/Files/sitemedia/Documents/Investigations/SORT%20Investigations/a_game_of_trust_1.pdf)
- [Ontario Ombudsman, A Game of Trust — By the numbers (fact sheet) — the Edmonds settlement and legal costs, KPMG and the statisticians, fiscal 2005-06 wins and investigations, complaints, monthly spending](https://www.ombudsman.on.ca/sites/default/files/documents/GameofTrustFactsEN.pdf)
- Betkyo engine source: _shared/seedApi.ts and _shared/demoLocal.ts (seed pair, hash shown before play, the derivation) and OriginalBaseDiceService.kt (the dice mapping and edge)
- Calculation for this article: the expected counts and ratios, the Poisson tails for 200 retailer wins, 83 owner wins and 22 Nova Scotia wins, the mean needed for a 1-in-20 result, the standard deviation, the legal-cost and spending ratios

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
