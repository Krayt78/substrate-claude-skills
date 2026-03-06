# Stepped Migration (Multi-Block) Reference

Complete reference for the `SteppedMigration` trait used for large or unbounded storage migrations that may span multiple blocks.

---

## SteppedMigration Trait

```rust
pub trait SteppedMigration {
    /// Type for tracking progress across blocks.
    type Cursor: codec::FullCodec + codec::MaxEncodedLen;

    /// Unique identifier for this migration.
    type Identifier: codec::FullCodec + codec::MaxEncodedLen;

    /// Return the unique identifier for this migration.
    fn id() -> Self::Identifier;

    /// Execute a single step of the migration.
    /// Returns:
    /// - Ok(None) -- migration complete
    /// - Ok(Some(cursor)) -- more work to do, resume from cursor
    /// - Err(SteppedMigrationError) -- error (e.g., insufficient weight)
    fn step(
        cursor: Option<Self::Cursor>,
        meter: &mut WeightMeter,
    ) -> Result<Option<Self::Cursor>, SteppedMigrationError>;

    /// Pre-flight check before migration starts (try-runtime only).
    #[cfg(feature = "try-runtime")]
    fn pre_upgrade() -> Result<Vec<u8>, TryRuntimeError> { Ok(Vec::new()) }

    /// Post-flight verification after migration completes (try-runtime only).
    #[cfg(feature = "try-runtime")]
    fn post_upgrade(_state: Vec<u8>) -> Result<(), TryRuntimeError> { Ok(()) }
}
```

---

## Complete Implementation

From `substrate/frame/multisig/src/migrations.rs`:

```rust
use crate::*;
use frame::prelude::*;

pub mod v2 {
    use super::*;
    use frame::{
        deps::frame_support::{
            migrations::{MigrationId, SteppedMigration, SteppedMigrationError},
            weights::WeightMeter,
        },
        traits::ReservableCurrency,
    };

    #[cfg(feature = "try-runtime")]
    extern crate alloc;
    #[cfg(feature = "try-runtime")]
    use alloc::{collections::btree_map::BTreeMap, vec::Vec};
    #[cfg(feature = "try-runtime")]
    use frame::deps::sp_runtime::TryRuntimeError;

    /// Unique pallet identifier for the migration system.
    /// Length must match the const generic on MigrationId.
    const PALLET_MIGRATIONS_ID: &[u8; 15] = b"pallet-multisig";

    pub struct LazyMigrationV1ToV2<T, OldCurrency>(core::marker::PhantomData<(T, OldCurrency)>);

    impl<T, OldCurrency> SteppedMigration for LazyMigrationV1ToV2<T, OldCurrency>
    where
        T: Config,
        OldCurrency: ReservableCurrency<T::AccountId, Balance = BalanceOf<T>>,
    {
        /// Cursor stores the raw storage key of the last processed entry.
        /// BoundedVec<u8, ConstU32<256>> is large enough for any storage key.
        type Cursor = BoundedVec<u8, ConstU32<256>>;

        /// MigrationId<N> where N matches the length of PALLET_MIGRATIONS_ID.
        type Identifier = MigrationId<15>;

        fn id() -> Self::Identifier {
            MigrationId {
                pallet_id: *PALLET_MIGRATIONS_ID,
                version_from: 1,
                version_to: 2,
            }
        }

        fn step(
            mut cursor: Option<Self::Cursor>,
            meter: &mut WeightMeter,
        ) -> Result<Option<Self::Cursor>, SteppedMigrationError> {
            // Weight for one migration step (use benchmark-derived weight)
            let required = T::WeightInfo::v2_migration_step(T::MaxSignatories::get());

            // Pre-check: ensure we have enough weight for at least one step
            if meter.remaining().any_lt(required) {
                return Err(SteppedMigrationError::InsufficientWeight { required });
            }

            // Get iterator -- resume from cursor or start fresh
            let mut iter = if let Some(ref last_key) = cursor {
                Multisigs::<T>::iter_from(last_key.to_vec())
            } else {
                Multisigs::<T>::iter()
            };

            // Process entries in a loop until weight runs out
            loop {
                // Try to consume weight for one step
                if meter.try_consume(required).is_err() {
                    break; // Out of weight -- will resume next block
                }

                if let Some((multisig_account, call_hash, multisig_data)) = iter.next() {
                    // === Per-entry migration logic ===
                    if !multisig_data.deposit.is_zero() {
                        let depositor = &multisig_data.depositor;
                        let deposit = multisig_data.deposit;

                        // Unreserve old balance
                        let remaining = OldCurrency::unreserve(depositor, deposit);

                        // Hold with new fungible trait
                        let to_hold = deposit.saturating_sub(remaining);
                        if !to_hold.is_zero() {
                            if let Err(err) = T::Fungible::hold(
                                &HoldReason::MultisigOperation.into(),
                                depositor,
                                to_hold,
                            ) {
                                log!(error, "Migration: Failed to hold: {:?}", err);
                                // Don't fail -- continue with next entry
                            }
                        }
                    }

                    // Update cursor to current position
                    let raw_key =
                        Multisigs::<T>::hashed_key_for(&multisig_account, &call_hash);
                    cursor = Some(
                        BoundedVec::try_from(raw_key).unwrap_or_else(|mut raw_key| {
                            raw_key.truncate(256);
                            BoundedVec::try_from(raw_key)
                                .expect("truncated to bound; qed")
                        }),
                    );
                } else {
                    // Iterator exhausted -- migration complete
                    log!(info, "Migration v1 to v2 complete");
                    return Ok(None);
                }
            }

            // Return cursor to resume in the next block
            Ok(cursor)
        }
    }
}
```

