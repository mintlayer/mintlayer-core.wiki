# Mintlayer Project Wiki

Welcome to the Mintlayer Project Wiki. This wiki is intended to provide detailed technical documentation for the Mintlayer core project.

## Table of Contents
1. [Introduction](#introduction)
2. [Security Issues](#security-issues)
3. [Bug Reporting](#bug-reporting)
4. [Contributing](#contributing)
5. [Building](#building)

## Introduction

[Mintlayer](https://www.mintlayer.org/) is a Layer 2 solution for Bitcoin, designed for issuing both fungible and non-fungible tokens that are directly interoperable with the Bitcoin network. Mintlayer is a PoS blockchain, transactions are non Turing-complete and based on UTXOs (Unspent Transaction Outputs). 

For a more technical introduction to Mintlayer, visit [our docs](https://docs.mintlayer.org/).

## Security Issues

If you find an issue related to the security of Mintlayer, please contact us at security@mintlayer.org so we can address the issue. Mintlayer has a [bug bounty program](https://www.mintlayer.org/bug-bounties), so if your security issue is valid, you are eligible for a reward paid in MLT. Do not disclose the security issue publicly until the core Mintlayer team has agreed the issue can be disclosed. See [SECURITY.md](https://github.com/mintlayer/mintlayer-core/blob/master/SECURITY.md) for more info.

## Bug Reporting

Non-security related bugs should be opened as [issues](https://github.com/mintlayer/mintlayer-core/issues/new) in the core Mintlayer repo. Give as much detail as possible. If you want to fix a bug, then see our guidelines for [contributing](https://github.com/mintlayer/mintlayer-core/blob/master/CONTRIBUTING.md).

## Contributing

Interested in contributing to the Mintlayer project? [See this guide](https://github.com/mintlayer/mintlayer-core/blob/master/CONTRIBUTING.md) for more information.

## Building

To build the project, install Rust (instructions in the contributing guide), then use `cargo build` to build and `cargo test` to run the tests.
