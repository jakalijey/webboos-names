# Webboos names

The web3 name systems that open in the [Webboos](https://apps.microsoft.com/detail/9PLD8SQ416FT) browser, and how each one is resolved.

Type a name like `vitalik.eth` or `sabircoin.near` into the address bar and Webboos reads it from its own chain, without a gateway site in between. This repository is the list of those name systems. If you run a name system that is not here, add it with a pull request: a merged entry is our signal to build its resolver.

## Name systems

| Name system | Endings | Chain | In Webboos |
| --- | --- | --- | --- |
| [Ethereum Name Service](https://ens.domains) | `.eth` | Ethereum | opens the site |
| [Solana Name Service](https://sns.id) | `.sol` | Solana | opens the site |
| [Nimiq names](https://nimiq.com) | `.nim` | Nimiq | opens the site |
| [NEAR accounts](https://near.org) | `.near` | NEAR | opens the site |
| [TON DNS](https://dns.ton.org) | `.ton` | TON | opens the site |
| [Bitcoin Name System](https://bns.one) | `.btc` | Stacks (Bitcoin) | info page |
| [Kaia Name Service](https://klaytn.domains) | `.klay`, `.kaia` | Kaia | opens the site |
| [Unstoppable Domains](https://unstoppabledomains.com) | `.crypto`, `.x`, `.nft`, `.wallet`, `.bitcoin`, `.dao`, `.888`, `.zil`, `.blockchain`, `.polygon`, `.unstoppable`, `.klever`, `.hi`, `.kresus`, `.anime`, `.manga`, `.binanceus`, `.go`, `.pudgy`, `.austin`, `.bitget`, `.clay`, `.xmr`, `.pog` | Polygon / Ethereum | opens the site |
| [Freename](https://freename.com) | user-created TLDs | several | info page |
| [Heylogram TV names](https://heylogram.com) | `.heylogramtv` | Polygon | opens the site |

"Opens the site" means the name's own website opens. "Info page" means Webboos shows who owns the name and where it lives, because the system has no website record yet.

## Add your name system

One file per name system in [`names/`](names). See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC0 1.0](LICENSE). The list is public domain.
