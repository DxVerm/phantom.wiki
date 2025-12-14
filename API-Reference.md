# API Reference

## Crypto Module

### FHE Operations

```rust
use phantom::crypto::fhe::{FheEngine, EncryptedValue};

// Initialize FHE engine
let engine = FheEngine::new()?;

// Encrypt a value
let encrypted = engine.encrypt(42u64)?;

// Perform operations on encrypted data
let result = engine.add(&encrypted1, &encrypted2)?;
let product = engine.multiply(&encrypted1, &encrypted2)?;

// Decrypt (requires private key)
let decrypted = engine.decrypt(&result)?;
```

### Post-Quantum Signatures

```rust
use phantom::crypto::signatures::{Dilithium, KeyPair};

// Generate key pair
let keypair = Dilithium::generate_keypair()?;

// Sign a message
let signature = keypair.sign(message)?;

// Verify signature
let valid = Dilithium::verify(&keypair.public_key, message, &signature)?;
```

### Zero-Knowledge Proofs

```rust
use phantom::crypto::zk::{ZkProver, ZkVerifier};

// Create a proof
let prover = ZkProver::new(circuit)?;
let proof = prover.prove(public_inputs, private_inputs)?;

// Verify the proof
let verifier = ZkVerifier::new(circuit)?;
let valid = verifier.verify(&proof, public_inputs)?;
```

## State Module

### Merkle Tree

```rust
use phantom::state::merkle::MerkleTree;

// Create new tree
let mut tree = MerkleTree::new();

// Insert data
tree.insert(key, value)?;

// Get proof
let proof = tree.get_proof(key)?;

// Verify proof
let valid = tree.verify_proof(&proof, root)?;
```

### Storage

```rust
use phantom::state::storage::Storage;

// Open storage
let storage = Storage::open("path/to/db")?;

// Store encrypted state
storage.put(key, encrypted_value)?;

// Retrieve state
let value = storage.get(key)?;
```

## Network Module

### P2P Communication

```rust
use phantom::network::{Node, NetworkConfig};

// Create node
let config = NetworkConfig::default();
let node = Node::new(config)?;

// Connect to peer
node.connect(peer_address)?;

// Broadcast transaction
node.broadcast(transaction)?;

// Subscribe to events
node.on_transaction(|tx| {
    // Handle incoming transaction
})?;
```

## DeFi Module

### AMM

```rust
use phantom::defi::amm::{Pool, SwapParams};

// Create liquidity pool
let pool = Pool::new(token_a, token_b)?;

// Add liquidity
pool.add_liquidity(amount_a, amount_b)?;

// Execute swap
let params = SwapParams {
    amount_in: 100,
    min_amount_out: 95,
    deadline: timestamp + 3600,
};
let amount_out = pool.swap(params)?;
```

### Lending

```rust
use phantom::defi::lending::{LendingPool, CollateralParams};

// Create lending pool
let pool = LendingPool::new(asset)?;

// Deposit collateral
pool.deposit(amount)?;

// Borrow against collateral
let params = CollateralParams {
    collateral_ratio: 150, // 150%
    interest_rate: 5,      // 5% APR
};
pool.borrow(amount, params)?;

// Repay loan
pool.repay(amount)?;
```

### Staking

```rust
use phantom::defi::staking::{StakingPool, StakeParams};

// Create staking pool
let pool = StakingPool::new(token)?;

// Stake tokens
let params = StakeParams {
    amount: 1000,
    lock_period: 30 * 24 * 60 * 60, // 30 days
};
pool.stake(params)?;

// Claim rewards
let rewards = pool.claim_rewards()?;

// Unstake
pool.unstake(amount)?;
```

## Light Client

```rust
use phantom::light_client::{LightClient, SyncConfig};

// Initialize light client
let config = SyncConfig::default();
let client = LightClient::new(config)?;

// Sync headers
client.sync()?;

// Verify transaction
let valid = client.verify_transaction(tx_hash, proof)?;

// Get current state
let state = client.get_state(key)?;
```
