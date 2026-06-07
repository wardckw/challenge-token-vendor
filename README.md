# Token Vendor

A decentralized token vending machine built for [Speedrun Ethereum](https://speedrunethereum.com/challenge/token-vendor). Users can buy and sell **GLD** (Gold) ERC-20 tokens for ETH at a fixed exchange rate.

## Live Demo

**Frontend:** https://challenge-token-vendor-psi.vercel.app

Connect MetaMask on **Sepolia** to interact with the app.

## Deployed Contracts (Sepolia)

| Contract | Address | Etherscan |
|----------|---------|-----------|
| **YourToken (GLD)** | `0x2a6e807DDc7a1506Daa8903Ce2ad6b3c0aaa520a` | [View on Etherscan](https://sepolia.etherscan.io/address/0x2a6e807DDc7a1506Daa8903Ce2ad6b3c0aaa520a) |
| **Vendor** | `0xA0FCC45483138252Ac7Ee0D8C1859087062C0CBA` | [View on Etherscan](https://sepolia.etherscan.io/address/0xA0FCC45483138252Ac7Ee0D8C1859087062C0CBA) |

**Exchange rate:** 100 GLD per 1 ETH

## What It Does

- **YourToken** — ERC-20 token with a fixed supply of 1000 GLD minted at deployment
- **Vendor** — Buys and sells GLD for ETH at a constant rate
  - `buyTokens()` — Send ETH, receive GLD
  - `sellTokens()` — Approve then sell GLD back for ETH (approve/transferFrom pattern)
  - `withdraw()` — Owner-only ETH withdrawal via `call`

## Tech Stack

- [Scaffold-ETH 2](https://scaffoldeth.io) — Full-stack Ethereum dev framework
- [Foundry](https://book.getfoundry.sh/) — Smart contract development and testing
- [Next.js](https://nextjs.org/) + [RainbowKit](https://www.rainbowkit.com/) — Frontend and wallet connection
- [OpenZeppelin](https://openzeppelin.com/contracts/) — ERC-20 and Ownable contracts

## Local Development

**Requirements:** Node.js (>= v20.18.3), Yarn, Git, Foundry

```bash
yarn install

# Terminal 1 — local blockchain
yarn chain

# Terminal 2 — deploy contracts
yarn deploy

# Terminal 3 — frontend
yarn start
```

Open http://localhost:3000

**Run tests:**

```bash
yarn test
```

**Deploy to Sepolia:**

```bash
yarn generate          # create deployer wallet (first time)
yarn account           # view address, fund with Sepolia ETH
yarn deploy --network sepolia
yarn verify --network sepolia
```

Update `targetNetworks` in `packages/nextjs/scaffold.config.ts` to `chains.sepolia` before shipping the frontend.

## Project Structure

```
packages/
  foundry/
    contracts/YourToken.sol   # ERC-20 token (Gold / GLD)
    contracts/Vendor.sol      # Token vending machine
    script/DeployYourToken.s.sol
    test/Vendor.t.sol           # Checkpoint-based tests
  nextjs/
    app/token-vendor/page.tsx   # Buy, sell, transfer UI
    app/events/page.tsx         # BuyTokens & SellTokens event log
```

## License

MIT
