# node-list-discouraged-peers

List discouraged peers in the node.

Discouraged peers are peers that have accumulated a bad score but have not yet reached the ban threshold. The node will avoid connecting to them but does not block them entirely.

## Usage

```
node-list-discouraged-peers
```

## Related

- [`node-undiscourage-peer-address`](node-undiscourage-peer-address-Command-Guide): Remove discouragement from a peer.
- [`node-list-banned-peers`](node-list-banned-peers-Command-Guide): List fully banned peers.
