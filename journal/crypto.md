# Crypto — summaries

Short answers from the Betkyo Journal's Crypto category. Each entry is the article's own summary; the full derivation, tables and sources are on the linked page.

## [Freysa AI: 13.19 ETH won with message 482, by telling a bot that “approve” means “receive”](https://betkyo.com/en/blog/freysa-ai-2024-13-19-eth-won-with-message-482-by-telling-a-bot-that-approve-means-receive/)

_2027-01-01 · 7 min_

Freysa was a public game in which an AI guarded a pot of ETH and was told never to pay it out. On **28 November 2024**, message **482** got it to say yes. According to press reports, the message told the AI that “approve” was for money coming in, and then offered a gift. The pot was **13.19 ETH**, or **$47,316**, and the winning wallet had paid a single fee of **0.1226 ETH**, about $438. The AI did not send the coins itself: they moved **93 minutes later**, signed with three of six keys. All players together had paid in **17.42 ETH**. No code was broken, and the payout was the prize the project had promised.

## [CryptoPunks bug: 85 Punks bought for 1,927 ETH, and every coin went back to the buyer](https://betkyo.com/en/blog/cryptopunks-bug-2017-85-punks-bought-for-1927-eth-and-every-coin-went-back-to-the-buyer/)

_2026-12-31 · 6 min_

The first CryptoPunks contract went live on **9 June 2017** with a mistake in its market. When a Punk was sold, the contract wrote the **buyer’s** name where the seller’s belonged, so the buyer got the Punk and could also collect the payment. There were **96 sales**, and the sellers received **0 ETH** for them. One wallet made **85** of the purchases between 18 and 20 June. It paid in **1,927 ETH** and withdrew exactly the same amount, but never had more than **211.6 ETH** inside at one time. The makers created a second contract on **22 June**, undid all the sales and gave the Punks back to their sellers. That second contract is the CryptoPunks collection people know today.

## [God.Game hack, 2018: 243.89 ETH taken after a 0.01 ETH purchase](https://betkyo.com/en/blog/god-game-hack-2018-243-89-eth-taken-after-a-0-01-eth-purchase/)

_2026-12-29 · 7 min_

God.Game was an Ethereum game in which token holders shared the fees of later buyers. On **20 August 2018** one wallet bought tokens for **0.01 ETH**. Fifty-two minutes later **243.89 ETH**, about **$66,900**, left the pot in a single withdrawal. In between, the game had made a bookkeeping mistake: it still held a note saying “already paid **0.000859 ETH**” for tokens that had moved on. Zero earned minus that note is slightly less than zero, and the game read the result as about **6 followed by 39 zeros** ETH. That number was used to create **30 billion** new tokens, and selling **0.9** of one was enough to claim almost the whole pot.

## [EOS.WIN, 2018: 9,175 EOS won in 43 seconds by picking a place in line](https://betkyo.com/en/blog/eos-win-hack-2018-9175-eos-won-in-43-seconds-by-picking-a-place-in-line/)

_2026-12-26 · 7 min_

EOS.WIN ran a dice game on the EOS blockchain. On **11 November 2018** one account won **9,175 EOS** from it after stakes, about **$49,700**, with ten bets in **43 seconds**. Each roll was worked out from public facts, and one of them was a counter that went up with every settled bet, so the number you got depended on **your place in line**. The account sent **five small helper bets** ahead of its own and let through only as many as it needed. In all 33 rounds played this way it won **19**, where fair dice give about 7. In every one of those 19 wins, the number of helpers let through was the smallest that gave a winning roll. A widely quoted figure of 20,000 EOS does not match the dice game’s records.

## [EOS MAX, 2018: 54,448 EOS won by a player who had already seen the dice](https://betkyo.com/en/blog/eos-max-hack-2018-54448-eos-won-by-a-player-who-had-already-seen-the-dice/)

_2026-12-24 · 6 min_

EOS MAX was a dice game on the EOS blockchain with rolls from 1 to 100. On **18 December 2018** one account won **54,448 EOS** from it after stakes, about **$140,000** at that day’s prices. In the main run it won **54 of 61** bets where fair dice give about 20, and in **20** of them the roll landed **exactly one below** the line it had picked. The roll was worked out from the account name, a bet counter and the stake. The line was **not** part of it. So the same stake at the same count always gave the same roll, whatever number you picked. Reports from that week say bets could be undone before they were final. Look once, let the bet vanish, then place it again with the line just above the answer.

