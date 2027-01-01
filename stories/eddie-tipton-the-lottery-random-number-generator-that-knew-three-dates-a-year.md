# Eddie Tipton: the lottery random number generator that knew three dates a year

_Source sheet. Written 2026-10-29. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/eddie-tipton-the-lottery-random-number-generator-that-knew-three-dates-a-year/)._

## The short version

Eddie Tipton was the **information security director of the Multi-State Lottery Association (MUSL)**, the body that ran the Hot Lotto draw for Iowa and other states, and he had helped write its random number generator. On **23 December 2010** he bought two Hot Lotto tickets at a Des Moines convenience store; on **29 December 2010** one of them won the **$14.3 million jackpot** (advertised at $16.5 million as an annuity). A New York lawyer tried to claim it for an anonymous Belize trust, **Hexham Investments**, an hour and fifty minutes before the ticket expired on 29 December 2011, and withdrew the claim in **January 2012** rather than say who had bought it. Prosecutors showed Tipton had entered the sealed draw room on **20 November 2010** to adjust the clock for daylight-saving time, that the camera there recorded **about one second per minute** that day, and that a self-deleting program could have been installed from a USB stick. Forensic examination of a sister generator in Wisconsin found extra code that, on **27 May, 23 November and 29 December**, if the date fell on a **Wednesday or Saturday** draw after **8 p.m.**, replaced the random draw with numbers Tipton could compute. Every jackpot tied to him, in **Colorado (2005), Wisconsin (2007), Kansas, Oklahoma (2011) and Iowa (2010)**, fell on 23 November or 29 December. He was convicted in **July 2015**, the conviction was vacated on appeal in June 2017, and that month he **pleaded guilty**, confessed to installing the code around 2005–2006, and was sentenced in **August 2017 to 25 years** with about **$2.2 million** in restitution. He was paroled in **July 2022**. Hot Lotto’s fair odds were **1 in 10,939,383**; for a player who knows the seed they are 1 in 1. The lesson is not that computers cannot be random. It is that a random number nobody outside the room can verify is only a promise, and the man who makes the promise can also keep the ticket.

## Figures

**The Iowa Hot Lotto case, in dates**

| DATE | EVENT |
| --- | --- |
| 20 November 2010 | Tipton enters MUSL’s sealed draw room to adjust the generator’s clock for daylight-saving time; the room camera is recording about one second per minute |
| 23 December 2010 | Two Hot Lotto tickets bought at a Des Moines QuikTrip, about 3:30 p.m. |
| 29 December 2010 | Draw: one ticket wins the jackpot, $14.3 million cash / $16.5 million annuity |
| 9 November – 29 December 2011 | Claims by a lawyer, then by the Belize-registered Hexham Investments Trust; the final attempt comes 1 h 50 min before expiry and is rejected |
| 26 January 2012 | Trustee Crawford Shaw withdraws the claim rather than name the buyer; the prize is forfeited |
| 15 January 2015 | Tipton arrested on two fraud counts after the tape and a colleague’s voice identification |
| 20 July 2015 | Convicted on both counts; sentenced in September to ten years, pending appeal |
| June 2017 | Iowa Supreme Court vacates the convictions (statute of limitations); the same month Tipton pleads guilty to ongoing criminal conduct and confesses to installing the code around 2005–2006 |
| 22 August 2017 | Sentenced to 25 years, the maximum; about $2.2 million in restitution to Colorado, Oklahoma, Wisconsin and Kansas |
| July 2022 | Paroled after five years |

_Dates from the Iowa case record as reported by the Des Moines Register, the Associated Press, The Daily Beast (7 July 2015) and CNN (22 August 2017). The Wikipedia summary of the case gives the cash value as $14.3 million and the advertised prize as $16.5 million; both figures appear in contemporary reporting._

**What the rigged generator did to the odds (calculation for this article)**

| SITUATION | JACKPOT ODDS PER TICKET | TICKETS TO COVER |
| --- | --- | --- |
| Hot Lotto, 5 of 39 plus 1 of 19, honest draw | 1 in 10,939,383 | 10,939,383 |
| Honest draw, 362 days of the year | 1 in 10,939,383 | 10,939,383 |
| 27 May, 23 November, 29 December on a Wednesday/Saturday after 8 p.m., author of the code | 1 in 1 | 1 (he bought 2) |
| Same dates, everyone else | 1 in 10,939,383 | 10,939,383 |

_C(39,5) × 19 = 575,757 × 19 = 10,939,383 for the matrix Hot Lotto used until May 2013. A player who can reproduce the generator’s state does not have better odds; he has the answer. The other 362 days were, as far as anyone has shown, honest, which is why the generator passed every audit it was given._


## Sources

- [The Daily Beast — M.L. Nestel, “Inside the Biggest Lottery Scam Ever” (7 July 2015): the QuikTrip purchase ($3.17 of hot dogs, two tickets, ~3:30 p.m.), the one-second-per-minute camera, the 20 November 2010 draw-room visit, the Hexham/“Hexam” claim 1 h 50 min before expiry, the January 2012 withdrawal](https://www.thedailybeast.com/inside-the-biggest-lottery-scam-ever)
- [CNN — “Ex-lottery worker who rigged winnings gets 25 years in prison” (22 August 2017): the sentence, the $2.2 million restitution split ($1.1 million Colorado, $644,000 Oklahoma, $391,000 Wisconsin, $30,000 Kansas), the June 2017 plea to ongoing criminal conduct over seven tickets in five states, the $14.3 million Iowa jackpot](https://www.newschannel5.com/news/national/ex-lottery-worker-who-rigged-winnings-gets-25-years-in-prison)
- [Associated Press via NBC26 — “Brother of jackpot rigger in massive lottery scandal arrested” (2016): the Wisconsin code segments, the $568,990 Colorado share of a $4.5 million jackpot, “each of the six were drawn on either November 23 or December 29th between 2005 and 2011”](https://www.nbc26.com/news/brother-of-jackpot-rigger-in-massive-lottery-scandal-arrested)
- [Wikipedia — “Hot Lotto fraud scandal” (summarising the Des Moines Register, AP, Ars Technica and State v. Tipton, 897 N.W.2d 653 (Iowa 2017)): the Wisconsin forensic finding (27 May, 23 November, 29 December; Wednesday/Saturday; after 8 p.m.), the per-state jackpots, the appeal, the 2017 confession, parole in July 2022, the Iowa Lottery’s April 2015 statement](https://en.wikipedia.org/wiki/Hot_Lotto_fraud_scandal)
- [Wikipedia — “Hot Lotto”: the 5-of-39 plus 1-of-19 matrix used until May 2013 and the Wednesday/Saturday draw schedule](https://en.wikipedia.org/wiki/Hot_Lotto)
- Betkyo engine source: _shared/seedApi.ts, _shared/demoLocal.ts, _shared/rng.ts (server seed commit, client seed, HMAC-SHA256 per round) and OriginalBaseDiceService.kt (9,999 results, ×1.98 at 50%, 1% edge)
- Calculation for this article: C(39,5) × 19 = 575,757 × 19 = 10,939,383

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
