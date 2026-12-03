# Troubleshooting Guide

Errors and warnings of `TxBuilder`, what each one means, and what to do.

The examples use `builder`, `wallet`, `recipient`, `parts` and `built` (a `BuiltTx`), which your app defines.

## Table of Contents

- [Error Classes](#error-classes)
- [Check a Code](#check-a-code)
- [Which Errors a Retry Can Fix](#which-errors-a-retry-can-fix)
- [Errors When Making a Part](#errors-when-making-a-part)
- [Errors When Building](#errors-when-building)
- [Errors When Signing and Submitting](#errors-when-signing-and-submitting)
- [Errors From Waiting and Plans](#errors-from-waiting-and-plans)
- [Build Warnings](#build-warnings)
- [Common Mistakes](#common-mistakes)
- [Ledger Errors on Submit](#ledger-errors-on-submit)
- [Debug Checklist](#debug-checklist)

---

## Error Classes

| Class | Thrown by |
|-------|-----------|
| `TxError` | The base. `TxError.is(error)` is true for any error of the package |
| `TxPartError` | A part builder such as `output(...)`, at the line that made the part |
| `TxBuildError` | `build()` and `plan()`: the parts cannot be built, or an option or argument is bad |
| `TxPlanError` | Signing, submitting and waiting, on a `BuiltTx` or a `TxPlan`, and the plan store |

Every error has `code` and `message`, and where they apply `part`, `label`, `details`, `cause` (such as the provider's error), `retryable` and `retryAfterMs`. A plan's `TxPlanError` also has `planId`, `status`, `step` and `txHash`.

---

## Check a Code

Check the code, not the message. `TxError.is(error, 'CODE')` narrows the error and types `error.details`. Give several codes to match any of them. It also works on errors from another copy of the package.

```typescript
import { output, TxError } from '@meshsdk/core';

const built = await builder
  .build(output({ address: recipient, value: { lovelace: 5_000_000n } }), { payer: wallet })
  .catch((error) => {
    if (TxError.is(error, 'INSUFFICIENT_FUNDS')) {
      console.log(error.details.unit, error.details.missing);
    } else if (TxError.is(error, 'EVALUATION_FAILED')) {
      console.log(error.details.failures); // each failed part, with its label
    }
    throw error; // nothing was sent
  });
```

Lists of codes, reasons and warnings can grow: keep a default branch.

---

## Which Errors a Retry Can Fix

`error.retryable` is `true` when repeating the same call, no earlier than `error.retryAfterMs`, is safe and may pass. Only these are retryable:

| Code | Repeat |
|------|--------|
| `SUBMIT_FAILED` | `submit()` on the same `BuiltTx` (`run()` for a plan). After `details.reason` `'unauthorized'`, fix the API key first |
| `CONFIRM_TIMEOUT` | `awaitInclusion()` on the same `BuiltTx` (`run()` for a plan) |
| `NOT_YET_VALID` | The call, after `retryAfterMs` |
| `CANNOT_OBSERVE` with `reason` `'unconfirmed'` | The call, after `retryAfterMs` |
| `STILL_LIVE` with `details.safeAfter` | `replan` or `add`, after `retryAfterMs` |

Every other error needs a fix. Build errors are safe to fix and build again, because nothing was sent. After the build, **never build again to retry**: a new build may pick other inputs, and both transactions could land. Repeat the call on the same object.

```typescript
import { TxError } from '@meshsdk/core';

await built.sign();
let sent = false;
for (let tries = 1; ; tries++) {
  try {
    if (!sent) await built.submit();
    sent = true;
    await built.awaitInclusion();
    break;
  } catch (error) {
    if (!TxError.is(error) || !error.retryable || tries === 3) throw error;
    await new Promise((r) => setTimeout(r, error.retryAfterMs ?? 5_000));
  }
}
```

`ABORTED` (from a `signal`): after `build()` or `plan()` nothing was sent; after `sign()` the signatures given stay; after `submit()` or `run()` the bytes may land, so call the same method again on the same object.

---

## Errors When Making a Part

`TxPartError`, thrown at the part call. None has `details`.

| Code | Cause | Fix |
|------|-------|-----|
| `INVALID_VALUE` | An amount is a string or number, or a unit or policy is malformed | Use `bigint` (`5_000_000n`) and `policyId + assetNameHex` units |
| `INVALID_ADDRESS` | An address does not parse, or is the wrong kind (a reward address as an output) | Use a valid address of the right kind |
| `INVALID_OUT_REF` | A bad tx hash or output index, or UTxO text that is not CBOR | Fix the out ref |
| `INVALID_SCRIPT` | A script does not parse, or a reference output holds no suitable script | Check the script and the output it names |
| `INVALID_DATA` | Plutus data or a hash that does not parse, metadata text over 64 bytes, a validity bound given two ways or out of range | Use `message({ text })` for long text; give each bound one way |
| `WITNESS_MISMATCH` | A key spend of a script output, or a script spend of a key output; a witness on a key credential; a script whose hash is not the credential | `spend.plutus` / `spend.native` for scripts, `spend.pubKey` for keys |
| `DATUM_MISMATCH` | `datum` does not fit the output spent | Give the datum the output was locked with; leave `datum` out for an inline datum |

---

## Errors When Building

`TxBuildError` from `build()` and `plan()`. Nothing was signed or sent. None is retryable.

### Setup and Options

| Code | Cause | Fix |
|------|-------|-----|
| `MISSING_PAYER` | No `payer` | Pass `{ payer: wallet }`, an address, or `{ changeAddress, utxos }` |
| `MISSING_PARAMETER` | Parameters, cost models or deposits unknown. `details.parameter`: `'params'`, `'costModels'` or `'deposits'` | Give a `provider`, or `params` and `costModels`; give `deposits` (or `deposit` on the part) for DRep and proposal deposits |
| `MISSING_FETCHER` | Something must be read and there is no provider | Give a `provider`, or pass UTxOs in full and `knownUtxos` |
| `MISSING_EVALUATOR` | Execution units are needed and `evaluator: null` | Give an evaluator, or `exUnits` on every redeemer |
| `NETWORK_MISMATCH` | An address, wallet, provider or transaction is on another network. `details.expected`, `details.found` | Use one network everywhere |
| `INVALID_OPTION` | An option or argument is not accepted (`network: 'testnet'`, `signers: key`, a partial `params`). `details.option`, `details.allowed` | Use an accepted value; a key goes through `keySigner(key)` |
| `PROVIDER_FAILED` | A provider read failed. `details.operation`, `error.cause` | Check the provider and API key |
| `WALLET_FAILED` | Reading the payer from a wallet failed | Check the wallet (a `MeshWallet` needs `await wallet.init()`), or give `{ changeAddress, utxos }` |
| `UNSUPPORTED_SERIALIZER` | The `serializer` has no `serializeTxPrototype` | Leave it out |
| `INVALID_SELECTION` | `coinSelection` returned a non-candidate | Return candidates only |
| `UNKNOWN_LABEL` | `outputOf` asked for a label no output has. `details.labels` | Use a label an `output` part has |
| `NOT_SERIALIZABLE` | A redeemer function in a plan on a builder with a `store`, or `toJSON()` | Give the redeemer as data |

### Parts and Inputs

| Code | Cause | Fix |
|------|-------|-----|
| `UNRESOLVED` | A part still leaves something open: a plan link outside a plan, an unknown guardrail. `details` lists the gaps | Give the missing data; use links only inside `plan()` |
| `DUPLICATE_PART` | The same input, policy, reward account, voter or collateral twice, or a once-only part (`validity`, `message`, `donation`, `collateralReturn`) twice. `details.item` | One `mint` part per policy with every name in `assets`; one `vote` part per voter |
| `UTXO_NOT_FOUND` | An out ref does not exist, could not be read, or is spent by a transaction of `after` | Pass the UTxO in full, or use `knownUtxos` |
| `INVALID_REDEEMER` | A redeemer function threw, asked for an item the transaction lacks, or returned non-data. `details.reason` | Fix the function |
| `INVALID_GUARD` | `guard.pubKey` with a hash of one of the transaction's scripts | Name a key hash |
| `NATIVE_SCRIPT_UNREAD` | `fromCbor` only: a native script whose keys cannot be read. `details.reason` | Do not sign it |

### Funds, Fees and Size

| Code | Cause | Fix |
|------|-------|-----|
| `INSUFFICIENT_FUNDS` | The payer cannot pay outputs, deposits and fee. `details.unit`, `details.missing`, `details.required`, `details.available` | Fund the payer, loosen `canSelect`, or mint/burn only tokens the payer holds |
| `INSUFFICIENT_COLLATERAL` | No collateral, or not enough. `details.required`, `details.available` | Fund the payer with an ada-only UTxO, or drop `topUpCollateral: false` |
| `INVALID_COLLATERAL` | Collateral inputs cannot cover the total, or hold a token with `collateralReturn: false` | Give lovelace-only inputs |
| `OUTPUT_BELOW_MIN_COIN` | An output holds less lovelace than required. `details.coin`, `details.minCoin` | Add lovelace, or leave `lovelace` out |
| `VALUE_TOO_LARGE` | An output's value exceeds `maxValSize` | Spread the tokens over several outputs |
| `TX_TOO_LARGE` | Over `maxTxSize`. `details.cause`: `'parts'`, `'referenceScripts'` or `'selection'` | Split parts into plan steps; for `'selection'`, give the same parts to `builder.plan()`, which consolidates |
| `FEE_TOO_LOW` | The given `fee` is below the minimum. `details.minFee` | Drop `fee` or raise it. A given fee is never raised |
| `FEE_NOT_CONVERGED` | Balancing did not settle | Rare: build again |

### Scripts

| Code | Cause | Fix |
|------|-------|-----|
| `EVALUATION_FAILED` | A script failed, or a redeemer was not priced. `details.failures` names each part | Label your parts; check the datum, redeemer, validity interval and required signers against the script |
| `EXUNITS_TOO_LOW` | Stated `exUnits` are below what the script needs. `details.needed`, `details.given` | Leave `exUnits` out |
| `EXUNITS_EXCEEDED` | The scripts need more than a transaction may use | Spread them over plan steps |
| `EVALUATION_NOT_CONVERGED` | Execution units did not settle | Rare: build again |

---

## Errors When Signing and Submitting

`TxPlanError`, from a `BuiltTx` or a plan.

| Code | Cause | Fix |
|------|-------|-----|
| `SIGN_DECLINED` | The user declined. Nothing changed | Ask again on the same object, or drop it |
| `SIGNER_FAILED` | The signer failed, timed out or changed account. `details.reason`: `'error'`, `'timeout'`, `'accountChanged'` | Connect again; after an account change, pass the new api as `signers` |
| `MISSING_SIGNATURES` | A key has not signed, or nobody can sign. Nothing was sent. `details.missing` | Name more signers: `built.sign({ signers: [wallet, keySigner(key)] })`. A stake, DRep, pool or cold key is a common miss |
| `INVALID_WITNESS` | A witness that does not decode or belongs to another body | Sign the transaction of this build |
| `MISSING_SUBMITTER` | No submitter in the call, the builder or the provider. Nothing was sent | `built.submit({ submitter: wallet })`, or give the builder a `provider` |
| `NOT_YET_VALID` | The lower bound is ahead of the tip. Nothing was sent | Call again after `retryAfterMs` |
| `SUBMIT_FAILED` | The outcome is unknown: the bytes may have arrived. `details.reason`: `'unavailable'`, `'rateLimited'`, `'unauthorized'`, `'refused'`, `'unknown'` | `submit()` again on the same object, then `awaitInclusion()` |
| `REJECTED` | The ledger refused it and the provider does not find it | Do not retry a `BuiltTx`. Look for it with `awaitInclusion()` before deciding it did not land |

---

## Errors From Waiting and Plans

| Code | Cause | Fix |
|------|-------|-----|
| `CONFIRM_TIMEOUT` | Not found in a block within `timeoutMs`. This does not mean "not paid" | `awaitInclusion()` or `run()` again |
| `CANNOT_OBSERVE` | The provider cannot follow plans. `details.reason`: `'noTip'`, `'noSearch'`, `'noDepth'`, `'noValidity'`, `'unconfirmed'` | Use a provider with block heights and `validContract` (the `BlockfrostWithHeights` subclass in [PATTERNS.md](./PATTERNS.md#blockfrost-for-plans), or `TxEmulator`); for a single transaction use `build()` |
| `EXPIRED` | A step's validity and margin passed and it is not on chain | `plan.replan({ id })` pays what is left |
| `SCRIPT_FAILED` | A step landed with a failed script; its collateral was taken | Fix the parts; `replan({ id, steps })` |
| `ORPHANED` | A step stands on a step that will not land | `replan` |
| `INVALID_STATE` | The plan is stopped, replaced or final, or a Plutus step ends past the horizon (`pastHorizon`) | Make a new plan; for `pastHorizon`, shorten `ttlMs` (the horizon is 36 hours on mainnet and preprod) |
| `STILL_LIVE` | An old transaction may still land beside a new step | With `safeAfter`, call again after `retryAfterMs` |
| `MISSING_ID` | A plan on a builder with a `store` needs an `id` | Pass `id` |
| `PLAN_EXISTS` | The `id` is recorded with other parts or options | `builder.resume(id)`, or repeat the same call. A new id pays again |
| `PLAN_NOT_FOUND`, `MISSING_STORE` | No record under the id; `resume(id)` without a store | Check the id and the builder's `store` |
| `VERSION_CONFLICT`, `STORE_FAILED` | Another writer changed the record; the store threw | Go on through `builder.resume(id)` |

---

## Build Warnings

A warning does not stop a build. `built.warnings` lists each with `code`, `message`, and `part` and `label` when it is about a part.

| Code | What it says |
|------|--------------|
| `VALID_FROM_FUTURE` | The lower bound of validity starts after the local clock: nodes refuse it until then |
| `COLLATERAL_FORFEITED` | Collateral and no collateral return: all of it is at stake if a script fails (`collateralReturn: false`) |
| `COLLATERAL_RETURN_ELSEWHERE` | `fromCbor` only: a collateral input belongs to someone the return does not pay |
| `FEE_ABOVE_MINIMUM` | The `fee` you gave is above the minimum |
| `NEVER_EXPIRES` | A prebuilt plan step has no end of validity |

---

## Common Mistakes

### Amounts as Strings

```typescript
import { output } from '@meshsdk/core';

// Wrong: INVALID_VALUE at the part call
// output({ address: recipient, value: { lovelace: '5000000' } })
output({ address: recipient, value: { lovelace: 5_000_000n } });
```

### JSON-Format Data Without Its Type

`conStr0()`, `integer()` and `byteString()` make cardano-cli JSON (`{ constructor, fields }`). As bare `data` they are not Mesh `Data`. Wrap them:

```typescript
import { conStr0, integer, mConStr0, output } from '@meshsdk/core';

output({
  address: builder.scriptAddress(script),
  value: { lovelace: 10_000_000n },
  datum: { type: 'inline', data: { type: 'JSON', content: conStr0([integer(42)]) } },
});
const redeemer = { data: mConStr0([42]) }; // Mesh format needs no wrapper
```

### Rebuilding to Retry

A failed `submit()` or `awaitInclusion()` is repeated on the same `BuiltTx`. A second `build()` may choose other inputs and pay twice.

### Old Chain Habits

| Old habit | `TxBuilder` |
|-----------|-------------|
| `changeAddress()`, `selectUtxosFrom()` | `{ payer }` |
| `txInCollateral(...)` | nothing: collateral is automatic |
| `spendingPlutusScriptV3()` before `txIn()` | `spend.plutus({ utxo, script: { code, version: 'V3' }, redeemer })` |
| `txInInlineDatumPresent()` | nothing: the datum is read from the output |
| `wallet.signTx()`, `wallet.submitTx()` | `built.sign()`, `built.submit()` |
| `resolveSlotNo()` | `validity({ until: Date.now() + 3_600_000 })` |
| `deserializePoolId(poolId)` | the bech32 pool id as it is |

### Plans on the Plain BlockfrostProvider

`plan()` throws `CANNOT_OBSERVE` before signing anything. Use `build()`, or the provider subclass in [PATTERNS.md](./PATTERNS.md#blockfrost-for-plans).

### Releasing Goods at `included`

A rollback can undo a block. Wait for `final`: `plan.run({ waitFor: 'final' })`.

### A Wallet on the Wrong Network

A `MeshWallet` with `networkId: 1` on a `preprod` builder is `NETWORK_MISMATCH`. Use `networkId: 0` for preprod and preview.

---

## Ledger Errors on Submit

The builder balances the transaction but does not check chain state: an unregistered stake key, an unknown pool or DRep, or an unknown governance action is refused by the node. The node's reason is in the error's `message` and `cause`.

| Ledger error | Usual cause |
|--------------|-------------|
| `BadInputsUTxO` | An input was already spent: two builds raced, or a transaction was rebuilt. Use `after`, or one build per payment |
| `OutsideValidityIntervalUTxO` | The transaction expired, or its start has not come |
| `ConwayWdrlNotDelegatedToDRep` | Withdrawal from a stake key that has not delegated its vote: add `certificate.voteDelegation` |

---

## Debug Checklist

1. **Log the code and details:** `error.code`, `error.label`, `error.details`, `error.cause`.
2. **Label your parts.** Errors repeat the label, and `EVALUATION_FAILED` names the failed part by it.
3. **Read the result before signing:**
   ```typescript
   console.log(built.fee, built.warnings, built.missing, built.outputs, built.collateral);
   ```
4. **Trace the build:**
   ```typescript
   const traced = await builder.build(parts, { payer: wallet, trace: (event) => console.log(event) });
   ```
5. **Reproduce on the emulator.** `TxEmulator` runs the ledger rules locally: see [PATTERNS.md](./PATTERNS.md#testing-on-the-emulator).