## [TronWow, 2019: 2.14 million TRX won by betting on numbers the dice did not have](https://betkyo.com/en/blog/tronwow-hack-2019-2-14-million-trx-won-by-betting-on-numbers-the-dice-did-not-have/)

_2026-12-23 · 6 min_

TronWow was a dice game on the TRON blockchain with rolls from 1 to 100. On **10 April 2019** one account placed **1,132** bets of 20 TRX that the roll would fall **outside 155 and 255**. Every roll from 1 to 100 does, so the bet could not lose, but the game priced it as if only **one** number could win and paid **97 times** the stake. All **1,117** of those bets that were settled won, 1,115 of them in under twelve minutes. After stakes the account was **2,144,674 TRX** ahead, about **$65,000** at the time. The attack is listed as a “random number attack”. We recomputed 6,494 rolls from the chain and found nothing wrong with them.

## [EOSCast, 2018: 63,014 EOS paid out in seven minutes for 12 bets that never sent a coin](https://betkyo.com/en/blog/eoscast-hack-2018-63014-eos-paid-out-in-7-minutes-for-12-bets-that-never-sent-a-coin/)

_2026-12-22 · 7 min_

EOSCast was a one-draw-a-minute betting game on the EOS blockchain. On **30 October 2018** the account `refundwallet` first tried to bet with a token of its own that was also called “EOS”; the game ignored all **8** tries. Then it called the game’s own deposit function directly, **12 times**, claiming stakes of **55,200 EOS** without sending any coin. The game booked all 12 as paid: 9 won, 3 lost, and it paid out **63,014.1 real EOS** in under seven minutes, about **$323,000** and **87.7%** of everything it held. The draws themselves were fair. The attacker did not need to know the result, because a lost bet cost nothing. The often-quoted **70,000** and **72,912 EOS** do not match the chain.

## [Rubixi, 2016: the Ethereum pyramid anyone could own, 156 changes of owner, and the 660 ETH nobody got back](https://betkyo.com/en/blog/rubixi-hack-2016-the-ethereum-pyramid-anyone-could-own-and-the-660-eth-nobody-got-back/)

_2026-12-21, revised 2027-01-01 · 7 min_

**Rubixi** was a “doubler” game on Ethereum, launched on **14 March 2016**: send at least 1 ETH, join a queue, and get paid **1.2× to 3×** back out of later deposits, minus a **10%** fee. Its setup function had a different name from the contract, so it never ran and stayed a public function that made **whoever called it the owner**. For 49 hours nobody owned the contract; then the **creator’s own address** called it and took **90.29 ETH** in fees. From **2 April** outsiders fought over the button and took **21.96 ETH**. In all, **1,367.10 ETH** came in; **113 of 150** deposits, **659.70 ETH**, were never paid back, and nobody who joined after the second day was paid at all. The button is still being pressed: **156** owner changes up to **7 December 2026**.

## [DEOSGames, 2018: a contract that refused to lose, 30 wins out of 30, and 4,383 EOS](https://betkyo.com/en/blog/deosgames-hack-2018-4383-eos-won-by-a-contract-that-refused-to-lose/)

_2026-12-20 · 7 min_

DEOSGames ran a dice game on EOS. At **13:20 UTC on 9 September 2018** the account `runningsnail`, one day old, installed a small contract; four minutes later it started betting. Every bet it got a result for, **30 out of 30**, was a win, including **24 jackpots of 197 EOS** on 10 EOS bets. The reason is on the chain: the house paid the bet and told the player the result in one transaction, and the player’s contract made that transaction fail whenever the result said **LOST**, so on EOS the whole settlement was undone. Net take: **4,383.46 EOS**, about **$22,200–22,500**. The widely quoted **4,728 EOS** is the 24 jackpots alone, and the **339 EOS deposit** does not appear on the chain.

## [Last Winner, 2018: a predictable airdrop, two jackpots won behind full blocks, and 15,166 ETH](https://betkyo.com/en/blog/last-winner-hack-2018-15166-eth-from-a-predictable-airdrop-and-two-jackpots-won-behind-full-blocks/)

