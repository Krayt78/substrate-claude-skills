---
name: benchmark-weights
description: Creates and updates FRAME pallet benchmarks and weight files. Encodes the #[benchmarks]/#[benchmark] macro structure, Linear parameter ranges, setup patterns, WeightInfo traits, and frame-omni-bencher usage. Use when adding or updating extrinsic weights.
---

# Benchmark & Weights

## 1. Purpose

Help create benchmarks that produce accurate weight functions for FRAME pallet extrinsics. Covers the full pipeline from benchmark definition to weight file generation. Weights are critical for preventing DoS attacks -- every dispatchable must have a weight proportional to its computational cost.

## 2. When to Use This Skill

- Adding benchmarks for new dispatchable functions
- Updating benchmarks when extrinsic logic changes
- Creating or updating `WeightInfo` traits and implementations
- Running `frame-omni-bencher` to generate weight files
- Adding benchmark-specific setup code
- Benchmarking migration steps or hooks (`on_initialize`, `on_finalize`)

## 3. Platform Detection

Look for these indicators:
- `#[benchmarks]` or `#[benchmark]` macros
- `benchmarking.rs` files in pallet `src/` directories
- `weights.rs` with `WeightInfo` trait
- `runtime-benchmarks` feature in `Cargo.toml`
- `#[pallet::weight(...)]` annotations on dispatchables

---

## 4. Benchmarking File Structure

The benchmark file lives at `src/benchmarking.rs` and is feature-gated:

```rust
#![cfg(feature = "runtime-benchmarks")]

use super::*;
use frame::benchmarking::prelude::*;
use crate::Pallet as MyPallet;

const SEED: u32 = 0;

// Helper/setup functions go here

#[benchmarks]
mod benchmarks {
    use super::*;

    #[benchmark]
    fn my_extrinsic(/* params */) -> Result<(), BenchmarkError> {
        // Setup
        // ...

        #[extrinsic_call]
        _(RawOrigin::Signed(caller), /* args */);

        // Post-condition assertions
        Ok(())
    }

    impl_benchmark_test_suite!(MyPallet, crate::tests::new_test_ext(), crate::tests::Test);
}
```

### Key Elements

- `#![cfg(feature = "runtime-benchmarks")]` -- entire file is gated
- `#[benchmarks]` module contains all benchmark functions
- Optional `where` clause for additional trait bounds:
  ```rust
  #[benchmarks(where T::Fungible: ReservableCurrency<T::AccountId, Balance = BalanceOf<T>>)]
  ```
- `impl_benchmark_test_suite!` at the end to test benchmarks run correctly

---

## 5. Benchmark Function Anatomy

### Basic Extrinsic Benchmark

```rust
#[benchmark]
fn as_multi_threshold_1(z: Linear<0, 10_000>) -> Result<(), BenchmarkError> {
    // 1. Setup: create accounts, fund them, prepare state
    let max_signatories = T::MaxSignatories::get().into();
    let (mut signatories, _) = setup_multi::<T>(max_signatories, z)?;
    let call: <T as Config>::RuntimeCall =
        frame_system::Call::<T>::remark { remark: vec![0; z as usize] }.into();
    let caller = signatories.pop().ok_or("signatories should have len 2 or more")?;

    // 2. Whitelist caller to exclude their account DB ops from measurement
    let caller_key = frame_system::Account::<T>::hashed_key_for(&caller);
    add_to_whitelist(caller_key.into());

    // 3. The measured call -- use #[extrinsic_call] for dispatchables
    #[extrinsic_call]
    _(RawOrigin::Signed(caller.clone()), signatories, Box::new(call));

    // 4. Post-condition assertions (verify the call did what it should)
    Ok(())
}
```

### Calling a Named Extrinsic

When the benchmark function name differs from the extrinsic:

```rust
#[benchmark]
fn as_multi_create(
    s: Linear<2, { T::MaxSignatories::get() }>,
    z: Linear<0, 10_000>,
) -> Result<(), BenchmarkError> {
    let (mut signatories, call) = setup_multi::<T>(s, z)?;
    let call_hash = call.using_encoded(blake2_256);
    let multi_account_id = Multisig::<T>::multi_account_id(&signatories, s.try_into().unwrap());
    let caller = signatories.pop().ok_or("signatories should have len 2 or more")?;
    let caller_key = frame_system::Account::<T>::hashed_key_for(&caller);
    add_to_whitelist(caller_key.into());

    // Call the `as_multi` extrinsic (not `as_multi_create`)
    #[extrinsic_call]
    as_multi(RawOrigin::Signed(caller), s as u16, signatories, None, call, Weight::zero());

    assert!(Multisigs::<T>::contains_key(multi_account_id, call_hash));
    Ok(())
}
```

### Benchmarking Non-Extrinsic Code (`#[block]`)

For hooks, migration steps, or arbitrary code:

