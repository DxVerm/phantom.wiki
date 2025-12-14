# DeFi Modules

PHANTOM includes a complete DeFi stack with privacy-preserving operations using FHE.

## Automated Market Maker (AMM)

### Overview

The AMM module implements a constant product market maker (x * y = k) with encrypted reserves.

### Features

- **Private Liquidity**: Reserves are encrypted using FHE
- **Encrypted Swaps**: Trade amounts remain confidential
- **Post-Quantum Security**: All signatures use Dilithium
- **ZK Price Proofs**: Verify fair pricing without revealing amounts

### Pool Creation

```rust
// Create a new liquidity pool
let pool = Pool::new(
    TokenConfig { symbol: "PHNTM", decimals: 18 },
    TokenConfig { symbol: "USDC", decimals: 6 },
)?;
```

### Adding Liquidity

```rust
// Deposit liquidity (amounts are encrypted)
let lp_tokens = pool.add_liquidity(
    EncryptedAmount::new(1000), // Token A
    EncryptedAmount::new(2000), // Token B
)?;
```

### Executing Swaps

```rust
// Swap tokens privately
let output = pool.swap(SwapParams {
    input_token: TokenA,
    input_amount: EncryptedAmount::new(100),
    min_output: EncryptedAmount::new(95),
    deadline: current_time + 3600,
})?;
```

## Lending Protocol

### Overview

The lending module enables collateralized borrowing with encrypted collateral ratios.

### Features

- **Private Collateral**: Collateral amounts are encrypted
- **Hidden Interest Rates**: Rates computed on encrypted values
- **Confidential Liquidations**: Protect borrower privacy
- **ZK Solvency Proofs**: Prove protocol health without exposing positions

### Depositing Collateral

```rust
// Deposit collateral into lending pool
let position = pool.deposit(DepositParams {
    asset: Asset::PHNTM,
    amount: EncryptedAmount::new(5000),
})?;
```

### Borrowing

```rust
// Borrow against collateral
let loan = pool.borrow(BorrowParams {
    collateral_position: position.id,
    borrow_asset: Asset::USDC,
    amount: EncryptedAmount::new(2000),
    max_interest_rate: 10, // 10% APR cap
})?;
```

### Repayment

```rust
// Repay loan
pool.repay(RepayParams {
    loan_id: loan.id,
    amount: EncryptedAmount::new(2100), // Principal + interest
})?;
```

### Liquidation

```rust
// Liquidate undercollateralized position
// (triggered automatically when collateral ratio < 120%)
let liquidation = pool.liquidate(position_id)?;
```

## Staking Mechanism

### Overview

The staking module enables token staking for network security and rewards.

### Features

- **Private Stakes**: Stake amounts are encrypted
- **Hidden Rewards**: Reward calculations use FHE
- **Flexible Lock Periods**: Choose your commitment level
- **Compound Interest**: Auto-compound for maximum returns

### Staking Tokens

```rust
// Stake tokens
let stake = pool.stake(StakeParams {
    amount: EncryptedAmount::new(10000),
    lock_period: LockPeriod::Days(90),
    auto_compound: true,
})?;
```

### Claiming Rewards

```rust
// Check pending rewards (returns encrypted amount)
let pending = pool.pending_rewards(stake.id)?;

// Claim rewards
let claimed = pool.claim_rewards(stake.id)?;
```

### Unstaking

```rust
// Unstake after lock period
let unstaked = pool.unstake(UnstakeParams {
    stake_id: stake.id,
    amount: EncryptedAmount::new(5000), // Partial unstake
})?;
```

## Security Considerations

### Collateral Ratios

| Asset Type | Min Ratio | Liquidation Ratio |
|------------|-----------|-------------------|
| Stablecoins | 110% | 105% |
| Major Tokens | 150% | 120% |
| Volatile Assets | 200% | 150% |

### Interest Rate Model

Interest rates are computed using a utilization-based model:

```
Base Rate + Utilization * Slope
```

- **Base Rate**: 2% APR
- **Optimal Utilization**: 80%
- **Slope 1** (below optimal): 4%
- **Slope 2** (above optimal): 100%

### Oracle Integration

PHANTOM uses decentralized oracles with ZK proofs for price feeds:

- Median price from multiple sources
- ZK proof of price accuracy
- Time-weighted average prices (TWAP)
