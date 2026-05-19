# Bounty #205: Solidity-to-Compact Comparison — Code Examples & Tutorial

A comprehensive technical guide showing how common Solidity patterns, data types, and smart
contract idioms translate into [Compact](https://compact.guide) — the language of the
[Vac](https://vac.dev) ecosystem for zero-knowledge–friendly smart contracts.

---

## Table of Contents

1. [Data Type Comparison](#1-data-type-comparison)
2. [Access Control Comparison](#2-access-control-comparison)
3. [Token Standard Comparison](#3-token-standard-comparison)
4. [Events vs. discloses](#4-events-vs-discloses)
5. [Common Pattern Translation](#5-common-pattern-translation)
6. [Full Example: Simple Vault](#6-full-example-simple-vault)

---

## 1. Data Type Comparison

### 1.1 Address → UserAddress

In Solidity every address is an `address` (160 bits). In Compact an account is identified by a
`UserAddress` which wraps a `Uint<31>` and is always associated with a public key.

| Solidity | Compact |
|---|---|
| `address` | `UserAddress` |
| `address payable` | `UserAddress` (all addresses can receive funds) |
| `address(this)` | `ctx.contractAddress` |
| `msg.sender` | `ctx.caller` |
| `address(0)` | `UserAddress.nullAddress()` |

**Solidity:**
```solidity
address owner;
function transferOwnership(address newOwner) external {
    require(newOwner != address(0));
    owner = newOwner;
}
```

**Compact:**
```
transferOwnership: (newOwner: UserAddress) -> () {
    require(newOwner != UserAddress.nullAddress());
    (owner = newOwner);
}
```

### 1.2 uint256 → Uint<64|128>

Compact does not natively support 256-bit unsigned integers outside circuits (ZK proofs).
Instead it provides bounded fixed-size integers. `Uint<64>` and `Uint<128>` are the most
common replacements.

| Solidity | Compact |
|---|---|
| `uint256` | `Uint<128>` (general), `Uint<64>` (balances often fit) |
| `uint128` | `Uint<128>` |
| `uint64` | `Uint<64>` |
| `uint8` .. `uint32` | `Uint<8>`, `Uint<16>`, `Uint<32>` |
| `uint256 public totalSupply` | `totalSupply: Mutable<Uint<128>>` |
| `++counter` | `counter += 1` |

**Solidity:**
```solidity
uint256 public totalSupply;
uint8 public decimals = 18;

function mint(uint256 amount) external {
    totalSupply += amount;
}
```

**Compact:**
```
totalSupply: Mutable<Uint<128>>

mint: (amount: Uint<64>) -> () {
    totalSupply.set(totalSupply.get(ctx) + amount);
}
```

> **Note:** Because Compact compiles to ZK circuits, using the smallest sufficient bit-width
> saves significant proving time. `Uint<64>` is almost always enough for token amounts;
> use `Uint<128>` only when aggregation is needed.

### 1.3 mapping → Map

Solidity's `mapping` maps keys to values with no iteration. Compact has `Map<K, V>`.

| Solidity | Compact |
|---|---|
| `mapping(address => uint256)` | `Map<UserAddress, Uint<64>>` |
| `mapping(uint256 => address)` | `Map<Uint<64>, UserAddress>` |
| map[key] | `map.get(ctx, key)` |
| map[key] = val | `map.set(key, val)` |
| delete map[key] | `map.delete(key)` |
| map[key]++ | `map.set(key, map.get(ctx, key) + 1)` |

**Solidity:**
```solidity
mapping(address => uint256) public balances;

function transfer(address to, uint256 amount) external {
    require(balances[msg.sender] >= amount);
    balances[msg.sender] -= amount;
    balances[to] += amount;
}
```

**Compact:**
```
balances: Map<UserAddress, Uint<64>>

transfer: (to: UserAddress, amount: Uint<64>) -> () {
    senderBalance = balances.get(ctx, ctx.caller);
    require(senderBalance >= amount);
    balances.set(ctx.caller, senderBalance - amount);
    balances.set(to, balances.get(ctx, to) + amount);
}
```

### 1.4 struct (Unchanged)

Both Solidity and Compact support structs with identical semantics — user-defined composite
types. Compact structs are automatically ZK-friendly.

**Solidity:**
```solidity
struct Vault {
    address owner;
    uint256 deposit;
    uint256 withdrawTime;
}
```

**Compact:**
```
Vault: (owner: UserAddress, deposit: Uint<128>, withdrawTime: Uint<64>)
```

---

## 2. Access Control Comparison

Solidity uses the `Ownable` pattern (OpenZeppelin) with a single `owner` address and
modifiers. Compact has **no built-in `Ownable`** — access control is managed through
public-key cryptography primitives like `ownPublicKey` and `witness`.

### 2.1 Ownable (Solidity) → ownPublicKey (Compact)

**Solidity (OpenZeppelin Ownable):**
```solidity
import "@openzeppelin/contracts/access/Ownable.sol";

contract MyContract is Ownable {
    function onlyOwnerCanDo() external onlyOwner {
        // ...
    }
}

```
The modifier `onlyOwner` checks `msg.sender == owner` internally.

**Compact equivalent using `ownPublicKey`:**
```
// Only the holder of a specific public key can call this function.
// The caller signs the transaction with their private key off-chain.
onlyPublicKey: Mutable<EdwardsPoint>

onlyOwnerCanDo: () -> () {
    require(ctx.caller.hasPublicKey(onlyPublicKey.get(ctx)));
    // ...
}
```

### 2.2 Role-Based Access → witness

For multi-role or granular permissions, use `witness` — a proof that a condition holds.

**Solidity (OpenZeppelin AccessControl):**
```solidity
import "@openzeppelin/contracts/access/AccessControl.sol";

contract MyContract is AccessControl {
    bytes32 public constant ADMIN_ROLE = keccak256("ADMIN_ROLE");
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");

    constructor() {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
    }

    function mint(address to, uint256 amount) external onlyRole(MINTER_ROLE) {
        // ...
    }
}
```

**Compact using witness:**
```
// Witness-based access: the caller provides a zero-knowledge proof that
// they satisfy the required condition (e.g., membership in a set).
mint: (to: UserAddress, amount: Uint<64>, proof: MintWitness) -> () {
    require(verifyMintWitness(proof, ctx.caller));
    // ... mint logic
}
```

| Concept | Solidity | Compact |
|---|---|---|
| Single owner | `Ownable` + `onlyOwner` modifier | `ownPublicKey` check |
| Role-based | `AccessControl` + modifiers | `witness` (ZK proof) |
| Timelock | `TimelockController` | Custom logic + `Uint<64>` timestamps |
| Multi-sig | Gnosis Safe (external) | `MultiSig` witness |

---

## 3. Token Standard Comparison

### 3.1 ERC-20 → Unshielded (U)

Compact splits tokens into two categories:
- **Unshielded (U):** Public, transparent — similar to ERC-20.
- **Shielded (S):** Private, zero-knowledge — no EVM equivalent.

**ERC-20 (Solidity):**
```solidity
contract MyToken is IERC20 {
    mapping(address => uint256) private _balances;
    uint256 private _totalSupply;

    function balanceOf(address account) external view returns (uint256) {
        return _balances[account];
    }

    function transfer(address to, uint256 amount) external returns (bool) {
        _transfer(msg.sender, to, amount);
        return true;
    }

    function _transfer(address from, address to, uint256 amount) internal {
        require(_balances[from] >= amount);
        _balances[from] -= amount;
        _balances[to] += amount;
        emit Transfer(from, to, amount);
    }
}
```

**Unshielded token (Compact):**
```
// An Unshielded token is public — every balance and transfer is visible.
// It compiles to a transparent ZK circuit (no privacy, but ZK-verifiable).
token MyToken is Unshielded<Uint<64>> {
    // Inherits: totalSupply, balanceOf, transfer, transferFrom, approve, allowance
}
```

Or a manual implementation:

```
myToken: Unshielded<Uint<64>>

constructor: () -> () {
    myToken.initialize(initialSupply: 1_000_000);
}

// transfer is built into the Unshielded trait
```

| Feature | ERC-20 | Unshielded<U> |
|---|---|---|
| Balances | `mapping(address => uint256)` | `Map<UserAddress, U>` (built-in) |
| Transfer | Custom `_transfer` | Built-in `transfer` |
| Approve/Allowance | Custom | Built-in `approve` / `allowance` |
| Events | `Transfer`, `Approval` | Auto-emitted `disclose`s |
| Decimals | Manual `decimals()` | Configurable in trait |
| ZK circuit | No | Yes — every action is a ZK proof |

### 3.2 Shielded tokens (no Solidity equivalent)

Compact's **Shielded** tokens provide private balances and transfers using zero-knowledge
proofs. There is no Ethereum equivalent (Tornado Cash is an anonymizer, not a native
private token).

```
token PrivateCoin is Shielded<Uint<64>> {
    // Balances are encrypted commitments
    // Transfers use zk-SNARKs to prove correctness without revealing amounts
}
```

---

## 4. Events vs. discloses

Solidity `event`s log data to the chain for off-chain consumption. Compact uses `disclose`
to reveal data that would otherwise be private in a ZK context.

| Solidity | Compact |
|---|---|
| `event Transfer(address from, address to, uint256 value)` | `disclose Transfer(from: UserAddress, to: UserAddress, value: Uint<64>)` |
| `emit Transfer(from, to, amount)` | `disclose Transfer(from, to, amount)` |
| `event indexed` | Automatic on first params |

**Solidity:**
```solidity
event Deposit(address indexed user, uint256 amount);

function deposit() external payable {
    emit Deposit(msg.sender, msg.value);
}
```

**Compact:**
```
Deposit: disclose (user: UserAddress, amount: Uint<64>)

deposit: (amount: Uint<64>) -> () {
    // ... deposit logic
    disclose Deposit(ctx.caller, amount);
}
```

Key difference: In Solidity, `event` is purely for logging. In Compact, `disclose` is
critical because **all data is private by default** — you must explicitly disclose
values for off-chain indexers or other users to see them.

---

## 5. Common Pattern Translation

### 5.1 Re-entrancy Guard

**Solidity:**
```solidity
bool private _locked;

modifier noReentrant() {
    require(!_locked);
    _locked = true;
    _;
    _locked = false;
}
```

**Compact:**
```
// Compact runs in a ZK circuit — there are no re-entrancy concerns because
// contract calls do not trigger recursive callback invocations.
// No guard needed.
```

### 5.2 Timelock / Vesting

**Solidity:**
```solidity
struct Vesting {
    address beneficiary;
    uint256 amount;
    uint256 startTime;
    uint256 duration;
}

function claim(Vesting memory vesting) external {
    require(block.timestamp >= vesting.startTime + vesting.duration);
    // transfer tokens
}
```

**Compact:**
```
Vesting: (beneficiary: UserAddress, amount: Uint<64>, start: Uint<64>, duration: Uint<64>)

claim: (vesting: Vesting, ctx: Context) -> () {
    require(ctx.blockTime >= vesting.start + vesting.duration);
    // transfer tokens
}
```

### 5.3 Pausable

**Solidity:**
```solidity
bool private _paused;

modifier whenNotPaused() {
    require(!_paused);
    _;
}

function pause() external onlyOwner {
    _paused = true;
}
```

**Compact:**
```
paused: Mutable<Bool>

whenNotPaused: (ctx: Context) -> () {
    require(!paused.get(ctx));
}

pause: () -> () {
    require(ctx.caller.hasPublicKey(ownerPubKey));
    paused.set(true);
}
```

### 5.4 Pull-over-Push (Withdrawal Pattern)

**Solidity:**
```solidity
mapping(address => uint256) public pendingWithdrawals;

function withdraw() external {
    uint256 amount = pendingWithdrawals[msg.sender];
    pendingWithdrawals[msg.sender] = 0;
    payable(msg.sender).transfer(amount);
}
```

**Compact:**
```
pendingWithdrawals: Map<UserAddress, Uint<64>>

withdraw: () -> () {
    amount = pendingWithdrawals.get(ctx, ctx.caller);
    require(amount > 0);
    pendingWithdrawals.set(ctx.caller, 0);
    ctx.transfer(ctx.caller, amount);
}
```

---

## 6. Full Example: Simple Vault

### Solidity version:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";

contract SimpleVault is Ownable {
    mapping(address => uint256) public deposits;
    uint256 public totalDeposits;

    event Deposited(address indexed user, uint256 amount);
    event Withdrawn(address indexed user, uint256 amount);

    function deposit() external payable {
        require(msg.value > 0);
        deposits[msg.sender] += msg.value;
        totalDeposits += msg.value;
        emit Deposited(msg.sender, msg.value);
    }

    function withdraw(uint256 amount) external {
        require(deposits[msg.sender] >= amount);
        deposits[msg.sender] -= amount;
        totalDeposits -= amount;
        payable(msg.sender).transfer(amount);
        emit Withdrawn(msg.sender, amount);
    }

    function emergencyWithdrawAll() external onlyOwner {
        payable(owner()).transfer(address(this).balance);
    }
}
```

### Compact version:

```compact
// SimpleVault — a minimal vault contract in Compact

deposits: Map<UserAddress, Uint<64>>
totalDeposits: Mutable<Uint<128>>
owner: Mutable<EdwardsPoint>

Deposited: disclose (user: UserAddress, amount: Uint<64>)
Withdrawn: disclose (user: UserAddress, amount: Uint<64>)

constructor: (ownerPubKey: EdwardsPoint) -> () {
    owner.set(ownerPubKey);
}

deposit: (amount: Uint<64>) -> () {
    require(amount > 0);
    userDeposit = deposits.get(ctx, ctx.caller);
    deposits.set(ctx.caller, userDeposit + amount);
    totalDeposits.set(totalDeposits.get(ctx) + amount);
    disclose Deposited(ctx.caller, amount);
}

withdraw: (amount: Uint<64>) -> () {
    userDeposit = deposits.get(ctx, ctx.caller);
    require(userDeposit >= amount);
    deposits.set(ctx.caller, userDeposit - amount);
    totalDeposits.set(totalDeposits.get(ctx) - amount);
    ctx.transfer(ctx.caller, amount);
    disclose Withdrawn(ctx.caller, amount);
}

emergencyWithdrawAll: () -> () {
    require(ctx.caller.hasPublicKey(owner.get(ctx)));
    vaultBalance = ctx.balanceOf(ctx.contractAddress);
    ctx.transfer(ctx.caller, vaultBalance);
}
```

---

## Key Takeaways

| Concept | Solidity | Compact |
|---|---|---|
| Account | `address` (160-bit) | `UserAddress` (public-key based) |
| Integers | `uint256`, `uint128`, ... | `Uint<N>` (N = 1..256, circuit-friendly) |
| Maps | `mapping(K => V)` | `Map<K, V>` with explicit `.get`/`.set`/`.delete` |
| Access control | `Ownable` / `AccessControl` (modifiers) | `ownPublicKey` / `witness` (ZK proofs) |
| Tokens (public) | ERC-20 | `Unshielded<U>` |
| Tokens (private) | None (Tornado Cash) | `Shielded<S>` |
| Logging | `event` / `emit` | `disclose` |
| Re-entrancy | `noReentrant` modifier | Not needed (no recursive callbacks) |
| Data visibility | Public by default | Private by default |
| Compilation target | EVM bytecode | ZK-SNARK circuits |

---

## References

- [Compact Language Guide](https://compact.guide)
- [Vac Protocol](https://vac.dev)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts)
- [ERC-20 Specification](https://eips.ethereum.org/EIPS/eip-20)
