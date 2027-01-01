# DEOSGames, 2018: a contract that refused to lose, 30 wins out of 30, and 4,383 EOS

_Source sheet. Written 2026-12-20. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/deosgames-hack-2018-4383-eos-won-by-a-contract-that-refused-to-lose/)._

## The short version

DEOSGames ran a dice game on EOS. At **13:20 UTC on 9 September 2018** the account `runningsnail`, one day old, installed a small contract; four minutes later it started betting. Every bet it got a result for, **30 out of 30**, was a win, including **24 jackpots of 197 EOS** on 10 EOS bets. The reason is on the chain: the house paid the bet and told the player the result in one transaction, and the player’s contract made that transaction fail whenever the result said **LOST**, so on EOS the whole settlement was undone. Net take: **4,383.46 EOS**, about **$22,200–22,500**. The widely quoted **4,728 EOS** is the 24 jackpots alone, and the **339 EOS deposit** does not appear on the chain.

## Figures

**9 September 2018, UTC (on-chain)**

| Time | Event |
| --- | --- |
| 13:20:36 | runningsnail installs a contract |
| 13:24:36 | first bet, 0.4 EOS on a short-odds roll |
| 13:37:26 | first 10 EOS bet on “under 5” |
| 13:38:04 | first 197 EOS jackpot |
| 13:46:31 | last bet |
| 14:01:22 | 24th jackpot, the last payout |
| 14:05:48 | DEOSGames pauses its EOS game |

_The jackpots came about once a minute for 23 minutes. The contract was under 4 minutes old at the first bet; the account was 24 hours 48 minutes old._

**runningsnail against DEOSGames, 9 September 2018**

| Item | EOS |
| --- | --- |
| 24 jackpots × 197 | 4,728.0000 |
| six small wins | 22.9616 |
| all payouts received | 4,750.9616 |
| all stakes sent (42 bets) | −367.5000 |
| net | 4,383.4616 |

_On-chain sums. At the 13:00–15:00 UTC price of $5.07–5.13 the net was about $22,200–22,500 (calculation for this article)._


## Sources

- [The Next Web, “Hacker exploits EOS betting platform to ‘win’ jackpot 24 times in a row”, 10 September 2018](https://thenextweb.com/news/eos-betting-platform-hacked)
- [DEOSGames on X, 10 September 2018: “a malicious contract exploit our contract” (archived)](https://web.archive.org/web/20181115164844/https://twitter.com/DEOS_Games/status/1039096917807058944)
- [The account runningsnail on EOS Authority](https://eosauthority.com/account/runningsnail)
- [The DEOSGames house account thedeosgames on EOS Authority](https://eosauthority.com/account/thedeosgames)
- [He et al., “A Survey on EOSIO Systems Security”, arXiv 2207.09227 (its “DEOS Game attack” is an April 2019 incident)](https://arxiv.org/abs/2207.09227)
- [Calculation for this article: the net from on-chain payouts and stakes, the dollar value at Binance hourly prices, the implied 5% odds and the chance of 24 jackpots in 36 bets](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
