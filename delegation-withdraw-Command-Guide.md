# delegation-withdraw

Send coins from a delegation id (that you own) to stop staking them.

Note that withdrawing from a delegation requires a lock period before the coins become spendable.

## Usage

```
delegation-withdraw <ADDRESS> <AMOUNT> <DELEGATION_ID>
```

## Arguments

- **`<ADDRESS>`**: The address that will receive the withdrawn coins.

- **`<AMOUNT>`**: The amount to withdraw from the delegation.

- **`<DELEGATION_ID>`**: The delegation id to withdraw from.

## Related

- [`delegation-create`](delegation-create-Command-Guide): Create a delegation.
- [`delegation-stake`](delegation-stake-Command-Guide): Send coins to a delegation.
- [`delegation-list-ids`](delegation-list-ids-Command-Guide): List your delegation ids and balances.
