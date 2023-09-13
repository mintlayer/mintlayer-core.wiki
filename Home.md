# Mintlayer Project Wiki

Welcome to the Mintlayer Project Wiki. This wiki is intended to provide detailed technical documentation for the Mintlayer core project.

## Table of Contents
1. [Home](#home)
2. [Introduction](#introduction)
3. [Installing Mintlayer](#installing-mintlayer)
   - [Install from Source](#install-from-source)
   - [Install from Docker](#install-from-docker)
   - [Install from Binaries](#install-from-binaries)
4. [Node Daemon Options](#node-daemon-options)
5. [Wallet CLI Options](#wallet-cli-options)
6. [Staking TML Tokens](#staking-tml-tokens)
7. [CLI Wallet Commands](#cli-wallet-commands)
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

---

## Installing Mintlayer

*Guidelines and resources for installing Mintlayer.*

### Install from Source

*Step-by-step guide to installing Mintlayer from the source.*

### Install from Docker

*Instructions for installing Mintlayer using Docker.*

### Install from Binaries

*Detailed guide on how to install Mintlayer from binaries.*

---

## Node Daemon Options

*An overview of the options available for the node daemon.*

---

## Wallet CLI Options

*Explanation of the options and functionalities available in the Wallet CLI.*

---

## Staking TML Tokens

*Guidance on how to stake TML tokens.*

---

## CLI Wallet Commands

*A comprehensive list of commands for the CLI wallet.*

---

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