_2026-12-18 · 9 min_

Last Winner was a closed-source FoMo3D copy launched on Ethereum on **6 August 2018**. Five accounts, grouped by the security firms SECBIT and AnChain.ai, took money from it two ways. Its **airdrop** drew from numbers anyone could compute before buying, so their contracts bought only when the draw would pay: **21,201 buys, every one ahead**, **3,940.56 ETH** net. The **jackpot** for the last buyer went to one of the five accounts in rounds **1, 2, 5 and 8**, **12,587.22 ETH** in all; in rounds 1 and 2 the block or blocks after its winning buy were about **97–98% filled** by accounts the group had funded. Net after gas: **15,165.52 ETH**, about **$4.7 million**. The widely quoted **12,948 ETH** is round 1 only, counted before stakes and gas.

## [King of the Ether Throne, 2016: the game where the crown changed hands but 98 ETH of payments bounced](https://betkyo.com/en/blog/king-of-the-ether-throne-2016-98-eth-that-bounced-because-the-throne-paid-with-2300-gas/)

_2026-12-17 · 7 min_

King of the Ether Throne launched on Ethereum on **6 February 2016**. Paying the claim price made you monarch; your payment, less 1%, went to the monarch you deposed, and the price rose by 50%. When the deposed monarch held their ether in a **contract wallet**, the game’s payment arrived with only **2,300 gas**, the wallet ran out and refused it, and the game carried on as if it had paid. Three payments bounced: **42.273, 7.77 and 48 ETH, 98.043 ETH** in all (the post-mortem’s timeline says 98.5). On **19 February** the developer swept the contract and sent all three back by hand, about **$465** at that day’s price.

## [EOSPlay, 2019: the dice game that rolled from a future block, and the attacker who made the blocks empty](https://betkyo.com/en/blog/eosplay-hack-2019-28786-eos-won-by-renting-the-network-and-emptying-the-blocks/)

_2026-12-17 · 9 min_

EOSPlay was a dice game on the EOS blockchain that took each roll from the ID of the block **ten blocks after the bet**. On **13 September 2019** (18:47–19:45 UTC) an account named `mumachayinmm` rented about **300 EOS** of network capacity, jammed the chain with throw-away work and played **174 rounds**. When a result block came out empty, its ID could be known in advance: in those **48 rounds the attacker won 44**. Over all 162 settled rounds it won **101 (62.3%)**, not “every roll”. The chain gives the net take from the game as **28,785.8441 EOS, about $107,000**. The “30,000 EOS” in every headline matches one round-number transfer the attacker made to its own second account 42 seconds after the last payout.

## [GovernMental, 2016: a 1,098 ETH jackpot nobody could pay for 52 days, and the 490-name list that cost more gas than a block](https://betkyo.com/en/blog/governmental-2016-a-1098-eth-jackpot-nobody-could-pay-for-52-days-and-the-490-name-list-that-cost-more-gas-than-a-block/)

_2026-12-13 · 6 min_

**GovernMental** was an Ethereum game in which lenders put in at least 1 ETH and were promised 110% back from later lenders. If nobody lent for **12 hours**, the last lender won the jackpot. The last loan came on **25 April 2016**; the payout first had to wipe a list of **490 lenders**, which needed more gas than the block limit of **4,712,388**. Every claim failed for **52 days**, until the limit rose and a claim went through on **17 June 2016**: **1,098.6932 ETH** to the last lender. The **237** lenders still waiting, owed **396.2464 ETH**, got nothing.

## [The EOSBet hacks, 2018: a dice house robbed twice in 31 days, by a bet it never received and a receipt that was not its own](https://betkyo.com/en/blog/eosbet-hack-2018-187272-eos-lost-to-a-fake-bet-and-a-forged-receipt-31-days-apart/)

_2026-12-12 · 10 min_

