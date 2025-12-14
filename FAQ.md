# Frequently Asked Questions

## General

### What is PHANTOM?

PHANTOM is a quantum-safe privacy blockchain that combines:
- **Fully Homomorphic Encryption (FHE)** for private computation
- **Post-quantum cryptography** for future-proof security
- **Zero-knowledge proofs** for efficient verification

### Why is post-quantum security important?

Quantum computers threaten current cryptographic standards like ECDSA and RSA. PHANTOM uses NIST-approved post-quantum algorithms (Dilithium and Kyber) that are resistant to attacks from both classical and quantum computers.

### How does FHE work?

Fully Homomorphic Encryption allows computations on encrypted data without decrypting it. This means:
- Transaction amounts stay private
- Smart contracts process encrypted inputs
- Validators never see plaintext data

### What makes PHANTOM different from other privacy chains?

| Feature | PHANTOM | Monero | Zcash | Oasis |
|---------|---------|--------|-------|-------|
| Post-Quantum | ✅ | ❌ | ❌ | ❌ |
| FHE | ✅ | ❌ | ❌ | ✅ |
| ZK Proofs | ✅ | ❌ | ✅ | ❌ |
| DeFi Ready | ✅ | Limited | Limited | ✅ |

## Technical

### What programming language is PHANTOM written in?

PHANTOM is written entirely in Rust for:
- Memory safety
- Performance
- Strong type system
- Active ecosystem

### How do I build PHANTOM?

```bash
git clone https://github.com/DxVerm/phantom.git
cd phantom
cargo build --release
```

### What are the system requirements?

Minimum:
- 4 GB RAM
- 2 CPU cores
- 10 GB storage
- Rust 1.70+

Recommended:
- 16 GB RAM
- 8 CPU cores
- 100 GB SSD
- GPU for FHE acceleration

### How do I run the tests?

```bash
cargo test           # All tests
cargo test crypto    # Crypto tests only
cargo test defi      # DeFi tests only
```

## DeFi

### What DeFi features are available?

- **AMM**: Automated Market Maker for token swaps
- **Lending**: Collateralized borrowing and lending
- **Staking**: Token staking with rewards

### Are DeFi operations private?

Yes! All DeFi operations use FHE:
- Swap amounts are encrypted
- Collateral ratios are private
- Stake amounts remain confidential

### What are the fees?

Fee structure (subject to change):
- Swap: 0.3%
- Lending: Variable (utilization-based)
- Staking: No fee (rewards may have performance fee)

## Security

### Has PHANTOM been audited?

Security audits are planned before mainnet launch. Firms include:
- Trail of Bits
- OpenZeppelin
- NCC Group

### How do I report a vulnerability?

Email: dxverm@pm.me
Subject: `[SECURITY] PHANTOM - Brief Description`

See [Security](Security) for full disclosure policy.

### Is PHANTOM open source?

Yes, PHANTOM is available under a dual MIT/Apache-2.0 license.

## Development

### How can I contribute?

1. Fork the repository
2. Create a feature branch
3. Write tests for new features
4. Submit a pull request

### Where can I get help?

- GitHub Issues: Bug reports and feature requests
- Email: dxverm@pm.me

### What's on the roadmap?

See [GitHub Issues](https://github.com/DxVerm/phantom/issues) for current roadmap items including:
- Public testnet launch
- Security audits
- Mainnet deployment
- Additional DeFi modules

## Purchasing / Investment

### Is PHANTOM for sale?

Yes, PHANTOM Protocol is available for acquisition. See the `/docs/sale/` directory in the repository for:
- Valuation documentation
- IP declarations
- Transfer agreements

### Who owns PHANTOM?

PHANTOM Protocol is the original work of Daniel Jacob Vermillion. All intellectual property rights are held by the sole developer.

### How do I inquire about purchasing?

Contact: dxverm@pm.me
