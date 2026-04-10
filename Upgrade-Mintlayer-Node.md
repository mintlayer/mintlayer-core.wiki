Upgrading your Mintlayer node is straightforward. The node handles any necessary data migrations (such as wallet file upgrades) automatically on first launch.

**Always back up your wallet file before upgrading.**

## Upgrading from Binaries (recommended)

1. Stop the running node and wallet.
2. Download the new binaries from [mintlayer.org/download](https://www.mintlayer.org/download/).
   Use the filters to select your operating system, architecture, and package type (ZIP, DEB, RPM, DMG, EXE, TAR.GZ).
3. Replace the old binaries with the new ones.
4. Start the node again.

The node will automatically apply any required upgrades to its data on startup.

## Upgrading from Source

```bash
git fetch --all --tags
git checkout tags/<latest_tag>
cargo build --release --bin node-daemon --bin wallet-cli
```

Replace `<latest_tag>` with the desired release tag (e.g. `v1.3.0`).

## Upgrading with Docker

```bash
docker pull mintlayer/mintlayer-core:latest
docker stop <your_container_name>
docker rm <your_container_name>
docker run --name <your_container_name> -d mintlayer/mintlayer-core:latest
```

## Need Help?

If you run into issues, consult the [Mintlayer documentation](https://docs.mintlayer.org/) or open an [issue](https://github.com/mintlayer/mintlayer-core/issues/new).
