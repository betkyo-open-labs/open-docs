# The EOSBet hacks, 2018: a dice house robbed twice in 31 days, by a bet it never received and a receipt that was not its own

_Source sheet. Written 2026-12-12. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/eosbet-hack-2018-187272-eos-lost-to-a-fake-bet-and-a-forged-receipt-31-days-apart/)._

## The short version

EOSBet, a dice game on the EOS blockchain, was hacked twice in 2018. On **14 September** an account called the casino’s own `transfer` action directly, placing **39 bets worth 38,101 EOS without sending any EOS**; winning bets were paid for real, **44,427.4302 EOS** in all. On **15 October**, 31 days later, a second attacker moved real EOS between two of his own accounts and forwarded the receipts to the casino, which never checked that it was the recipient: **142,845 EOS** left its hot wallet, by EOSBet’s own figure. The widely quoted “65,000 EOS” is three of the attacker’s exchange deposits, not the loss. Total: **187,272 EOS**, about **$977,000** at the prices of those hours.

## Figures

**The September attack, read from blocks 16303525–16304909 (14 Sep 2018, UTC)**

| Time | What happened |
| --- | --- |
| 03:03:48 | first direct call: a 1 EOS test |
| 03:04:52 | a 100 EOS test |
| 03:05:10–03:06:42 | 33 calls of 1,000 EOS |
| 03:07:29, 03:07:50 | two transfers out of 10,000 EOS |
| 03:08:31 | one call of 2,000 EOS |
| 03:14:29–03:15:20 | last three calls of 1,000 EOS |

_39 calls, 38,101 EOS of stake that was never sent, in 11 minutes 32 seconds. All were roll under 50 with a referrer._

**The October attack, read from blocks 21654053–21678481 (15 Oct 2018, UTC)**

| Time | What happened |
| --- | --- |
| 02:39–03:02 | whoiswinner1 created; 114 EOS arrives |
| 03:18–03:27 | ilovedice123 created; contract deployed |
| 03:51–04:00 | trial notices of 1 to 1.555 EOS |
| 05:10:31–05:36:12 | 937 notices of 50, 200 and 500 EOS |
| 05:12–05:45 | 14 deposits to two exchanges |
| 06:03:24 | the attacker wipes his contract |

_The 937 main-phase notices were all roll under 92: a 91% chance to win 1.0824×. They carried 276,650 EOS of notional stake, the same coins cycled._

**The October loss, by source**

| Figure | What it is | Source |
| --- | --- | --- |
| 142,845 EOS | left the hot wallet | EOSBet |
| 138,046 EOS | sent to exchanges | the blocks |
| 138,724 EOS | gained by the main account | PeckShield |
| 65,000 EOS | three deposits | press |


## Sources

- [EOSBet, “EOSBet Transfer Hack Statement”, r/eos, 15 September 2018](https://www.reddit.com/r/eos/comments/9fxyd4/eosbet_transfer_hack_statement/)
- [EOSBet, “EOSBet Statement on Hack and 1st Dividend Distribution”, 15 October 2018 (archived copy of 16 November 2018)](http://web.archive.org/web/20181116022909/https://medium.com/@eosbetcasino/eosbet-statement-on-hack-and-1st-dividend-distribution-a5c9aa617eaf)
- [EOSBet, “Bankroll Size Update”, r/EOSBetCasino, 16 September 2018](https://www.reddit.com/r/EOSBetCasino/comments/9gcd1c/)
- [EOSBet dice contract source, published 26 September 2018](https://gitlab.com/EOSBetCasino/eosbetdice_public)
- [PeckShield, “‘Fake Transfer Notice’ Loophole Details Explained, 140K EOS Tokens Lost by EOSBet”, 26 October 2018 (archived)](http://web.archive.org/web/20211019032401/https://blog.peckshield.com/2018/10/26/eos/)
- [He et al., “Security Analysis of EOSIO Smart Contracts”, arXiv 2003.06568 (Table 6)](https://arxiv.org/abs/2003.06568)
- [ChainSecurity, “The Dispatcher: First Line Of Defense In Any EOS Smart Contract”, 19 July 2019](https://chainsecurity.com/blog/the-dispatcher----first-line-of-defense-in-any-eos-smart-contract)
- [TNW, “EOS gambling dApp hacked” (15 October 2018): the “at least 65,000 EOS” report](https://thenextweb.com/news/eos-dapp-hacked)
- [Block data: public EOS nodes, v1/chain/get_block over both attack windows; contract table globalvars (lifetime totals)](https://eos.api.eosnation.io/v1/chain/get_info)
- [Calculation for this article: payout multipliers, the expected and exact September payout, the October notional and expected value, exchange deposit sums, dollar values at hourly prices, and the house-edge comparison](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
