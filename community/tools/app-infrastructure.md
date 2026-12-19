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

## [Bitpont quote API and MCP](https://www.bitpont.com/developers/quotes/)

For OP Mainnet swaps, pass token addresses, base units, wallet and slippage to `POST /api/v1/agent/services/quote/optimism-swap`. Check `rankingNote` for omitted costs. For Mode, World Chain, Soneium and Zora, [connect via MCP](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) at `https://www.bitpont.com/api/v1/mcp`. Use `bitpont_read_bridge_tokens` to match tokens by chain and address.
