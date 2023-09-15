# Mintlayer Project Wiki

Welcome to the Mintlayer Project Wiki. This wiki is intended to provide detailed technical documentation for the Mintlayer core project.

## Table of Contents
1. [Home](#home)
2. [Introduction](#introduction)
3. [Installing Mintlayer](Installing-Mintlayer)
    * [Install from Source](Install-from-source)
    * [Install from Docker](Install-from-docker)
    * [Install from Binaries](Install-from-binaries)
4. [Node Daemon Options](Node-Daemon-Options-Guide)
5. [Wallet CLI Options](Mintlayer-Command-Line-Options)
6. [Staking TML Tokens](Staking-TML-Tokens)
7. [CLI Wallet Commands](Mintlayer-Wallet-Command-Line)
8. [Security Issues](#security-issues)
9. [Bug Reporting](#bug-reporting)
10. [Contributing](#contributing)
11. [Building](#building)

---

## Home

*Introduction to the Mintlayer project and wiki.*

---

## Introduction

[Mintlayer](https://www.mintlayer.org/) is a Layer 2 solution for Bitcoin, designed for issuing both fungible and non-fungible tokens that are directly interoperable with the Bitcoin network. Mintlayer is a PoS blockchain, transactions are non Turing-complete and based on UTXOs (Unspent Transaction Outputs). 

For a more technical introduction to Mintlayer, visit [our docs](https://docs.mintlayer.org/).


## Security Issues

If you find an issue related to the security of Mintlayer, please contact us at security@mintlayer.org so we can address the issue. Mintlayer has a [bug bounty program](https://www.mintlayer.org/bug-bounties), so if your security issue is valid, you are eligible for a reward paid in ML. Do not disclose the security issue publicly until the core Mintlayer team has agreed the issue can be disclosed. See [SECURITY.md](https://github.com/mintlayer/mintlayer-core/blob/master/SECURITY.md) for more info.

---

## Bug Reporting

Non-security related bugs should be opened as [issues](https://github.com/mintlayer/mintlayer-core/issues/new) in the core Mintlayer repo. Give as much detail as possible. If you want to fix a bug, then see our guidelines for [contributing](https://github.com/mintlayer/mintlayer-core/blob/master/CONTRIBUTING.md).

---

## Contributing

Interested in contributing to the Mintlayer project? [See this guide](https://github.com/mintlayer/mintlayer-core/blob/master/CONTRIBUTING.md) for more information.

---

## Building

To build the project, install Rust (instructions in the contributing guide), then use `cargo build` to build and `cargo test` to run the tests.

