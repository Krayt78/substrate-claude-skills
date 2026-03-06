# Benchmarking Patterns Reference

Complete patterns and templates for FRAME pallet benchmarks.

---

## Complete Benchmark File Template

```rust
// benchmarking.rs

#![cfg(feature = "runtime-benchmarks")]

use super::*;
use frame::benchmarking::prelude::*;
use crate::Pallet as MyPallet;

const SEED: u32 = 0;

/// Helper: create and fund an account.
fn funded_account<T: Config>(name: &'static str, index: u32) -> T::AccountId {
    let account = account(name, index, SEED);
    let balance = BalanceOf::<T>::max_value() / 10u32.into();
    let _ = T::Fungible::set_balance(&account, balance);
    account
}

/// Helper: setup common state for benchmarks.
fn setup_state<T: Config>(n: u32) -> Result<Vec<T::AccountId>, &'static str> {
    let mut accounts = Vec::new();
    for i in 0..n {
        accounts.push(funded_account::<T>("participant", i));
    }
    accounts.sort();
    Ok(accounts)
}

#[benchmarks(where T::Fungible: SomeTrait<T::AccountId, Balance = BalanceOf<T>>)]
mod benchmarks {
    use super::*;

    /// Benchmark for `my_extrinsic`.
    /// `n`: Number of items to process.
    #[benchmark]
    fn my_extrinsic(n: Linear<1, { T::MaxItems::get() }>) -> Result<(), BenchmarkError> {
        // --- Setup ---
        let caller = funded_account::<T>("caller", 0);
        let items = setup_state::<T>(n)?;

        // Whitelist caller to exclude their account DB ops
        let caller_key = frame_system::Account::<T>::hashed_key_for(&caller);
        add_to_whitelist(caller_key.into());

        // --- Measured call ---
        #[extrinsic_call]
        _(RawOrigin::Signed(caller.clone()), items);

        // --- Post-conditions ---
        assert_eq!(SomeStorage::<T>::get(), Some(expected_value));
        Ok(())
    }

    /// Benchmark for a hook or non-extrinsic code.
    #[benchmark]
    fn on_initialize(n: Linear<0, 100>) -> Result<(), BenchmarkError> {
        // Setup state
        for i in 0..n {
            SomeStorage::<T>::insert(i, Data::default());
        }

        #[block]
        {
            MyPallet::<T>::on_initialize(1u32.into());
        }

        assert_eq!(ProcessedCount::<T>::get(), n);
        Ok(())
    }

    impl_benchmark_test_suite!(MyPallet, crate::tests::new_test_ext(), crate::tests::Test);
}
```

---

## Common Setup Patterns

### Account Creation

```rust
// Single account with specific seed
let caller = account::<T::AccountId>("caller", 0, SEED);

// Multiple accounts
let mut accounts: Vec<T::AccountId> = Vec::new();
for i in 0..count {
    accounts.push(account("participant", i, SEED));
}
```

### Balance Funding

```rust
// Set exact balance (replaces existing)
let _ = T::Fungible::set_balance(&account, balance);

// Fund with max balance / 10 (safe from overflow)
let balance = BalanceOf::<T>::max_value() / 10u32.into();
let _ = T::Fungible::set_balance(&account, balance);
```

### Pre-creating State

```rust
// Insert storage entries
SomeMap::<T>::insert(key, value);

// Call another extrinsic to set up state
MyPallet::<T>::create_item(
    RawOrigin::Signed(caller.clone()).into(),
    item_data,
)?;
```

### Whitelisting

Exclude specific storage keys from being counted in the benchmark:

```rust
// Whitelist caller's system account
let caller_key = frame_system::Account::<T>::hashed_key_for(&caller);
add_to_whitelist(caller_key.into());
```

---

## Where Clause for Additional Trait Bounds

When benchmarks need traits not in the pallet's `Config`:

```rust
#[benchmarks(where T::Fungible: ReservableCurrency<T::AccountId, Balance = BalanceOf<T>>)]
mod benchmarks {
    // Benchmarks can now use ReservableCurrency methods
}
```

---

## Calling Named Extrinsics

When the benchmark name differs from the extrinsic name:

