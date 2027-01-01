# TronWow, 2019: 2.14 million TRX won by betting on numbers the dice did not have

_Source sheet. Written 2026-12-23. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/tronwow-hack-2019-2-14-million-trx-won-by-betting-on-numbers-the-dice-did-not-have/)._

## The short version

TronWow was a dice game on the TRON blockchain with rolls from 1 to 100. On **10 April 2019** one account placed **1,132** bets of 20 TRX that the roll would fall **outside 155 and 255**. Every roll from 1 to 100 does, so the bet could not lose, but the game priced it as if only **one** number could win and paid **97 times** the stake. All **1,117** of those bets that were settled won, 1,115 of them in under twelve minutes. After stakes the account was **2,144,674 TRX** ahead, about **$65,000** at the time. The attack is listed as a “random number attack”. We recomputed 6,494 rolls from the chain and found nothing wrong with them.

## Figures

**How the game priced a 20 TRX bet (on-chain payouts)**

| Bet | Rolls that really win | Rolls the price assumed | Paid on a win |
| --- | --- | --- | --- |
| Inside 1 to 95 | 95 | 95 | 20.42 TRX |
| Outside 1 and 95 | 7 | 7 | 277.14 TRX |
| Outside 248 and 255 | all 100 | 94 | 20.64 TRX |
| Outside 155 and 255 | all 100 | 1 | 1,940 TRX |

_The price rule is inferred from these payouts. It fits every winning bet we could read, to the cent._

**10 April 2019, UTC (on-chain)**

| Time | What the account did | Result |
| --- | --- | --- |
| 15:02–17:16 | four ordinary bets, 1 to 95 or 6 to 100 | 3 won, 1 lost |
| 18:10–18:37 | six trials with unusual ranges | 1 won, 5 lost |
| 18:47 | outside 248 and 255 | won 20.64 |
| 18:49:30 | outside 155 and 255 | won 1,940 |
| 18:59 | 22,859 TRX arrives from another account |  |
| 19:21:48 | the same bet, over and over | 1,115 wins |
| 19:33:09 | last payout | 1,940 |
| 19:34:00 | 2,161,044 TRX sent on to another account |  |

_Left out: one ordinary bet at 18:59 (won), and three bets on 155 and 255 at 19:15, of which one won and two were never settled._

**The published figures and the chain**

| Published | On the chain |
| --- | --- |
| “1,203 attacks” | 1,144 accepted bets plus 59 refused ones. That includes the ten test bets |
| “2,167,377 TRX profits” | the payouts, before the stakes come off. The profit was 2,144,674 |
| “11 April” | 10 April, 18:50 UTC for the first big win. It was already the 11th in Beijing |
| “random number attack” | the rolls check out; the price of the bet was wrong |

_In all the contract sent the account 2,167,677.84 TRX. Take off 300 TRX of refunds and the published figure is exact._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- The missing 3 is the house edge (worked out from the payouts; the contract’s source code was never published on TronScan).
- We do not know whether the website offered it at all.
- We found no statement from the operator and no sign that the money came back.

## Sources

- [The TronWow contract on TronScan](https://tronscan.org/#/contract/TENL4Lus6anuFfrti49c4Fs1dVxfqGToPs)
- [The betting account on TronScan](https://tronscan.org/#/address/TQkHga98u2yMAJqnkt7Nzg6iSeisLgMuJE)
- [SlowMist Hacked, TRON list (1,203 attacks, 2,167,377 TRX, “random number attack”)](https://hacked.slowmist.io/?c=Tron&page=2)
- [Calculation for this article: the recomputed rolls, the price rule, the totals and the dollar value at the Binance hourly price](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
