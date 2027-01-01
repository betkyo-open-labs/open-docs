# Don Johnson: $15 million from Atlantic City, and the 20% rebate that flipped the edge

_Source sheet. Written 2026-10-21. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/don-johnson-15-million-from-atlantic-city-and-the-20-percent-rebate-that-flipped-the-edge/)._

## The short version

Between **December 2010 and April 2011** Don Johnson, a Bensalem, Pennsylvania racetrack executive and former jockey, won about **$15 million** at three Atlantic City casinos: **$4.23 million at Caesars**, about **$5 million at the Borgata** over five months, and **$5.8 million at the Tropicana** in one 12-hour session in April 2011, betting **$100,000 a hand**. New Jersey’s April 2011 filings show the Tropicana’s table-game win fell **54.4%** year-on-year, to $3.19 million, against a state-wide drop of 15.4%. He was not counting cards; the casinos were watching. He had negotiated a **trip-to-trip 20% rebate on losses once they passed $500,000**, plus rules (six-deck hand shuffle, dealer stands on soft 17, split and double on up to four hands) that by his figuring cut the house edge to **about 0.25%**. A rebate on losses is an option on the downside: in a near-coin-flip game where you stop at −$500,000 and pay $400,000, but keep playing while ahead, the expected value is positive — roughly **+$80,000 to +$90,000 per attempt** in the calculation below — even though the game itself is still against you. The Tropicana’s president, who had approved the $100,000 limit, was out within weeks, and every casino then pulled the terms.

## Figures

**April 2011 casino win, New Jersey Division of Gaming Enforcement monthly release**

|  | TABLE GAME WIN | VS APRIL 2010 | SLOT WIN | TOTAL CASINO WIN |
| --- | --- | --- | --- | --- |
| Tropicana | $3,190,942 | −54.4% (from $7,000,191) | $16,075,112 (−5.6%) | $19,266,054 (−19.8%) |
| All 11 Atlantic City casinos | $80,869,071 | −15.4% (from $95,642,929) | $208,579,252 (−3.4%) | $289,448,323 (−7.1%) |

_Casino win is what the house kept after paying players. The Tropicana’s April table win was the second-lowest of the eleven casinos. Johnson’s $5.8 million came out of this line; the Borgata and Caesars sessions fell in earlier months and are not visible here._

**The Tropicana terms, as Johnson described them**

| TERM | WHAT IT DOES |
| --- | --- |
| 20% rebate once losses pass $500,000, per trip | A $500,000 loss costs $400,000; the threshold resets each visit |
| $1 million front money, $100,000 maximum bet | Bets large enough that a session reaches the threshold or a big win in a few hundred hands |
| Six-deck, hand-shuffled shoe | Fewer decks and no continuous shuffler: a slightly lower edge, and visible shoe composition |
| Dealer stands on soft 17 | Worth about 0.2% to the player versus a dealer who hits it |
| Split and double on up to four hands | Resplitting and doubling after splits, each a small reduction in the edge |
| House edge after all adjustments | About 0.25% by Johnson’s figuring; the Tropicana’s CEO put the gap for a perfect player at one or two hands in a hundred |

_From Johnson’s account to The Atlantic (he would not disclose every clause of the e-mailed agreement). A standard six-deck game with ordinary rules runs about 0.4–0.6% against basic strategy; the engine figures for Betkyo’s own rules are in the verified block below._

**One session under the Tropicana terms, fair-game approximation (calculation for this article)**

| QUIT WHEN AHEAD BY | CHANCE OF GETTING THERE FIRST | EXPECTED WIN | EXPECTED REBATED LOSS | EXPECTED VALUE |
| --- | --- | --- | --- | --- |
| $2.4 million | 17.2% | +$414,000 | −$331,000 | +$83,000 |
| $5.8 million | 7.9% | +$460,000 | −$368,000 | +$92,000 |

_With no edge, the chance of reaching +T before −L is L ÷ (L + T). A loss is capped at $500,000 and rebated to $400,000; a win is T. The expected value is 0.2 × L × T ÷ (L + T), which is positive for every target and approaches $100,000 (20% of the $500,000 threshold) as the target grows. The 0.25% edge subtracts about $250 per hand played, tens of thousands over the few hundred hands a session typically lasts: enough to trim these numbers, not enough to change their sign._


## Sources

- [The Atlantic — Mark Bowden, “The Man Who Broke Atlantic City” (April 2012 issue): the $800,000 hand, $100,000 a hand, the 20% discount past $500,000, the trip-to-trip change, six-deck hand shuffle, soft 17, four-hand splits and doubles, the 0.25% figure, the “cheap date” and “missed the math” remarks, Giannantonio’s departure, the October 2011 $2 million](https://www.theatlantic.com/magazine/archive/2012/04/the-man-who-broke-atlantic-city/308900/)
- [WHYY — “Bensalem man wins nearly $15 million playing blackjack” (23 May 2011, citing The Press of Atlantic City and AP): $4.23 million at Caesars in December, about $5 million at the Borgata over five months, $5.8 million at the Tropicana in a 12-hour session in April](https://whyy.org/articles/bensalem-man-wins-nearly-15-million-playing-blackjack)
- [New Jersey Division of Gaming Enforcement — Monthly Press Release Statistics for April 2011: Tropicana table game win $3,190,942 vs $7,000,191 (−54.4%), slot win $16,075,112 (−5.6%), total $19,266,054 (−19.8%); all casinos table game win $80,869,071 (−15.4%)](https://www.nj.gov/lps/ge/docs/Financials/PressRel2011/April2011pressrelease.pdf)
- [Win-Vector — “Betting with their money” (14 June 2015): an independent worked model of the loss-rebate stopping problem (pay 80% of the deficit past $500,000, keep betting when ahead)](https://win-vector.com/2015/06/14/betting-with-their-money/)
- Betkyo engine source: blackjack/derive.ts (infinite shoe, S17, 3:2, double on any two incl. after split, one split, split aces one card, dealer peek); return 99.43% with basic strategy computed for the basic-strategy article
- Calculation for this article: P(+T before −L) = L ÷ (L + T) for a fair game; EV = 0.2 × L × T ÷ (L + T) with L = $500,000 → +$83,000 at T = $2.4 million, +$92,000 at T = $5.8 million; edge drag $250 per hand; session σ ≈ 1.15 × $100,000 × √720 ≈ $3.09 million

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
