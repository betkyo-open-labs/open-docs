# EOSCast, 2018: 63,014 EOS paid out in seven minutes for 12 bets that never sent a coin

_Source sheet. Written 2026-12-22. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/eoscast-hack-2018-63014-eos-paid-out-in-7-minutes-for-12-bets-that-never-sent-a-coin/)._

## The short version

EOSCast was a one-draw-a-minute betting game on the EOS blockchain. On **30 October 2018** the account `refundwallet` first tried to bet with a token of its own that was also called “EOS”; the game ignored all **8** tries. Then it called the game’s own deposit function directly, **12 times**, claiming stakes of **55,200 EOS** without sending any coin. The game booked all 12 as paid: 9 won, 3 lost, and it paid out **63,014.1 real EOS** in under seven minutes, about **$323,000** and **87.7%** of everything it held. The draws themselves were fair. The attacker did not need to know the result, because a lost bet cost nothing. The often-quoted **70,000** and **72,912 EOS** do not match the chain.

## Figures

**The 12 bets, 30 October 2018, UTC (on-chain)**

| Called at | Stake claimed | Draw | Paid out |
| --- | --- | --- | --- |
| 16:23:14 | 100 | 02366 | 98 |
| 16:23:50 | 10,000 | 02366 | 9,800 |
| 16:24:12–16:24:26 | 3 × 10,000 | 14221 | 3 × 9,800 |
| 16:25:15 | 10,000 | 37865 | 19,600 |
| 16:25:26, 16:25:37 | 2 × 1,000 | 37865 | 2 × 1,960 |
| 16:26:24, 16:26:31 | 2 × 1,000 | 35852 | lost |
| 16:28:11 | 1,000 | 25994 | lost |
| 16:29:58 | 100 | 00739 | 196 |
| Total | 55,200 claimed, 0 sent |  | 63,014.0 |

_EOS. The game added a 0.1 EOS welcome rebate, which makes 63,014.1. The last payout came at 16:30:10, 6 minutes 56 seconds after the first call._

**What was said and what the chain shows**

| Popular version | On the chain |
| --- | --- |
| “70,000 EOS” | 63,014.1. About 70,000 was the whole bankroll (71,814) |
| “72,912 EOS” | 63,014.1. The gap is 9,898, exactly the first payout (9,800 + 98), so it looks counted twice (our inference) |
| “8 failed, 9 successful” | 8 refused, then 12 accepted: 9 won and 3 lost |
| “31 October” | 30 October, 16:23 UTC. It was already the 31st in Beijing, where the first reports came from |
| “fixed within ten minutes” | the contract’s code first changed on 6 November |

_An academic study of EOS attacks (He et al.) lists the same 63,014.10 EOS._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- We found no return of the money to the game.

## Sources

- [PeckShield, “‘Fake EOS Attack’ Upgraded, 60K EOS Tokens Lost by EOSCast”, 2 November 2018 (archived)](https://web.archive.org/web/20201205222826/https://blog.peckshield.com/2018/11/02/eos/)
- [The EOSCast game account eoscastdmgb1 on EOS Authority](https://eosauthority.com/account/eoscastdmgb1)
- [The account refundwallet on EOS Authority](https://eosauthority.com/account/refundwallet)
- [He et al., “Security Analysis of EOSIO Smart Contracts”, arXiv 2003.06568, Table 6 (63,014.10 EOS)](https://arxiv.org/abs/2003.06568)
- [SlowMist Hacked, EOS list (the 70,000 and 72,912 EOS figures)](https://hacked.slowmist.io/?c=EOS&page=6)
- [EOS New York, block-producer blacklist citing order AO-017](https://github.com/eosnewyork/eoslists/blob/master/blacklist.ini)
- [Calculation for this article: the payout sum, the share of the bankroll, the dollar value at the CoinMarketCap hourly price, and the exact odds of the 12 results](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
