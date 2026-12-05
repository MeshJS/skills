# MeshTxBuilder Reference (Legacy)

Reference for the deprecated fluent `MeshTxBuilder` from `@meshsdk/transaction`.

Use this file only to read or maintain existing `MeshTxBuilder` code. Write new code with `TxBuilder` ([SKILL.md](./SKILL.md), [TRANSACTION.md](./TRANSACTION.md)). To port old code, use the `mesh-tx-builder-migration` skill.

`MeshTxBuilder` still ships in `@meshsdk/transaction` 2.0 and `@meshsdk/core` 2.0, marked `@deprecated`. It now builds through `TxBuilder`: the same methods, a transaction that may differ in bytes. See [What Changed in 2.0](#what-changed-in-20).

## Table of Contents

- [Constructor](#constructor)
- [The Chain](#the-chain)
- [Inputs and Outputs](#inputs-and-outputs)
- [Script Calls](#script-calls)
- [Certificates and Governance](#certificates-and-governance)
- [Configuration](#configuration)
- [Completion and Utilities](#completion-and-utilities)
- [Data Formats](#data-formats)
- [Old Shapes](#old-shapes)
- [What Changed in 2.0](#what-changed-in-20)

---

## Constructor

```typescript
import { MeshTxBuilder } from '@meshsdk/core';

const txBuilder = new MeshTxBuilder({
  fetcher: provider,     // IFetcher: looks up UTxOs and parameters
  submitter: provider,   // ISubmitter: for txBuilder.submitTx()
  evaluator: provider,   // IEvaluator, or null to keep the redeemers' units
  network: 'preprod',    // pass it on test networks
  // serializer, selector: Mesh's own only (else INVALID_OPTION)
  // params: Partial<Protocol>, isHydra: boolean, verbose: boolean
});
```

A builder holds the transaction being built. Call `reset()` before building a second one with the same instance, or create a new instance.

---

## The Chain

Every method returns `this`. A chain ends in `complete()`, which returns the unsigned transaction as CBOR hex.

```typescript
const unsignedTx = await txBuilder
  .txOut(recipient, [{ unit: 'lovelace', quantity: '5000000' }])
  .changeAddress(changeAddress)
  .selectUtxosFrom(utxos)
  .complete();
const signedTx = await wallet.signTx(unsignedTx);
const txHash = await wallet.submitTx(signedTx);
```

Order rules:

1. A script marker comes **before** the item it marks: `spendingPlutusScriptV3()` before `txIn()`, `mintPlutusScriptV3()` before `mint()`, `withdrawalPlutusScriptV3()` before `withdrawal()`, `votePlutusScriptV3()` before `vote()`.
2. The script, datum and redeemer calls of an item follow that item, before the next item starts.
3. `changeAddress()` is required for `complete()`. `selectUtxosFrom()` gives the UTxOs to select from.

Script spend:

```typescript
import { mConStr0 } from '@meshsdk/core';

const unsignedTx = await txBuilder
  .spendingPlutusScriptV3()
  .txIn(scriptUtxo.input.txHash, scriptUtxo.input.outputIndex, scriptUtxo.output.amount, scriptUtxo.output.address)
  .txInScript(scriptCbor)
  .txInInlineDatumPresent()          // or .txInDatumValue(datum)
  .txInRedeemerValue(mConStr0([]))
  .txInCollateral(collateral.input.txHash, collateral.input.outputIndex, collateral.output.amount, collateral.output.address)
  .changeAddress(changeAddress)
  .selectUtxosFrom(utxos)
  .complete();
```

Plutus mint:

```typescript
import { mConStr0, stringToHex } from '@meshsdk/core';

const unsignedTx = await txBuilder
  .mintPlutusScriptV3()
  .mint('1', policyId, stringToHex('MeshToken'))
  .mintingScript(policyCbor)
  .mintRedeemerValue(mConStr0([]))
  .txInCollateral(collateral.input.txHash, collateral.input.outputIndex, collateral.output.amount, collateral.output.address)
  .changeAddress(changeAddress)
  .selectUtxosFrom(utxos)
  .complete();
```

---

## Inputs and Outputs

| Method | Signature | Note |
|--------|-----------|------|
| `txIn` | `(txHash, txIndex, amount?: Asset[], address?, scriptSize?)` | Amount and address are looked up through the fetcher when left out |
| `txInCollateral` | `(txHash, txIndex, amount?, address?)` | Required for Plutus transactions |
| `readOnlyTxInReference` | `(txHash, txIndex, scriptSize?)` | Reference input: read, not spent |
| `txOut` | `(address, amount: Asset[])` | `[{ unit: 'lovelace', quantity: '5000000' }]` |
| `txOutInlineDatumValue` | `(datum, type = 'Mesh')` | Datum held in the output |
| `txOutDatumHashValue` | `(datum, type = 'Mesh')` | Only the hash in the output |
| `txOutDatumEmbedValue` | `(datum, type = 'Mesh')` | Hash in the output, datum in the witness set |
| `txOutReferenceScript` | `(scriptCbor, version = 'V3')` | Stores a script in the output |

---

## Script Calls

Each Plutus context has a marker in two equivalent forms: `spendingPlutusScriptV3()` or `spendingPlutusScript('V3')`, and the same for `mint`, `withdrawal` and `vote`. V1, V2 and V3 exist for each.

| Context | Script | Reference script | Redeemer | Datum |
|---------|--------|------------------|----------|-------|
| Spend (Plutus) | `txInScript(cbor)` | `spendingTxInReference(txHash, txIndex, scriptSize?, scriptHash?)` | `txInRedeemerValue(r, type?, exUnits?)` | `txInInlineDatumPresent()`, `txInDatumValue(d, type?)` |
| Spend (native) | `txInScript(cbor)` | `simpleScriptTxInReference(txHash, txIndex, scriptHash?, scriptSize?)` | none | none |
| Mint | `mint(quantity, policyId, nameHex)` then `mintingScript(cbor)` | `mintTxInReference(txHash, txIndex, scriptSize?, scriptHash?)` | `mintRedeemerValue(r, type?, exUnits?)` | none |
| Withdrawal | `withdrawal(rewardAddress, coin)` then `withdrawalScript(cbor)` | `withdrawalTxInReference(...)` | `withdrawalRedeemerValue(r, type?, exUnits?)` | none |
| Vote | `vote(voter, govActionId, procedure)` then `voteScript(cbor)` | `voteTxInReference(...)` | `voteRedeemerValue(r, type?, exUnits?)` | none |
| Certificate | `certificateScript(cbor, version?)` | `certificateTxInReference(txHash, txIndex, scriptSize?, scriptHash?, version?)` | `certificateRedeemerValue(r, type?, exUnits?)` | none |
| Proposal | `proposalScript(cbor, version)` | `proposalTxInReference(txHash, txIndex, scriptSize, scriptHash, version)` | `proposalRedeemerValue(r, type?, exUnits?)` | none |

Aliases: `spendingReferenceTxInInlineDatumPresent()` is `txInInlineDatumPresent()`, `spendingReferenceTxInRedeemerValue()` is `txInRedeemerValue()`, `mintReferenceTxInRedeemerValue()` is `mintRedeemerValue()`.

`exUnits` defaults to `DEFAULT_REDEEMER_BUDGET`. With an evaluator the builder replaces them with evaluated units.

---

## Certificates and Governance

| Method | Signature |
|--------|-----------|
| `registerStakeCertificate` | `(rewardAddress, coin?)` - certificate 0, no witness |
| `deregisterStakeCertificate` | `(rewardAddress, coin?)` - certificate 1 |
| `delegateStakeCertificate` | `(rewardAddress, poolId)` |
| `registerPoolCertificate` | `(poolParams: PoolParams)` |
| `retirePoolCertificate` | `(poolId, epoch)` |
| `drepRegistrationCertificate` | `(drepId, anchor?, coin?)` |
| `drepUpdateCertificate` | `(drepId, anchor?)` |
| `drepDeregistrationCertificate` | `(drepId, coin?)` |
| `voteDelegationCertificate` | `(drep: DRep, rewardAddress)` |
| `vote` | `(voter: Voter, govActionId: { txHash, txIndex }, procedure: VotingProcedure)` |
| `proposal` | `(governanceAction, anchor, rewardAccount, deposit?)` |

---

## Configuration

| Method | Signature | Note |
|--------|-----------|------|
| `changeAddress` | `(addr)` | Required for `complete()` |
| `selectUtxosFrom` | `(utxos: UTxO[])` | UTxOs for coin selection |
| `invalidBefore`, `invalidHereafter` | `(slot: number)` | Validity in slots. `resolveSlotNo(network, ms)` converts a time |
| `requiredSignerHash` | `(pubKeyHash)` | Extra required signer |
| `metadataValue` | `(label, metadata)` | 674 is a CIP-20 message, 721 CIP-25 NFT metadata |
| `metadataScript` | `(scriptCbor, 'Native' \| 'PlutusV1' \| 'PlutusV2' \| 'PlutusV3')` | Auxiliary script |
| `signingKey` | `(skeyHex)` | Signs in `completeSigning()` |
| `setFee` | `(fee: string)` | A fixed fee |
| `setTotalCollateral`, `setCollateralReturnAddress` | `(value)` | Collateral return settings |
| `setDonation` | `(donation: string)` | Treasury donation |
| `setNetwork` | `(network \| costModels)` | Network for cost models and slots |
| `setCostModels` | `(costModels: number[][])` | |
| `protocolParams` | `(params: Partial<Protocol>)` | |
| `chainTx` | `(txHex)` | A transaction not yet on chain, for evaluation |
| `inputForEvaluation` | `(utxo: UTxO)` | A UTxO the provider does not know yet |

---

## Completion and Utilities

| Method | Returns | Note |
|--------|---------|------|
| `complete(body?)` | `Promise<string>` | Selects inputs, balances, evaluates. Needs `changeAddress()` |
| `completeSync(body?)` | `string` | No reads, no balancing |
| `completeUnbalanced(body?)`, `completeUnbalancedSync(body?)` | `string` | No balancing |
| `completeSigning()` | `string` | Adds the `signingKey()` signatures |
| `submitTx(txHex)` | `Promise<string \| undefined>` | Through the `submitter` |
| `reset()` | `void` | Clears the builder, and a fee set with `setFee()` |
| `txHex` | `string` | The last transaction built |
| `calculateFee()`, `getActualFee()` | `bigint` | |
| `getSerializedSize()` | `number` | |
| `getTotalExecutionUnits()` | units | |
| `calculateMinLovelaceForOutput(output)` | `bigint` | |

`TxParser` parses a transaction hex into a `MeshTxBuilderBody` and is not deprecated: `new TxParser(serializer, fetcher?)`, then `await parser.parse(txHex, utxos?)`.

---

## Data Formats

Datum and redeemer calls take `(content, type)`, where `type` is `'Mesh'` (the default), `'JSON'` or `'CBOR'`.

| Type | Content | Helpers |
|------|---------|---------|
| `'Mesh'` (default) | `{ alternative: 0, fields: [...] }` | `mConStr0`, `mConStr1`, `mPubKeyAddress`, ... |
| `'JSON'` | `{ constructor: 0, fields: [{ int: 42 }] }` | `conStr0`, `integer`, `byteString`, `pubKeyAddress`, ... |
| `'CBOR'` | hex | |

The type must match the content. A `conStr0(...)` value without `'JSON'` fails:

```typescript
.txOutInlineDatumValue(conStr0([integer(42)]), 'JSON')
.txInRedeemerValue(mConStr0([]))
```

See [AIKEN-MAPPING.md](./AIKEN-MAPPING.md) for Aiken types. `TxBuilder` takes the same content as `data` (Mesh) or `{ type: 'JSON', content }`.

---

## Old Shapes

```typescript
interface Asset { unit: string; quantity: string }             // 'lovelace' or policyId + nameHex
interface Anchor { anchorUrl: string; anchorDataHash: string }
type Voter =
  | { type: 'ConstitutionalCommittee'; hotCred: Credential }
  | { type: 'DRep'; drepId: string }
  | { type: 'StakingPool'; keyHash: string };
interface VotingProcedure { voteKind: 'Yes' | 'No' | 'Abstain'; anchor?: Anchor }
// DRep: { dRepId } | { alwaysAbstain: null } | { alwaysNoConfidence: null }
```

---

## What Changed in 2.0

`MeshTxBuilder` is an adapter over `TxBuilder`. Old code keeps working, with these differences:

- It throws where it used to return a transaction the ledger refuses: `OUTPUT_BELOW_MIN_COIN`, `FEE_TOO_LOW`, `NETWORK_MISMATCH`, `DATUM_MISMATCH`, `INVALID_DATA`. Errors are `TxError`s with a `code`. Old message text is gone.
- On a test network, pass `network: 'preprod'` (or `'preview'`) to the constructor: a script transaction with a validity interval on a network nothing names is `EVALUATION_FAILED`.
- Every Plutus transaction gets collateral, a total collateral and a collateral return. Collateral from `txInCollateral` is used as given: too small is `INSUFFICIENT_COLLATERAL`.
- With a fetcher and no `evaluator`, scripts run in a local evaluator. A script input the provider does not know yet is `UTXO_NOT_FOUND`: give it with `chainTx` or `inputForEvaluation`, or pass `evaluator: null`.
- Exact repeats of one input, and `.mint()` calls of one policy, merge. Two entries that differ are `DUPLICATE_PART`.
- `completeSync()` and the unbalanced forms read nothing: an input without amount or address is `UNRESOLVED`.
- Removed: `selectUtxos`, `getUtxosForSelection`, `evaluateRedeemers`, `completeCostModels`, `updateByTxPrototype`, the `sort*` methods and the protected members.
- Deprecated and kept: `txEvaluationMultiplier` (multiplies nothing), `MeshTxBuilderBody`, `emptyTxBuilderBody`, `cloneTxBuilderBody`, `serializeTxBody`.