```rust
#[benchmark]
fn v2_migration_step(s: Linear<2, { T::MaxSignatories::get() }>) -> Result<(), BenchmarkError> {
    // ... setup ...

    #[block]
    {
        // Code to benchmark -- this block is measured
        let mut iter = Multisigs::<T>::iter();
        let (account, hash, data) = iter.next().ok_or("no entry")?;
        // ... migration logic ...
    }

    // Assertions
    Ok(())
}
```

---

## 6. Linear Parameter Ranges

Parameters define the input dimensions that affect weight:

```rust
// Simple range
z: Linear<0, 10_000>

// Using runtime constants for upper bound
s: Linear<2, { T::MaxSignatories::get() }>

// Multiple parameters (multi-dimensional benchmark)
fn my_benchmark(
    s: Linear<2, { T::MaxSignatories::get() }>,
    z: Linear<0, 10_000>,
) -> Result<(), BenchmarkError> { ... }
```

The benchmarking framework will run the function at multiple points across each range and perform linear regression to derive the weight formula.

---

## 7. Setup Patterns

### Account Creation and Funding

```rust
const SEED: u32 = 0;

fn setup_multi<T: Config>(
    s: u32,
    z: u32,
) -> Result<(Vec<T::AccountId>, Box<<T as Config>::RuntimeCall>), &'static str> {
    let mut signatories: Vec<T::AccountId> = Vec::new();
    for i in 0..s {
        let signatory = account("signatory", i, SEED);
        let balance = BalanceOf::<T>::max_value() / 10u32.into();
        let _ = T::Fungible::set_balance(&signatory, balance);
        signatories.push(signatory);
    }
    signatories.sort();
    let call: <T as Config>::RuntimeCall =
        frame_system::Call::<T>::remark { remark: vec![0; z as usize] }.into();
    Ok((signatories, Box::new(call)))
}
```

### Whitelisting

Exclude certain storage reads/writes from the benchmark measurement:

```rust
let caller_key = frame_system::Account::<T>::hashed_key_for(&caller);
add_to_whitelist(caller_key.into());
```

### Pre-creating State

```rust
// Create a multisig operation before benchmarking approval
Multisig::<T>::as_multi(
    RawOrigin::Signed(caller).into(),
    s as u16,
    signatories,
    None,
    call,
    Weight::zero(),
)?;
```

---

## 8. WeightInfo Trait

Defined in `weights.rs`, one function per benchmark:

```rust
/// Weight functions needed for `pallet_multisig`.
pub trait WeightInfo {
    fn as_multi_threshold_1(z: u32) -> Weight;
    fn as_multi_create(s: u32, z: u32) -> Weight;
    fn as_multi_approve(s: u32, z: u32) -> Weight;
    fn as_multi_complete(s: u32, z: u32) -> Weight;
    fn approve_as_multi_create(s: u32) -> Weight;
    fn approve_as_multi_approve(s: u32) -> Weight;
    fn cancel_as_multi(s: u32) -> Weight;
    fn poke_deposit(s: u32) -> Weight;
    fn v2_migration_step(s: u32) -> Weight;
}
```

Referenced in Config:

```rust
#[pallet::config]
pub trait Config: frame_system::Config {
    /// Weight information for extrinsics in this pallet.
    type WeightInfo: weights::WeightInfo;
}
```

---

## 9. Generated Weight Functions

Auto-generated by `frame-omni-bencher`. Structure:

```rust
pub struct SubstrateWeight<T>(PhantomData<T>);
impl<T: frame_system::Config> WeightInfo for SubstrateWeight<T> {
    /// Storage: `Multisig::Multisigs` (r:1 w:1)
    /// Proof: `Multisig::Multisigs` (`max_values`: None, `max_size`: Some(3346), added: 5821, mode: `MaxEncodedLen`)
    /// The range of component `s` is `[2, 100]`.
    /// The range of component `z` is `[0, 10000]`.
    fn as_multi_create(s: u32, z: u32) -> Weight {
        // Proof Size summary in bytes:
        //  Measured:  `229 + s * (2 +/- 0)`
        //  Estimated: `6811`
        // Minimum execution time: 41_568_000 picoseconds.
        Weight::from_parts(29_976_762, 6811)
            // Standard Error: 1_712
            .saturating_add(Weight::from_parts(144_320, 0).saturating_mul(s.into()))
            // Standard Error: 16
            .saturating_add(Weight::from_parts(1_819, 0).saturating_mul(z.into()))
            .saturating_add(T::DbWeight::get().reads(1_u64))
            .saturating_add(T::DbWeight::get().writes(1_u64))
    }
}

// For backwards compatibility and tests.
impl WeightInfo for () {
    fn as_multi_create(s: u32, z: u32) -> Weight {
        Weight::from_parts(29_976_762, 6811)
            .saturating_add(Weight::from_parts(144_320, 0).saturating_mul(s.into()))
            .saturating_add(Weight::from_parts(1_819, 0).saturating_mul(z.into()))
            .saturating_add(RocksDbWeight::get().reads(1_u64))
            .saturating_add(RocksDbWeight::get().writes(1_u64))
    }
}
```