EOSBet, a dice game on the EOS blockchain, was hacked twice in 2018. On **14 September** an account called the casino’s own `transfer` action directly, placing **39 bets worth 38,101 EOS without sending any EOS**; winning bets were paid for real, **44,427.4302 EOS** in all. On **15 October**, 31 days later, a second attacker moved real EOS between two of his own accounts and forwarded the receipts to the casino, which never checked that it was the recipient: **142,845 EOS** left its hot wallet, by EOSBet’s own figure. The widely quoted “65,000 EOS” is three of the attacker’s exchange deposits, not the loss. Total: **187,272 EOS**, about **$977,000** at the prices of those hours.

## [The SmartBillions hack, 2017: a lottery dared hackers with 1,500 ETH and lost 400 to a hash cache that was 99% empty](https://betkyo.com/en/blog/smartbillions-hack-2017-400-eth-won-by-waiting-out-256-blocks-and-the-hash-cache-that-was-99-percent-empty/)

_2026-12-11 · 9 min_

On **4–5 October 2017** two addresses each took **200 ETH** from **SmartBillions**, an Ethereum lottery that had deposited **1,500 ETH** as a public “hack us” prize. An Ethereum contract can read only the last **256** block hashes, so for older tickets the lottery looked up the result in its own cache of past hashes. That cache was filled only when someone played, ten blocks at a time, and **99.3%** of it had never been written. An empty entry decoded as `000000`, so a **0.01 ETH** bet on `000001`, claimed after 256 blocks, matched five of six digits and paid **20,000×**. The owner withdrew the other **1,100 ETH** 13.5 minutes after the second win. Players received **400.43 ETH**, about **$117,000**.

## [The PoWH hack, 2018: 866 ETH paid out for 100 tokens that did not exist, and the 0 − 1 underflow behind it](https://betkyo.com/en/blog/powh-hack-2018-866-eth-drained-by-selling-100-tokens-that-did-not-exist-the-0-minus-1-underflow/)

_2026-12-10 · 9 min_

On **1 February 2018** an Ethereum token called **Proof of Weak Hands (POWH)**, launched from 4chan’s /biz/ board as an openly declared pyramid scheme, paid **866.116049 ETH** (about **$889,000** at that day’s price) to one address. Its `transferFrom` checked the owner’s balance but `sell` debited the caller, so a caller holding nothing went from **0 to 0 − 1 = 2^256 − 1** tokens. Selling **100 tokens** when only **9.496** existed then wrapped the supply, the price formula subtracted zero, and the sale was worth the **entire reserve**. It took **10 minutes 39 seconds** and about 0.014 ETH of gas. The drained contract was PoWH Coin; **PoWH3D**, the rewrite launched 24 days later without that function, was not drained.

## [Just-Dice, 2013–2014: the Bitcoin dice site where players were the house, a 63,000 BTC bankroll, and the Kelly math behind its 0.5% cap](https://betkyo.com/en/blog/just-dice-2013-the-bitcoin-dice-site-where-players-were-the-house-a-63000-btc-bankroll-and-the-kelly-math-of-its-cap/)

_2026-12-09 · 11 min_

Just-Dice went live on **20 June 2013**: a Bitcoin dice game with a **1% house edge** (a 50% roll paid 1.98×) and one new idea, a “Be the Bank!” tab where any player could move coins into the house bankroll and take a pro-rata share of every bet, win or lose. Within a week investors had put in over **9,000 BTC**; the highest weekly total the operator published was **63,000.11 BTC**, on 13 October 2013. A player’s profit on one bet was capped at **1%** of the bankroll at launch and **0.5%** by October 2013. That 1% is exactly the Kelly fraction for the house at every win chance, so the cut was a move to half Kelly, which lowers the chance of the bankroll ever halving under max bets from about **50%** to about **12.5%**. The edge was real and still not enough on its own: in one September 2013 weekend a whale called Nakowa won close to **11,000 BTC**, and the site went from about 7,000 BTC of profit to about 2,000 BTC in the red. Just-Dice stopped taking bitcoin bets on **23 June 2014**, citing Canada’s new rules (calculations for this article).

## [SatoshiDice, 2012–2013: the dice game that was half of Bitcoin’s traffic, a 1.9% edge, and the 126,315 BTC sale](https://betkyo.com/en/blog/satoshidice-2012-the-dice-game-that-was-half-of-bitcoin-a-1-9-percent-edge-and-the-126315-btc-sale/)

_2026-12-05 · 10 min_

