# SDK integration guide

How a client such as `splitstream-sdk-cli` integrates with the vault. The
normative interface is the [contract reference](contract-reference.md); this
page collects the integration rules in one place.

## 1. Know who signs what

Every public function's required signer is in the
[auth requirement table](contract-reference.md#auth-requirement-table):
`admin`, `oracle`, `contributor`, `from` (the depositor), or `none`.

- Read-only views never require auth — simulate them freely.
- `deposit` is signed by the `from` argument (any funding address).
- `credit_claim`, `withdraw` and `claim_vested` are signed by the
  `contributor` argument itself — a client must never request the admin or
  oracle key on a contributor's behalf.
- `distribute_fixed` is oracle-gated; `admin_distribute_fixed` is the
  admin-gated twin with the same body and events.
- A failed `require_auth` aborts the invocation rather than returning a
  contract error.

## 2. Read state with the views

| Need | View |
|---|---|
| Claim eligibility, root and balance in one snapshot | `get_claim_context(cycle_id, contributor)` |
| Single-cycle metadata | `get_cycle_info(cycle_id)` or `get_cycle_root(cycle_id)` |
| Solvency position (`credited_total`, `vesting_reserved`, `total`) | `get_liabilities()` |
| Free funds above liabilities (sweep cap) | `get_available_funds()` |
| Vesting schedule | `get_vesting(contributor)` |
| Configured fixed split | `get_fixed_shares()` |

All views are read-only: no auth, no storage writes, no TTL bump.

## 3. Build proofs exactly

The Merkle leaf format is frozen:
`sha256(contributor.to_xdr(env) ++ amount.to_xdr(env))`, with sorted-pair
hashing at every level. The worked 4-leaf example with every hash, the final
root and a runnable snippet is in
[protocol mechanics](protocol-mechanics.md#building-a-proof-from-a-payout-manifest).
Use XDR bytes, not string concatenation, and expect `InvalidProof` (7) when
the proof or leaf encoding is wrong.

## 4. Handle every outcome

Error discriminants are frozen on-chain ABI — see the
[error troubleshooting table](contract-reference.md#error-troubleshooting).
Common claim-path errors: `ClaimsNotYetOpen` (13) before `posted_at + 86_400`,
`AlreadyClaimed` (6), `InvalidProof` (7), `CycleTotalExceeded` (19), and
`InsufficientBalance` (8) on withdraw. Key operational failure modes are in
[what happens when](for-maintainers.md#what-happens-when).

## 5. Index events by frozen topic

Topic names and payloads are in the
[event schema](contract-reference.md#event-schema-for-indexers). Match the
topic tuple exactly as documented; do not derive topic names dynamically.

## 6. Use integer amounts only

All amounts are `i128` stroops; there are no floats anywhere in the contract.
JSON clients should carry amounts as decimal strings and never round.