---

## Cursor Patterns

### BoundedVec Cursor (raw storage keys)

Most common pattern -- stores the raw storage key:

```rust
type Cursor = BoundedVec<u8, ConstU32<256>>;

// Update cursor after processing an entry
let raw_key = MyStorage::<T>::hashed_key_for(&key1, &key2);
cursor = Some(BoundedVec::try_from(raw_key).unwrap_or_else(|mut raw_key| {
    raw_key.truncate(256);
    BoundedVec::try_from(raw_key).expect("truncated to bound; qed")
}));

// Resume from cursor
let mut iter = if let Some(ref last_key) = cursor {
    MyStorage::<T>::iter_from(last_key.to_vec())
} else {
    MyStorage::<T>::iter()
};
```

### Simple Key Cursor

For StorageMap with simple keys:

```rust
type Cursor = BoundedVec<u8, ConstU32<64>>;

// Using the key directly
let raw_key = MyMap::<T>::hashed_key_for(&account_id);
cursor = Some(BoundedVec::try_from(raw_key).expect("key fits; qed"));
```

---

## WeightMeter Usage

```rust
// Check if enough weight remains before starting
if meter.remaining().any_lt(required) {
    return Err(SteppedMigrationError::InsufficientWeight { required });
}

// Try to consume weight (returns Err if insufficient)
if meter.try_consume(required).is_err() {
    break; // Stop processing, resume later
}
```

---

## SteppedMigrationError Variants

```rust
pub enum SteppedMigrationError {
    /// Not enough weight to perform the next step.
    InsufficientWeight { required: Weight },
    /// The migration encountered an invalid state.
    InvalidCursor,
    /// The migration failed for another reason.
    Failed,
}
```

---

## Iterator Patterns

### StorageMap iteration

```rust
// Start from beginning
let mut iter = MyMap::<T>::iter();

// Resume from cursor
let mut iter = MyMap::<T>::iter_from(last_key.to_vec());

// Get next entry (key, value)
if let Some((key, value)) = iter.next() { ... }
```

### StorageDoubleMap iteration

```rust
// Start from beginning (returns key1, key2, value)
let mut iter = MyDoubleMap::<T>::iter();

// Resume from cursor
let mut iter = MyDoubleMap::<T>::iter_from(last_key.to_vec());

// Get next entry
if let Some((key1, key2, value)) = iter.next() { ... }

// Get hashed key for cursor
let raw_key = MyDoubleMap::<T>::hashed_key_for(&key1, &key2);
```

---

## Runtime Registration

Stepped migrations are registered with `pallet_migrations`:

```rust
impl pallet_migrations::Config for Runtime {
    type Migrations = (
        pallet_multisig::migrations::v2::LazyMigrationV1ToV2<Runtime, Balances>,
    );

    // For benchmarks
    #[cfg(feature = "runtime-benchmarks")]
    type Migrations = pallet_migrations::mock_helpers::MockedMigrations;
}
```