SatoshiDice was announced on **24 April 2012**. You bet by sending bitcoin to one of its `1dice…` addresses; each address stood for a target out of **65,536**, and the site answered every bet with a transaction, a payout or a tiny loss notice. Because every bet made two transactions, it was **around half of all Bitcoin transactions**, at times about **60%** (operator, Fistful of Bitcoins, Federal Reserve). From August 2012 the posted edge was **1.9%**, but a flat **0.0005 BTC** came off every payout, so a 0.01 BTC bet on the 50% address actually returned **95.35%**. On the operator’s own figures (5,246 BTC wagered a day) it made about 78 BTC a day, and in **July 2013** the business sold for **126,315 BTC**, about $11.5 million (calculations for this article).

## [What the withdraw window checks before it sends](https://betkyo.com/en/blog/what-the-withdraw-window-checks-before-it-sends/)

_2026-09-11, revised 2026-12-28 · 7 min_

A withdrawal here takes two steps. In the **form** the window checks that the **address** has the shape the chosen network uses, that the **amount** is no more than your **balance** and at least the coin’s **minimum withdrawal**, and that a **tag or memo**, if you give one, fits the chain. The **network fee is taken out of the amount** you withdraw, and the form shows what is left as **You receive**. Then a **review step** prints the network, the whole address, the tag, the amount, the fee and what you receive once more. If you have turned on **two-factor sign-in**, that is where the **six-digit code** goes. Only **Confirm withdrawal** sends the request, and the server checks it again. None of this can tell whose address it is, which is why [the address article](https://betkyo.com/en/blog/address-poisoning-the-wrong-address-is-already-in-your-history/) exists.

## [Dust: the balance you cannot withdraw, and why it exists](https://betkyo.com/en/blog/dust-the-balance-you-cannot-withdraw-and-why-it-exists/)

_2026-09-11, revised 2026-12-26 · 7 min_

**Dust** is a balance so small that the network fee to move it would cost as much as, or more than, the balance itself. It exists because a blockchain charges for the act of writing a transaction, not for the amount written: on Bitcoin the fee depends on the size of the transaction in bytes, on Ethereum on the gas it uses, and neither knows or cares whether the value inside is a cent or a million. Dust accumulates from rounding, from fees that leave a remainder, from partial withdrawals, and occasionally from strangers, since a tiny unsolicited transfer is the classic first move of [an address-poisoning scam](https://betkyo.com/en/blog/address-poisoning-the-wrong-address-is-already-in-your-history/). Bitcoin nodes will refuse to relay an output below a dust threshold at all, a few hundred satoshis by default. The withdraw window on this site holds a **minimum withdrawal per coin**, stored in the coin’s smallest unit alongside its fee and shown converted to normal units, and a request below it is refused before it is sent. The minimum is not there to keep your money. It is there because a withdrawal smaller than its own fee is a transaction that spends your balance on the network and delivers nothing.

## [Address poisoning: the wrong address is already in your history](https://betkyo.com/en/blog/address-poisoning-the-wrong-address-is-already-in-your-history/)

_2026-09-11, revised 2026-12-26 · 7 min_

**Address poisoning** is a scam that plants a look-alike address in your transaction history so that you copy it by mistake. The attacker generates a wallet address whose **first and last few characters match** an address you use often, then sends you a tiny or zero-value transfer from it. The next time you scroll your history for “the address I always send to” and copy it, you copy the attacker’s, and the transfer is final. In **May 2024** a wallet sent **1,155 WBTC**, about seventy million dollars, to a poisoned address in one transaction; the funds were later returned after negotiation, which almost never happens. The defence is a rule, not a tool: **never copy a receiving address from history.** On this site the deposit address is fetched from the wallet service when you open the deposit window, shown with a copy button that writes the exact string and a QR code that encodes it; a destination tag, where a coin needs one, has its own copy button. Copy from there, check more than the ends, and send a small test when the amount is large.

## [When a stablecoin loses the peg: what a casino balance is actually made of](https://betkyo.com/en/blog/when-a-stablecoin-loses-the-peg/)

_2026-09-05 · 9 min_

A **stablecoin** is a token whose issuer promises it can be redeemed for one unit of a currency, usually the US dollar. The promise is not the price: the price is whatever the market pays, and it has broken several times. **TerraUSD (UST)** fell from $1 to under $0.10 in the second week of **May 2022** and never came back. **USD Coin (USDC)** traded as low as about **$0.87** on **11 March 2023** after its issuer disclosed $3.3 billion stuck in the failed Silicon Valley Bank, then recovered within two days. **DAI**, mostly backed by USDC at the time, fell with it. On this site a balance is stored as a **count of coin units** at each coin’s own precision — six decimals for USDT — and the fiat line under it is that count **multiplied by a price map the server sends**; the client code says fiat is “a DISPLAY currency only”. When the price of the coin you hold moves, the number of coins you hold does not, and neither does the size of your bets in coin. What moves is what those coins buy.

## [What a confirmation is, and why your deposit waits for several](https://betkyo.com/en/blog/what-a-confirmation-is/)

_2026-09-01, revised 2026-12-26 · 8 min_

A **confirmation** is one block, counted from the block that contains your transaction: that block is the first confirmation, and every block built on top of it adds one. Zero confirmations means the network has seen the transaction; it has not yet agreed on it. Each further block makes reversing it exponentially harder — in the Bitcoin whitepaper’s own calculation, an attacker with 10% of the network has a **20% chance of undoing a one-confirmation transaction and about 0.02% after six**, which is where the “six confirmations” convention comes from. A casino waits before crediting because a deposit that is credited, wagered and then reversed is money the house has already paid out. **The required count is set per coin and printed on the deposit screen next to the address.**

## [Right coin, wrong network: how a deposit goes missing](https://betkyo.com/en/blog/right-coin-wrong-network/)

_2026-09-01, revised 2026-12-26 · 8 min_

A token like USDT is not one asset. It is a separate asset on every chain it exists on — TRON, Ethereum, Polygon and others — and a deposit address is valid on **exactly one** of them. Send the Ethereum version to an address that is only being watched on TRON and the coins arrive on a chain nobody is looking at. Some mistakes protect themselves: a TRON address begins with **T**, a Bitcoin address with **1, 3 or bc1**, and a wallet will refuse to send across formats. The dangerous case is the one that looks right — **Ethereum, Polygon and other EVM chains all use the same 0x address**, so a transfer on the wrong one goes through without complaint. This wallet asks you to choose the network **before** it issues an address, and some coins (XRP) need a **destination tag** as well as an address.

## [Where the money sits: hot wallets, cold storage and what “proof of reserves” proves](https://betkyo.com/en/blog/where-the-money-sits/)

_2026-08-07, revised 2026-11-06 · 8 min_

A deposit moves coins into someone else’s custody — you now hold a **claim**, not the coins. Operators split holdings into a small **hot wallet** for withdrawals and a large **cold** reserve kept offline, because online keys are the ones that get stolen. **Proof of reserves** shows a venue controls certain assets at a point in time; it does **not** show what it owes, so reserves without a matching liability attestation prove much less than they appear to. The reliable player-side defence is simply not leaving more on any platform than you intend to play with.

## [Where a crypto price comes from: there is no such thing as “the” price](https://betkyo.com/en/blog/where-a-crypto-price-comes-from/)

_2026-08-07 · 8 min_

No single exchange owns the price of a crypto asset — each has its own order book, and they disagree constantly. A **price oracle** aggregates many venues into one published number, usually by taking a **volume-weighted median** rather than an average, because a median cannot be dragged by one broken or manipulated venue. The number that matters for a settled bet is not “the market price” but **which published feed the settlement reads**, and that is a question you should be able to ask any venue.

## [Paying the network, not the house: a player’s guide to crypto fees](https://betkyo.com/en/blog/crypto-fees-for-players/)

_2026-07-24, revised 2026-11-06 · 8 min_

Crypto fees are paid to **the network’s miners or validators, not to the casino** — they are the cost of writing to a public ledger. The three habits that minimize them: **pick the cheap rail for the asset** (the same stablecoin can differ enormously between networks), **avoid peak congestion** (fees are an auction), and **withdraw in fewer, larger moves** rather than many small ones. Whatever the network charges, it should be shown to you before you confirm — here, it is.



---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
