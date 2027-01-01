# Last Winner, 2018: a predictable airdrop, two jackpots won behind full blocks, and 15,166 ETH

_Source sheet. Written 2026-12-18. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/last-winner-hack-2018-15166-eth-from-a-predictable-airdrop-and-two-jackpots-won-behind-full-blocks/)._

## The short version

Last Winner was a closed-source FoMo3D copy launched on Ethereum on **6 August 2018**. Five accounts, grouped by the security firms SECBIT and AnChain.ai, took money from it two ways. Its **airdrop** drew from numbers anyone could compute before buying, so their contracts bought only when the draw would pay: **21,201 buys, every one ahead**, **3,940.56 ETH** net. The **jackpot** for the last buyer went to one of the five accounts in rounds **1, 2, 5 and 8**, **12,587.22 ETH** in all; in rounds 1 and 2 the block or blocks after its winning buy were about **97–98% filled** by accounts the group had funded. Net after gas: **15,165.52 ETH**, about **$4.7 million**. The widely quoted **12,948 ETH** is round 1 only, counted before stakes and gas.

## Figures

**The five accounts’ airdrop attempts on Last Winner, all time (on-chain)**

| Outcome | Transactions | Share |
| --- | --- | --- |
| reverted | 42,693 | 60.3% |
| went through, bought nothing | 6,932 | 9.8% |
| bought, and came out ahead | 21,201 | 29.9% |
| all attempts | 70,826 | 100% |

_Not one of the 21,201 buys returned less than it cost. The airdrop paid back 6,060.66 ETH on 2,120.10 ETH staked: 3,940.56 ETH net, on 1,844.09 ETH of gas._

**Jackpots won by 0x5167… (round-end events, on-chain)**

| Round | Date, 2018 UTC | ETH |
| --- | --- | --- |
| 1 | 17 Aug 00:57 | 7,754.73 |
| 2 | 24 Aug 13:07 | 4,546.18 |
| 5 | 30 Aug 03:04 | 156.31 |
| 8 | 13 Sep 20:56 | 129.99 |
| total |  | 12,587.22 |

_The round-2 jackpot of 4,546.18 ETH does not appear in any account of the attack we found._

**The five accounts against Last Winner, all time**

| Item | ETH |
| --- | --- |
| airdrop, net of stakes | +3,940.56 |
| withdrawals minus key buys | +13,126.89 |
| of which jackpots | 12,587.22 |
| gas on game transactions | −1,851.43 |
| gas on block filling | −50.50 |
| net after costs | +15,165.52 |

_On-chain sums; the net is about $4.7 million at each day’s closing price (calculation for this article). About 690 ETH of the withdrawals were not jackpots; what they were was not checked._


## Sources

- [AnChain.ai, “Exposing An $18 Million USD Smart Contract Vulnerability”, 22 August 2018 (archived)](https://web.archive.org/web/20210117/https://anchainai.medium.com/largest-smart-contract-attacks-in-blockchain-history-exposed-part-1-93b975a374d0)
- [SECBIT, the round-1 figures as reported by Odaily, 28 September 2018](https://www.odaily.news/en/post/5133892)
- [SECBIT, “How the winner got Fomo3D prize — A Detailed Explanation” (Coinmonks): the abnormal blocks at Last Winner’s end](https://medium.com/coinmonks/how-the-winner-got-fomo3d-prize-a-detailed-explanation-b30a69b7813f)
- [PeckShield, “Pwning Fomo3D Revealed: Iterative, Pre-Calculated Contract Creation For Airdrop Prizes!”, 24 July 2018](https://peckshield.com/2018/07/24/fomo3d/)
- [The Last Winner contract on Blockscout](https://eth.blockscout.com/address/0xDd9fd6b6F8f7ea932997992bbE67EabB3e316f3C)
- [The jackpot-winning account 0x5167… on Blockscout](https://eth.blockscout.com/address/0x5167350D082C9EC48ED6fd4C694dEa7361269705)
- [Block 6160903: 27 failing filler transactions, 98.1% of the gas](https://eth.blockscout.com/block/6160903)
- [Calculation for this article: the airdrop net, the all-time net after gas and block filling, the round-1 comparison with 12,948 ETH, the dollar values at daily closes](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
