# Versioned Migration (Single-Block) Reference

Complete reference for single-block migrations using `OnRuntimeUpgrade`, `UncheckedOnRuntimeUpgrade`, and the `VersionedMigration` wrapper.

---

## Option 1: VersionedMigration Wrapper (Recommended)

Automatically handles version checking. Write the migration logic as `UncheckedOnRuntimeUpgrade`, then wrap it:

```rust
use frame_support::migrations::VersionedMigration;
use frame_support::traits::UncheckedOnRuntimeUpgrade;

pub mod v1 {
    use super::*;

    /// Inner migration logic (no version checking).
    pub struct InnerMigrateV0ToV1<T: Config>(PhantomData<T>);

    impl<T: Config> UncheckedOnRuntimeUpgrade for InnerMigrateV0ToV1<T> {
        fn on_runtime_upgrade() -> Weight {
            let mut count = 0u64;

            // Drain old storage
            v0::OldStorage::<T>::drain().for_each(|(key, old_value)| {
                // Transform to new format
                let new_value = NewType {
                    data: old_value.data,
                    extra_field: Default::default(),
                };
                NewStorage::<T>::insert(key, new_value);
                count += 1;
            });

            T::DbWeight::get().reads_writes(count + 1, count + 1)
        }

        #[cfg(feature = "try-runtime")]
        fn pre_upgrade() -> Result<Vec<u8>, TryRuntimeError> {
            let count = v0::OldStorage::<T>::iter().count() as u64;
            Ok(count.encode())
        }

        #[cfg(feature = "try-runtime")]
        fn post_upgrade(state: Vec<u8>) -> Result<(), TryRuntimeError> {
            let old_count: u64 = Decode::decode(&mut &state[..])
                .expect("pre_upgrade provides valid state; qed");
            let new_count = NewStorage::<T>::iter().count() as u64;
            ensure!(new_count == old_count, "Migration lost entries");
            Ok(())
        }
    }

    /// Public migration type with automatic version guard.
    pub type MigrateV0ToV1<T> = VersionedMigration<
        0,                          // from version
        1,                          // to version
        InnerMigrateV0ToV1<T>,      // the migration logic
        Pallet<T>,                  // the pallet
        <T as frame_system::Config>::DbWeight,
    >;
}
```

### How VersionedMigration Works

1. Checks `on_chain_storage_version()` matches `version_from`
2. If yes, runs the inner migration
3. Updates on-chain storage version to `version_to`
4. If version doesn't match, returns 0 weight (no-op)

---

## Option 2: OnRuntimeUpgrade with Manual Version Check

For more control, implement `OnRuntimeUpgrade` directly:

```rust
pub mod v1 {
    use super::*;
    use frame::traits::ReservableCurrency;

    type OpaqueCall<T> = frame::traits::WrapperKeepOpaque<<T as Config>::RuntimeCall>;

    /// Old storage layout (to read pre-migration data).
    #[frame::storage_alias]
    type Calls<T: Config> = StorageMap<
        Pallet<T>,
        Identity,
        [u8; 32],
        (OpaqueCall<T>, <T as frame_system::Config>::AccountId, BalanceOf<T>),
    >;

    pub struct MigrateToV1<T, OldCurrency>(core::marker::PhantomData<(T, OldCurrency)>);

    impl<T: Config, OldCurrency> OnRuntimeUpgrade for MigrateToV1<T, OldCurrency>
    where
        OldCurrency: ReservableCurrency<T::AccountId, Balance = BalanceOf<T>>,
    {
        #[cfg(feature = "try-runtime")]
        fn pre_upgrade() -> Result<Vec<u8>, frame::try_runtime::TryRuntimeError> {
            log!(info, "Number of calls to refund and delete: {}", Calls::<T>::iter().count());
            Ok(Vec::new())
        }

        fn on_runtime_upgrade() -> Weight {
            let current = Pallet::<T>::in_code_storage_version();
            let onchain = Pallet::<T>::on_chain_storage_version();

            // Version guard: skip if already migrated
            if onchain > 0 {
                log!(info, "MigrateToV1 should be removed");
                return T::DbWeight::get().reads(1);
            }

            // Drain old storage and refund deposits
            let mut call_count = 0u64;
            Calls::<T>::drain().for_each(|(_call_hash, (_data, caller, deposit))| {
                OldCurrency::unreserve(&caller, deposit);
                call_count.saturating_inc();
            });

            // Update on-chain version
            current.put::<Pallet<T>>();

            T::DbWeight::get().reads_writes(
                call_count.saturating_add(1),
                call_count.saturating_mul(2).saturating_add(1),
            )
        }

        #[cfg(feature = "try-runtime")]
        fn post_upgrade(_state: Vec<u8>) -> Result<(), frame::try_runtime::TryRuntimeError> {
            ensure!(
                Calls::<T>::iter().count() == 0,
                "there are some dangling calls that need to be destroyed and refunded"
            );
            Ok(())
        }
    }
}
```

---

## Storage Alias Patterns

### StorageMap alias

```rust
#[frame::storage_alias]
type OldMap<T: Config> = StorageMap<
    Pallet<T>,
    Blake2_128Concat,
    <T as frame_system::Config>::AccountId,
    OldValueType,
>;
```

### StorageValue alias

```rust
#[frame::storage_alias]
type OldValue<T: Config> = StorageValue<Pallet<T>, u32, ValueQuery>;
```

### StorageDoubleMap alias

```rust
#[frame::storage_alias]
type OldDoubleMap<T: Config> = StorageDoubleMap<
    Pallet<T>,
    Twox64Concat,
    <T as frame_system::Config>::AccountId,
    Blake2_128Concat,
    [u8; 32],
    OldMultisigData,
>;
```

---

## Weight Return Patterns

### Counted operations

```rust
fn on_runtime_upgrade() -> Weight {
    let count = OldStorage::<T>::drain().count() as u64;

    T::DbWeight::get().reads_writes(
        count + 1,           // reads: drain each entry + version check
        count * 2 + 1,       // writes: remove old + insert new + set version
    )
}
```

### No-op guard

```rust
fn on_runtime_upgrade() -> Weight {
    if Pallet::<T>::on_chain_storage_version() >= 1 {
        return T::DbWeight::get().reads(1); // Only version check
    }
    // ... actual migration ...
}
```

---

## Runtime Registration

Single-block migrations go in the `Executive` type:

```rust
/// Tuple of migrations to run on runtime upgrade.
type Migrations = (
    pallet_multisig::migrations::v1::MigrateToV1<Runtime, Balances>,
    pallet_staking::migrations::v15::MigrateV14ToV15<Runtime>,
);

pub type Executive = frame_executive::Executive<
    Runtime,
    Block,
    frame_system::ChainContext<Runtime>,
    Runtime,
    AllPalletsWithSystem,
    Migrations,  // <-- single-block migrations listed here
>;
```

---

## try-runtime Testing

```bash
# Build with try-runtime feature
cargo build --release --features try-runtime

# Test against live chain
try-runtime --runtime ./target/release/wbuild/runtime.wasm \
    on-runtime-upgrade live --uri wss://rpc.polkadot.io
```

This will:
1. Connect to the live chain
2. Run `pre_upgrade()` for all migrations
3. Execute `on_runtime_upgrade()`
4. Run `post_upgrade()` with state from `pre_upgrade()`
5. Report any failures
