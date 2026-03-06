# Pallet Structure Reference

Complete templates and patterns for FRAME pallet development.

---

## Complete lib.rs Skeleton

```rust
//! # My Pallet
//!
//! Description of what this pallet does.
//!
//! - [`Config`]
//! - [`Call`]
//!
//! ## Overview
//!
//! Detailed description of the pallet's purpose and functionality.
//!
//! ## Interface
//!
//! ### Dispatchable Functions
//!
//! * `do_something` - Description.

// Ensure we're `no_std` when compiling for Wasm.
#![cfg_attr(not(feature = "std"), no_std)]

mod benchmarking;
pub mod migrations;
mod tests;
pub mod weights;

extern crate alloc;
use alloc::{boxed::Box, vec, vec::Vec};
use frame::{
    prelude::*,
    traits::{
        fungible::{Inspect, InspectHold, Mutate, MutateHold},
        tokens::Precision,
    },
};
use frame_system::RawOrigin;
pub use weights::WeightInfo;

/// Re-export all pallet items.
pub use pallet::*;

/// The log target of this pallet.
pub const LOG_TARGET: &'static str = "runtime::my_pallet";

// Logging macro
#[macro_export]
macro_rules! log {
    ($level:tt, $patter:expr $(, $values:expr)* $(,)?) => {
        log::$level!(
            target: crate::LOG_TARGET,
            concat!("[{:?}] ", $patter),
            <frame_system::Pallet<T>>::block_number() $(, $values)*
        )
    };
}

// Type aliases for readability
pub type BalanceOf<T> =
    <<T as Config>::Fungible as Inspect<<T as frame_system::Config>::AccountId>>::Balance;

// Custom types (or put in types.rs)
#[derive(
    Clone, Eq, PartialEq, Encode, Decode, DecodeWithMemTracking,
    Default, Debug, TypeInfo, MaxEncodedLen,
)]
pub struct MyData<Balance, AccountId> {
    pub amount: Balance,
    pub owner: AccountId,
}

#[frame::pallet]
pub mod pallet {
    use super::*;

    // --- Composite Enums ---

    /// A reason for holding funds.
    #[pallet::composite_enum]
    pub enum HoldReason {
        /// Funds held for an operation deposit.
        MyOperation,
    }

    // --- Config ---

    #[pallet::config]
    pub trait Config: frame_system::Config {
        /// The overarching event type.
        #[allow(deprecated)]
        type RuntimeEvent: From<Event<Self>>
            + IsType<<Self as frame_system::Config>::RuntimeEvent>;

        /// The overarching call type.
        type RuntimeCall: Parameter
            + Dispatchable<RuntimeOrigin = Self::RuntimeOrigin, PostInfo = PostDispatchInfo>
            + GetDispatchInfo
            + From<frame_system::Call<Self>>;

        /// The currency type, used for deposits.
        type Fungible: Inspect<Self::AccountId>
            + Mutate<Self::AccountId>
            + InspectHold<Self::AccountId, Reason: From<HoldReason>>
            + MutateHold<Self::AccountId, Reason: From<HoldReason>>;

        /// The base deposit amount.
        #[pallet::constant]
        type DepositBase: Get<BalanceOf<Self>>;

        /// Maximum number of items.
        #[pallet::constant]
        type MaxItems: Get<u32>;

        /// Weight information for extrinsics in this pallet.
        type WeightInfo: weights::WeightInfo;

        /// Query the current block number.
        type BlockNumberProvider: BlockNumberProvider;
    }

    // --- Pallet Struct ---

    const STORAGE_VERSION: StorageVersion = StorageVersion::new(1);

    #[pallet::pallet]
    #[pallet::storage_version(STORAGE_VERSION)]
    pub struct Pallet<T>(_);

    // --- Storage ---

    #[pallet::storage]
    pub type SomeValue<T: Config> = StorageValue<_, u32, ValueQuery>;

    #[pallet::storage]
    pub type Items<T: Config> = StorageMap<
        _,
        Blake2_128Concat,
        T::AccountId,
        MyData<BalanceOf<T>, T::AccountId>,
    >;

    // --- Errors ---

    #[pallet::error]
    pub enum Error<T> {
        /// Item not found in storage.
        NotFound,
        /// Caller is not the owner.
        NotOwner,
        /// Too many items.
        TooManyItems,
        /// Insufficient balance for deposit.
        InsufficientBalance,
    }

    // --- Events ---

    #[pallet::event]
    #[pallet::generate_deposit(pub(super) fn deposit_event)]
    pub enum Event<T: Config> {
        /// An item was created.
        ItemCreated {
            who: T::AccountId,
            amount: BalanceOf<T>,
        },
        /// An item was removed.
        ItemRemoved {
            who: T::AccountId,
        },
    }

    // --- Hooks ---

    #[pallet::hooks]
    impl<T: Config> Hooks<frame_system::pallet_prelude::BlockNumberFor<T>> for Pallet<T> {}

    // --- Dispatchables ---

    #[pallet::call]
    impl<T: Config> Pallet<T> {
        /// Create a new item with a deposit.
        #[pallet::call_index(0)]
        #[pallet::weight(T::WeightInfo::create_item())]
        pub fn create_item(
            origin: OriginFor<T>,
            amount: BalanceOf<T>,
        ) -> DispatchResult {
            let who = ensure_signed(origin)?;

            // Validate
            ensure!(!Items::<T>::contains_key(&who), Error::<T>::TooManyItems);

            // Hold deposit
            T::Fungible::hold(&HoldReason::MyOperation.into(), &who, amount)?;

            // Write
            Items::<T>::insert(&who, MyData { amount, owner: who.clone() });

            // Emit event
            Self::deposit_event(Event::ItemCreated { who, amount });
            Ok(())
        }

        /// Remove an item and return the deposit.
        #[pallet::call_index(1)]
        #[pallet::weight(T::WeightInfo::remove_item())]
        pub fn remove_item(origin: OriginFor<T>) -> DispatchResult {
            let who = ensure_signed(origin)?;

            // Validate
            let item = Items::<T>::get(&who).ok_or(Error::<T>::NotFound)?;
            ensure!(item.owner == who, Error::<T>::NotOwner);

            // Release deposit
            let _ = T::Fungible::release(
                &HoldReason::MyOperation.into(),
                &who,
                item.amount,
                Precision::BestEffort,
            );

            // Write
            Items::<T>::remove(&who);

            // Emit event
            Self::deposit_event(Event::ItemRemoved { who });
            Ok(())
        }
    }
}

// --- Helper functions (outside pallet module) ---

impl<T: Config> Pallet<T> {
    /// A public helper function.
    pub fn item_count() -> u32 {
        Items::<T>::iter().count() as u32
    }

    /// An internal helper function.
    pub(crate) fn calculate_deposit() -> BalanceOf<T> {
        T::DepositBase::get()
    }
}
```

