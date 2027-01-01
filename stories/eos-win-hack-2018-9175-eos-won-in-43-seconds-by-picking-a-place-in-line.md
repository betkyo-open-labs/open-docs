# EOS.WIN, 2018: 9,175 EOS won in 43 seconds by picking a place in line

_Source sheet. Written 2026-12-26. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/eos-win-hack-2018-9175-eos-won-in-43-seconds-by-picking-a-place-in-line/)._

## The short version

EOS.WIN ran a dice game on the EOS blockchain. On **11 November 2018** one account won **9,175 EOS** from it after stakes, about **$49,700**, with ten bets in **43 seconds**. Each roll was worked out from public facts, and one of them was a counter that went up with every settled bet, so the number you got depended on **your place in line**. The account sent **five small helper bets** ahead of its own and let through only as many as it needed. In all 33 rounds played this way it won **19**, where fair dice give about 7. In every one of those 19 wins, the number of helpers let through was the smallest that gave a winning roll. A widely quoted figure of 20,000 EOS does not match the dice game’s records.

## Figures

**The ten big bets: the roll with 0, 1, 2, 3 or 4 helpers ahead (it needed 0 to 19)**

| Stake, EOS | Possible rolls | Let through | Result |
| --- | --- | --- | --- |
| 512.55 | 78, 67, 76, 14, 4 | 3 | 14, won |
| 490.53 | 60, 47, 82, 30, 80 | 0 | 60, lost |
| 495.92 | 2, 84, 85, 35, 25 | 0 | 2, won |
| 474.63 | 22, 74, 1, 34, 58 | 2 | 1, won |
| 454.25 | 63, 2, 56, 38, 49 | 1 | 2, won |
| 434.75 | 34, 53, 32, 99, 19 | 4 | 19, won |
| 416.08 | 79, 22, 79, 59, 88 | 0 | 79, lost |
| 420.64 | 25, 61, 31, 84, 84 | 1 | 61, lost |
| 425.26 | 16, 31, 29, 72, 41 | 0 | 16, won |
| 407.00 | 75, 48, 37, 52, 91 | 0 | 75, lost |

_In time order. Stakes, helpers and results are on the chain; the other rolls are our calculation from the published formula. In no round were all five helpers let through._

**EOS bets on the game, 10 to 12 November 2018**

| Group | Bets | Won | Fair dice |
| --- | --- | --- | --- |
| With helpers | 33 | 19 | 6.6 |
| Same account, no helpers | 92 | 36 | 38.7 |
| 95 other accounts | 835 | 538 | 523.8 |

_Fair dice: the wins you would expect, calculated from the line picked in each bet. The groups picked different lines, so compare each row with its own last column. The 28 helper bets that were settled are left out._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- Our best guess is that the account’s program counted on the normal timing and the network was late.
- By our reconstruction, the game’s balance went from 15,595 to 46,595 EOS.
- We did not check what others won in the site’s other games, so the source of the larger number stays open.
- We found no public statement by the team about 11 November, and no large transfer back to the game by midday on the 12th.
- Who was behind the account is not established in anything we read, and we do not guess.

## Sources

- [The game’s account on the EOS chain (eosluckydice)](https://eosauthority.com/account/eosluckydice)
- [The betting account on the EOS chain (lockonthecha)](https://eosauthority.com/account/lockonthecha)
- [EOS.WIN’s published code and its change history](https://github.com/eoswindev/contract)
- [SlowMist Hacked, list of EOS incidents (the 20,000 EOS figure)](https://hacked.slowmist.io/?c=EOS&page=5)
- [SlowMist on the January 2019 attack (Internet Archive)](https://web.archive.org/web/20250909133945/https://slowmist.medium.com/slowmist-eos-dapp-new-transaction-congestion-attack-and-general-defense-suggestions-63b61515a235)
- [Calculation for this article: the recomputed rolls, the fair-dice expectations, the game’s balance and the dollar value at the Bitfinex hourly price](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
