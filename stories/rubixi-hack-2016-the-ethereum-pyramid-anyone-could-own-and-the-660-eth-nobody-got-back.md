# Rubixi, 2016: the Ethereum pyramid anyone could own, 156 changes of owner, and the 660 ETH nobody got back

_Source sheet. Written 2026-12-21, revised 2027-01-01. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/rubixi-hack-2016-the-ethereum-pyramid-anyone-could-own-and-the-660-eth-nobody-got-back/)._

## The short version

**Rubixi** was a “doubler” game on Ethereum, launched on **14 March 2016**: send at least 1 ETH, join a queue, and get paid **1.2× to 3×** back out of later deposits, minus a **10%** fee. Its setup function had a different name from the contract, so it never ran and stayed a public function that made **whoever called it the owner**. For 49 hours nobody owned the contract; then the **creator’s own address** called it and took **90.29 ETH** in fees. From **2 April** outsiders fought over the button and took **21.96 ETH**. In all, **1,367.10 ETH** came in; **113 of 150** deposits, **659.70 ETH**, were never paid back, and nobody who joined after the second day was paid at all. The button is still being pressed: **156** owner changes up to **7 December 2026**.

## Figures

**Who took Rubixi’s fees (ETH, from the chain)**

| Taker | Withdrawals | ETH | When |
| --- | --- | --- | --- |
| The creator’s address | 9 | 90.29 | 17 Mar – 2 Apr 2016 |
| Five other addresses | 14 | 21.89 | 2–9 Apr 2016 |
| Fifteen more addresses | 20 | 0.07 | small amounts, 2 Apr 2016 to 2026 |

**Every ether Rubixi received and where it went (chain totals)**

| Item | ETH | About, in 2016 dollars |
| --- | --- | --- |
| Queue deposits (150, from 96 addresses) | 1,365.05 | $16,900 |
| Sends under 1 ETH (kept as fees) and ETH sent with calls | 2.05 |  |
| Total received | 1,367.10 |  |
| Paid back to 37 deposits | 1,250.82 |  |
| Fees: creator’s address | 90.29 | $1,000 |
| Fees: other owners | 21.96 | $240 |
| Still in the contract | 4.02 |  |
| Deposits never paid (113, from 85 addresses) | 659.70 in, 977.11 promised | $7,700 in |


## Sources

- [The Rubixi contract on Etherscan (verified source, transactions and internal transactions)](https://etherscan.io/address/0xe82719202e5965Cf5D9B6673B7503a3b92DE20be)
- [Atzei, Bartoletti, Cimoli, “A survey of attacks on Ethereum smart contracts”, IACR ePrint 2016/1007, §4.4 Rubixi](https://eprint.iacr.org/2016/1007)
- [Bitcointalk, Rubixi launch thread (topic 1400536), 16 March 2016 onward (archived copy read)](https://bitcointalk.org/index.php?topic=1400536.0)
- [HackerNoon, “Smart Contract Attacks [Part 2] – Ponzi Games Gone Wrong”, 2018](https://hackernoon.com/smart-contract-attacks-part-2-ponzi-games-gone-wrong-d5a8b1a98dd8)
- [Solidity v0.4.22 release notes (the constructor keyword)](https://github.com/ethereum/solidity/releases/tag/v0.4.22)
- [Calculation for this article: a replay of the verified contract over every transaction, the ledger totals, daily ETH/USD closes and the 1.5 / 0.9 queue arithmetic](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
