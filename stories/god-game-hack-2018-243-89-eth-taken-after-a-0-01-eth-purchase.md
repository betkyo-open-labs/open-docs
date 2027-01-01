# God.Game hack, 2018: 243.89 ETH taken after a 0.01 ETH purchase

_Source sheet. Written 2026-12-29. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/god-game-hack-2018-243-89-eth-taken-after-a-0-01-eth-purchase/)._

## The short version

God.Game was an Ethereum game in which token holders shared the fees of later buyers. On **20 August 2018** one wallet bought tokens for **0.01 ETH**. Fifty-two minutes later **243.89 ETH**, about **$66,900**, left the pot in a single withdrawal. In between, the game had made a bookkeeping mistake: it still held a note saying “already paid **0.000859 ETH**” for tokens that had moved on. Zero earned minus that note is slightly less than zero, and the game read the result as about **6 followed by 39 zeros** ETH. That number was used to create **30 billion** new tokens, and selling **0.9** of one was enough to claim almost the whole pot.

## Figures

**Five amounts from the same afternoon**

| What | ETH |
| --- | --- |
| The note left behind | 0.000859 |
| The dividend the game logged | 6.28 × 10^39 |
| All ETH that existed that day | 101,451,890 |
| The pot | 244.27 |
| The big withdrawal | 243.89 |

_Read from the Ethereum chain, except the total of all ETH, which is from CoinMarketCap’s snapshot of 20 August 2018. 6.28 × 10^39 is 628 followed by 37 zeros._

**The pot of God.Game up to 16:57:26 UTC**

|  | ETH |
| --- | --- |
| Paid in by 155 wallets | 296.88 |
| Paid out before | 52.61 |
| In the pot | 244.27 |
| The big withdrawal | 243.89 |
| Left | 0.38 |

_Dividends that players turned back into tokens (6.29 ETH) are not counted as money paid in, because no new ETH arrived._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- If you bought and sold straight away at an unchanged price, you got back 81% of what you paid, by our calculation.
- The size looks chosen to fit, though that is our reading.
- We found no sign of one by another route, but cannot rule it out.

## Sources

- [The God.Game contract on Etherscan (verified source and all payments)](https://etherscan.io/address/0xCA6378fcdf24Ef34B4062Dda9F1862Ea59BaFD4d)
- [Etherscan, the withdrawal of 243.89 ETH in block 6182468](https://etherscan.io/tx/0x303ab6b797679ab98d52009a7252121e99276e0861f633482ad0b2f80fcada11)
- [Etherscan, the purchase for 0.01 ETH in block 6182229](https://etherscan.io/tx/0x56a9fce24006347e2495170f851161bc472845cc9142c73dea30b257baf3a332)
- [Etherscan, the first withdrawal that failed after the impossible dividend, 16:53:59 UTC](https://etherscan.io/tx/0x970af20e4ca75d32d2b1654e31b910033142a303c46170b816c726ce9248b9b6)
- [Etherscan, the 100 ETH payment into Last Winner on 26 August 2018](https://etherscan.io/tx/0x4bfd587118ee76f1a852892f658c214348e6e3b7dfdd4e82dc1171bc4d50b54f)
- [CoinMarketCap, snapshot of 20 August 2018 (ETH price and supply)](https://coinmarketcap.com/historical/20180820/)
- SECBIT Labs, analysis of God.Game, 2018, in Chinese (the announcement of 22 August, the earlier games). A technical text with the exact steps, so we name it without a link
- Knownsec 404 and BCSEC, analyses from August 2018, in Chinese (read for comparison, not linked for the same reason)
- [Calculation for this article: the ledger of all payments, the results per wallet, the failed withdrawals, the 81% and the dollar values](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
