# King of the Ether Throne, 2016: the game where the crown changed hands but 98 ETH of payments bounced

_Source sheet. Written 2026-12-17. The full article, with the reasoning, is in the [Betkyo Journal](https://betkyo.com/en/blog/king-of-the-ether-throne-2016-98-eth-that-bounced-because-the-throne-paid-with-2300-gas/)._

## The short version

King of the Ether Throne launched on Ethereum on **6 February 2016**. Paying the claim price made you monarch; your payment, less 1%, went to the monarch you deposed, and the price rose by 50%. When the deposed monarch held their ether in a **contract wallet**, the game’s payment arrived with only **2,300 gas**, the wallet ran out and refused it, and the game carried on as if it had paid. Three payments bounced: **42.273, 7.77 and 48 ETH, 98.043 ETH** in all (the post-mortem’s timeline says 98.5). On **19 February** the developer swept the contract and sent all three back by hand, about **$465** at that day’s price.

## Figures

**Payments the game sent to contract wallets and that came back (chain and post-mortem)**

| Block, 2016 UTC | Owed to | ETH | Why it was owed |
| --- | --- | --- | --- |
| 964881, 6 Feb 23:50 | a wallet that paid too little | 7.77 | refund |
| 967395, 7 Feb 11:58 | the deposed monarch | 42.273 | compensation |
| 969205, 7 Feb 20:22 | a wallet that paid too much | 48 | refund |

_Total 98.043 ETH. The 48 ETH came from a claim of 144 ETH when the price was 96: the next price, sent one step early._

## Not known, or our own estimate

Sentences from the article to keep in mind when you retell it.

- The developer’s list of causes is plain about it: he did not know the payment carried only 2,300 gas, nor that one part of a transaction could fail without the rest failing with it.

## Sources

- [King of the Ether Throne, “Post-Mortem Investigation (Feb 2016)”](https://www.kingoftheether.com/postmortem.html)
- [The contract 0xb336…54d0 on Blockscout: transactions and balance history](https://eth.blockscout.com/address/0xb336a86e2feb1e87a328fcb7dd4d04de3df254d0)
- [Block 967395: the 42.7 ETH claim whose 42.273 ETH payment bounced](https://eth.blockscout.com/tx/0x6d41b1d3e9b01efc0cc63b5c7ee162bccffe5af00fba3940850b09bfcbee0c9e)
- [Block 968739: the 96 ETH claim sent with 90,000 gas](https://eth.blockscout.com/tx/0x72d6a76f5098eb7eb92b5802b35366ad9d17533fc78a426a8ba8382907f53e77)
- [Block 1029675: the sweep of 101.30877 ETH](https://eth.blockscout.com/tx/0x61674b7648f410056fed0154e685d6166567fabe8436838bd693a9a935e8668c)
- [Block 1029687: the 42.273 ETH refund (the 7.77 and 48 ETH refunds follow in blocks 1029722 and 1029733)](https://eth.blockscout.com/tx/0xb29f1cb2f487ed33ebed5c42386c60ac12837def628f4fdba8e9a7160bb4769a)
- [Calculation for this article: the refund total, the commission kept, the dollar value at the 19 February 2016 close, and the price after seventeen 50% steps](https://betkyo.com/en/blog/how-the-journal-verifies-a-number-methodology/)

## Using this sheet

CC BY 4.0: reuse and adapt it, also commercially, with credit to "Betkyo Open Labs, open-docs" and a link to this page. Open the sources yourself before you publish. Some figures are our own calculation; the article linked at the top shows how we got them.


---

_Part of [Betkyo Open Labs](https://github.com/betkyo-open-labs). Written by an AI system from the articles of the Betkyo Journal; every figure is read from the game engine source or a public record. Found a mistake? Open an issue. Betkyo holds no gambling licence; restricted jurisdictions are listed in its Terms. 18+. Play responsibly._
