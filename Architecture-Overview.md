# Architecture Overview

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      PHANTOM Protocol                        │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Light     │  │    DeFi     │  │      Network        │  │
│  │   Client    │  │   Modules   │  │       Layer         │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
│         │                │                     │             │
│  ┌──────┴────────────────┴─────────────────────┴──────────┐  │
│  │                    State Layer                         │  │
│  │    ┌────────────┐  ┌────────────┐  ┌────────────┐     │  │
│  │    │   Merkle   │  │  Storage   │  │ Consensus  │     │  │
│  │    │    Tree    │  │   Engine   │  │   Module   │     │  │
│  │    └────────────┘  └────────────┘  └────────────┘     │  │
│  └────────────────────────────────────────────────────────┘  │
│                              │                               │
│  ┌───────────────────────────┴────────────────────────────┐  │
│  │                  Cryptographic Layer                   │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────────┐   │  │
│  │  │    FHE     │  │ Dilithium  │  │   ZK Proofs   │   │  │
│  │  │   (TFHE)   │  │   + Kyber  │  │   (Groth16)   │   │  │
│  │  └────────────┘  └────────────┘  └────────────────┘   │  │
│  └────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Layer Details

### Cryptographic Layer

The foundation of PHANTOM's security:

| Component | Implementation | Purpose |
|-----------|---------------|---------|
| FHE | TFHE-rs | Computation on encrypted data |
| Signatures | Dilithium (FIPS 204) | Post-quantum digital signatures |
| KEM | Kyber (FIPS 203) | Post-quantum key encapsulation |
| ZK Proofs | Groth16 (arkworks) | Zero-knowledge verification |

### State Layer

Manages blockchain state with privacy:

- **Merkle Tree**: Efficient state commitments and proofs
- **Storage Engine**: Persistent encrypted state storage
- **Consensus Module**: Byzantine fault-tolerant agreement

### Application Layer

User-facing functionality:

- **DeFi Modules**: AMM, lending, staking
- **Light Client**: Resource-efficient verification
- **Network**: P2P communication and gossip

## Data Flow

```
User Transaction
       │
       ▼
┌──────────────────┐
│  Encrypt (FHE)   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Sign (Dilithium)│
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Broadcast (P2P)  │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Validate (ZK)    │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Consensus (BFT)  │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Update State     │
└──────────────────┘
```

## Key Design Decisions

### Why Post-Quantum Cryptography?

Quantum computers threaten current cryptographic standards. PHANTOM uses NIST-approved post-quantum algorithms:

- **Dilithium**: Lattice-based signatures, resistant to Shor's algorithm
- **Kyber**: Lattice-based KEM for secure key exchange

### Why FHE?

Fully Homomorphic Encryption enables:

- Private smart contracts
- Encrypted DeFi operations
- Hidden transaction amounts
- Confidential voting

### Why Zero-Knowledge Proofs?

ZK proofs provide:

- Efficient verification without revealing data
- Scalable state transitions
- Privacy-preserving compliance proofs
