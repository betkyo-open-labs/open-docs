# CryptoPunks bug: 85 Punks bought for 1,927 ETH, and every coin went back to the buyer

_Source sheet. Written 2026-12-31. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/cryptopunks-bug-2017-85-punks-bought-for-1927-eth-and-every-coin-went-back-to-the-buyer/)._

## The short version

The first CryptoPunks contract went live on **9 June 2017** with a mistake in its market. When a Punk was sold, the contract wrote the **buyer’s** name where the seller’s belonged, so the buyer got the Punk and could also collect the payment. There were **96 sales**, and the sellers received **0 ETH** for them. One wallet made **85** of the purchases between 18 and 20 June. It paid in **1,927 ETH** and withdrew exactly the same amount, but never had more than **211.6 ETH** inside at one time. The makers created a second contract on **22 June**, undid all the sales and gave the Punks back to their sellers. That second contract is the CryptoPunks collection people know today.

## Figures

**Five purchases by the same wallet (on-chain, UTC)**

| June 2017 | Paid | Bought | Money back |
| --- | --- | --- | --- |
| 18 June | 5 ETH | 09:22:24 | 09:23:08 |
| 18 June | 100 ETH | 09:25:16 | 09:26:32 |
| 18 June | 100 ETH | 09:28:18 | 09:28:51 |
| 18 June | 100 ETH | 09:30:17 | 09:30:47 |
| 19 June | 200 ETH | 07:59:00 | 07:59:12 |

_Picked to show the pattern. Money that came back could pay for the next purchase._

**Sales and payouts, 9 to 25 June 2017 (our count from the chain)**

| Buyers | Sales | ETH paid in | ETH back to them | ETH to sellers |
| --- | --- | --- | --- | --- |
| The one wallet | 85 | 1,927.13 | 1,927.13 | 0 |
| Eight others | 11 | 13.37 | 12.37 | 0 |
| Total | 96 | 1,940.50 | 1,939.50 | 0 |

_Rounded to two decimals. One Punk was sold twice, so the 96 sales are 95 different Punks. Two sellers also bought Punks and collected their own purchase money. The 1 wei at the start of this story was one of these: that seller had paid it for a Punk four days earlier._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- We do not know if those two withdrawals are how it was noticed.

## Sources

- [The first contract on the Ethereum chain](https://etherscan.io/address/0x6Ba6f2207e343923BA692e5Cae646Fb0F566DB8D)
- [The second contract on the Ethereum chain](https://etherscan.io/address/0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB)
- [Larva Labs, CryptoPunks Market page, 29 June 2017 (Internet Archive): the makers’ explanation of the bug and the new contract](https://web.archive.org/web/20170629192017/http://www.larvalabs.com/cryptopunks/market)
- [Larva Labs, CryptoPunks home page, 15 June 2017 (Internet Archive): 11 cents, 8,090 unclaimed, no way to change the code](https://web.archive.org/web/20170615231506/http://www.larvalabs.com:80/cryptopunks)
- [Larva Labs, CryptoPunks repository on GitHub (dates of the repair work)](https://github.com/larvalabs/cryptopunks)
- [Reddit, r/ethereum, 17 June 2017: the first dated warning we found (title and time read in the PullPush archive)](https://www.reddit.com/r/ethereum/comments/6hu6r6/do_not_sell_your_cryptopunks_there_is_a_bug_in/)
- [Wired, “The 10,000 Faces That Launched an NFT Revolution”](https://www.wired.com/story/the-10000-faces-that-launched-an-nft-revolution/)
- Blog post of 1 September 2022: the buyer was returning Punks to their sellers (not linked, because it names a user)
- [The Defiant via CryptoNews, 19 December 2026 (the name PrePunks)](https://cryptonews.net/news/nft/33922405/)
- [Calculation for this article: all sales and payouts of the first contract, the most money inside at one time, the comparison of the two owner lists and the later returns](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
