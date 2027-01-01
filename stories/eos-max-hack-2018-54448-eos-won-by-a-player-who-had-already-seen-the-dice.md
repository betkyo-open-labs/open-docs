# EOS MAX, 2018: 54,448 EOS won by a player who had already seen the dice

_Source sheet. Written 2026-12-24. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/eos-max-hack-2018-54448-eos-won-by-a-player-who-had-already-seen-the-dice/)._

## The short version

EOS MAX was a dice game on the EOS blockchain with rolls from 1 to 100. On **18 December 2018** one account won **54,448 EOS** from it after stakes, about **$140,000** at that day’s prices. In the main run it won **54 of 61** bets where fair dice give about 20, and in **20** of them the roll landed **exactly one below** the line it had picked. The roll was worked out from the account name, a bet counter and the stake. The line was **not** part of it. So the same stake at the same count always gave the same roll, whatever number you picked. Reports from that week say bets could be undone before they were final. Look once, let the bet vanish, then place it again with the line just above the answer.

## Figures

**Eight of its bets, 18 December 2018, UTC (on-chain)**

| Time | Stake | Needed | Rolled | Paid |
| --- | --- | --- | --- | --- |
| 19:07:41 | 197 EOS | under 16 | 15 | 1,293.63 |
| 19:16:36 | 200 EOS | under 4 | 3 | 6,566.67 |
| 19:20:41 | 198 EOS | under 15 | 14 | 1,393.07 |
| 19:44:06 | 194 EOS | under 17 | 16 | 1,194.31 |
| 20:57:41 | 200 EOS | under 11 | 10 | 1,970.00 |
| 21:14:51 | 198 EOS | under 13 | 12 | 1,625.25 |
| 21:40:52 | 199 EOS | under 9 | 8 | 2,450.19 |
| 22:20:17 | 150 EOS | under 8 | 7 | 2,110.71 |

_Picked to show the pattern. The next table counts all the bets._

**The same game, the same evening (long shots: a line of 35 or lower)**

|  | Long shots | Fair dice would give | Won |
| --- | --- | --- | --- |
| This account | 39 | 7.4 wins | 36 |
| 20 other players | 114 | 8.0 wins | 7 |

_This account: its 61 bets from 18:45 to 22:27. Other players: a sample of 375 bets between 18:38 and 19:59. Fair wins calculated from each bet’s own line._

**Two bets, seconds apart, with the same stake (on-chain, UTC)**

| First bet | Rolled | Second bet | Rolled |
| --- | --- | --- | --- |
| 18:45:25 · 200 EOS under 50 | 18 | 18:45:33 · 200 EOS under 20 | 4, won anyway |
| 19:05:04 · 198 EOS under 96 | 19 | 19:05:12 · 198 EOS under 21 | 73, lost |
| 21:32:30 · 199.5 EOS under 50 | 33 | 21:32:41 · 199.5 EOS under 34 | 54, lost |

_Each second line sits one or two above the first roll. That this was a failed repeat is our reading; the times, lines and rolls are on the chain._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- An undone bet leaves no trace on the chain, so we cannot show you one.
- Who controlled the accounts was not established in anything we read, and we do not guess.

## Sources

- [The game’s account on the EOS chain (eosmaxiodice)](https://eosauthority.com/account/eosmaxiodice)
- [The betting account on the EOS chain (eykkxszdrnnc)](https://eosauthority.com/account/eykkxszdrnnc)
- [IMEOS via Tencent Cloud, 20 December 2018, in Chinese (losses per game, BetDice’s statements, the EOS LIVE analysis)](https://cloud.tencent.com/developer/news/374346)
- [CaptainAltcoin, 20 December 2018 (BetDice’s statement in English, the EOS MAX figure)](https://captainaltcoin.com/nano-boulton-upgrade-is-impressive-eos-dapps-are-paradise-for-hackers-while-dash-and-venezuela-love-is-still-strong/)
- [Calculation for this article: the recomputed rolls, the fair-dice expectations, the totals and the dollar value at the Bitfinex daily price range](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