```rust
#[benchmark]
fn as_multi_create(
    s: Linear<2, { T::MaxSignatories::get() }>,
    z: Linear<0, 10_000>,
) -> Result<(), BenchmarkError> {
    // ... setup ...

    // Call `as_multi` extrinsic, not `as_multi_create`
    #[extrinsic_call]
    as_multi(RawOrigin::Signed(caller), s as u16, signatories, None, call, Weight::zero());

    // ... assertions ...
    Ok(())
}
```

Use `_` to call the extrinsic with the same name as the benchmark:

```rust
#[benchmark]
fn cancel_as_multi(s: Linear<2, { T::MaxSignatories::get() }>) -> Result<(), BenchmarkError> {
    // ... setup ...

    #[extrinsic_call]
    _(RawOrigin::Signed(caller), s as u16, signatories, timepoint, call_hash);

    Ok(())
}
```

---

## Migration Step Benchmarking

```rust
#[benchmark]
fn v2_migration_step(s: Linear<2, { T::MaxSignatories::get() }>) -> Result<(), BenchmarkError> {
    // Setup: insert storage entry simulating pre-migration state
    let caller = funded_account::<T>("depositor", 0);
    let deposit = MyPallet::<T>::calculate_deposit(s as u16);

    Multisigs::<T>::insert(
        &multi_account_id,
        call_hash,
        Multisig {
            when: MyPallet::<T>::timepoint(),
            deposit,
            depositor: caller.clone(),
            approvals: BoundedVec::try_from(vec![caller.clone()])
                .map_err(|_| "too many signatories")?,
        },
    );

    // Reserve funds using old method (simulating pre-migration)
    <T::Fungible as ReservableCurrency<T::AccountId>>::reserve(&caller, deposit)
        .map_err(|_| "failed to reserve")?;

    let caller_key = frame_system::Account::<T>::hashed_key_for(&caller);
    add_to_whitelist(caller_key.into());

    #[block]
    {
        // Execute migration step logic
        let mut iter = Multisigs::<T>::iter();
        let (account, hash, data) = iter.next().ok_or("no entry")?;

        if !data.deposit.is_zero() {
            let remaining = <T::Fungible as ReservableCurrency<T::AccountId>>::unreserve(
                &data.depositor, data.deposit,
            );
            let to_hold = data.deposit.saturating_sub(remaining);
            if !to_hold.is_zero() {
                T::Fungible::hold(&HoldReason::MultisigOperation.into(), &data.depositor, to_hold)
                    .map_err(|_| "failed to hold")?;
            }
        }

        let _raw_key = Multisigs::<T>::hashed_key_for(&account, &hash);
    }

    // Verify
    assert_eq!(
        T::Fungible::balance_on_hold(&HoldReason::MultisigOperation.into(), &caller),
        deposit
    );
    Ok(())
}
```

---

## Error Handling in Benchmarks

```rust
#[benchmark]
fn my_benchmark() -> Result<(), BenchmarkError> {
    // Return string errors
    let value = storage.get(key).ok_or("value not found in storage")?;

    // Return BenchmarkError for stopping
    if condition {
        return Err(BenchmarkError::Stop("reason for stopping"));
    }

    // Propagate DispatchError from pallet calls
    MyPallet::<T>::some_call(origin, args)
        .map_err(|e| BenchmarkError::Stop("pallet call failed"))?;

    Ok(())
}
```

---

## Multiple Linear Components

For multi-dimensional benchmarks:

```rust
#[benchmark]
fn complex_operation(
    s: Linear<2, { T::MaxSignatories::get() }>,  // Signatories
    z: Linear<0, 10_000>,                          // Data length
) -> Result<(), BenchmarkError> {
    // Both `s` and `z` vary independently
    // The framework performs multivariate linear regression
    // Weight = base + a*s + b*z
    Ok(())
}
```

The generated weight function will have parameters matching the benchmark:

```rust
fn complex_operation(s: u32, z: u32) -> Weight {
    Weight::from_parts(base, proof_size)
        .saturating_add(Weight::from_parts(per_s, 0).saturating_mul(s.into()))
        .saturating_add(Weight::from_parts(per_z, 0).saturating_mul(z.into()))
        .saturating_add(T::DbWeight::get().reads(N))
        .saturating_add(T::DbWeight::get().writes(M))
}
```
