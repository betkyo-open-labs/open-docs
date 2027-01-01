# The PoWH hack, 2018: 866 ETH paid out for 100 tokens that did not exist, and the 0 − 1 underflow behind it

_Source sheet. Written 2026-12-10. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/powh-hack-2018-866-eth-drained-by-selling-100-tokens-that-did-not-exist-the-0-minus-1-underflow/)._

## The short version

On **1 February 2018** an Ethereum token called **Proof of Weak Hands (POWH)**, launched from 4chan’s /biz/ board as an openly declared pyramid scheme, paid **866.116049 ETH** (about **$889,000** at that day’s price) to one address. Its `transferFrom` checked the owner’s balance but `sell` debited the caller, so a caller holding nothing went from **0 to 0 − 1 = 2^256 − 1** tokens. Selling **100 tokens** when only **9.496** existed then wrapped the supply, the price formula subtracted zero, and the sale was worth the **entire reserve**. It took **10 minutes 39 seconds** and about 0.014 ETH of gas. The drained contract was PoWH Coin; **PoWH3D**, the rewrite launched 24 days later without that function, was not drained.

## Figures

**What the code checked and what it changed (verified contract source)**

| Step | Account used | Effect |
| --- | --- | --- |
| allowance check | owner | correct |
| balance check | owner | correct |
| sell() debit | caller | 0 − 1 wraps |

**The attack, transaction by transaction (blocks and decoded inputs from Blockscout; balances from archive reads)**

| Time (UTC) | What happened | Result |
| --- | --- | --- |
| 05:15:22 | 0x945C…AB94 buys 0.00001 ETH of POWH | a dust balance |
| 05:18:44 | it approves 0xB9cd…2774 for that balance | allowance set |
| 05:27:29 | 0xB9cd calls transferFrom(0x945C, POWH, 1 unit) | balance 0 → 2^256 − 1 |
| 05:30:34 | 0xB9cd sells its whole balance | paid −192 wei, balance 0 |
| 05:35:59 | transferFrom again | balance 2^256 − 1 |
| 05:37:10 | 0xB9cd sells 100 POWH | credited 866.116 ETH |
| 05:38:08 | withdraw() | 866.116049 ETH paid out |

_One unit is 10^-18 POWH. The setup also included 0.193 ETH of gas money sent from 0x945C to 0xB9cd at 05:26:22._

**The sale that emptied the reserve (archive state at block 5009831; replay = calculation for this article)**

| Figure | Value |
| --- | --- |
| Supply before | 9.496202 POWH |
| Tokens sold | 100 POWH |
| Supply − sold, wrapped | 2^256 − 90.5038 POWH |
| Exponential shift | 2^391 → 0 |
| Sale price | 866.116049 ETH |
| reserve() at that block | 866.116049 ETH |

_The replay matches the chain to the wei: 866,116,048,810,780,129,792 wei, plus the 192 wei already owed, is exactly what withdraw() sent._


## Sources

- [PoWH Coin contract (PonziTokenV3, verified source) on Etherscan](https://etherscan.io/address/0xa7ca36f7273d4d38fc2aec5a454c497f86728a7a#code)
- [PoWH Coin contract on Blockscout (verified source, API v2)](https://eth.blockscout.com/api/v2/smart-contracts/0xA7CA36F7273D4d38fc2aEC5A454C497F86728a7A)
- [The withdrawal transaction, 1 February 2018 05:38:08 UTC (866.116 ETH internal transfer)](https://etherscan.io/tx/0x496c0411f52978dfd7953b7e6965465977162bfaf7b88c0c78fcdc97cd395d62)
- [The drain address 0xB9cd…2774 on Etherscan](https://etherscan.io/address/0xB9cd700b8A16069Bf77edEdC71c3284780422774)
- [Etherscan daily ETH price (CSV)](https://etherscan.io/chart/etherprice?output=csv)
- [Eric Banisadr, “How $800k Evaporated from the PoWH Coin Ponzi Scheme Overnight”, Medium, February 2018 (archived 2 February 2018)](http://web.archive.org/web/20180202150326/https://medium.com/@ebanisadr/how-800k-evaporated-from-the-powh-coin-ponzi-scheme-overnight-1b025c33b530)
- [PoWH3D contract (Hourglass, verified source) on Blockscout](https://eth.blockscout.com/api/v2/smart-contracts/0xB3775fB83F7D12A36E0475aBdD1FCA35c091efBe)
- [Solidity 0.8.0 breaking changes: checked arithmetic](https://docs.soliditylang.org/en/v0.8.0/080-breaking-changes.html)
- [Calculation for this article: a 256-bit replay of the contract’s fixed-point maths (both sales, to the wei), the bonding curve, the 23.5% recoup figure, share taken, cost against prize, dollar values and timings](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