---

## Complete Cargo.toml Template

```toml
[package]
name = "pallet-my-pallet"
version = "1.0.0"
authors.workspace = true
edition.workspace = true
license = "Apache-2.0"
homepage.workspace = true
repository.workspace = true
description = "FRAME pallet for doing something"
readme = "README.md"

[lints]
workspace = true

[package.metadata.docs.rs]
targets = ["x86_64-unknown-linux-gnu"]

[dependencies]
codec = { workspace = true }
frame = { workspace = true, features = ["runtime"] }
scale-info = { features = ["derive"], workspace = true }

# third party
log = { workspace = true }

[dev-dependencies]
pallet-balances = { workspace = true, default-features = true }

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
try-runtime = [
    "frame/try-runtime",
    "pallet-balances/try-runtime",
]
```

---

## Complete Test Mock Runtime Template

```rust
// tests.rs

#![cfg(test)]

use super::*;
use crate as pallet_my_pallet;
use frame::{prelude::*, runtime::prelude::*, testing_prelude::*};

type Block = frame_system::mocking::MockBlockU32<Test>;

construct_runtime!(
    pub struct Test {
        System: frame_system,
        Balances: pallet_balances,
        MyPallet: pallet_my_pallet,
    }
);

#[derive_impl(frame_system::config_preludes::TestDefaultConfig)]
impl frame_system::Config for Test {
    type Block = Block;
    type AccountData = pallet_balances::AccountData<u64>;
}

#[derive_impl(pallet_balances::config_preludes::TestDefaultConfig)]
impl pallet_balances::Config for Test {
    type ReserveIdentifier = [u8; 8];
    type AccountStore = System;
    type RuntimeHoldReason = RuntimeHoldReason;
}

parameter_types! {
    pub static DepositBase: u64 = 1;
}

impl Config for Test {
    type RuntimeEvent = RuntimeEvent;
    type RuntimeCall = RuntimeCall;
    type Fungible = Balances;
    type DepositBase = DepositBase;
    type MaxItems = ConstU32<100>;
    type WeightInfo = ();
    type BlockNumberProvider = frame_system::Pallet<Test>;
}

pub fn new_test_ext() -> TestState {
    let mut t = frame_system::GenesisConfig::<Test>::default().build_storage().unwrap();
    pallet_balances::GenesisConfig::<Test> {
        balances: vec![(1, 100), (2, 100), (3, 100), (4, 50), (5, 20)],
        ..Default::default()
    }
    .assimilate_storage(&mut t)
    .unwrap();
    let mut ext = TestState::new(t);
    ext.execute_with(|| System::set_block_number(1));
    ext
}

// --- Tests ---

#[test]
fn create_item_works() {
    new_test_ext().execute_with(|| {
        assert_ok!(MyPallet::create_item(RuntimeOrigin::signed(1), 10));
        assert!(Items::<Test>::contains_key(1));
        System::assert_last_event(
            Event::ItemCreated { who: 1, amount: 10 }.into(),
        );
    });
}

#[test]
fn create_item_fails_insufficient_balance() {
    new_test_ext().execute_with(|| {
        assert_noop!(
            MyPallet::create_item(RuntimeOrigin::signed(5), 100),
            pallet_balances::Error::<Test>::InsufficientBalance
        );
    });
}

#[test]
fn remove_item_works() {
    new_test_ext().execute_with(|| {
        assert_ok!(MyPallet::create_item(RuntimeOrigin::signed(1), 10));
        assert_ok!(MyPallet::remove_item(RuntimeOrigin::signed(1)));
        assert!(!Items::<Test>::contains_key(1));
    });
}
```

