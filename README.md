# Self Repaying Protocol

Smart contracts for self repaying loans, based on [Alchemix V2](https://github.com/alchemix-finance/v2-foundry).

The idea is simple. You deposit a yield bearing token, like a Yearn vault token, and borrow a synthetic asset against it (for example alUSD against DAI, USDC or USDT). Your collateral keeps earning yield, and that yield is used to pay off the loan over time. There are no interest payments and no forced liquidations, because borrowing is capped by a minimum collateralization ratio (Alchemix uses 200%, so you can borrow up to half of your deposit).

## How the pieces fit together

- `AlchemistV2` is the core contract. It holds deposits, tracks each account's debt, mints synthetic tokens and harvests yield to pay down debt.
- `AlchemicTokenV2` is the synthetic token (alUSD, alETH). Only approved contracts can mint it.
- `TransmuterV2` lets holders swap synthetic tokens back to the underlying asset 1:1, filled over time from harvested yield.
- `TransmuterBuffer` sits between the Alchemist and the Transmuters and moves funds to wherever they're needed.
- `adapters/YearnTokenAdapter` is how the Alchemist talks to Yearn vaults. New yield sources plug in as new adapters.
- `WETHGateway` lets you deposit plain ETH instead of WETH.
- `gALCX` is a wrapper for staked ALCX governance tokens.
- `CrossChainCanonicalAlchemicTokenV2` is a version of the synthetic token that can be bridged to other chains.

Deployment records for Ethereum mainnet and Fantom are in `deployments/`.

## Getting started

You'll need Node.js 16 and Yarn.

```bash
git clone https://github.com/AI-pro017/self-repaying-protocol.git
cd self-repaying-protocol
yarn install
yarn compile
yarn test
```

To run against a mainnet fork, create a `.env` file:

```env
ALCHEMY_API_KEY=your-key
FORK=true
FORK_BLOCK=14000000
```

Other useful commands:

| Command | What it does |
| --- | --- |
| `yarn coverage` | Test coverage report |
| `yarn typechain` | Regenerate the TypeScript bindings in `typechain/` |
| `yarn startnode` | Local Hardhat node without deploying |
| `yarn fork` | Copy the mainnet deployment files so a forked node can use them |
| `REPORT_GAS=1 yarn test` | Tests with a gas usage report |

## Project layout

```text
contracts/      Solidity source, with interfaces, libraries and test mocks
test/           Hardhat tests
deployments/    Deployed addresses and ABIs for mainnet, Fantom and the V1 contracts
typechain/      Generated TypeScript types
artifacts/      Compiled contracts
```

## Credits and license

The contracts were written by the Alchemix team. Licenses are set per file in the SPDX headers. Most are GPL (2.0 or 3.0 or later) or AGPL-3.0, with a few MIT files.
