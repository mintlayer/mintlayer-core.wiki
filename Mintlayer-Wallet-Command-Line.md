# Mintlayer Wallet CLI Guide

## Table of Contents
- [Wallet Management](#wallet-management)
- [Blockchain Information](#blockchain-information)
- [Accounts and Addresses](#accounts-and-addresses)
- [Staking and Pools](#staking-and-pools)
- [Token and Coins Management](#token-and-coins-management)
- [Network](#network)
- [REPL and Miscellaneous](#repl-and-miscellaneous)

## Wallet Management
- [createwallet](createwallet-Command-Guide): Create a new wallet
- [openwallet](openwallet-Command-Guide): Open existing wallet
- [closewallet](closewallet-Command-Guide): Close wallet file
- [encryptprivatekeys](encryptprivatekeys-Command-Guide): Encrypts the private keys with a new password (wallet must be unlocked)
- [removeprivatekeysencryption](removeprivatekeysencryption-Command-Guide): Remove any existing encryption (wallet must be unlocked)
- [unlockprivatekeys](unlockprivatekeys-Command-Guide): Unlock private keys
- [lockprivatekeys](lockprivatekeys-Command-Guide): Lock private keys
- [showseedphrase](showseedphrase-Command-Guide): Show the seed phrase for the loaded wallet (if saved)
- [purgeseedphrase](purgeseedphrase-Command-Guide): Delete the seed phrase from the loaded wallet (if saved)

## Blockchain Information
- [chainstateinfo](chainstateinfo-Command-Guide): Returns the node chainstate
- [bestblock](bestblock-Command-Guide): Returns the current best block hash
- [bestblockheight](bestblockheight-Command-Guide): Returns the current best block height
- [blockid](blockid-Command-Guide): Get a block ID at height
- [getblock](getblock-Command-Guide): Get a block by its hash
- [generateblock](generateblock-Command-Guide): Generate a block with given transactions to specified reward destination
- [generateblocks](generateblocks-Command-Guide): Generate multiple blocks
- [submitblock](submitblock-Command-Guide): Submit a block to be included in the chain

## Accounts and Addresses
- [createnewaccount](createnewaccount-Command-Guide): Creates a new account
- [selectaccount](selectaccount-Command-Guide): Select a wallet account for usage
- [newaddress](newaddress-Command-Guide): Generate a new unused address
- [showreceiveaddresses](showreceiveaddresses-Command-Guide): Display existing receiving addresses
- [newpublickey](newpublickey-Command-Guide): Generate a new unused public key
- [submittransaction](submittransaction-Command-Guide): Submits a transaction to mempool and broadcasts if valid
- [abandontransaction](abandontransaction-Command-Guide): Abandon an unconfirmed transaction
- [syncwallet](syncwallet-Command-Guide): Sync wallet
- [listpendingtransactions](listpendingtransactions-Command-Guide): List pending transactions that can be abandoned


## Staking and Pools
- [startstaking](startstaking-Command-Guide): Start staking
- [stopstaking](stopstaking-Command-Guide): Stop staking
- [stakepoolbalance](stakepoolbalance-Command-Guide): Get stake pool balance
- [listpoolids](listpoolids-Command-Guide): List available Pool Ids
- [listdelegationids](listdelegationids-Command-Guide): List available Delegation Ids with their balances
- [createdelegation](createdelegation-Command-Guide): Create a delegation
- [delegatestaking](delegatestaking-Command-Guide): Delegate staking
- [sendfromdelegationtoaddress](sendfromdelegationtoaddress-Command-Guide): Send from delegation to address
- [createstakepool](createstakepool-Command-Guide): Create a stake pool
- [decommissionstakepool](decommissionstakepool-Command-Guide): Decommission a stake pool
- [getvrfpublickey](getvrfpublickey-Command-Guide): Get VRF public key

## Token and Coins Management
- [issuenewtoken](issuenewtoken-Command-Guide): Issue a new token
- [issuenewnft](issuenewnft-Command-Guide): Issue a new NFT
- [sendtoaddress](sendtoaddress-Command-Guide): Send to an address
- [sendtokenstoaddress](sendtokenstoaddress-Command-Guide): Send tokens to an address
- [getbalance](getbalance-Command-Guide): Get wallet balance
- [listutxo](listutxo-Command-Guide): List unspent transaction outputs

## Network
- [connect](connect-Command-Guide): Connect to the remote peer
- [disconnect](disconnect-Command-Guide): Disconnect the remote peer
- [listbanned](listbanned-Command-Guide): List banned addresses
- [ban](ban-Command-Guide): Ban address
- [unban](unban-Command-Guide): Unban address
- [peercount](peercount-Command-Guide): Get connected peer count
- [connectedpeers](connectedpeers-Command-Guide): Get connected peers
- [addreservedpeer](addreservedpeer-Command-Guide): Add reserved peer
- [removereservedpeer](removereservedpeer-Command-Guide): Remove reserved peer

## REPL and Miscellaneous
- [rescan](rescan-Command-Guide): Rescan
- [nodeversion](nodeversion-Command-Guide): Node version
- [nodeshutdown](nodeshutdown-Command-Guide): Node shutdown
- [exit](exit-Command-Guide): Quit the REPL
- [history](history-Command-Guide): Print history
- [clear](clear-Command-Guide): Clear screen
- [clearhistory](clearhistory-Command-Guide): Clear history
- [help](help-Command-Guide): Print help message or the help of given subcommand(s)
