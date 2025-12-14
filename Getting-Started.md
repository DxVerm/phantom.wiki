# Getting Started

## Prerequisites

- Rust 1.70+ (stable)
- Cargo
- Git

## Installation

```bash
# Clone the repository
git clone https://github.com/DxVerm/phantom.git
cd phantom

# Build the project
cargo build --release

# Run tests
cargo test

# Run with all features
cargo build --release --all-features
```

## Project Structure

```
phantom/
├── src/
│   ├── crypto/          # Cryptographic primitives
│   │   ├── fhe.rs       # Fully Homomorphic Encryption
│   │   ├── signatures.rs # Post-quantum signatures
│   │   └── zk.rs        # Zero-knowledge proofs
│   ├── state/           # State management
│   │   ├── merkle.rs    # Merkle tree implementation
│   │   └── storage.rs   # State storage
│   ├── consensus/       # Consensus mechanism
│   ├── network/         # P2P networking
│   ├── defi/            # DeFi modules
│   │   ├── amm.rs       # Automated Market Maker
│   │   ├── lending.rs   # Lending protocol
│   │   └── staking.rs   # Staking mechanism
│   └── light_client/    # Light client implementation
├── tests/               # Integration tests
└── docs/                # Documentation
```

## Running Tests

```bash
# Run all tests
cargo test

# Run specific module tests
cargo test crypto
cargo test defi
cargo test consensus

# Run with verbose output
cargo test -- --nocapture
```

## Configuration

PHANTOM uses sensible defaults, but you can configure:

- Network parameters in `src/network/config.rs`
- Consensus parameters in `src/consensus/config.rs`
- DeFi parameters in `src/defi/config.rs`

## Next Steps

- Read the [Architecture Overview](Architecture-Overview) to understand the system design
- Check the [API Reference](API-Reference) for integration details
- Explore [DeFi Modules](DeFi-Modules) for financial primitives
