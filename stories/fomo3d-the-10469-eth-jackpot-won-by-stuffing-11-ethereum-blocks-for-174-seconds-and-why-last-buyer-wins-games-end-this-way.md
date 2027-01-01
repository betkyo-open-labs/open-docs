# FoMo3D’s first jackpot: one key, 11 stuffed blocks, 10,469 ETH, and why a last-buyer-wins game could only end this way

_Source sheet. Written 2026-12-04. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/fomo3d-the-10469-eth-jackpot-won-by-stuffing-11-ethereum-blocks-for-174-seconds-and-why-last-buyer-wins-games-end-this-way/)._

## The short version

FoMo3D’s first round ended on **22 August 2018 at 06:51:16 UTC**. At 06:48:22 one address bought **1.003 keys for 0.0055 ETH**, which left **174 seconds** on the clock. Its helper contract then filled **11 blocks** (6191898 to 6191908) with transactions designed to fail and burn their gas, outbidding everyone at up to **501 gwei**, so no other purchase got in. One rival broke through but ran out of gas. The address was credited with **10,469.64 ETH**, about **$2.83 million**. The attack window cost **19.43 ETH** and the helper contract’s whole life **46.36 ETH**, a return of 226 to 539 times. The deeper reason it ended this way: in a last-buyer-wins game the last key costs almost nothing next to the prize, so nobody rationally stops buying, and the round can only end when buying is blocked (calculations for this article).

## Figures

**The blocks after the winning buy (Etherscan and Blockscout block records; time left and fees are calculations for this article)**

| Block | Seconds left | Attacker calls | Gas price, gwei | Attacker fees, ETH |
| --- | --- | --- | --- | --- |
| 6191897 | 168 | 0 | — | 0 |
| 6191898 | 153 | 2 | 11–14 | 0.09 |
| 6191899 | 138 | 3 | 11–14 | 0.09 |
| 6191900 | 129 | 3 | 21 | 0.16 |
| 6191901 | 120 | 2 | 21 | 0.16 |
| 6191902 | 112 | 4 | 21 | 0.15 |
| 6191903 | 103 | 2 | 190 | 1.50 |
| 6191904 | 79 | 3 | 190 | 1.52 |
| 6191905 | 40 | 3 | 501 | 3.96 |
| 6191906 | 31 | 3 | 501 | 4.01 |
| 6191907 | 25 | 3 | 501 | 3.81 |
| 6191908 | 19 | 4 | 501 | 3.99 |
| 6191909 | ended | 0 | — | 0 |

_Block 6191897 held no attacker calls and no FoMo3D purchase either: its miner filled it mostly with zero-fee token transfers._

**The cost against the prize (calculations for this article, ETH at $270.37)**

| Measure | ETH | About | Prize ÷ cost |
| --- | --- | --- | --- |
| The 32 attack transactions | 19.43 | $5,250 | 539× |
| Helper contract, all 5,883 transactions to the end | 46.36 | $12,530 | 226× |
| The prize | 10,469.64 | $2.83 million | — |

_The 46.36 ETH includes three days of testing from 18 August. The attacker used other test contracts too, which are not summed here, so this is a floor._

**The chance of being last at which a purchase breaks even (calculations for this article)**

| What you spend | Break-even chance of being last |
| --- | --- |
| One key plus ordinary gas | 1 in 1.34 million |
| One key plus the rival’s 5,560-gwei gas | 1 in 6,156 |
| The attacker’s whole 46.36 ETH | 1 in 226 |

**FoMo3D Long rounds 1 to 4 (contract storage; shares are calculations for this article)**

| Round | Ended (UTC) | New ETH in | Prize, ETH |
| --- | --- | --- | --- |
| 1 | 22 Aug 2018 | 96,493 | 10,469.64 |
| 2 | 24 Sep 2018 | 6,060 (6.3% of round 1) | 3,264.41 |
| 3 | 13 Oct 2018 | 468 | 376.71 |
| 4 | 27 Oct 2018 | 67 | 45.99 |

_Round 2’s pot was larger than its new money because it started with round 1’s 25% carry-over of 5,452.94 ETH._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- SECBIT also found no sign that miners were in on it.

## Sources

- [FoMo3D Long verified contract source on Etherscan — the 1-hour start, 30 seconds per key, the 24-hour cap, the key price formula and the pot split](https://etherscan.io/address/0xA62142888ABa8370742bE823c1782D17A0389Da1#code)
- [Etherscan, the winning purchase in block 6191896 (1.003 keys for 0.0055 ETH)](https://etherscan.io/tx/0x7a06d9f11e650fbb2061b320442e26b4a704e1277547e943d73e5b67eb49c349)
- [Etherscan, the rival’s failed purchase in block 6191907 (5,559.7 gwei, out of gas)](https://etherscan.io/tx/0x5e7309de3aab2a36286fc04aebcfadec627bcb4aa89af4dad82001a5993d1be1)
- [Etherscan, the round-ending transaction in block 6191909 (10,469.637 ETH credited to the winner)](https://etherscan.io/tx/0xa143a1ee36e1065c3388440ef7e7b38ed41925ca4799c8a4d429fa3ee1966012)
- [Etherscan, the winner’s withdrawal in block 6191962 and the day’s ether price](https://etherscan.io/tx/0xe08a519c03cb0aed0e04b33104112d65fa1d3a48cd3aeab65f047b2abce9d508)
- [Etherscan, the helper contract and its creator](https://etherscan.io/address/0x18e1b664c6a2e88b93c1b71f61cbf76a726b7801)
- [SECBIT Labs, “How the winner got Fomo3D prize — a detailed explanation”, 23 August 2018](https://secbit.io/blog/en/2018/08/23/how-the-winner-got-fomo3d-prize-a-detailed-explanation/)
- [Onur Solmaz, “The anatomy of a block stuffing attack”, 18 October 2018](https://solmaz.io/2018/10/18/anatomy-block-stuffing/)
- [Vice (Motherboard), 23 August 2018 — the developers’ 40 to 50 ETH estimate](https://www.vice.com/en/article/fomo3d-winner-clogged-ethereum-blockchain)
- [Eskandari, Moosavi and Clark, “SoK: Transparent Dishonesty: front-running attacks on Blockchain” (Financial Cryptography 2019) — suppression attacks](https://arxiv.org/abs/1902.05164)
- [Qin, Zhou and Gervais, “Quantifying Blockchain Extractable Value: How dark is the forest?” (2021) — timer games as a war of attrition](https://arxiv.org/abs/2101.05511)
- Betkyo engine source: _shared/seedApi.ts and _shared/demoLocal.ts (seed pair, hash shown before play, the derivation) and OriginalBaseDiceService.kt (the dice mapping and edge)
- Calculation for this article: time left per block, attack fees per block, cost multiples and dollar figures, the key price at the end, the prize-to-key ratio and break-even chances, the pot share, round-by-round new money

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