---

## Common Derive Combinations

### For storage structs

```rust
#[derive(
    Clone, Eq, PartialEq, Encode, Decode, DecodeWithMemTracking,
    Default, Debug, TypeInfo, MaxEncodedLen,
)]
```

### For structs with bounded generics

```rust
#[derive(Clone, Eq, PartialEq, Encode, Decode, Default, Debug, TypeInfo, MaxEncodedLen, DecodeWithMemTracking)]
#[scale_info(skip_type_params(MaxApprovals))]
pub struct MyStruct<Balance, AccountId, MaxApprovals>
where
    MaxApprovals: Get<u32>,
{
    pub amount: Balance,
    pub owner: AccountId,
    pub approvals: BoundedVec<AccountId, MaxApprovals>,
}
```

### For simple enums

```rust
#[derive(Clone, Encode, Decode, Eq, PartialEq, Debug, MaxEncodedLen, TypeInfo)]
pub enum Status {
    Active,
    Inactive,
    Pending,
}
```

---

## no_std and alloc Pattern

```rust
// At crate root
#![cfg_attr(not(feature = "std"), no_std)]
extern crate alloc;
use alloc::{boxed::Box, vec, vec::Vec};

// For try-runtime only imports
#[cfg(feature = "try-runtime")]
extern crate alloc;
#[cfg(feature = "try-runtime")]
use alloc::{collections::btree_map::BTreeMap, vec::Vec};
```
