# Wheel bias: the two men who beat roulette by writing numbers down, and why a court said it was legal

_Source sheet. Written 2026-09-09, revised 2026-11-06. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/wheel-bias-jagger-and-garcia-pelayo/)._

## The short version

**Wheel bias** is any physical imperfection that makes some roulette pockets land more often than 1 in 37. A pocket that comes up 1 in 30 instead of 1 in 37 turns a 35-to-1 bet from a 2.7% loss into a **20% edge**, and the only way to find one is to record thousands of spins. **Joseph Jagger**, a British engineer, studied the wheels at Monte Carlo around 1881 (some tellings say 1873), found a biased one, and won a reported two million francs before the casino changed its wheels. **Gonzalo García-Pelayo**, a Spanish record producer, did the same with his family at Casino Gran Madrid in the early 1990s, won well over a million euros in today’s money, was barred and accused of cheating, and in **2004 Spain’s Supreme Court ruled his method legitimate**: he had exploited the casino’s failure to maintain its wheels, not tampered with them. The contrast with Phil Ivey, whose edge sorting an English court called a sting, is the whole law of advantage play in two cases. On this site there is no wheel to wear: the pocket is floor(u × 37) from the committed seed, which gives every pocket exactly 1 in 37.

## Figures

**Expected return of a 35-to-1 single-number bet when one pocket is favoured**

| THE POCKET LANDS | INSTEAD OF | RETURN ON THAT NUMBER | WHO HAS THE EDGE |
| --- | --- | --- | --- |
| 1 in 37 | fair | 97.3% | house, 2.7% |
| 1 in 36 | fair | 100.0% | nobody |
| 1 in 35 | fair | 102.9% | player, 2.9% |
| 1 in 33 | fair | 109.1% | player, 9.1% |
| 1 in 30 | fair | 120.0% | player, 20% |

_Return = 36 × probability. A bias that moves one pocket from 1 in 37 to 1 in 30 is a difference of about six spins in a thousand, invisible to the eye and worth a fifth of every bet placed on it._

**Flaw in the equipment, and what the player did about it**

| CASE | THE FLAW | THE PLAYER’S ACT | THE COURT |
| --- | --- | --- | --- |
| Jagger, Monte Carlo, c. 1881 | a worn wheel favouring some numbers | recorded spins, bet the numbers | never litigated; the casino changed its wheels |
| García-Pelayo, Madrid, 1990s | poorly maintained wheels with biased pockets | recorded spins, bet the numbers | legitimate (Supreme Court of Spain, 2004) |
| Ivey, London, 2012 | card backs printed off-centre | had the dealer rotate the high cards | cheating (UK Supreme Court, 2017) |

_The flaw is not the deciding factor in any of the three. The player’s conduct is._


## Sources

- [Wikipedia — Joseph Jagger: the trip around 1881 with his son and nephew, a month of studying the tables, the reputed two million francs, and the movable partitions that followed](https://en.wikipedia.org/wiki/Joseph_Jagger)
- [Anne Fletcher, “From the Mill to Monte Carlo” (Amberley, 2018) — the biography the Wikipedia account cites: the Bradford textile background and the Monte Carlo win](https://www.amberley-books.com/from-the-mill-to-monte-carlo.html)
- [The Times — “How mill worker broke the bank at Monte Carlo” (14 August 2018): the 1881 date of the win](https://www.thetimes.com/culture/books/article/how-mill-worker-broke-the-bank-at-monte-carlo-kmm7k6g0s)
- [Wikipedia — Gonzalo García-Pelayo: the Casino Gran Madrid method and the 2004 Supreme Court ruling](https://en.wikipedia.org/wiki/Gonzalo_Garc%C3%ADa-Pelayo)
- [Wikipedia — Ivey v Genting Casinos (UK) Ltd, for the contrast drawn above](https://en.wikipedia.org/wiki/Ivey_v_Genting_Casinos_(UK)_Ltd)
- Betkyo engine source: roulette/derive.ts (deriveRouletteSpin, floor(u × 37))
- The return table is arithmetic (36 × probability); sums and dates for Jagger and García-Pelayo are as reported in the sources above and vary between accounts

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
