---
title: "Etherscan"
source_url: https://claude.com/marketplace/plugins/etherscan
description: "Explore wallets, tokens, transactions, contracts, logs, blocks, and gas across 60+ EVM chains with Etherscan"
updated: 2026-12-28
---

# Etherscan

Explore wallets, tokens, transactions, contracts, logs, blocks, and gas across 60+ EVM chains with Etherscan

[Add to Claude](https://claude.ai/directory/62130cf5-e5a6-40db-82e7-437c49718e26)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Developer tools, Financial services
- **Made by:** [etherscan](https://etherscan.io/)
- **Sign-in:** Not required
- **Plugin URL:** `https://mcp-keyless.etherscan.io/mcp`
- **Listed:** September 2026
- **More info:** [Documentation](https://docs.etherscan.io/), [Support](https://etherscan.io/contactus), [Privacy policy](https://etherscan.io/privacypolicy)

Etherscan is the most-used block explorer in crypto. This connector gives Claude read-only access to authoritative onchain data through the Etherscan API V2, covering 60+ EVM chains — Ethereum, BNB Chain, Polygon, Arbitrum, Optimism, Base, and more — through a single endpoint. No API key or account is required.

With it, Claude can:

• Look up native coin balances and ERC-20/721/1155 token transfer history for any address

• Retrieve normal, internal, and token-transfer transaction history

• Fetch a transaction by hash and check its status and receipt

• Read verified smart-contract source code and ABIs, and find a contract's creator and creation transaction

• Query event logs by address and topics over a block range

• Resolve a block by timestamp and read live gas-oracle prices

• List all supported chains

Every tool is read-only: it retrieves public blockchain data and never signs transactions, moves funds, or modifies state. Results preserve exact addresses, hashes, amounts, and timestamps so you can verify them on Etherscan. An optional interactive dashboard renders wallet, transaction, token, and contract results as a clean visual card.

Use it to investigate wallets and transactions, inspect and audit contracts, trace token flows, monitor gas, and answer onchain questions in plain language — across every major EVM network from one connector.

## Tools

`get_block_by_timestamp`, `get_contract_abi`, `get_contract_creation`, `get_contract_source`, `get_gas_oracle`, `get_internal_transactions`, `get_logs`, `get_native_balance`, `get_supported_chains`, `get_token_transfers`, `get_transaction_by_hash`, `get_transaction_receipt`, `get_transaction_receipt_status`, `get_transaction_status`, `get_transactions`, `render_etherscan_widget`, `resolve_ens_name`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
