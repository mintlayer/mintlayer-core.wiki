# staking-start

Start staking, assuming there are staking pools in the selected account in this wallet.

## Usage

```
staking-start
```

## Notes

The node must be running and the wallet must be synced before staking can begin. Use `staking-status` to confirm staking is active after starting.

Staking can also be started automatically on wallet launch with the `--start-staking-for-account <INDEX>` startup option.

## Related

- [`staking-stop`](staking-stop-Command-Guide): Stop staking.
- [`staking-status`](staking-status-Command-Guide): Show current staking status.
- [`staking-create-pool`](staking-create-pool-Command-Guide): Create a staking pool.
