# CS:GO Lotto: the owners on camera, an 8% cut, and why a winning clip proves nothing about the odds

_Source sheet. Written 2026-12-07. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/csgo-lotto-2016-the-owners-on-camera-the-8-percent-cut-and-why-a-winning-clip-proves-nothing-about-the-odds/)._

## The short version

CS:GO Lotto let players stake Counter-Strike weapon skins in pools; one depositor, drawn at random with a chance equal to their share, took the pool less a fee of up to **8%**. The FTC says two YouTubers, its president and vice president, each owning **42.5%**, posted at least **20 videos** of themselves gambling on it without disclosing that, gambling with skins the company supplied, while paid influencers got **$2,500 to $55,000** each. The final order (November 2017) required disclosure and monitoring; they neither admitted nor denied the allegations, and there was no fine. The arithmetic: every entry loses **8%** on average, and a channel that films 30 long-shot tries has a **63.6%** chance of a big winning clip while expecting to lose money (calculations for this article).

## Figures

**What the endorsement payments were worth in fee terms (calculation for this article)**

| Payment | Equals the 8% fee on |
| --- | --- |
| $2,500 | $31,250 of player wagers |
| $55,000 | $687,500 of player wagers |

_Gross fee, not profit; the record does not say how much betting the influencers brought in._

**A channel that films long-shot entries like that one (calculation for this article)**

| Tries filmed | Chance of at least one big win to post | Expected cost of the tries |
| --- | --- | --- |
| 10 | 28.6% | $127 |
| 30 | 63.6% | $381 |
| 60 | 86.7% | $763 |


## Sources

- [FTC complaint, In the Matter of CSGOLotto, Inc., Trevor Martin and Thomas Cassell (archived)](https://web.archive.org/web/20180124163613/https://www.ftc.gov/system/files/documents/cases/1623184_c-_csgolotto_complaint.pdf)
- [FTC press release, 7 September 2017 — first complaint against individual influencers (archived)](https://web.archive.org/web/20170908155503/https://www.ftc.gov/news-events/press-releases/2017/09/csgo-lotto-owners-settle-ftcs-first-ever-complaint-against)
- [FTC decision and order, 28 November 2017 (archived)](https://web.archive.org/web/20180124163612/https://www.ftc.gov/system/files/documents/cases/1623184_c-_csgolotto_decision_and_order.pdf)
- [csgolotto.com, “How it works” (archived July 2016)](https://web.archive.org/web/20160706010215/https://csgolotto.com/how-it-works)
- csgolotto.com round history, ten rounds (archived February 2016; not linked here because it lists players’ account names)
- [Valve statement on skin-gambling sites, 13 July 2016](https://store.steampowered.com/news/22883)
- Betkyo engine source: _shared/seedApi.ts and _shared/demoLocal.ts (seed pair, hash shown before play, the derivation) and OriginalBaseDiceService.kt (the dice mapping and edge)
- Calculation for this article: the house share in the archived rounds, expected value per entry, fee-equivalent wagers, winning-clip chances and costs, the 30× bound

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
