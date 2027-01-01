# The Bulgarian lottery repeat: the same six numbers four days apart, 18 winners, and why 1 in 5.2 million was the wrong question

_Source sheet. Written 2026-12-03, revised 2027-01-01. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/the-bulgarian-lottery-repeat-2009-the-same-six-numbers-four-days-apart-18-winners-and-why-1-in-5-2-million-was-the-wrong-question/)._

## The short version

On **6 September 2009** the third drawing of Bulgaria’s TOTO 2 **“6 of 42”** game produced **4, 15, 23, 24, 35, 42**, and on **10 September** the machine drew the same six again, live on television. The chance that one specific draw repeats the one before is **1 in 5,245,786** (most English explainers wrongly used 6/49 and 1 in 14 million). An inquiry found no wrongdoing. The useful distinction is between **any two draws ever matching**, which over the game’s history had a chance of 24% within one drawing and 92% across all three, and **a draw matching the one right before it**, which stays rare even across hundreds of lotteries. The **18 winners** were not luck at all: people who re-bet the last winning line (calculations for this article).

## Figures

**The chance that one draw repeats the draw before it (calculation for this article)**

| Game | Combinations | Chance of a repeat |
| --- | --- | --- |
| 6 of 42 (the real game) | 5,245,786 | 1 in 5.2 million |
| 6 of 49 (often quoted) | 13,983,816 | 1 in 14 million |
| 6 of 42, same order too | 3,776,965,920 | 1 in 3.8 billion |

**Bulgarian 6 of 42, 1993 to September 2009, about 1,708 rounds (calculation for this article)**

| Question | Chance |
| --- | --- |
| Third drawing repeats the one before, ever | 0.03% (1 in 3,074) |
| Any of the three drawings repeats its own previous | 0.10% (1 in 1,025) |
| Any two third-drawing results identical | 24.3% |
| Any two results across the three drawings identical | 91.8% |

_Two rounds a week is an assumption; the start date of 6 of 42 within 1993 was not found._

**Chance of at least one back-to-back repeat, assumed lottery counts, two draws a week (calculation for this article)**

| Assumed lotteries | All 6 of 42 | All 6 of 49 |
| --- | --- | --- |
| 100 games for 20 years | 3.9% | 1.5% |
| 100 games for 50 years | 9.4% | 3.6% |
| 200 games for 50 years | 18.0% | 7.2% |

**Combinations played vs six-match winners (assumed volumes; calculation for this article)**

| Combinations | Random winners | Nobody wins | Re-bettors for 18 |
| --- | --- | --- | --- |
| 100,000 | 0.02 | 98.1% | 1 in 5,561 |
| 500,000 | 0.10 | 90.9% | 1 in 27,926 |
| 1,000,000 | 0.19 | 82.6% | 1 in 56,150 |
| 2,000,000 | 0.38 | 68.3% | 1 in 113,515 |

_Re-bettors for 18 = the share of lines that copied the previous winning numbers needed to produce 18 winners._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- Nobody published a check of the archive, so we cannot say whether one had already happened unnoticed; the officials’ “first time in 52 years” is what they said, not something we verified.

## Sources

- [BNT (Bulgarian National Television), 16 September 2009 (in Bulgarian) — the third drawing of 6 of 42, rounds 72 and 73, the minister’s check, the physicist on players who re-bet the last numbers](https://bntnews.bg/bg/a/14509-proverki-v-tototo-zaradi-tiraji-s-ednakvi-chisla-na-igrata-6-ot-42)
- [Money.bg, 16 September 2009 (in Bulgarian) — rounds and dates, 10,164.70 leva, the usual prize, the newspaper reader, the deputy head’s statement, round 74, 2008 revenue and the share paid out](https://money.bg/archive/naznachiha-proverka-zaradi-ednakvi-chisla-v-6-ot-42.html)
- [dnes.bg, 17 September 2009 (in Bulgarian, archived) — the commission’s findings, the winners, the winner who skipped the previous draw](https://web.archive.org/web/20100331033334/http://www.dnes.bg/obshtestvo/2009/09/17/tototo-chisto-haide-sega-za-treti-pyt-4-15-23-24-35-42.77890)
- [BBC News, “Bulgarian lottery repeat probed”, 16 September 2009 (mirror) — the numbers, the live machine draw, no top-prize winner in the first draw, the record 18](https://sites.oxy.edu/lengyel/M150/lotteries/BBC%20NEWS%20Europe%20Bulgarian%20lottery%20repeat%20probed.html)
- [Reuters via the Irish Times, 17 September 2009 — “the first time in the 52-year history of the lottery”, the inquiry chairman](https://www.irishtimes.com/news/coincidence-strikes-bulgaria-lottery-1.846396)
- [Novinite, 16 October 2009 — two consecutive draws of the 6 of 42 game](https://www.novinite.com/articles/108979/Neighbors+Flock+to+Bulgaria+over+State+Lottery+Jackpot)
- [David Hand, Scientific American, 1 February 2014 — the law of truly large numbers and the 6/49 figures](https://www.scientificamerican.com/article/math-explains-likely-long-shots-miracles-and-winning-the-lottery/)
- [Ynet, 17 October 2010 — the Israeli draws 2187 and 2194, the winners and prizes, the one-in-4-trillion estimate](https://www.ynetnews.com/articles/0,7340,L-3970484,00.html)
- [Hayadan, 28 February 2011 (in Hebrew) — 6 of 37 with a strong number, 45 pairs in ten draws, 1 in 51,662](https://hayadan.com/miscalculation-of-probability-0103111)
- Betkyo engine source: _shared/seedApi.ts and _shared/demoLocal.ts (seed pair, hash shown before play, the derivation) and OriginalBaseDiceService.kt (the dice mapping and edge)
- Calculation for this article: combinations and repeat chances, rounds per year, back-to-back and any-match probabilities, draws for even odds, the worldwide table, the 18-winner table, the three-number chance, the Israeli figures

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
