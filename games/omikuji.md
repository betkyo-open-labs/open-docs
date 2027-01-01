# Omikuji

A shrine fortune slip you scratch open: match three symbols and the slip pays, up to ×100.
Omikuji is the fastest game on the floor — scratch, match, done — with every slip verifiable like any other round.

## How a round works

1. Set your bet and take a slip.
2. Scratch to reveal the symbols.
3. Match three of a kind to win — top matches pay up to ×100.

## How a round is derived

Every Omikuji round is derived from a server seed committed by SHA-256 hash before you bet, your client seed and a nonce. The open verifier implements the same derivation: [provably-fair-verifier](https://github.com/betkyo-open-labs/provably-fair-verifier) (also on npm as `betkyo-provably-fair-verifier`). The scheme is explained at [https://betkyo.com/en/fairness/](https://betkyo.com/en/fairness/).

## Odds and derivations

- [Omikuji, priced: six fortunes, a 30.9% hit rate, and the two-大吉 card that pays nothing](https://betkyo.com/en/blog/omikuji-priced-six-fortunes-a-30-9-percent-hit-rate-and-the-two-daikichi-card-that-pays-nothing/) — Nine cells, seven glyphs, three of a kind to win. The tier weights are integers in the engine, so every number here is exact: 大吉 is one card in a thousand, the ×1.5 末吉 pays more of the return than any other tier, and a losing card shows two 大吉 glyphs almost half the time — a near miss that is built into how the card is painted, not a sign of anything.
- [Amidakuji: the ladder lottery where no two lines collide, and why a hand-drawn one is not an even draw](https://betkyo.com/en/blog/amidakuji-the-ladder-lottery-why-no-two-lines-collide-and-how-many-rungs-make-it-fair/) — Draw a line per person, add some rungs, follow your line down. Japan has settled who pays and who goes first this way for centuries. Two facts about it are worth knowing: the rungs can never send two people to the same prize, and a ladder with only a handful of rungs is far from an even draw. With eight lines and eight rungs, the leftmost line ends under itself 48% of the time and reaches the far prize once in 137,257 sheets.
- [Designing Fukubukuro: the lucky bag that always pays something](https://betkyo.com/en/blog/designing-fukubukuro-the-lucky-bag-that-always-pays-something/) — Every New Year Japanese shops sell sealed bags at a fixed price and promise the contents are worth more. Our version keeps the sealed bag and drops the promise: every open pays something, but what it pays is a weighted draw you can read line by line. Two bags, fifteen items, one number from a committed seed. Here is the whole table and what it was tuned to do.


## FAQ

**Can I try Omikuji for free?**

Yes. Every Betkyo original can be played free with fun money — no account or deposit needed. Sign in only when you want to play with crypto.

**What is the best slip in Omikuji?**

Matching the top symbol three times pays ×100.

**Is Omikuji provably fair?**

Yes. Every Betkyo original commits to its randomness before you bet: a server seed fixed by its SHA-256 hash and mixed with your own client seed, or, for the shared-round games, a hash chain published in advance. The fairness page explains the exact scheme.


Guide on the site: [https://betkyo.com/en/guide/omikuji/](https://betkyo.com/en/guide/omikuji/)


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
