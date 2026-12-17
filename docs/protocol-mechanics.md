# Protocol mechanics

## The cycle lifecycle

A cycle runs through six steps. Steps 3, 5 and 6 happen in this contract; the
rest happen elsewhere.

1. **Contributors open and merge PRs.** *(elsewhere — the project's code repo.)*
2. **The manifest is built.** *(elsewhere — splitstream-actions scores the
   merged PRs and computes the Merkle root over the `(contributor, amount)`
   leaves.)*
3. **`post_cycle_root(cycle_id, root, total_amount)`** — the oracle posts the
   root. Oracle auth. One post per cycle. The cycle enters the challenge window.
4. **The 24-hour challenge window runs.** `CHALLENGE_WINDOW_SECS = 86_400`
   seconds from `posted_at`. Claims are rejected until it elapses; the admin may
   replace the root once (see below).
5. **`credit_claim(contributor, cycle_id, amount, proof)`** — the contributor
   proves their `(address, amount)` against the stored root. Contributor auth.
   On success the amount is credited to a pull-payment balance and the root is
   locked forever.
6. **`withdraw(contributor)`** — the contributor's full balance is transferred
   to them. Contributor auth.

The contract is pull-payment throughout. Steps 5 and 6 are separate calls: a
claim never pushes tokens to a contributor, and the contract never iterates a
contributor list.

## Worked example: a Merkle claim

The leaf format is frozen:

```
leaf = sha256(contributor.to_xdr(env) ++ amount.to_xdr(env))
```

Siblings are hashed in sorted-pair order, so proof order never matters. Both
conventions are computed in `merkle.rs` and must match splitstream-actions
byte-for-byte. See
[building a proof from a payout manifest](#building-a-proof-from-a-payout-manifest)
for the full byte-level derivation from a manifest to a proof.

A manifest for cycle `1` with two contributors:

| Contributor | Amount |
|---|---|
| A | 400 |
| B | 600 |
| | **1 000 total** |

1. The oracle calls `post_cycle_root(1, root, 1_000)` at timestamp `t`:
   `CycleInfo { root, total_amount: 1_000, posted_at: t, claims_started: false,
   replaced: false }`.
2. At `t + 86_399` — one second short of the window — A calls
   `credit_claim(A, 1, 400, proof)`. Rejected with `ClaimsNotYetOpen`. The window
   is inclusive: claims open at exactly `t + 86_400`.
3. At `t + 86_400`, A claims 400 with proof `[leaf_hash(B, 600)]`. A's leaf
   hashes with that sibling to the stored root, so A is credited 400 and
   `claims_started` is set to `true` for cycle `1`.
4. B claims 600 with proof `[leaf_hash(A, 400)]`. Credited 600.
5. A calls `withdraw(A)`: balance 400 is zeroed, then 400 tokens are
   transferred. B calls `withdraw(B)`: 600 tokens. Total outflow 1 000, equal to
   `total_amount`.

Note that this contract verifies the proof and pays. It does not compute the
points behind 400 and 600 — that arithmetic lives in splitstream-actions. The
contract does, however, track the cumulative amount claimed per cycle and reject
any claim that would push it above the posted `total_amount`
(`CycleTotalExceeded`, 19), so a root whose leaves sum higher than the total it
was posted with cannot over-pay.

## Building a proof from a payout manifest

This is the full path from a manifest to a proof, matching
`contracts/vault/src/merkle.rs` byte-for-byte:

1. **Leaf preimage:** for every `(contributor, amount)` entry in the manifest,
   concatenate `contributor.to_xdr(env)` and `amount.to_xdr(env)`.
2. **Leaf hash:** `leaf = sha256(preimage)`.
3. **Sort leaves** by their 32-byte hash in ascending byte order.
4. **Build the tree:** pair adjacent sorted leaves; hash each pair with the
   sorted-pair rule `sha256(min(a, b) ++ max(a, b))`; repeat on the resulting
   level until one node remains — that is the root.
5. **Emit the proof:** the proof is the list of sibling hashes from the leaf's
   level up to the root, bottom-up. Verification starts at the leaf and folds
   each sibling with `hash_pair` in order; the final fold must equal the root.

The worked example below uses 4 leaves (a power-of-two count, like the tree
helper in `contracts/vault/src/test.rs`), so every level pairs cleanly.

### Worked example: four leaves

Manifest for cycle `1` (amounts in stroops, total `1 000`):

| Contributor | Address (StrKey) | Amount |
|---|---|---|
| Alice | `GAIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCF6M` | 400 |
| Bob | `GARCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCFRVX` | 300 |
| Carol | `GAZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTHCM6` | 200 |
| Dave | `GBCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIZCA` | 100 |

These are illustrative account addresses (the public key bytes are `0x11`,
`0x22`, `0x33`, `0x44` repeated 32 times); never send real funds to them.

**Step 1 — XDR encodings.** Each account `Address` encodes to 44 bytes and each
`i128` to 20 bytes:

| Contributor | `address.to_xdr(env)` | `amount.to_xdr(env)` |
|---|---|---|
| Alice | `00000012 00000000 00000000 1111…1111` | `0000000a 0000000000000000 0000000000000190` (400) |
| Bob | `00000012 00000000 00000000 2222…2222` | `0000000a 0000000000000000 000000000000012c` (300) |
| Carol | `00000012 00000000 00000000 3333…3333` | `0000000a 0000000000000000 00000000000000c8` (200) |
| Dave | `00000012 00000000 00000000 4444…4444` | `0000000a 0000000000000000 0000000000000064` (100) |

The first four bytes `00000012` are `ScVal::ADDRESS` (18), followed by
`ScAddress::ACCOUNT` (`00000000`) and `PublicKey::ED25519` (`00000000`) plus
the raw 32-byte public key. `amount.to_xdr` is `ScVal::I128` (10) followed by
the 16-byte `Int128Parts` (`hi` as signed big-endian, `lo` as unsigned
big-endian), so small amounts have a zero `hi` half.

**Step 2 — leaf hashes.** `sha256(address.to_xdr(env) ++ amount.to_xdr(env))`:

| Contributor | Amount | Leaf hash |
|---|---|---|
| Alice | 400 | `a96bb274879ae5352098059309f5eb340f22124246338958b6933e2f07161d72` |
| Bob | 300 | `ff6ce8a9b9b6da0ff2892b635f784ad0d8e5afb6ff7660c67864285c37c28d14` |
| Carol | 200 | `7fe7615f2591700ab4b9f0e1c19b77c0f2c6e485856b80e42a43cdd9a0f87679` |
| Dave | 100 | `8b2bb2708d8241b030ccf89b178137dd40c24b96ca64903cea9ad41c8f9490fb` |

**Step 3 — sort leaves.** Ascending by hash:

1. Carol — `7fe7615f2591700ab4b9f0e1c19b77c0f2c6e485856b80e42a43cdd9a0f87679`
2. Dave — `8b2bb2708d8241b030ccf89b178137dd40c24b96ca64903cea9ad41c8f9490fb`
3. Alice — `a96bb274879ae5352098059309f5eb340f22124246338958b6933e2f07161d72`
4. Bob — `ff6ce8a9b9b6da0ff2892b635f784ad0d8e5afb6ff7660c67864285c37c28d14`

**Step 4 — build the tree.**

- `n1 = hash_pair(Carol, Dave) = sha256(7fe7…7679 ++ 8b2b…90fb) = 2ef864e5e0a585fcc75991e0ccf1eab8794ecd51fddebf2108b4b2d60521a412`
- `n2 = hash_pair(Alice, Bob) = sha256(a96b…1d72 ++ ff6c…8d14) = cf2eb486628647d926383cfe7aabf72b0822a6029ff2c8044c271b3ad25c2a0b`
- `root = hash_pair(n1, n2) = sha256(2ef8…a412 ++ cf2e…2a0b) = d96aad4e66388eac0bcf3c5f911ead4aafb817503be17dafc03e9a5b3acb0058`

**Step 5 — proofs.** Each proof is the sibling list from the leaf upward:

| Contributor | Proof (bottom-up) | Fold |
|---|---|---|
| Carol | `[leaf(Dave), n2]` | `hash_pair(hash_pair(Carol, Dave), n2) = root` |
| Dave | `[leaf(Carol), n2]` | `hash_pair(hash_pair(Dave, Carol), n2) = root` |
| Alice | `[leaf(Bob), n1]` | `hash_pair(hash_pair(Alice, Bob), n1) = root` |
| Bob | `[leaf(Alice), n1]` | `hash_pair(hash_pair(Bob, Alice), n1) = root` |

The post goes on-chain as `post_cycle_root(1, root, 1_000)`. After the
challenge window, Carol calls `credit_claim(Carol, 1, 200, [leaf(Dave), n2])`.

### Why manifest order does not matter (sorted pairs)

Leaves are sorted by hash before pairing, and each pair is hashed in ascending
byte order. Reordering the manifest rows changes nothing: putting Alice and Bob
before Carol and Dave still sorts to `[Carol, Dave, Alice, Bob]` and yields the
same `n1`, `n2` and root `d96aad…0058`. At the pair level,
`hash_pair(Carol, Dave)` and `hash_pair(Dave, Carol)` are the same call —
the verifier swaps the operands if `a > b` — so a proof does not need to know
whether its leaf sits on the left or right of a sibling. What *does* matter is
the level order of the proof list (bottom-up) and the leaf preimage bytes.

### Why naive SHA-256 of strings fails

The contract hashes XDR bytes, not text:

```
sha256(contributor.to_xdr(env) ++ amount.to_xdr(env))
```

A naive implementation such as `sha256("GAIRCE...F6M:400")`,
`sha256("GAIRCE...F6M" + "400")`, or hashing the decoded 32-byte public key
followed by `str(400)` produces completely different bytes, so every proof
built that way fails on-chain with `InvalidProof` (7). Three encoding details
are easy to miss:

- The contributor is a full `ScVal::Address` (StrKey is *not* hashed; its
  decoded address is wrapped in the XDR `ScAddress` union). Contract addresses
  use `ScAddress::Contract` (`00000001` + 32-byte hash), not the account form
  shown above.
- The amount is a 20-byte `ScVal::I128`, big-endian with a 16-byte hi/lo
  split, not a decimal string and not a little-endian integer.
- Pair hashing concatenates two 32-byte hashes in ascending byte order before
  SHA-256; it is not `sha256(a ++ b)` with arbitrary sides.

### Reference snippet (Python)

Standard library only; reproduces the contract's `leaf_hash`, `hash_pair` and
the root above byte-for-byte:

```python
import base64
import hashlib
import struct

def crc16_xmodem(data: bytes) -> int:
    crc = 0
    for byte in data:
        crc ^= byte << 8
        for _ in range(8):
            crc = ((crc << 1) ^ 0x1021) & 0xFFFF if crc & 0x8000 else (crc << 1) & 0xFFFF
    return crc

def address_to_xdr(strkey: str) -> bytes:
    raw = base64.b32decode(strkey + "=" * (-len(strkey) % 8))
    payload, checksum = raw[:-2], raw[-2:]
    assert checksum == struct.pack("<H", crc16_xmodem(payload)), "bad strkey checksum"
    assert payload[0] == 6 << 3, "expected an account (G...) address"
    pubkey = payload[1:]
    assert len(pubkey) == 32
    # ScVal::Address(ScAddress::Account(AccountId(PublicKey::Ed25519(pubkey))))
    return struct.pack(">I", 18) + struct.pack(">I", 0) + struct.pack(">I", 0) + pubkey

def i128_to_xdr(amount: int) -> bytes:
    # ScVal::I128(Int128Parts { hi: i64, lo: u64 })
    return (
        struct.pack(">I", 10)
        + struct.pack(">q", amount >> 64)
        + struct.pack(">Q", amount & ((1 << 64) - 1))
    )

def leaf_hash(strkey: str, amount: int) -> bytes:
    return hashlib.sha256(address_to_xdr(strkey) + i128_to_xdr(amount)).digest()

def hash_pair(a: bytes, b: bytes) -> bytes:
    first, second = (a, b) if a <= b else (b, a)
    return hashlib.sha256(first + second).digest()

manifest = [
    ("GAIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCF6M", 400),  # Alice
    ("GARCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCFRVX", 300),  # Bob
    ("GAZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTGMZTHCM6", 200),  # Carol
    ("GBCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIRCEIZCA", 100),  # Dave
]
leaves = sorted(leaf_hash(addr, amount) for addr, amount in manifest)
level1 = [hash_pair(leaves[0], leaves[1]), hash_pair(leaves[2], leaves[3])]
root = hash_pair(level1[0], level1[1])
assert root.hex() == "d96aad4e66388eac0bcf3c5f911ead4aafb817503be17dafc03e9a5b3acb0058"

# Carol is leaves[0]; proof = [leaf(Dave) = leaves[1], n2 = level1[1]].
cur = leaves[0]
for sibling in [leaves[1], level1[1]]:
    cur = hash_pair(cur, sibling)
assert cur == root
```

The contract-side equivalent is `merkle::leaf_hash`, `merkle::hash_pair` and
`merkle::verify_proof` in `contracts/vault/src/merkle.rs`. The Rust contract
test suite exercises the same convention through `verify_proof`; a committed
cross-repo golden fixture with these exact bytes is tracked in issue #35 (not
yet in the repository), and the contract-side `leaf_hash`/`hash_pair` were
used to check every value in the tables above.

## Worked example: fixed splits and dust

The fixed-split formula is integer basis-point math with truncation toward zero,
applied per recipient and never to a running remainder:

```
share_i = amount * bps_i / 10_000
```

**Two recipients, exact split.** Shares `6_000` and `4_000` bps, amount
`1_000_000` stroops. Each payout is exact: `1_000_000 * 6_000 / 10_000 = 600_000`
and `1_000_000 * 4_000 / 10_000 = 400_000`. Credited total is `1_000_000`, dust
is `0`, and the vault keeps whatever it held before. If the vault held exactly
`1_000_000` and nothing was reserved, `get_available_funds` returns `0` because
both balances are credited liabilities.

**Three recipients with truncation.** Shares `3_333`, `3_333` and `3_334` bps,
amount `100` stroops. Payouts are `100 * 3_333 / 10_000 = 33`, `33` and
`100 * 3_334 / 10_000 = 33`. Credited total is `99`; dust is `1` stroop, which
stays in the vault and is not credited to anyone. If the vault held `100` and
had no other liabilities, `get_available_funds` is `100 - 99 = 1` — the dust is
sweepable free funds.

In both examples the formula is applied independently to each recipient. The
earlier `50/30/20` example with amount `9` credits `4`, `2` and `1` (dust `2` in
the vault). Dust is never redistributed; distribute larger amounts or accept
that the remainder accumulates in the vault.

## Vesting math

Vesting is linear in ledger sequence numbers, not timestamps:

```
elapsed   = min(max(current_ledger - start_ledger, 0), duration_ledgers)
vested    = total * elapsed / duration_ledgers        (integer truncation toward zero)
claimable = max(vested - claimed, 0)
```

`claim_vested` transfers `claimable` directly to the contributor, not into the
pull-payment `Balance`; it does not credit a pull-payment balance and does not
touch `get_balance`.

Worked example: `total = 1_000`, `duration_ledgers = 100`, created at ledger
`100`. At 0% (ledger 100) vested is `0`; at 25% (ledger 125) vested is
`250`; at 50% (ledger 150) vested is `500`; at 100% (ledger 200) vested is
`1_000`. Each claim pays the difference from the prior claim.

Re-creating a schedule preserves `claimed` and resets `start_ledger` to the
current ledger; `total` can never shrink below `claimed` (rejected with
`InvalidAmount`). Example: after claiming `500`, an admin recreates a schedule
with `total = 800`, `duration = 100`. The new schedule remembers `claimed =
500`, starts at zero elapsed, and vests only `800 - 500 = 300` new stroops over
its life; a `total` of `400` is rejected. A zero-duration schedule is rejected
with `InvalidAmount`; an elapsed value above the duration is capped at the
duration, so a schedule never vests more than `total`. Behaviour is proven by
`vesting_releases_linearly_and_transfers_directly`,
`vesting_recreate_preserves_claimed`, `vesting_recreate_below_claimed_is_rejected`
and `vesting_rejects_invalid_params_and_missing_schedule` in
`contracts/vault/src/test.rs`.

## Sweep lifecycle (72-hour timeline)

`request_sweep` records `{to, amount, requested_at}` and starts the
`SWEEP_TIMELOCK_SECS = 259_200` second (72 hour) clock from
`contracts/vault/src/sweep.rs`.

```
t=0 request_sweep -> pending
  |-- request_sweep again: overwrite, timelock restarts at the new requested_at
  |-- cancel_sweep: clear request (idempotent)
  `-- t >= 72h execute_sweep:
        amount <= balance(vault) - CreditedTotal - VestingReserved
        else InsufficientFreeFunds (18)
        transfer, clear request, emit sweep_executed
```

`InsufficientFreeFunds` is the liability cap: `CreditedTotal` (all pull-payment
balances) plus `VestingReserved` (`sum(total - claimed)`) are reserved, so a
sweep can only move free funds. Storage TTL matters here: the pending request is
persistent (`SweepRequest`) because temporary storage's ~1-day Mainnet maximum
TTL is shorter than the 72-hour timelock. The state diagram complements the
[sequence diagram](#sequence-diagrams); see the
[maintainer runbook](for-maintainers.md#the-sweep-mechanism).

## The challenge window

A posted root is **not** immediately claimable. It is provisional for 24 hours.

**What a dispute looks like.** The oracle posts a root, and maintainers see
something wrong in the cycle it encodes: a merged PR missing, a duplicate
address, a weight that does not match the agreed scoring. No contributor can
have claimed yet, because claims are still closed.

**Who can act.** The admin, and only the admin, via:

```rust
challenge_and_replace_root(cycle_id, new_root, new_total_amount)
```

This is deliberately not oracle-gated. The automated relay posts roots; it cannot
override its own dispute window.

**The checks, in order.** `ClaimsAlreadyStarted` if any claim has succeeded;
`ChallengeWindowClosed` if 24 hours have elapsed since `posted_at`;
`RootAlreadyReplaced` on a second replacement; `CycleNotFound` for an unknown
cycle. Exactly one replacement is allowed.

**The window does not restart.** `posted_at` is preserved through a replacement,
so total dispute time is bounded to 24 hours from the original post. A
replacement at hour 23 leaves one hour.

**After a replacement.** The stored root is the new one, so every claim must
prove against the new manifest. Proofs built for the old root fail with
`InvalidProof`.

**The permanent lock.** The first successful `credit_claim` sets
`claims_started = true`. From that moment `challenge_and_replace_root` is
rejected with `ClaimsAlreadyStarted` — permanently, even if the 24 hours have
not elapsed. One contributor claiming is enough to finalize the root for
everyone.

**The boundary.** The two paths cross cleanly at exactly `t + 86_400`:
replacement requires `elapsed < 86_400`, and claims require
`elapsed >= 86_400`. At that instant replacement is closed and claims are open.

**If you miss the window.** The root is final and no admin call can change it.
There is no per-cycle cancel or re-post — `post_cycle_root` rejects an
already-posted cycle with `CycleAlreadyPosted`. A corrected distribution has to
be posted as a new cycle root, subject to a new 24-hour window. The only other
admin lever over pooled funds is the sweep (72-hour timelock, below).

## The three settlement strategies

**Merkle-proof claims** — Cycle-based points payouts. The oracle posts a
manifest root with `post_cycle_root` (oracle auth). After the challenge window,
contributors call `credit_claim` (contributor auth) to prove a
`(contributor, amount)` leaf against the stored root and are credited a
pull-payment balance, which they then pull with `withdraw` (contributor auth).
The root is locked by the first successful claim.

**Fixed basis-point waterfalls** — recurring team/community/reserve splits. The
admin calls `configure_fixed_shares` (admin auth) with a share list whose basis
points sum to exactly 10 000, or it is rejected with `InvalidShareTotal`.
Distributions are triggered by the oracle via `distribute_fixed` (oracle auth)
or manually by the admin via `admin_distribute_fixed` (admin auth). Both credit
each recipient `amount * bps / 10_000` to their pull-payment balance and emit
one event per recipient; they share one internal body and cannot drift. An
empty share list makes a distribution a no-op.

**Linear vesting streams** — maintainer retention rewards. The admin calls
`create_vesting(contributor, total, duration_ledgers)` (admin auth) to create or
re-create a schedule. The contributor calls `claim_vested` (contributor auth) to
claim whatever has newly vested, which is transferred directly rather than
credited to a pull-payment balance. Re-creating a schedule preserves the
already-claimed amount, so a replaced schedule can never pay twice.

## Sequence diagrams

Happy path: deposit, post, wait for the challenge window, claim, withdraw.

```mermaid
sequenceDiagram
    participant Funder
    participant Oracle
    participant Vault
    participant Contributor
    Funder->>Vault: deposit(from, amount)
    Oracle->>Vault: post_cycle_root(cycle_id, root, total)
    Note over Vault: 24h challenge window
    Contributor->>Vault: credit_claim(contributor, cycle_id, amount, proof)
    Vault-->>Contributor: balance credited, claims_started=true
    Contributor->>Vault: withdraw(contributor)
    Vault-->>Contributor: tokens transferred
```
Caption: see the [contract reference](contract-reference.md#public-functions).

Challenge path, including a failed second replacement:

```mermaid
sequenceDiagram
    participant Oracle
    participant Admin
    participant Vault
    Oracle->>Vault: post_cycle_root(cycle_id, old_root, total)
    Admin->>Vault: challenge_and_replace_root(cycle_id, new_root, new_total)
    Vault-->>Admin: root replaced, replaced=true, posted_at unchanged
    Admin->>Vault: challenge_and_replace_root(cycle_id, other_root, other_total)
    Vault-->>Admin: RootAlreadyReplaced (15)
    Note over Vault: first claim sets claims_started=true and locks the root
```
Caption: see the [contract reference](contract-reference.md#errors).

Sweep path with the 72-hour timelock:

```mermaid
sequenceDiagram
    participant Admin
    participant Vault
    participant Token
    Admin->>Vault: request_sweep(to, amount)
    Note over Vault: SWEEP_TIMELOCK_SECS = 259_200s (72h)
    Admin->>Vault: execute_sweep()
    Vault->>Vault: check amount <= balance - credited - reserved
    Vault->>Token: transfer(vault, to, amount)
    Vault-->>Admin: sweep_executed, request cleared
```
Caption: see the [contract reference](contract-reference.md#public-functions).
