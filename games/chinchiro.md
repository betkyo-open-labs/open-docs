# Chinchiro

The izakaya dice duel: three dice against the dealer, best combination wins, top hands pay up to ×6.
Chinchiro ranks rolls the traditional way — special triples and straights beat simple points — and settles head-to-head against the house.

## How a round works

1. Set your bet amount.
2. Roll three dice; the game reads your best combination automatically.
3. The dealer rolls against you — the stronger hand takes the round, with top combinations paying up to ×6.

## How a round is derived

Every Chinchiro round is derived from a server seed committed by SHA-256 hash before you bet, your client seed and a nonce. The open verifier implements the same derivation: [provably-fair-verifier](https://github.com/betkyo-open-labs/provably-fair-verifier) (also on npm as `betkyo-provably-fair-verifier`). The scheme is explained at [https://betkyo.com/en/fairness/](https://betkyo.com/en/fairness/).

## Odds and derivations

- [Chinchiro, priced: the dealer rolls first, the no-hand push, and the exact 2.616% edge](https://betkyo.com/en/blog/chinchiro-priced-the-dealer-rolls-first-and-the-push-that-makes-a-2-6-percent-edge/) — Our Chinchiro has no commission and no rounding — every payout is a whole multiple of the stake. So where does the house edge live? In who rolls first, in ties, and in one rule we changed from the street game: a dealer who fails to make a hand pushes instead of losing. Here is every probability, the return against each dealer point, and why that single rule is worth 12.5 points.
- [Chō-han, priced: ×1.98 on even or odd, ×5.94 on doubles, and the 21 calls that hide an even bet](https://betkyo.com/en/blog/cho-han-odds-priced-1-98-on-even-or-odd-5-94-on-doubles-and-the-21-calls-that-hide-an-even-bet/) — Two dice have 36 ways to land, and every number in this game comes from counting them. Even and odd take 18 each, doubles take 6, and all three bets return exactly 99%. The dealer’s 21 traditional calls split twelve to nine in favour of even, and the bet is still dead level. Here is the count, the price, and what the doubles bet really costs in patience.
- [Sic Bo’s cheapest bet and its dearest: Big, Small and the triple tax](https://betkyo.com/en/blog/sic-bo-big-small-and-the-triple-tax/) — Three dice, fifty boxes on the layout, and a spread of house edges from under 3% to nearly 19%. Our engine prints every multiplier in a source comment, so the price of each box can be worked out exactly — and the whole edge on the two most-played boxes turns out to be six specific rolls.
- [How a casino round is derived: a step-by-step walkthrough](https://betkyo.com/en/blog/verify-a-casino-round/) — What “provably fair” actually promises, the commit-reveal scheme behind it, and how one of your own rounds is derived step by step — plus what verification deliberately does not claim.


## FAQ

**Can I try Chinchiro for free?**

Yes. Every Betkyo original can be played free with fun money — no account or deposit needed. Sign in only when you want to play with crypto.

**What is the top payout in Chinchiro?**

The strongest combinations pay up to ×6.

**Is Chinchiro provably fair?**

Yes. Every Betkyo original commits to its randomness before you bet: a server seed fixed by its SHA-256 hash and mixed with your own client seed, or, for the shared-round games, a hash chain published in advance. The fairness page explains the exact scheme.


Guide on the site: [https://betkyo.com/en/guide/chinchiro/](https://betkyo.com/en/guide/chinchiro/)


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
