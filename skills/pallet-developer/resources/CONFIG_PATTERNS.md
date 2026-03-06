# Config Patterns Reference

Common `Config` trait patterns, associated types, and runtime configuration examples.

---

## Common Config Associated Types

### RuntimeEvent (required)

```rust
/// The overarching event type.
#[allow(deprecated)]
type RuntimeEvent: From<Event<Self>> + IsType<<Self as frame_system::Config>::RuntimeEvent>;
```

### RuntimeCall (for pallets that dispatch calls)

```rust
/// The overarching call type.
type RuntimeCall: Parameter
    + Dispatchable<RuntimeOrigin = Self::RuntimeOrigin, PostInfo = PostDispatchInfo>
    + GetDispatchInfo
    + From<frame_system::Call<Self>>;
```

### Currency / Fungible

Modern (fungible traits):
```rust
/// The currency type using modern fungible traits.
type Fungible: Inspect<Self::AccountId>
    + Mutate<Self::AccountId>
    + InspectHold<Self::AccountId, Reason: From<HoldReason>>
    + MutateHold<Self::AccountId, Reason: From<HoldReason>>;
```

Legacy (Currency trait, avoid in new pallets):
```rust
/// The currency type (deprecated, use Fungible traits instead).
type Currency: Currency<Self::AccountId> + ReservableCurrency<Self::AccountId>;
```

### WeightInfo

```rust
/// Weight information for extrinsics in this pallet.
type WeightInfo: weights::WeightInfo;
```

### BlockNumberProvider

```rust
/// Query the current block number.
type BlockNumberProvider: BlockNumberProvider;
```

### Custom Origins

```rust
/// Origin that can execute force operations.
type ForceOrigin: EnsureOrigin<Self::RuntimeOrigin>;

/// Origin that can update parameters.
type UpdateOrigin: EnsureOrigin<Self::RuntimeOrigin>;

/// Origin that can approve proposals.
type ApproveOrigin: EnsureOrigin<Self::RuntimeOrigin>;
```

### Constants

```rust
/// The base deposit amount.
#[pallet::constant]
type DepositBase: Get<BalanceOf<Self>>;

/// The per-item deposit factor.
#[pallet::constant]
type DepositFactor: Get<BalanceOf<Self>>;

/// Maximum number of items.
#[pallet::constant]
type MaxItems: Get<u32>;
```

### Handler Traits

```rust
/// Handler for unbalanced decreases (burns).
type BurnDestination: OnUnbalanced<NegativeImbalanceOf<Self, I>>;

/// Processing spends.
type SpendFunds: SpendFunds<Self, I>;

/// Payment mechanism.
type Paymaster: Pay<Beneficiary = Self::Beneficiary, AssetKind = Self::AssetKind>;
```

---

## Loose Coupling Patterns

### Trait Objects (correct)

```rust
// Depend on abstract traits, not concrete pallets
#[pallet::config]
pub trait Config: frame_system::Config {
    type Fungible: Inspect<Self::AccountId> + Mutate<Self::AccountId>;
}
```

### Concrete Types (avoid)

```rust
// Don't do this -- tightly couples to pallet_balances
#[pallet::config]
pub trait Config: frame_system::Config + pallet_balances::Config {
    // Bad: requires pallet_balances in your runtime
}
```

### Instance Support

For pallets that can have multiple instances (like assets):

```rust
#[pallet::config]
pub trait Config<I: 'static = ()>: frame_system::Config {
    type RuntimeEvent: From<Event<Self, I>>
        + IsType<<Self as frame_system::Config>::RuntimeEvent>;
}
```

---

## Runtime Configuration Examples

### From the multisig pallet (tests):

```rust
impl pallet_multisig::Config for Test {
    type RuntimeEvent = RuntimeEvent;
    type RuntimeCall = RuntimeCall;
    type Fungible = Balances;
    type DepositBase = MultisigDepositBase;
    type DepositFactor = MultisigDepositFactor;
    type MaxSignatories = ConstU32<3>;
    type WeightInfo = ();
    type BlockNumberProvider = frame_system::Pallet<Test>;
}
```

### From a production runtime:

```rust
impl pallet_multisig::Config for Runtime {
    type RuntimeEvent = RuntimeEvent;
    type RuntimeCall = RuntimeCall;
    type Fungible = Balances;
    type DepositBase = ConstU128<100_000_000_000>;
    type DepositFactor = ConstU128<10_000_000_000>;
    type MaxSignatories = ConstU32<100>;
    type WeightInfo = pallet_multisig::weights::SubstrateWeight<Runtime>;
    type BlockNumberProvider = frame_system::Pallet<Runtime>;
}
```

### With custom origins:

```rust
impl pallet_treasury::Config for Runtime {
    type RejectOrigin = EnsureRootOrHalfCouncil;
    type ApproveOrigin = EnsureRootOrTwoThirdsCouncil;
    type SpendOrigin = EnsureWithSuccess<EnsureRoot<AccountId>, AccountId, MaxBalance>;
}
```

---

## EnsureOrigin Variants

| Type | Description |
|------|-------------|
| `EnsureRoot<AccountId>` | Only root/sudo |
| `EnsureSigned<AccountId>` | Any signed account |
| `EnsureSignedBy<Who, AccountId>` | Specific account(s) |
| `EnsureRootOrHalfCouncil` | Root or 50%+ council votes |
| `EnsureRootOrTwoThirdsCouncil` | Root or 67%+ council votes |
| `EnsureNone` | Must be unsigned |
| `EnsureWithSuccess<Origin, AccountId, Success>` | Origin with success value |

---

## Get<T> Patterns

### Compile-time constants

```rust
type MaxItems = ConstU32<100>;
type DepositBase = ConstU128<1_000_000>;
type ExistentialDeposit = ConstU64<1>;
```

### Runtime-configurable (for tests)

```rust
parameter_types! {
    pub static DepositBase: u64 = 1;
    pub static DepositFactor: u64 = 1;
}

impl Config for Test {
    type DepositBase = DepositBase;
    type DepositFactor = DepositFactor;
}
```

### Dynamic (from another pallet)

```rust
type BlockNumber = frame_system::Pallet<Runtime>;
```

---

## Type Alias Patterns

```rust
// Balance type from the Fungible trait
pub type BalanceOf<T> =
    <<T as Config>::Fungible as Inspect<<T as frame_system::Config>::AccountId>>::Balance;

// Block number from a custom provider
pub type BlockNumberFor<T> =
    <<T as Config>::BlockNumberProvider as BlockNumberProvider>::BlockNumber;

// For instance pallets
pub type DepositBalanceOf<T, I = ()> =
    <<T as Config<I>>::Currency as Currency<<T as SystemConfig>::AccountId>>::Balance;
```
