<div align="center">

<img src="banner.png" alt="Arclune" width="100%">

**Tokenized stocks, ETFs and commodities on Robinhood Chain.**

Swap tokenized assets, earn with liquidity pools and Morpho vaults, and launch tokens from your own wallet.

<p>
  <a href="https://arclune-apps.vercel.app"><img src="https://img.shields.io/badge/Site-arclune--apps.vercel.app-00e5ff?style=flat-square&labelColor=0d0e1a" alt="Site"></a>
  <a href="https://robinhoodchain.blockscout.com"><img src="https://img.shields.io/badge/Robinhood_Chain-4663-00e5ff?style=flat-square&labelColor=0d0e1a" alt="Robinhood Chain 4663"></a>
  <a href="https://github.com/Arclune-apps/contracts#reproduce-the-build"><img src="https://img.shields.io/badge/bytecode-reproducible-00e5ff?style=flat-square&labelColor=0d0e1a&logo=ethereum&logoColor=white" alt="Reproducible bytecode"></a>
  <a href="https://github.com/Arclune-apps/api"><img src="https://img.shields.io/badge/API-public-00e5ff?style=flat-square&labelColor=0d0e1a" alt="Public API"></a>
  <img src="https://img.shields.io/badge/non--custodial-yes-00e5ff?style=flat-square&labelColor=0d0e1a" alt="Non-custodial">
</p>

</div>

---

Arclune runs on Robinhood Chain. It is an interface for tokenized real-world assets: it shows live prices of Stock Tokens,
ETFs, commodities and treasuries, finds the best route through Uniswap v4 pools, and sends every transaction from your own
wallet. Arclune never holds your funds or your keys, and it has no contract of its own except the token that each Launchpad
creator deploys. The Launchpad token has a fixed supply and no owner, and anyone can check that a token is the real
contract.

## How Arclune works

| Part | What it does |
| :--- | :--- |
| Markets | Live prices, charts and the official contract of every supported asset. A value that cannot be read shows as a dash, never as a guess |
| Swap | A quote from the Uniswap v4 Quoter, the best of the direct route and the route through ETH, Permit2 approvals and a minimum received you set |
| Pools | Uniswap v4 pools of the supported assets with TVL, volume and fees read from the chain, and concentrated liquidity positions |
| Lend, Borrow and Vaults | Morpho Blue markets and Morpho vaults, with a borrow limit kept under the liquidation level |
| Perps | Arcus order books, with a trading key that can place and cancel orders but cannot withdraw |
| Launchpad | A 1,000,000,000 supply token deployed from the creator's wallet, which opens its own Uniswap v4 pool in the constructor |

Arclune runs on Robinhood Chain mainnet (4663) and its development network (46630).

## Repositories

The app itself is not public. These repositories hold everything that you can read, run and check.

| Repository | What it holds |
| :--- | :--- |
| [contracts](https://github.com/Arclune-apps/contracts) | The Launchpad token source, its artifacts and a script that rebuilds the bytecode |
| [api](https://github.com/Arclune-apps/api) | The public read API: prices, quotes, candles, block and health |
| [docs](https://github.com/Arclune-apps/docs) | How each part of Arclune works |
| [interfaces](https://github.com/Arclune-apps/interfaces) | The ABI and the contract addresses on both networks, as JSON and typed constants |
| [verify](https://github.com/Arclune-apps/verify) | Checks that an address is an Arclune token |
