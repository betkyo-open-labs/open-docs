# The SmartBillions hack, 2017: a lottery dared hackers with 1,500 ETH and lost 400 to a hash cache that was 99% empty

_Source sheet. Written 2026-12-11. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/smartbillions-hack-2017-400-eth-won-by-waiting-out-256-blocks-and-the-hash-cache-that-was-99-percent-empty/)._

## The short version

On **4–5 October 2017** two addresses each took **200 ETH** from **SmartBillions**, an Ethereum lottery that had deposited **1,500 ETH** as a public “hack us” prize. An Ethereum contract can read only the last **256** block hashes, so for older tickets the lottery looked up the result in its own cache of past hashes. That cache was filled only when someone played, ten blocks at a time, and **99.3%** of it had never been written. An empty entry decoded as `000000`, so a **0.01 ETH** bet on `000001`, claimed after 256 blocks, matched five of six digits and paid **20,000×**. The owner withdrew the other **1,100 ETH** 13.5 minutes after the second win. Players received **400.43 ETH**, about **$117,000**.

## Figures

**The SmartBillions pay table (contract source; odds = calculation for this article)**

| Digits matched | Pays | Chance |
| --- | --- | --- |
| 6 | 7,000,000× | 1 in 16,777,216 |
| 5 | 20,000× | 1 in 186,414 |
| 4 | 500× | 1 in 4,971 |
| 3 | 25× | 1 in 249 |
| 2 | 3× | 1 in 22 |

_Expected return 0.8615 per 1 staked: a house edge of 13.85%, the figure the source code itself states._

**What an empty cache slot paid (calculation for this article, from the contract’s decoding rule)**

| Position in slot | Result read | Bet 000000 | Bet 000001 |
| --- | --- | --- | --- |
| first block | 000001 | 20,000× | 7,000,000× |
| other nine | 000000 | 7,000,000× | 20,000× |

**The two paid wins and what followed (UTC; transactions and logs from Blockscout and Etherscan)**

| Time | What happened | Result |
| --- | --- | --- |
| 4 Oct 20:25 | 0x6245…DB69 bets 0.01 ETH on 000001 | ticket placed |
| 4 Oct 22:57 | it claims after 270 blocks | 200 ETH paid |
| 4 Oct 23:15 | 0x7835…fDA6 bets 0.01 ETH on 000001 | ticket placed |
| 5 Oct 01:20 | it claims after 261 blocks | 200 ETH paid |
| 5 Oct 01:34 | owner withdraws 1,100 ETH | 0.43 ETH left |
| 5 Oct 01:39–01:48 | six jackpot claims | 0.42 ETH paid in all |
| 5 Oct 02:17 | owner sets the maximum bet to zero | game closed |

_Blocks took about 30.5 seconds in this window, so 256 blocks was about 130 minutes. The first winner waited 151 minutes._

**Six “jackpots” after the withdrawal (internal transfers, Blockscout)**

| Prize on paper | Paid |
| --- | --- |
| 1,400 ETH | 0.2127 ETH |
| 70,000 ETH | 0.1064 ETH |
| 70,000 ETH | 0.0532 ETH |
| 70,000 ETH | 0.0266 ETH |
| 70,000 ETH | 0.0133 ETH |
| 70,000 ETH | 0.0066 ETH |

_The contract still records 351,599.58 ETH owed to players. It holds 0.0036 ETH._


## Sources

- [SmartBillions contract (verified source, Solidity 0.4.14) on Etherscan](https://etherscan.io/address/0x5acE17f87c7391E5792a7683069A8025B83bbd85#code)
- [SmartBillions contract on Blockscout (verified source, API v2)](https://eth.blockscout.com/api/v2/smart-contracts/0x5acE17f87c7391E5792a7683069A8025B83bbd85)
- [The 1,500 ETH deposit, 2 October 2017 12:04:25 UTC](https://etherscan.io/tx/0x0d8921f0c2894723833293c130722f38c4f4f23e3aabc55fc23fc5db604dc0c3)
- [The first 200 ETH claim, 4 October 2017 22:57:00 UTC](https://etherscan.io/tx/0x09cd170f4f33497b91e8a29ad2da115acfbf09586099a4b56b5564473e8c7e01)
- [The second 200 ETH claim, 5 October 2017 01:20:44 UTC](https://etherscan.io/tx/0xc6b09476c9bc42355eb0d3e087eb2654e0686bcb741da35457fe61acecfe6fa4)
- [The owner’s coldStore withdrawal of 1,100 ETH, 5 October 2017 01:34:14 UTC](https://etherscan.io/tx/0xd0e5d7ed76f582442f2a5881ba2f7d0efb524ba2cadc99d09530397e0f110f74)
- [SmartBillions, “SmartBillions just put 450 000 USD for breaking the smart contract!”, Steemit, 3 October 2017](https://steemit.com/bitcoin/@smartbillions/smartbillions-just-put-450-000-usd-for-breaking-the-smart-contract)
- [SmartBillions, “Smart contract improved, Hackathon 2.0 starts”, Steemit, 9 October 2017](https://steemit.com/blockchain/@smartbillions/smartbillions-smart-contract-improved-hackathon-2-0-starts)
- [CoinGeek, “SmartBillions bet $450,000 that they can’t be hacked, and they got hacked”, 9 October 2017](https://coingeek.com/smartbillions-bet-450000-cant-hacked-got-hacked/)
- [CCN report (contemporary repost): the 200 ETH withdrawn twice and the critics’ “backdoor” view](https://steemit.com/news/@sona4ajay/smartbillions-challenges-hackers-with-1-500-ether-reward-gets-hacked-and-pulls-most-of-it-out)
- [Etherscan daily ETH price (CSV)](https://etherscan.io/chart/etherprice?output=csv)
- [Calculation for this article: the pay table odds and 13.85% edge, what an empty slot decodes to, cache coverage from a storage read and a replay of the contract’s code, the luck test, block times, cost against prize and dollar values](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
