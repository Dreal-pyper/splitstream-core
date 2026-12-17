# For maintainers

The admin-facing operations that live in this contract. All of them are
admin-gated except `distribute_fixed`, which is oracle-gated.

For failure behaviour — oracle offline, lost admin key, token paused or
blacklisting, instance/persistent TTL lapse and RPC outage — see the
[what happens when](#what-happens-when) table at the end of this page. It
states the user-visible effect and the recovery action for each, and says
plainly where no recovery exists in this release.

The admin and oracle addresses are set once in `initialize` and cannot be
changed: this contract has no rotation function for either key, and no function
to change the settlement token. Treat both keys as permanent for a deployment.

## Configuring fixed-share waterfalls

```rust
configure_fixed_shares(shares: Vec<(Address, u32)>)   // admin auth
```

A real, valid split:

```rust
[
  (team_address,    5_000),  // 50.00%
  (community,       3_000),  // 30.00%
  (reserve,         2_000),  // 20.00%
]                            //           = 10_000
```

Rules and gotchas:

- The basis points must sum to **exactly** 10 000, or the call fails with
  `InvalidShareTotal` (9). 9 999 is as invalid as 5 001.
- An empty list sums to 0 and is therefore also rejected. You cannot clear the
  split list once configured — you can only replace it with another list that
  sums to 10 000.
- The call overwrites the previous list in one write. Re-configuring is safe and
  emits `fixed_shares_configured` with the new list.
- `get_fixed_shares()` reads the current list. It returns an empty vector when
  the list was never configured.

Distributing:

| Function | Auth | When to use |
|---|---|---|
| `distribute_fixed(amount)` | oracle | The automated cycle trigger. |
| `admin_distribute_fixed(amount)` | admin | Manual trigger when no oracle key is available. |

Both share one internal body, so they credit identical amounts and emit
identical `fixed_distributed` events. Both reject a non-positive `amount` with
`InvalidAmount`, and both are a no-op when the share list is empty.

Amounts are integer math with truncation per recipient: `amount * bps / 10_000`.
Distributing 9 across 50/30/20 credits 4, 2 and 1 — 7 of the 9 — and the
remaining 2 stay in the vault as reclaimable dust. Distribute amounts large
enough that this is negligible.

Distribution credits pull-payment balances; it does not move tokens. Keep the
vault funded with `deposit` so recipients can `withdraw`.

## Creating vesting schedules

```rust
create_vesting(contributor: Address, total: i128, duration_ledgers: u32)   // admin auth
```

A real schedule, and what it pays:

| Ledger | Elapsed | Vested | `claim_vested` returns |
|---|---|---|---|
| 100 (`start_ledger`) | 0 / 100 | 0 | 0 |
| 150 | 50 / 100 | 500 | 500 |
| 150 (again) | 50 / 100 | 500 | 0 |
| 200 | 100 / 100 | 1 000 | 500 |
| 200 (again) | 100 / 100 | 1 000 | 0 |

That is `total = 1_000`, `duration_ledgers = 100`, created at ledger 100.
Vesting is linear in ledger sequence, and elapsed time is capped at the
duration, so a schedule never vests more than `total`.

Notes:

- `vested` is a global figure, not an increment: `claim_vested` transfers
  `vested - claimed` and records the new `claimed`. A second claim in the same
  ledger returns 0, which is a legitimate state, not an error.
- `claim_vested` transfers directly to the contributor — it does not credit a
  pull-payment balance. Vesting is a separate accounting track from
  `get_balance`.
- Re-creating a schedule **preserves `claimed`**. That is the safety property:
  replacing a schedule can never let a contributor re-claim what they already
  took. Only `total`, `start_ledger` and `duration_ledgers` change, and
  `start_ledger` resets to the current ledger — so a re-created schedule vests
  from scratch while still remembering past claims.
- `total <= 0` or `duration_ledgers == 0` fails with `InvalidAmount`.
- A contributor with no schedule gets `NoVestingSchedule` (17) from
  `claim_vested`, distinct from a zero balance.
- The vault must hold the tokens at claim time. Fund it with `deposit`.

## Disputing a cycle

```rust
challenge_and_replace_root(cycle_id, new_root, new_total_amount)   // admin auth
```

Use it when, after the oracle posted a cycle root, you find a real error in the
points that root encodes — a merged PR missing, a duplicated address, a wrong
weight — and **no one has claimed yet**.

The constraint is a hard 24 hours from the original post (`posted_at`), and one
replacement per cycle:

| Situation | Result |
|---|---|
| Within 24h, no claims yet | Root replaced. `replaced = true`. |
| Second replacement | `RootAlreadyReplaced` (15) |
| 24h elapsed (`elapsed >= 86_400`) | `ChallengeWindowClosed` (14) |
| Any claim has succeeded | `ClaimsAlreadyStarted` (16) — checked first, even after the window closes |
| Unknown `cycle_id` | `CycleNotFound` (5) |

`posted_at` is preserved across a replacement, so the window never restarts.
A replacement at hour 23 leaves you one hour; a replacement at hour 23 of an
already-replaced cycle is rejected outright.

After a replacement the new root governs. Proofs built for the old manifest fail
with `InvalidProof`, so re-publishing the corrected manifest off-chain is part
of the job, not an afterthought.

**If you miss the window,** the root is final. No admin call can change it:
`challenge_and_replace_root` returns `ChallengeWindowClosed`, and
`post_cycle_root` returns `CycleAlreadyPosted` for that cycle. There is no
cancel or re-post per cycle. The corrected distribution has to run as a new
cycle with a new root and its own 24-hour window. The only other lever over
pooled funds is a sweep — which is a blunt, whole-vault instrument, not a
correction.

## The sweep mechanism

The emergency exit for pooled funds, protected by a 72-hour timelock so a
compromised admin key cannot drain the vault in one transaction.

```rust
request_sweep(to: Address, amount: i128)   // admin auth — starts the 72h clock
execute_sweep()                            // admin auth — after 72h
cancel_sweep()                             // admin auth — any time
```

| Step | Behavior |
|---|---|
| `request_sweep` | Registers `{ to, amount, requested_at }`. Rejects `amount <= 0` with `InvalidAmount`. Emits `sweep_requested`. |
| `request_sweep` again | Overwrites the pending request and **restarts the timelock** from the new `requested_at`. |
| `execute_sweep` | Requires `elapsed >= SWEEP_TIMELOCK_SECS = 259_200` (72h) and `amount <=` the vault's free funds. Transfers the amount, clears the request, emits `sweep_executed`. |
| `execute_sweep` before 72h | `SweepNotReady` (10). |
| `execute_sweep` above free funds | `InsufficientFreeFunds` (18). Free funds are the token balance minus `get_total_credited()` and `get_vesting_reserved()` — see `get_available_funds()`. |
| `execute_sweep` with no request | `NoSweepPending` (11). |
| `cancel_sweep` | Clears any pending request, idempotent, emits `sweep_cancelled` only if a request existed. |

The timelock is measured in ledger timestamp seconds, not sequence numbers.

Two things to know before sweeping:

- **The sweep is reserve-aware.** It can only move funds above every
  outstanding `Balance` entry and the outstanding vesting liability. If you
  request more than `get_available_funds()` returns, `execute_sweep` fails with
  `InsufficientFreeFunds` — contributors' `withdraw` and `claim_vested` calls
  can no longer be stranded by a sweep. To release pool funds, distribute or
  settle the liabilities first, then sweep what is left.
- **Only the admin can cancel.** `cancel_sweep` requires the same key that
  calls `execute_sweep`, so the timelock is not a veto anyone else holds. What
  it buys is 72 hours of visibility: contributors can `withdraw` credited
  balances and `claim_vested` accrued amounts before the transfer lands.
  Overwriting a request restarts the clock, which extends that window again.

## Recovering from a lapsed instance TTL

Every state-changing entry point calls `storage::bump_instance`, which extends
the contract instance and code TTL to `INSTANCE_TTL_LEDGERS` (6,311,520
ledgers, about one year at 5 seconds per ledger). A lapsed instance makes
every entry point unreachable. The test
`cycle_root_and_ttl::every_state_change_refreshes_the_instance_ttl` checks
that the bump is present on every state change.

Recovery on Testnet:

1. Check whether the contract still responds:
   `stellar contract invoke --id <VAULT_CONTRACT_ID> --network testnet -- get_fixed_shares`
2. If the instance expired, extend it with the Soroban RPC or a restore
   transaction using `stellar contract extend` against the vault contract ID.
   Restore the contract instance and code entries before calling any state
   change.
3. Confirm the read works again with `get_fixed_shares` and `get_available_funds`.
4. Re-run the sweep/claims checks if the lapse happened during an operation.

Persistent entries (`CycleData`, `CycleClaimed`, `Balance`, `FixedShares`,
`Vesting`, `SweepRequest`, `CycleClaimedTotal`) have their own TTL of
`PERSISTENT_TTL_LEDGERS` (535,680 ledgers, about 31 days) and expire
independently. If a persistent entry lapses, its accounting data is lost; no
entry in this contract archives expired data. Monitor TTL headroom for the
instance and for active cycles, especially before the 24-hour challenge window
or a 72-hour sweep timelock. Run this Testnet exercise on a rehearsal vault
before relying on it: let a test entry lapse, restore it, and confirm
`get_cycle_info` and `get_balance` return the expected values.

## What happens when

Failure modes operators ask about. Each row states the user-visible effect from
the code in `contracts/vault/src/` and the recovery action that exists today;
where no recovery exists, the gap is linked to its tracking issue.

| Situation | User-visible effect | Recovery action |
|---|---|---|
| **Oracle offline** (relay down or oracle key unavailable) | No new `post_cycle_root` calls, so new cycles cannot open and claims cannot start for unposted cycles. `distribute_fixed` cannot run. Existing posted cycles keep working: `credit_claim` and `withdraw` still pay contributors, `claim_vested` still pays vesting, and a pending sweep can still be executed by the admin. The admin can still run `admin_distribute_fixed`, `configure_fixed_shares`, `create_vesting` and the sweep functions. | Restore the relay holding the oracle key and resume posting; use `admin_distribute_fixed` for fixed splits meanwhile. There is no on-chain oracle rotation (`set_oracle`) in this release — tracked in #103; the stored oracle address is not readable by a view — tracked in #119; key custody/rotation is tracked in #122. |
| **Admin key lost** | Every admin-gated call fails for everyone: no root replacement inside the 24-hour window, no `configure_fixed_shares`, `admin_distribute_fixed`, `create_vesting`, or `request_sweep`/`execute_sweep`/`cancel_sweep`. Contributors can still claim against an already-posted root (after its window) and withdraw; the oracle can still post roots and run `distribute_fixed`. A pending sweep stays pending and cannot be executed or cancelled. | **No on-chain recovery exists in this release.** There is no admin transfer or rotation function (tracked in #105), no view returning the stored admin (tracked in #119), and no migration entry point (tracked in #170). Recovering the key from custody backups (#122) is the only path; otherwise the admin-gated operations stay unavailable. |
| **Token paused or blacklisting** (the SEP-41 token fixed at `initialize`) | Every function that transfers the token fails when the token call fails: `deposit`, `withdraw`, `claim_vested` and `execute_sweep`. A failed token call aborts the invocation, so the call's state changes roll back: `withdraw` keeps the balance (`take_balance` reverts), `claim_vested` keeps the schedule and `VestingReserved`, `execute_sweep` keeps the pending request. Calls that do not transfer still work: `credit_claim`, `distribute_fixed`/`admin_distribute_fixed`, `configure_fixed_shares`, `create_vesting`, `request_sweep`/`cancel_sweep`, and the views (except `get_available_funds` if the token's `balance` itself fails). Token errors propagate as host errors, not a `SplitStreamError` variant — tracked in #67 and #152. | Wait until the token pauses are lifted or the vault/recipient is no longer blacklisted/frozen, then retry; the failed calls left no partial state and an elapsed sweep timelock still holds. There is no vault-side pause switch (#109) and the token address cannot be changed after `initialize`. If the token is permanently paused or the vault/recipient stays blacklisted, tokens cannot move out of the vault. |
| **Instance TTL lapse** (`INSTANCE_TTL_LEDGERS = 6_311_520`, ~1 year at 5s) | `Admin`, `Oracle`, `Token`, `CreditedTotal` and `VestingReserved` live in instance storage, and every state-changing entry point calls `storage::bump_instance` to extend the instance and code TTL to `INSTANCE_TTL_LEDGERS`. If the instance TTL reaches zero (for example more than a year with no state change), the whole contract is unreachable: every entry point, including read-only views, fails. Funds remain in the vault's token balance but nothing can credit, withdraw, vest-claim or sweep until the instance is restored. | Restore/extend the contract instance and code entries through Soroban RPC or a restore transaction (`stellar contract extend`), then confirm with a read such as `get_fixed_shares`. Step-by-step: [Recovering from a lapsed instance TTL](#recovering-from-a-lapsed-instance-ttl). The contract has no self-heal entry point; long-idle instance TTL coverage is tracked in #86. |
| **Persistent TTL lapse** (`PERSISTENT_TTL_LEDGERS = 535_680`, ~31 days at 5s) | `CycleData`, `CycleClaimed`, `CycleClaimedTotal`, `Balance`, `FixedShares`, `Vesting` and `SweepRequest` each carry their own TTL, extended only when written (reads do not refresh). A lapsed entry is gone and reads fall back to defaults while the aggregate counters still count it: a lapsed `Balance` reads `0` while its share of `CreditedTotal` stays reserved (cannot be withdrawn or swept); a lapsed `CycleData` reads as unposted (`credit_claim` returns `CycleNotFound`, and `post_cycle_root` would accept that cycle id again); a lapsed `CycleClaimed` allows another claim but `CycleClaimedTotal` still caps the cycle total; lapsed `FixedShares` makes distributions a no-op; lapsed `Vesting` returns `NoVestingSchedule` while its remaining amount stays in `VestingReserved`; lapsed `SweepRequest` returns `NoSweepPending`. | Monitor TTL headroom before the 24-hour window and 72-hour timelock and keep active entries fresh by writing them through their entry point (`configure_fixed_shares` rewrites `FixedShares`, `request_sweep` rewrites `SweepRequest`, `create_vesting` rewrites `Vesting`). No entry in this contract archives, restores or migrates expired data: `migrate()` is tracked in #170 and stale-cycle retirement in #171. A truly lapsed entry's accounting cannot be reconstructed on-chain. |
| **RPC outage** | Clients cannot submit transactions or read state, but the contract state does not change. Ledger time keeps advancing, so the 24-hour challenge window (`CHALLENGE_WINDOW_SECS = 86_400` seconds) and 72-hour sweep timelock (`SWEEP_TIMELOCK_SECS = 259_200` seconds) can elapse while no one can call: a posted root becomes claimable and no longer replaceable, and a pending sweep becomes executable. Transactions that never landed have no effect; resubmitting blindly can double-submit non-idempotent calls. | Wait for the RPC provider or switch to another one, then re-read state (`get_claim_context`, `get_cycle_info`, `get_liabilities`) before retrying. If the challenge window was missed during the outage the root is final: post a new cycle with its own 24-hour window — there is no per-cycle cancel (#171). If a pending sweep should not run, `request_sweep` overwrites it and restarts the 72-hour timelock. |

No failure behaviour in this table relies on an admin rescue that the contract
does not implement. Open gaps: oracle rotation (#103), admin rotation (#105),
admin/oracle read views (#119), token failure semantics (#67, #152),
deposits-paused switch (#109), migration entry point (#170), stale-cycle
retirement (#171), long-idle instance TTL coverage (#86).
