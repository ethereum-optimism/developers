# Application Infrastructure

Building on blockchain from scratch is often tedious, difficult to integrate, and requires specialized knowledge. For traditional developers this can be a daunting task, and is a key obstacle to web3 adoption. Application infrastructure tools help abstract many complexities found in blockchain, such as paying for gas fees, transaction signing and confirmation, private key management, and smart contract deployment.

> Please open a pull request if you'd like a project to be added to this list (guidance: succinct overview of the project / solution highlighting main features, include OP Mainnet / Testnet link or relevant documentation -- character count limit: 500)
> 

## Owl Protocol

[Owl Protocol](https://owlprotocol.xyz) is a complete, gasless API for web3 and smart wallets. The platform allows anyone to integrate or build entire products on the blockchain without private keys or crypto, making Web3 truly accessible for any developer.

### API features

- Seamless, familiar API development without gas fees or obtrusive signing requests.
- Social logins and API key or JWT-based authentication for back-end or client-side interactions.
- Fully integrated with a dashboard to allow your entire team to create new projects, monitor usage, and manage your app or integration.

You can explore the REST API reference at: [https://docs-api.owlprotocol.xyz](https://docs-api.owlprotocol.xyz/).

Check out their docs at [docs.owlprotocol.xyz](https://docs.owlprotocol.xyz), or get started with their easy [tutorial](https://docs.owlprotocol.xyz/quickstart).

## [Bitpont Swap Quote API](https://www.bitpont.com/developers/quotes/)

Wallet developers can request exact-input swap quotes on OP Mainnet with `POST /api/v1/agent/services/quote/optimism-swap`. Use token contract addresses and an input amount in base units. Each available route reports expected and minimum output. Check `rankingNote` for missing gas or approval costs before comparing routes.
