# wallet-unlock-private-keys

Unlocks the private keys for usage.

## Usage

```
wallet-unlock-private-keys <PASSWORD>
```

## Arguments

- **`<PASSWORD>`**: The current encryption password.

## Notes

This command is available in cold wallet mode (`--cold-wallet`). After unlocking, the private keys remain available until `wallet-lock-private-keys` is called or the wallet is closed.

## Related

- [`wallet-lock-private-keys`](wallet-lock-private-keys-Command-Guide): Lock the private keys again.
- [`wallet-encrypt-private-keys`](wallet-encrypt-private-keys-Command-Guide): Set or change the encryption password.
- [`wallet-disable-private-keys-encryption`](wallet-disable-private-keys-encryption-Command-Guide): Remove encryption entirely.
