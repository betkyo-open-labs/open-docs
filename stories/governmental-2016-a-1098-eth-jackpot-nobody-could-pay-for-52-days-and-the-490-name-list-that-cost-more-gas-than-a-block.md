# GovernMental, 2016: a 1,098 ETH jackpot nobody could pay for 52 days, and the 490-name list that cost more gas than a block

_Source sheet. Written 2026-12-13. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/governmental-2016-a-1098-eth-jackpot-nobody-could-pay-for-52-days-and-the-490-name-list-that-cost-more-gas-than-a-block/)._

## The short version

**GovernMental** was an Ethereum game in which lenders put in at least 1 ETH and were promised 110% back from later lenders. If nobody lent for **12 hours**, the last lender won the jackpot. The last loan came on **25 April 2016**; the payout first had to wipe a list of **490 lenders**, which needed more gas than the block limit of **4,712,388**. Every claim failed for **52 days**, until the limit rose and a claim went through on **17 June 2016**: **1,098.6932 ETH** to the last lender. The **237** lenders still waiting, owed **396.2464 ETH**, got nothing.

## Figures

**The contract’s state one block before the payout (eth_call at block 1,719,865)**

| Figure | Value |
| --- | --- |
| Jackpot | 1,098.6932 ETH |
| Creditors on the list | 490 |
| Creditors already repaid | 253 |
| Creditors still waiting | 237, owed 396.2464 ETH |


## Sources

- [GovernMental contract “Government” (verified source, solc 0.2.1) on Blockscout](https://eth.blockscout.com/api/v2/smart-contracts/0xF45717552f12Ef7cb65e95476F217Ea008167Ae3)
- [GovernMental contract on Etherscan](https://etherscan.io/address/0xF45717552f12Ef7cb65e95476F217Ea008167Ae3)
- [The last loan, 25 April 2016 15:38:59 UTC](https://etherscan.io/tx/0x17b744b15d8011735dbd7ce25654261d755ce16c200118c081f1cdcaa0b50138)
- [A failed claim at the full block gas limit of 4,712,388, 26 April 2016](https://etherscan.io/tx/0x7536bd057e8de69f462af9922f5654f1c7e640d335a4ed7be9a4e0dfdeed75a5)
- [The successful payout, 17 June 2016 09:11:19 UTC](https://etherscan.io/tx/0x0d80d67202bd9cb6773df8dd2020e7190a1b0793e8ec4fc105257e8128f0506b)
- [Etherscan daily ETH price (CSV)](https://etherscan.io/chart/etherprice?output=csv)
- [Calculation for this article: contract state before the payout, timer and day counts, gas against block limits, unpaid creditors and dollar values](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
