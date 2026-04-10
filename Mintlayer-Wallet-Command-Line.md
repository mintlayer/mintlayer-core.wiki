# Mintlayer Wallet CLI Guide

This page lists all commands available in the interactive `wallet-cli` REPL. Type `help` inside the wallet to see the list at any time, or `help <command>` for details on a specific command.

Commands are grouped by function. Commands marked with *(cold)* are available without a node connection (using `--cold-wallet`).

## Table of Contents
- [Wallet Management](#wallet-management)
- [Accounts](#accounts)
- [Addresses](#addresses)
- [Standalone Addresses](#standalone-addresses)
- [Staking and Pools](#staking-and-pools)
- [Delegations](#delegations)
- [Tokens and NFTs](#tokens-and-nfts)
- [Orders](#orders)
- [Transactions](#transactions)
- [HTLC](#htlc)
- [Challenge Signing](#challenge-signing)
- [Node](#node)
- [REPL and Miscellaneous](#repl-and-miscellaneous)

---

## Wallet Management

| Command | Description |
|---------|-------------|
| [wallet-create](wallet-create-Command-Guide) | *(cold)* Create a new wallet. This will create a new file without scanning the blockchain. |
| [wallet-recover](wallet-recover-Command-Guide) | *(cold)* Recover a wallet. This will create a new wallet file and scan the blockchain for associated transactions. |
| [wallet-open](wallet-open-Command-Guide) | *(cold)* Open an existing wallet file. |
| [wallet-close](wallet-close-Command-Guide) | *(cold)* Close the currently opened wallet file. |
| [wallet-info](wallet-info-Command-Guide) | *(cold)* Obtain certain information about the wallet, such as the number of accounts and their names. |
| [wallet-encrypt-private-keys](wallet-encrypt-private-keys-Command-Guide) | *(cold)* Encrypts the private keys with a new password, expects the wallet to be unlocked. |
| [wallet-disable-private-keys-encryption](wallet-disable-private-keys-encryption-Command-Guide) | *(cold)* Completely and totally remove any existing encryption, expects the wallet to be unlocked. **Warning:** After this, your wallet file will be USABLE BY ANYONE without a password. |
| [wallet-unlock-private-keys](wallet-unlock-private-keys-Command-Guide) | *(cold)* Unlocks the private keys for usage. |
| [wallet-lock-private-keys](wallet-lock-private-keys-Command-Guide) | *(cold)* Locks the private keys so they can't be used until they are unlocked again. |
| [wallet-show-seed-phrase](wallet-show-seed-phrase-Command-Guide) | *(cold)* Show the seed phrase for the loaded wallet if it has been stored. |
| [wallet-purge-seed-phrase](wallet-purge-seed-phrase-Command-Guide) | *(cold)* Delete the seed phrase from the loaded wallet's database, if it has been stored. |
| [wallet-set-lookahead-size](wallet-set-lookahead-size-Command-Guide) | *(cold)* Set the lookahead size for key generation. |
| [wallet-rescan](wallet-rescan-Command-Guide) | Rescan the blockchain and re-detect all operations related to the selected account in this wallet. |
| [wallet-sync](wallet-sync-Command-Guide) | Force the wallet to scan the remaining blocks from node until the tip is reached. |

---

## Accounts

| Command | Description |
|---------|-------------|
| [account-create](account-create-Command-Guide) | Creates a new account with an optional name. |
| [account-rename](account-rename-Command-Guide) | Renames the selected account with an optional name. If the name is not specified, it will remove any existing name for the account. |
| [account-select](account-select-Command-Guide) | Switch to a given wallet account. |
| [account-balance](account-balance-Command-Guide) | Get the total balance in the selected account in this wallet. See available options to include more categories, like locked coins. |
| [account-utxos](account-utxos-Command-Guide) | Lists all the utxos owned by this account. |
| [account-extended-public-key-as-hex](account-extended-public-key-as-hex-Command-Guide) | *(cold)* Shows the account's extended public key. |
| [account-sign-raw-transaction](account-sign-raw-transaction-Command-Guide) | *(cold)* Signs transaction inputs that are not yet signed. |

---

## Addresses

| Command | Description |
|---------|-------------|
| [address-new](address-new-Command-Guide) | *(cold)* Generate a new unused address. |
| [address-show](address-show-Command-Guide) | *(cold)* Show receive-addresses with their usage state. |
| [address-qrcode](address-qrcode-Command-Guide) | *(cold)* Creates a QR code of the provided address. |
| [address-reveal-public-key-as-hex](address-reveal-public-key-as-hex-Command-Guide) | *(cold)* Reveal the public key behind the specified "public key hash" address as a hex encoded string. |
| [address-reveal-public-key-as-address](address-reveal-public-key-as-address-Command-Guide) | *(cold)* Reveal the public key behind the specified "public key hash" address in address encoding. |
| [address-send](address-send-Command-Guide) | Send a given coin amount to a given address. The wallet will automatically calculate the required fees. |
| [address-sweep-spendable](address-sweep-spendable-Command-Guide) | Sweep all spendable coins or tokens from the specified (or all) addresses to the given destination address. |
| [address-deposit-data](address-deposit-data-Command-Guide) | Store data on the blockchain. |

---

## Standalone Addresses

Standalone addresses are watch-only or independently-managed addresses added to the wallet without deriving them from the wallet's seed.

| Command | Description |
|---------|-------------|
| [standalone-address-show](standalone-address-show-Command-Guide) | *(cold)* Show added standalone addresses with their labels. |
| [standalone-address-details](standalone-address-details-Command-Guide) | *(cold)* Show standalone address details. |
| [standalone-address-label-rename](standalone-address-label-rename-Command-Guide) | *(cold)* Add, rename or delete a label to an already added standalone address. |
| [standalone-add-watch-only-address](standalone-add-watch-only-address-Command-Guide) | *(cold)* Add a new standalone watch-only address not derived from the selected account's key chain. |
| [standalone-add-private-key-from-hex](standalone-add-private-key-from-hex-Command-Guide) | *(cold)* Add a new standalone private key not derived from the selected account's key chain. |
| [standalone-add-multisig](standalone-add-multisig-Command-Guide) | *(cold)* Add a new standalone multi-signature address. |
| [standalone-multisig-utxos](standalone-multisig-utxos-Command-Guide) | Lists all the utxos owned by multisig addresses watched by this account. |

---

## Staking and Pools

A minimum pledge of **40,000 TML** is required to create a staking pool.

| Command | Description |
|---------|-------------|
| [staking-start](staking-start-Command-Guide) | Start staking, assuming there are staking pools in the selected account in this wallet. |
| [staking-stop](staking-stop-Command-Guide) | Stop staking, assuming there are staking pools staking currently in the selected account in this wallet. |
| [staking-status](staking-status-Command-Guide) | Show the staking status for the currently selected account in this wallet. |
| [staking-pool-balance](staking-pool-balance-Command-Guide) | Obtain the balance of a staking pool. |
| [staking-list-pools](staking-list-pools-Command-Guide) | List ids of pools that are controlled by the selected account in this wallet. |
| [staking-list-owned-pools-for-decommission](staking-list-owned-pools-for-decommission-Command-Guide) | List pools that can be decommissioned by the selected account in this wallet. |
| [staking-list-created-block-ids](staking-list-created-block-ids-Command-Guide) | List the blocks created by the selected account in this wallet through staking/mining/etc. |
| [staking-create-pool](staking-create-pool-Command-Guide) | Create a staking pool. The pool will be capable of creating blocks and gaining rewards, as well as taking delegations from other users. |
| [staking-decommission-pool](staking-decommission-pool-Command-Guide) | Decommission a staking pool, given its id. This assumes that the decommission key is owned by the selected account in this wallet. |
| [staking-decommission-pool-request](staking-decommission-pool-request-Command-Guide) | Create a request to decommission a pool. This assumes that the decommission key is owned by another wallet. |
| [staking-new-vrf-public-key](staking-new-vrf-public-key-Command-Guide) | *(cold)* Issue a new staking VRF (Verifiable Random Function) key for this account. |
| [staking-show-vrf-public-keys](staking-show-vrf-public-keys-Command-Guide) | *(cold)* Show the issued staking VRF (Verifiable Random Function) keys for this account. |
| [staking-show-legacy-vrf-key](staking-show-legacy-vrf-key-Command-Guide) | *(cold)* Shows the legacy VRF key that uses an abandoned derivation mechanism. |
| [staking-sweep-delegation](staking-sweep-delegation-Command-Guide) | Sweep all the coins from a delegation to a given address. The wallet will automatically calculate the required fees. |

---

## Delegations

| Command | Description |
|---------|-------------|
| [delegation-create](delegation-create-Command-Guide) | Create a delegation to a given pool id and the owner address/destination. |
| [delegation-list-ids](delegation-list-ids-Command-Guide) | List delegation ids controlled by the selected account in this wallet, with their balances. |
| [delegation-stake](delegation-stake-Command-Guide) | Send coins to a delegation id to be staked. |
| [delegation-withdraw](delegation-withdraw-Command-Guide) | Send coins from a delegation id (that you own) to stop staking them. Note that stopping the delegation requires a lock period. |

---

## Tokens and NFTs

| Command | Description |
|---------|-------------|
| [token-issue-new](token-issue-new-Command-Guide) | Issue a new fungible token. |
| [token-nft-issue-new](token-nft-issue-new-Command-Guide) | Issue a new non-fungible token (NFT). |
| [token-change-authority](token-change-authority-Command-Guide) | Change the authority address of a token. |
| [token-change-metadata-uri](token-change-metadata-uri-Command-Guide) | Change the metadata URI of a token. |
| [token-mint](token-mint-Command-Guide) | Given a token that is already issued, mint new tokens and increase the circulating supply. |
| [token-unmint](token-unmint-Command-Guide) | Unmint existing tokens and reduce the circulating supply. |
| [token-lock-supply](token-lock-supply-Command-Guide) | Lock the circulating supply for the token. **THIS IS IRREVERSIBLE.** |
| [token-freeze](token-freeze-Command-Guide) | Freeze the token, which forbids any operations with it (except for the optional unfreeze). |
| [token-unfreeze](token-unfreeze-Command-Guide) | Unfreeze the token, making all operations available for it again. |
| [token-send](token-send-Command-Guide) | Send the given token amount to the given address. |

---

## Orders

| Command | Description |
|---------|-------------|
| [order-create](order-create-Command-Guide) | Create an order for exchanging one currency for another. |
| [order-fill](order-fill-Command-Guide) | Fill an order (partially or fully) with the asked currency. |
| [order-freeze](order-freeze-Command-Guide) | Freeze an order to prevent further fills. |
| [order-conclude](order-conclude-Command-Guide) | Conclude an order and withdraw accumulated funds. |
| [order-list-own](order-list-own-Command-Guide) | List orders whose conclude key is owned by the selected account. |
| [order-list-all-active](order-list-all-active-Command-Guide) | List all active (non-concluded, non-frozen) orders, with optional currency filters. |

---

## Transactions

| Command | Description |
|---------|-------------|
| [utxo-spend](utxo-spend-Command-Guide) | Spend a specific UTXO, moving its funds to a given address. |
| [transaction-compose](transaction-compose-Command-Guide) | Compose a new transaction from the specified outputs and selected utxos. |
| [transaction-abandon](transaction-abandon-Command-Guide) | Abandon an unconfirmed transaction in the wallet database, and make the consumed inputs available to be used again. |
| [transaction-list-pending](transaction-list-pending-Command-Guide) | List the pending transactions that can be abandoned. |
| [transaction-list-by-address](transaction-list-by-address-Command-Guide) | List transactions owned by this account that have already been included in a block, with an optional address filter. |
| [transaction-get](transaction-get-Command-Guide) | Get a transaction from the wallet, if present. |
| [transaction-get-raw](transaction-get-raw-Command-Guide) | Get a transaction from the wallet, if present, as hex encoded raw transaction. |
| [transaction-get-signed-raw](transaction-get-signed-raw-Command-Guide) | Get a signed transaction from the wallet, if present, as hex encoded raw transaction. |
| [transaction-create-from-cold-input](transaction-create-from-cold-input-Command-Guide) | Creates a transaction that spends from a specific address, and returns the change to the same address (unless one is specified), without signature. |
| [transaction-inspect](transaction-inspect-Command-Guide) | Print the summary of a transaction. |

---

## HTLC

| Command | Description |
|---------|-------------|
| [htlc-create-transaction](htlc-create-transaction-Command-Guide) | Create a transaction with an HTLC output (without broadcasting). |
| [htlc-generate-secret](htlc-generate-secret-Command-Guide) | Generate a random HTLC secret. |
| [htlc-calc-secret-hash](htlc-calc-secret-hash-Command-Guide) | Compute the hash of an HTLC secret. |

---

## Challenge Signing

| Command | Description |
|---------|-------------|
| [challenge-sign-plain](challenge-sign-plain-Command-Guide) | *(cold)* Signs a challenge with a private key corresponding to the provided address. |
| [challenge-verify-plain](challenge-verify-plain-Command-Guide) | *(cold)* Verifies a signed challenge against an address. |

---

## Node

These commands interact with the connected Mintlayer node.

### Info and Control

| Command | Description |
|---------|-------------|
| [node-version](node-version-Command-Guide) | Obtain the node version. |
| [node-shutdown](node-shutdown-Command-Guide) | Shutdown the node. |
| [node-enable-p2p-networking](node-enable-p2p-networking-Command-Guide) | Enable or disable p2p networking in the node. |
| [node-chainstate-info](node-chainstate-info-Command-Guide) | Returns the current node's chainstate information (block height and more). |
| [node-best-block-id](node-best-block-id-Command-Guide) | Returns the current best block id. |
| [node-best-block-height](node-best-block-height-Command-Guide) | Returns the current best block height. |
| [node-best-block-timestamp](node-best-block-timestamp-Command-Guide) | Returns the current best block timestamp. |
| [node-block-id](node-block-id-Command-Guide) | Get the block id of the block at a given height. |
| [node-get-block](node-get-block-Command-Guide) | Get a block by its id, represented as hex encoded bytes. |
| [node-submit-block](node-submit-block-Command-Guide) | Submit a block to be included in the chain. |
| [node-submit-transaction](node-submit-transaction-Command-Guide) | Submits a transaction to mempool, and if it is valid, broadcasts it to the network. |
| [node-generate-block](node-generate-block-Command-Guide) | Generate a block with the given transactions to the specified reward destination. |

### Peers

| Command | Description |
|---------|-------------|
| [node-peer-count](node-peer-count-Command-Guide) | Get the number of connected peers in the node. |
| [node-list-connected-peers](node-list-connected-peers-Command-Guide) | List connected peers in the node. |
| [node-list-reserved-peers](node-list-reserved-peers-Command-Guide) | List reserved peers in the node. |
| [node-add-reserved-peer](node-add-reserved-peer-Command-Guide) | Add a reserved peer in the node. |
| [node-remove-reserved-peer](node-remove-reserved-peer-Command-Guide) | Remove a reserved peer in the node. |
| [node-connect-to-peer](node-connect-to-peer-Command-Guide) | Connect to a remote peer in the node. |
| [node-disconnect-peer](node-disconnect-peer-Command-Guide) | Disconnect a remote peer in the node. |
| [node-list-banned-peers](node-list-banned-peers-Command-Guide) | List banned peers in the node. |
| [node-ban-peer-address](node-ban-peer-address-Command-Guide) | Ban an address in the node for the specified duration. |
| [node-unban-peer-address](node-unban-peer-address-Command-Guide) | Unban an address in the node. |
| [node-list-discouraged-peers](node-list-discouraged-peers-Command-Guide) | List discouraged peers in the node. |
| [node-undiscourage-peer-address](node-undiscourage-peer-address-Command-Guide) | Undiscourage an address in the node. |

---

## REPL and Miscellaneous

| Command | Description |
|---------|-------------|
| [config-broadcast](config-broadcast-Command-Guide) | Configure broadcasting to Mempool to yes or no. When set to no, transactions are returned as hex instead of being submitted automatically; use `node-submit-transaction` to broadcast manually. |
| [version](version-Command-Guide) | *(cold)* Print the version of the wallet software and possibly the git commit hash, if found. |
| [exit](exit-Command-Guide) | *(cold)* Exit the wallet. |
| [rpc-shutdown-and-exit](rpc-shutdown-and-exit-Command-Guide) | Shutdown the RPC interface or the remote wallet it is connected to and exit the wallet. |
| [history-print](history-print-Command-Guide) | *(cold)* Print command history in the wallet for this execution. |
| [history-clear](history-clear-Command-Guide) | *(cold)* Clear command history for this execution. |
| [screen-clear](screen-clear-Command-Guide) | *(cold)* Clear screen. |
| `help` | *(cold)* Print this message or the help of the given subcommand(s). |
