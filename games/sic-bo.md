# Sic Bo

Three dice, one shake, a whole table of ways to bet it. Big or small is the classic call; a specific triple pays ×181.
Sic Bo scales from the simplest coin-flip-style bets to long-shot triples on the same roll.

## How a round works

1. Place bets on the layout — big/small, totals, combinations, or triples.
2. Three dice are shaken and revealed.
3. All bets settle at once; a specific triple pays ×181.

## How a round is derived

Every Sic Bo round is derived from a server seed committed by SHA-256 hash before you bet, your client seed and a nonce. The open verifier implements the same derivation: [provably-fair-verifier](https://github.com/betkyo-open-labs/provably-fair-verifier) (also on npm as `betkyo-provably-fair-verifier`). The scheme is explained at [https://betkyo.com/en/fairness/](https://betkyo.com/en/fairness/).

## Odds and derivations

- [Sic Bo’s cheapest bet and its dearest: Big, Small and the triple tax](https://betkyo.com/en/blog/sic-bo-big-small-and-the-triple-tax/) — Three dice, fifty boxes on the layout, and a spread of house edges from under 3% to nearly 19%. Our engine prints every multiplier in a source comment, so the price of each box can be worked out exactly — and the whole edge on the two most-played boxes turns out to be six specific rolls.
- [Chō-han, priced: ×1.98 on even or odd, ×5.94 on doubles, and the 21 calls that hide an even bet](https://betkyo.com/en/blog/cho-han-odds-priced-1-98-on-even-or-odd-5-94-on-doubles-and-the-21-calls-that-hide-an-even-bet/) — Two dice have 36 ways to land, and every number in this game comes from counting them. Even and odd take 18 each, doubles take 6, and all three bets return exactly 99%. The dealer’s 21 traditional calls split twelve to nine in favour of even, and the bet is still dead level. Here is the count, the price, and what the doubles bet really costs in patience.
- [Chinchiro, priced: the dealer rolls first, the no-hand push, and the exact 2.616% edge](https://betkyo.com/en/blog/chinchiro-priced-the-dealer-rolls-first-and-the-push-that-makes-a-2-6-percent-edge/) — Our Chinchiro has no commission and no rounding — every payout is a whole multiple of the stake. So where does the house edge live? In who rolls first, in ties, and in one rule we changed from the street game: a dealer who fails to make a hand pushes instead of losing. Here is every probability, the return against each dealer point, and why that single rule is worth 12.5 points.
- [One nonce, many numbers: what the cursor counts](https://betkyo.com/en/blog/one-nonce-many-numbers-what-the-cursor-counts/) — A dice roll needs one random number. A bingo card and its 38 balls need sixty-three. A blackjack hand needs as many as the cards it deals. Every provably fair explainer stops at “server seed, client seed, nonce”, but the fourth input is where a whole round comes from, and it is the part you can read in our engine source.


## FAQ

**Can I try Sic Bo for free?**

Yes. Every Betkyo original can be played free with fun money — no account or deposit needed. Sign in only when you want to play with crypto.

**What is the biggest payout in Sic Bo?**

Calling a specific triple pays ×181.

**Is Sic Bo provably fair?**

Yes. Every Betkyo original commits to its randomness before you bet: a server seed fixed by its SHA-256 hash and mixed with your own client seed, or, for the shared-round games, a hash chain published in advance. The fairness page explains the exact scheme.


Guide on the site: [https://betkyo.com/en/guide/sic-bo/](https://betkyo.com/en/guide/sic-bo/)


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
