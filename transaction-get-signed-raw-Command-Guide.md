# transaction-get-signed-raw

Get a signed transaction from the wallet, if present, as a hex encoded raw transaction.

## Usage

```
transaction-get-signed-raw <TRANSACTION_ID>
```

## Arguments

- **`<TRANSACTION_ID>`**: The transaction id, encoded in hex.

## Related

- [`transaction-get-raw`](transaction-get-raw-Command-Guide): Get the unsigned raw transaction as hex.
- [`transaction-inspect`](transaction-inspect-Command-Guide): Decode and inspect a raw transaction hex.
- [`node-submit-transaction`](node-submit-transaction-Command-Guide): Broadcast a signed transaction.
