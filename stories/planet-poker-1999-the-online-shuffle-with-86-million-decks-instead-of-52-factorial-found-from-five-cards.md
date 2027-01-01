# Planet Poker, 1999: the online shuffle with 86 million decks instead of 52!, found from five cards

_Source sheet. Written 2026-12-14. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/planet-poker-1999-the-online-shuffle-with-86-million-decks-instead-of-52-factorial-found-from-five-cards/)._

## The short version

In **September 1999** researchers at Reliable Software Technologies showed that the shuffle used by **PlanetPoker**, which the site had published to prove its fairness, was badly broken. It seeded its random numbers with the **milliseconds since midnight**, so it could deal only **86,400,000** different decks out of **52!** (about 8 × 10^67). After syncing with the server clock they cut that to **about 200,000**, and with their **two pocket cards and the three flop cards** their program found the exact deck in real time. An off-by-one bug also meant **card 52 could never end in place 52**: in our run of 200,000 shuffles it happened **0** times. The software maker changed its shuffle after they got in touch.

## Figures

**How many decks the shuffle could actually deal**

| Stage | Possible decks |
| --- | --- |
| A real, fair shuffle | 52! ≈ 8.07 × 10^67 |
| Any 32-bit seed | 2^32 ≈ 4.29 billion |
| Seed = milliseconds since midnight | 86,400,000 |
| After syncing to the server clock | about 200,000 |


## Sources

- [Reliable Software Technologies, “How to Cheat at Online Poker: A Study in Software Security”, Datamation, 28 September 1999](https://www.datamation.com/applications/how-to-cheat-at-online-poker-a-study-in-software-security/)
- [The same article as a PDF (republished copy)](https://gwern.net/doc/cs/cryptography/2006-arkin.pdf)
- [Calculation for this article: deck counts, seed ranges, a 200,000-shuffle rerun of the published code and the three-card distribution](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
