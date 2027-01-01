# The auditor was the attack: Ronald Harris and the slot machine he was paid to check

_Source sheet. Written 2026-08-28, revised 2026-11-21. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/ronald-harris-slot-machine-scandal/)._

## The short version

**Ronald Dale Harris** was a computer engineer at the Nevada Gaming Control Board whose job was detecting software built to cheat at slot machines. In 1993 and 1994 he used that access to plant a routine in slot machines that paid out on a **specific sequence of coins**, and by late 1994 he had a program that predicted the results of keno and video poker games without touching them. He and **Reid E. McNeal** were charged on **15 January 1995** after attempting to collect a **$100,000** keno jackpot at Bally’s Park Place in Atlantic City. The case is the clearest demonstration of why “a trusted expert inspected it” is a weaker guarantee than a proof anyone can check.

## Figures

**The same man, two different failures of the same trust model**

|  | THE COIN-SEQUENCE BACKDOOR | THE KENO PREDICTOR |
| --- | --- | --- |
| What changed | The program on the machine | Nothing |
| What an inspection would find | The altered code — if someone re-read it | Nothing to find; the machine was compliant |
| Why it worked | The inspector was the attacker | The output was predictable to anyone who knew the algorithm |
| The fix it implies | Do not rely on one trusted reader | Do not rely on the method staying secret |

**The public record**

| DATE | EVENT |
| --- | --- |
| 1993–1994 | Three associates collect rigged slot jackpots in Reno, Lake Tahoe and Las Vegas |
| December 1994 | The predictor wins $10,000 from a Las Vegas keno machine |
| 15 January 1995 | Harris and McNeal charged in New Jersey over the $100,000 keno jackpot attempt |
| 21 June 1995 | New Jersey excludes Harris (final order) and issues a preliminary order against McNeal |
| 9 August 1996 | Harris pleads guilty in Reno to four counts of slot cheating |
| 20 February 1997 | Nevada adds Harris to its list of excluded persons (the black book) |
| 5 November 1997 | The New Jersey exclusion order against McNeal is made final |
| January 1998 | A Reno judge sentences Harris to seven years for racketeering |

_Harris had pleaded guilty to racketeering in place of the four cheating counts; the maximum was 20 years. He remains on Nevada’s list of excluded persons, which bars him from entering casinos in the state._


## Sources

- [New Jersey Division of Gaming Enforcement — exclusion order for Reid E. McNeal, docket 95-0240-EL (charges of 15 January 1995, the $100,000 Bally’s Park Place keno attempt, Harris’s role)](https://www.nj.gov/oag/ge/exclusion/mcneal_reid.pdf)
- [New Jersey Division of Gaming Enforcement — exclusion record for Ronald D. Harris, docket 95-0239-EL (occupation, charges, final order of 21 June 1995)](https://www.nj.gov/oag/ge/exclusion/harris_ronalddale.html)
- [Las Vegas Sun, 14 June 1996 — the indictment: the altered slot-testing program, the coin sequence, the three associates, the Reno and Lake Tahoe jackpots](https://lasvegassun.com/news/1996/jun/14/former-control-board-agent-indicted-for-cheating-c/)
- [Las Vegas Sun, 10 August 1996 — guilty plea to four cheating counts; agents’ laptops installed the program](https://lasvegassun.com/news/1996/aug/10/ex-control-board-agent-pleads-guilty-to-cheating/)
- [Las Vegas Sun, 9 January 1998 — seven-year sentence, at least $42,000 in jackpots, the keno predictor and the Atlantic City arrest](https://lasvegassun.com/news/1998/jan/09/slot-cheater-receives-seven-year-prison-term/)
- [Nevada Gaming Control Board — excluded person: Ronald Dale Harris (date of exclusion 20 February 1997)](https://www.gaming.nv.gov/divisions/enforcement-division/excluded-persons-and-most-wanted/ronald-dale-harris/)
- Auguste Kerckhoffs, “La cryptographie militaire” (1883) — the principle that a system must stay secure with everything but the key made public

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
