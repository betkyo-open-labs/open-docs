# Ippei Mizuhara: 19,000 bets, a 12% loss rate, and the bankroll that was never his

_Source sheet. Written 2026-10-18, revised 2026-12-26. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/ippei-mizuhara-19000-bets-and-the-12-percent-that-broke-someone-elses-bankroll/)._

## The short version

Between late 2021 and January 2024 **Ippei Mizuhara**, Shohei Ohtani’s interpreter, placed **about 19,000 sports bets** with an illegal bookmaker — roughly **25 a day, averaging about $12,800 each**. His winning bets came to **$142.3 million**, his losing bets to **$182.9 million**: a **net loss of about $40.7 million**, or **12.5% of everything he wagered**. To cover the debts he moved **about $17 million** out of Ohtani’s bank account, impersonating the player on calls to the bank. He pleaded guilty in 2024 to bank fraud and filing a false tax return and in **February 2025 was sentenced to 57 months** in federal prison, with **$16,975,010** in restitution to Ohtani and **$1,149,400** to the IRS. The arithmetic is the lesson: a standard sports book keeps about **4.5%** of a break-even bettor’s money; losing 12.5% means he was picking at roughly **46%** against the 52.4% a bettor needs to break even at −110, and a bookmaker extending credit let him keep going long past the point where any prepaid balance would have stopped him.

## Figures

**Mizuhara’s betting, per the federal complaint and plea agreement**

| ITEM | FIGURE |
| --- | --- |
| Bets placed | about 19,000 (late 2021 → January 2024) |
| Pace | about 25 bets a day, about $12,800 average stake |
| Winning bets | $142.3 million |
| Losing bets | $182.9 million |
| Net result | −$40.7 million (complaint balance: −$40,678,435.94) |
| Net loss as a share of money wagered | 12.5% |
| Taken from Ohtani’s account | about $17 million (restitution $16,975,010) |
| Sentence (6 February 2025) | 57 months, 3 years supervised release; $1,149,400 to the IRS |

_Figures from the US Attorney’s Office (Central District of California) complaint and plea agreement as reported by iGaming Business and CBS Sports. He did not bet on baseball; MLB’s investigation treated Ohtani as the victim._

**What $325 million of wagers costs at different edges**

| GAME | EDGE | EXPECTED LOSS ON $325M |
| --- | --- | --- |
| Dice at 50%, ×1.98 (engine) | 1.00% | $3.25 million |
| Roulette, single zero | 2.70% | $8.8 million |
| Sports at −110, 50% picks | 4.5% | $14.8 million |
| Mizuhara, actual | 12.5% | $40.7 million |

_Expected loss = money wagered × edge. The first three rows are what the same volume costs a player who is merely paying the house; the last is what it cost a player who was also losing the picks._


## Sources

- [iGaming Business — “Ippei Mizuhara pleads guilty in illegal sports betting case” (May 2024): the plea agreement figures — 19,000+ wagers, $142.3M won, $182.9M lost, $40.7M net, $16,975,010 restitution, the San Diego bookmaker](https://igamingbusiness.com/sports-betting/ippei-mizuhara-pleads-guilty-in-illegal-sports-betting-case/)
- [CBS Sports — “Shohei Ohtani’s former interpreter Ippei Mizuhara sentenced to 57 months in prison and must pay $18.1M” (6 February 2025): sentence, supervised release, the 25-bets-a-day and $12,800-average figures, the bank impersonation](https://www.cbssports.com/mlb/news/shohei-ohtanis-former-interpreter-ippei-mizuhara-sentenced-to-57-months-in-prison-and-must-pay-18-1m/)
- [Business Insider — the federal complaint’s net balance of −$40,678,435.94](https://businessinsider.nl/shohei-ohtanis-ex-interpreter-was-really-bad-at-sports-betting-according-to-court-documents/)
- Betkyo engine source: OriginalBaseDiceService.kt (9,999 results, ×1.98 at 50%, 1% edge)
- Calculation for this article: implied win rate at −110 from a 12.5% loss of handle (1.909p = 0.875 → p ≈ 0.458; break-even 0.524)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
