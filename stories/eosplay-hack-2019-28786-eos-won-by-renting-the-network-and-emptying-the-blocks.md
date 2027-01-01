# EOSPlay, 2019: the dice game that rolled from a future block, and the attacker who made the blocks empty

_Source sheet. Written 2026-12-17. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/eosplay-hack-2019-28786-eos-won-by-renting-the-network-and-emptying-the-blocks/)._

## The short version

EOSPlay was a dice game on the EOS blockchain that took each roll from the ID of the block **ten blocks after the bet**. On **13 September 2019** (18:47–19:45 UTC) an account named `mumachayinmm` rented about **300 EOS** of network capacity, jammed the chain with throw-away work and played **174 rounds**. When a result block came out empty, its ID could be known in advance: in those **48 rounds the attacker won 44**. Over all 162 settled rounds it won **101 (62.3%)**, not “every roll”. The chain gives the net take from the game as **28,785.8441 EOS, about $107,000**. The “30,000 EOS” in every headline matches one round-number transfer the attacker made to its own second account 42 seconds after the last payout.

## Figures

**The 162 settled rounds, by what the result block held (chain-read)**

| Result block | Rounds | Won | Net, EOS |
| --- | --- | --- | --- |
| empty | 48 | 44 | +60,316 |
| attacker tx inside | 68 | 35 | −8,404 |
| neither | 46 | 22 | +334 |
| all settled | 162 | 101 | +52,246 |

_Net = payouts minus stakes for those rounds. A fair coin wins 44 or more of 48 about once in 1.3 billion tries; 101 or more of 162 about once in a thousand (calculation for this article)._

**The figures, 13 September 2019 (UTC)**

| Figure | What it is | Source |
| --- | --- | --- |
| 28,785.8441 EOS | net take from EOSPlay | the chain |
| 30,000 EOS | one transfer to its own m1 account | the chain |
| 52,245.8441 EOS | profit on settled rounds | the chain |
| 23,460 EOS | stakes left unsettled | the chain |
| $107,101 | net take at $3.7206 | calculation |
| $110,000 | headline figure | press |

_The 30,000 EOS transfer went from mumachayinmm to mumachayinm1 at 19:42:43, 42 seconds after the last payout. That the round number came from explorers showing it is our inference._


## Sources

- [cmichel, “What really happened during the EOSPlay hack”, 26 September 2019](https://hive.blog/eos/@cmichel/what-really-happened-with-the-eos-play-hack)
- [SlowMist, analysis of the EOSPlay random number attack, 1 October 2019 (archived)](https://web.archive.org/web/20220720013345/https://slowmist.medium.com/details-of-a-new-type-random-number-attack-on-eos-ede0211d9cc2)
- [Dexaran, “EOS congestion 9/13/2019 and EOSPlay hack”, 14 September 2019 (archived)](https://web.archive.org/web/20201112014631/https://medium.com/@dexaran820/eos-congestion-9-13-2019-and-eosplay-hack-cbafcba2d1dc)
- [Cointelegraph, “Hacker spends $1K to win over $110K in EOS betting game using REX”, 14 September 2019](https://cointelegraph.com/news/hacker-spends-1k-to-win-over-110k-in-eos-betting-game-using-rex)
- [CryptoSlate, report on the EOSIO exploit and the 30,000 EOS figure, 14 September 2019](https://cryptoslate.com/eosio-exploit-attacker-30000-eos-freeze/)
- [Account history: public EOS history node, v1/history/get_actions for mumachayinmm and its sibling accounts, 12–15 September 2019](https://eos.greymass.com/v1/chain/get_info)
- [Block data: public EOS node, v1/chain/get_block for the result block of every round](https://eos.api.eosnation.io/v1/chain/get_info)
- [Calculation for this article: the net take, the win rates by block type and their chance under a fair coin, the house edge, the rental total, the dollar value at the hourly price, and the reconciliation with cmichel’s table](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