### Weight Components

- `Weight::from_parts(execution_time_picoseconds, proof_size_bytes)` -- two-dimensional weight
- `.saturating_add(Weight::from_parts(per_unit, 0).saturating_mul(param.into()))` -- linear scaling
- `.saturating_add(T::DbWeight::get().reads(N))` -- database read cost
- `.saturating_add(T::DbWeight::get().writes(N))` -- database write cost

---

## 10. Weight Annotations in Pallet

### Simple weight

```rust
#[pallet::call_index(3)]
#[pallet::weight(T::WeightInfo::cancel_as_multi(other_signatories.len() as u32))]
pub fn cancel_as_multi(...) -> DispatchResult { ... }
```

### Max of multiple scenarios

```rust
#[pallet::call_index(1)]
#[pallet::weight({
    let s = other_signatories.len() as u32;
    let z = call.using_encoded(|d| d.len()) as u32;

    T::WeightInfo::as_multi_create(s, z)
        .max(T::WeightInfo::as_multi_approve(s, z))
        .max(T::WeightInfo::as_multi_complete(s, z))
        .saturating_add(*max_weight)
})]
pub fn as_multi(...) -> DispatchResultWithPostInfo { ... }
```

### With additional DB operations

```rust
#[pallet::call_index(0)]
#[pallet::weight({
    let dispatch_info = call.get_dispatch_info();
    (
        T::WeightInfo::as_multi_threshold_1(call.using_encoded(|c| c.len() as u32))
            .saturating_add(T::DbWeight::get().reads_writes(1, 1))
            .saturating_add(dispatch_info.call_weight),
        dispatch_info.class,
    )
})]
pub fn as_multi_threshold_1(...) -> DispatchResultWithPostInfo { ... }
```

---

## 11. Running Benchmarks

### Build with benchmarks enabled

```bash
cargo build --release --features runtime-benchmarks -p kitchensink-runtime
```

### Generate weights with frame-omni-bencher

```bash
frame-omni-bencher v1 benchmark pallet \
    --extrinsic=* \
    --runtime=target/production/wbuild/kitchensink-runtime/kitchensink_runtime.wasm \
    --pallet=pallet_multisig \
    --header=substrate/HEADER-APACHE2 \
    --output=substrate/frame/multisig/src/weights.rs \
    --wasm-execution=compiled \
    --steps=50 \
    --repeat=20 \
    --heap-pages=4096 \
    --template=substrate/.maintain/frame-umbrella-weight-template.hbs
```

### Key flags

- `--steps=50` -- number of sample points per parameter range
- `--repeat=20` -- repetitions per sample for statistical accuracy
- `--template=...` -- Handlebars template for output format
- `--pallet=pallet_name` -- which pallet to benchmark
- `--extrinsic=*` -- benchmark all extrinsics (or specify names)

---

## 12. Cargo.toml Features

```toml
[features]
default = ["std"]
std = [
    "codec/std",
    "frame/std",
    "log/std",
    "scale-info/std",
]
runtime-benchmarks = [
    "frame/runtime-benchmarks",
    "pallet-balances/runtime-benchmarks",
]
```

---

## 13. Formatting (Mandatory Final Step)

After all code changes are complete, you MUST run these formatting checks and fix any issues:

### Rust Formatting
```bash
# Check formatting
cargo +nightly fmt --all -- --check

# If the check fails, auto-format:
cargo +nightly fmt --all
```

### TOML Formatting (only if Cargo.toml files were modified)
```bash
# Check formatting — only run on Cargo.toml files that were actually changed
taplo format --check --config .config/taplo.toml <path/to/changed/Cargo.toml>

# If the check fails, auto-format the specific files:
taplo format --config .config/taplo.toml <path/to/changed/Cargo.toml>
```

**Important**: Only format TOML files that were modified as part of this task. Do NOT run taplo on the entire workspace — if it triggers on crates we are not working on, we should not change them.

---

## 14. Checklist

Before finalizing benchmarks:

- [ ] Every dispatchable has a corresponding `#[benchmark]` function
- [ ] `Linear` parameters cover the full input range (use runtime constants for bounds)
- [ ] Setup code creates realistic on-chain conditions
- [ ] `add_to_whitelist()` used for caller accounts
- [ ] Post-condition assertions verify the benchmark executed correctly
- [ ] `impl_benchmark_test_suite!` included at end of `#[benchmarks]` module
- [ ] `WeightInfo` trait has one function per benchmark
- [ ] `#[cfg(feature = "runtime-benchmarks")]` gating on `benchmarking.rs`
- [ ] `runtime-benchmarks` feature propagated in `Cargo.toml`
- [ ] Weight annotations in pallet use `T::WeightInfo::function_name(...)`

For detailed patterns and templates, see [BENCHMARKING_PATTERNS.md](resources/BENCHMARKING_PATTERNS.md) and [WEIGHT_GENERATION.md](resources/WEIGHT_GENERATION.md).
