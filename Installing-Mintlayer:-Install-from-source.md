# Install from Source

Installing Mintlayer from source allows you to access the latest features and updates directly from the repository. Follow the steps below to compile and install Mintlayer from source.

## Prerequisites

- Ensure you have `git` installed on your system.
- Ensure you have `Rust` and `Cargo` installed. If not, you can install them via [Rustup](https://rustup.rs/).

## Steps for Linux/Osx

1. **Clone the Repository**

   First, clone the Mintlayer repository to your local machine:

   ```bash
   git clone http://git.mintlayer.org/mintlayer/mintlayer-core.git
   ```

2. **Navigate to the Directory**

   Change your current directory to the cloned repository:

   ```bash
   cd mintlayer-core
   ```

3. **Compile the Source**

   Use Cargo to compile the source files:

   ```bash
   cargo build --release
   ```

   NOTE: By using the `--release` flag, you are building the binaries optimized for production 
   release. Alternatively, you can omit this flag for a faster build.


4. **Run Mintlayer Node**

   After successful compilation, you can run Mintlayer:

   ```bash
   ./target/release/node-daemon
   ```

5. **Open a new terminal and run the Wallet**

   ```bash
    cd mintlayer-core
   ./target/release/wallet-cli
   ```

## Conclusion

You've now successfully installed Mintlayer from source. For more configurations and advanced usage, refer to the official Mintlayer documentation.

