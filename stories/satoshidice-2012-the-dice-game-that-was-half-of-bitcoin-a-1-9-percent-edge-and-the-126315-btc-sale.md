# SatoshiDice, 2012–2013: the dice game that was half of Bitcoin’s traffic, a 1.9% edge, and the 126,315 BTC sale

_Source sheet. Written 2026-12-05. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/satoshidice-2012-the-dice-game-that-was-half-of-bitcoin-a-1-9-percent-edge-and-the-126315-btc-sale/)._

## The short version

SatoshiDice was announced on **24 April 2012**. You bet by sending bitcoin to one of its `1dice…` addresses; each address stood for a target out of **65,536**, and the site answered every bet with a transaction, a payout or a tiny loss notice. Because every bet made two transactions, it was **around half of all Bitcoin transactions**, at times about **60%** (operator, Fistful of Bitcoins, Federal Reserve). From August 2012 the posted edge was **1.9%**, but a flat **0.0005 BTC** came off every payout, so a 0.01 BTC bet on the 50% address actually returned **95.35%**. On the operator’s own figures (5,246 BTC wagered a day) it made about 78 BTC a day, and in **July 2013** the business sold for **126,315 BTC**, about $11.5 million (calculations for this article).

## Figures

**Three rows of the August 2012 table (archived satoshidice.com)**

| Address target | Chance to win | Pays |
| --- | --- | --- |
| less than 32,768 | 50% | 1.957× |
| less than 32,000 | 48.83% | 2.004× |
| less than 1 | 0.0015% | 64,000× |

**What a bet on the 50% address really returned (calculation for this article)**

| Bet | Return after the payout fee | Total cost with the bettor’s own fee |
| --- | --- | --- |
| 0.001 BTC (2012 minimum) | 72.85% | — |
| 0.01 BTC (2013 minimum) | 95.35% | 9.65% |
| Several BTC | close to 98.1% | close to 1.9% |

**The edge behind the price (calculations for this article)**

| Question | Answer |
| --- | --- |
| Wagers needed to keep 126,315 BTC at 1.9% | 6.65 million BTC |
| Bets at the August 2012 average of 0.57 BTC | about 11.7 million |
| Days at 5,246 BTC wagered a day | 1,267 (about 3.5 years) |
| Price ÷ the projected yearly profit (36,386 BTC) | about 3.5 years |


## Sources

- [Archived satoshidice.com, 1 May 2012 (0.818% table)](https://web.archive.org/web/20120501094159/http://satoshidice.com:80/)
- [Archived satoshidice.com, 14 June 2012 (1.5% table)](https://web.archive.org/web/20120614064958/http://satoshidice.com:80/)
- [Archived satoshidice.com, 12 July 2012 (3.0% table)](https://web.archive.org/web/20120712144730/http://satoshidice.com/)
- [Archived satoshidice.com, 4 August 2012 (1.9% table)](https://web.archive.org/web/20120804125615/http://satoshidice.com:80/)
- [Archived satoshidice.com, 20 October 2012 (rules, fees, verification)](https://web.archive.org/web/20121020063227/http://www.satoshidice.com:80/)
- [Archived satoshidice.com, 1 June 2013 (minimum payment 0.00005430 BTC)](https://web.archive.org/web/20130601082250/http://satoshidice.com:80/)
- [Launch thread on bitcointalk, 24 April 2012 (archived topic 77870)](https://web.archive.org/web/20130305123722/https://bitcointalk.org/index.php?topic=77870.0)
- [Bitcoin wiki, SatoshiDice (the fairness method, the DoS debate) and its talk page](https://en.bitcoin.it/wiki/SatoshiDice)
- [blockchain.com, confirmed Bitcoin transactions per day](https://api.blockchain.info/charts/n-transactions?timespan=3years&start=2011-07-01&format=json&sampled=false)
- [Operator’s share offering post, 20 August 2012 (archived bitcointalk topic 101902)](https://web.archive.org/web/20121024050433/https://bitcointalk.org/index.php?topic=101902.0)
- [Meiklejohn et al., “A Fistful of Bitcoins”, IMC 2013](https://cseweb.ucsd.edu/~smeiklejohn/files/imc13.pdf)
- [Badev and Chen, “Bitcoin: Technical Background and Data Analysis”, Federal Reserve FEDS 2014-104](https://www.federalreserve.gov/econresdata/feds/2014/files/2014104pap.pdf)
- [CoinDesk, 18 July 2013 — the 126,315 BTC sale](https://www.coindesk.com/markets/2013/07/18/bitcoin-company-acquisitions-begin-gambling-site-satoshidice-sells-for-115-million-126315-btc)
- [US SEC press release 2014-111, 3 June 2014](https://www.sec.gov/news/press-release/2014-111)
- [Bitcoin Core PR #2577 — dust outputs non-standard](https://github.com/bitcoin/bitcoin/pull/2577)
- [Bitcoin Core 0.8.2 release notes, 29 May 2013](https://bitcoin.org/en/release/v0.8.2)
- [Bitcoin Magazine, 6 May 2013 — the minimum output size and SatoshiDice](https://bitcoinmagazine.com/technical/bitcoin-developers-adding-0-007-minimum-transaction-output-size-1367825159)
- Betkyo engine source: _shared/seedApi.ts and _shared/demoLocal.ts (seed pair, hash shown before play, the derivation) and OriginalBaseDiceService.kt (the dice mapping and edge)
- Calculation for this article: the table formula, returns after fees, share of transactions, wagers and days behind the sale price, bets until the edge shows, chance of being ahead

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
