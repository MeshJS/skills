# TxBuilder API Reference

Full API of `TxBuilder` and its parts, from `@meshsdk/transaction` 2.0 (re-exported by `@meshsdk/core`).

The examples use `builder` (a `TxBuilder`), `provider`, `wallet` (a `MeshWallet` or `BrowserWallet`), `changeAddress` (the wallet's address), `recipient`, `utxo`/`utxos` (Mesh `UTxO`s), `script` (a `PlutusScript`, `{ code, version }`) and `scriptUtxo`, which your app defines.

## Table of Contents

- [TxBuilder](#txbuilder)
- [Build Options](#build-options)
- [The Payer](#the-payer)
- [Parts: Inputs](#parts-inputs)
- [Parts: Outputs](#parts-outputs)
- [Parts: Mint](#parts-mint)
- [Parts: Withdrawals](#parts-withdrawals)
- [Parts: Certificates](#parts-certificates)
- [Parts: Votes and Proposals](#parts-votes-and-proposals)
- [Parts: Time, Metadata and Signers](#parts-time-metadata-and-signers)
- [Input Shapes](#input-shapes)
- [BuiltTx](#builttx)
- [Signers and Submitters](#signers-and-submitters)
- [BlindTx](#blindtx)
- [TxPlan](#txplan)
- [Helpers](#helpers)

---

## TxBuilder

```text
new TxBuilder(options: TxBuilderOptions)
```

| Option | What it does | Default |
|--------|--------------|---------|
| `network` | `'mainnet'`, `'preprod'`, `'preview'` or `customNetwork({ systemStart, slotLengthMs, epochLength })`. `'testnet'` is `INVALID_OPTION` | required |
| `provider` | Reads UTxOs, parameters, cost models, reward balances; submits; plans also read the tip | none |
| `submitter` | Submits in place of the provider | the provider |
| `evaluator` | Works out execution units. `null`: none, every redeemer needs `exUnits` | a local evaluator |
| `params` | A whole `Protocol`, used instead of reading it | read from the provider |
| `costModels` | `number[][]`, V1 first | read from the provider |
| `deposits` | `{ drepDeposit?, govActionDeposit? }` (`bigint`), which `Protocol` does not carry | none |
| `serializer` | An `IMeshTxSerializer` with `serializeTxPrototype` | the built-in encoder |
| `planDefaults` | `ttlMs`, `expiryMarginMs`, `confirmations`, `pollMs`, `resendMs` for plans | built-in values |
| `store` | A `TxPlanStore` that records every plan under an `id` | none |

A builder with neither `provider` nor `params` reads and signs only: `build()`, `plan()` and `chain()` throw `MISSING_PARAMETER` at the call.

| Method | Returns | What it does |
|--------|---------|--------------|
| `build(parts?, options?)` | `Promise<BuiltTx>` | Builds and balances one transaction. Signs and sends nothing |
| `plan(steps, options?)` | `Promise<TxPlan>` | Builds one step (a parts list) or named steps (`{ name: parts }`). Signs and sends nothing |
| `add(...parts)` | `TxBuilder` | A new builder that also holds these parts; they go first in every build |
| `chain()` | `Promise<ChainSnapshot>` | `{ network, params, costModels }`, to spread into an offline builder |
| `slotAt(time, round?)` | `number` | The slot that holds a POSIX ms time; `'up'` for the first slot starting at or after it |
| `timeAt(slot)` | `number` | The POSIX ms a slot starts at |
| `scriptAddress(script, stake?)` | `string` | The address of a Plutus or native script on the builder's network |
| `rewardAddress(credential)` | `string` | The reward address of a script or credential |
| `readPayer(payer)` | `Promise<PayerSnapshot>` | `{ changeAddress, utxos }` as a build reads them |
| `fromCbor(tx, { knownUtxos? })` | `Promise<BuiltTx>` | Reads a transaction built elsewhere. Builds nothing |
| `fromCbor(tx, { blind: true })` | `Promise<BlindTx>` | Reads the bytes alone, no UTxOs |
| `restore(json)` | `Promise<BuiltTx>` | Brings back `JSON.parse(JSON.stringify(built))` |
| `resume(idOrJson, { payer? })` | `Promise<TxPlan>` | Brings back a plan from the `store` or its JSON |

```typescript
import { output, TxBuilder } from '@meshsdk/core';

// Offline: parameters saved once from an online builder
const snapshot = await builder.chain();
const offline = new TxBuilder({ ...snapshot });
const built = await offline.build(
  output({ address: recipient, value: { lovelace: 3_000_000n } }),
  { payer: { changeAddress, utxos } }, // nothing is read
);

// Reusable parts
const withFee = builder.add(output({ address: recipient, value: { lovelace: 1_000_000n } }));
const both = await withFee.build(
  output({ address: changeAddress, value: { lovelace: 2_000_000n } }),
  { payer: wallet },
);
```

---

## Build Options

The second argument of `build()`. `plan()` takes them too, with [plan options](#txplan).

| Option | What it does | Default |
|--------|--------------|---------|
| `payer` | Who pays and gets the change. See [The Payer](#the-payer) | none: `MISSING_PAYER` |
| `canSelect` | `(utxo: Utxo) => boolean`: which payer UTxOs may be selected, for payment and collateral | all selectable |
| `coinSelection` | `(need, candidates) => picked`: replaces the built-in selection for this build | each token from its largest holders, then lovelace |
| `sendAllTo` | Spends every selectable UTxO and sends what is left to this address | none |
| `fee` | A fixed fee (`bigint`). Too low: `FEE_TOO_LOW`. Above the minimum: warning `FEE_ABOVE_MINIMUM` | worked out |
| `after` | A `BuiltTx`, a `TxPlan` or a list, not yet seen by the provider: their inputs are not selected, their change can be | none |
| `knownUtxos` | UTxOs the parts name by out ref that the provider may not know | none |
| `topUpCollateral` | `false`: `collateral` parts are used as given; short is `INSUFFICIENT_COLLATERAL` | `true` |
| `collateralReturn` | `false`: no collateral return; all collateral lovelace at stake (`COLLATERAL_FORFEITED`) | `true` |
| `extraKeyWitnesses` | Key witnesses expected beyond those the parts need | none |
| `registeredPools` | Operator key hashes of pools already registered (a `poolRegistration` is then an update) | none |
| `signal` | An `AbortSignal`: aborting is `ABORTED` | none |
| `trace` | `(event) => void`: `payer`, `fetched`, `round`, `evaluated` events | none |

Script-locked UTxOs and UTxOs a part only reads are never selected.

```typescript
import { output } from '@meshsdk/core';

const built = await builder.build(
  output({ address: recipient, value: { lovelace: 5_000_000n } }),
  {
    payer: wallet,
    canSelect: (candidate) => !candidate.script && Object.keys(candidate.value).length === 1, // ada-only
    signal: AbortSignal.timeout(30_000),
    trace: (event) => console.log(event.type),
  },
);
```

---

## The Payer

| Payer | Read at the build | Signs by default |
|-------|-------------------|------------------|
| A wallet: `MeshWallet`, `BrowserWallet`, a CIP-30 api | its change address and UTxOs | yes |
| An address (string) | its UTxOs, through the provider | no |
| `{ changeAddress, utxos }` | nothing | no |

`utxos` may be Mesh `UTxO`s, the builder's `Utxo`s, or CIP-30 CBOR hex. A `MeshWallet` needs `await wallet.init()` before use.

---

## Parts: Inputs

| Part | Params | Note |
|------|--------|------|
| `spend.pubKey` | `{ utxo, label? }` | A key-locked output. In a plan, `utxo` may be `{ step, output }` or `{ step, change: true }` |
| `spend.native` | `{ utxo, script, label? }` | `script`: a `NativeScript`, its CBOR, or `{ reference }`. No redeemer, no collateral |
| `spend.plutus` | `{ utxo, script, redeemer, datum?, label? }` | `datum` only for an output holding a datum hash: `{ data }`. `'inline'` and `'none'` (V3) are checks |
| `referenceInput` | `{ utxo, label? }` | Read, not spent. Scripts see its datum and value |
| `collateral` | `{ utxo, label? }` | Choose the collateral. Without it the builder picks |
| `collateralReturn` | `{ address, totalCollateral?, label? }` | Where leftover collateral goes |

A key spend of a script-locked output, or the reverse, is `WITNESS_MISMATCH`.

```typescript
import { collateral, mConStr0, referenceInput, spend } from '@meshsdk/core';

const built = await builder.build(
  [
    spend.pubKey({ utxo }),
    spend.plutus({
      utxo: scriptUtxo,
      script: { reference: { txHash: refTxHash, outputIndex: 0 } }, // a reference script
      redeemer: { data: mConStr0([]) },
      label: 'unlock',
    }),
    referenceInput({ utxo: { txHash: refTxHash, outputIndex: 1 } }), // an oracle datum
    collateral({ utxo: collateralUtxo }),
  ],
  { payer: wallet },
);
```

A redeemer may be a function of the final transaction, for scripts that need positions. `tx.self` is the index of the item itself, `tx.input(ref)`, `tx.referenceInput(ref)` and `tx.output(label)` give other indexes. Such a part cannot be recorded by a plan store (`NOT_SERIALIZABLE`).

```typescript
import { mConStr0, output, spend } from '@meshsdk/core';

const built = await builder.build(
  [
    spend.plutus({
      utxo: scriptUtxo,
      script,
      redeemer: { data: (tx) => mConStr0([tx.self, tx.output('payout')]) },
    }),
    output({ address: recipient, value: { lovelace: 5_000_000n }, label: 'payout' }),
  ],
  { payer: wallet },
);
```

---

## Parts: Outputs

```text
output({ address, value, datum?, scriptRef?, label? })
```

| Field | Takes |
|-------|-------|
| `value` | `{ lovelace?: bigint, [unit]: bigint }`, or an old `Asset[]`. No `lovelace`: the output holds its minimum |
| `datum` | `{ type: 'inline', data }`, `{ type: 'hash', data, embed? }`, or `{ type: 'hash', hash }` |
| `scriptRef` | A `PlutusScript` or `NativeScript` to store in the output |
| `label` | A name for `outputOf`, redeemer functions and plan links |

```typescript
import { mConStr0, output } from '@meshsdk/core';

const built = await builder.build(
  [
    output({ address: recipient, value: { lovelace: 2_000_000n, [unit]: 1n } }),
    output({
      address: builder.scriptAddress(script),
      value: { lovelace: 10_000_000n },
      datum: { type: 'inline', data: mConStr0([]) },
      label: 'vault',
    }),
    output({ address: changeAddress, value: {}, scriptRef: script }), // deploy a reference script
  ],
  { payer: wallet },
);
```

A reward address as an output address is `INVALID_ADDRESS`. Too little lovelace is `OUTPUT_BELOW_MIN_COIN`.

---

## Parts: Mint

| Part | Params |
|------|--------|
| `mint.native` | `{ script, assets, policyId?, label? }` |
| `mint.plutus` | `{ script, redeemer, assets, policyId?, label? }` |

`assets` maps asset names in hex (`''` for the empty name) to `bigint`. A negative quantity burns. One part per policy: a second part of the same policy is `DUPLICATE_PART`. `policyId` is needed only for a script given by out ref alone.

```typescript
import { mConStr0, mint, resolveScriptHash, stringToHex } from '@meshsdk/core';

const minted = await builder.build(
  mint.plutus({
    script: { code: policyCode, version: 'V3' },
    redeemer: { data: mConStr0([]) },
    assets: { [stringToHex('A')]: 1n, [stringToHex('B')]: -1n }, // mint A, burn B
  }),
  { payer: wallet },
);

const byReference = mint.plutus({
  script: { reference: { txHash: refTxHash, outputIndex: 0 }, version: 'V3' },
  policyId: resolveScriptHash(policyCode, 'V3'),
  redeemer: { data: mConStr0([]) },
  assets: { [stringToHex('MeshToken')]: 1n },
});
```

---

## Parts: Withdrawals

| Part | Params | Note |
|------|--------|------|
| `withdrawal.pubKey` | `{ rewardAddress, amount }` | `amount`: the whole balance as `bigint`, or `'all'` to read it |
| `withdrawal.native` | `{ script, amount, rewardAddress? }` | No `rewardAddress`: the script's own |
| `withdrawal.plutus` | `{ script, redeemer, amount, rewardAddress? }` | `0n` runs the script without withdrawing (only with a zero balance) |

---

## Parts: Certificates

Every certificate goes in the parts list and keeps its order. `stake`, `cold` and `hot` take a reward address or a credential `{ type: 'KEY' | 'SCRIPT', value: hash }`. `pool` takes a bech32 pool id or the operator key hash. `drep` takes a DRep id, a credential, or in a delegation `'alwaysAbstain'` / `'alwaysNoConfidence'`.

| Builder | Params | Deposit | Signed by |
|---------|--------|---------|-----------|
| `certificate.stakeRegistration` | `{ stake, deposit?, witness? }` | pays `keyDeposit` | stake key |
| `certificate.stakeDeregistration` | `{ stake, refund?, witness? }` | refunds `keyDeposit` | stake key |
| `certificate.stakeDelegation` | `{ stake, pool, witness? }` | none | stake key |
| `certificate.voteDelegation` | `{ stake, drep, witness? }` | none | stake key |
| `certificate.stakeAndVoteDelegation` | `{ stake, pool, drep, witness? }` | none | stake key |
| `certificate.stakeRegistrationAndDelegation` | `{ stake, pool, deposit?, witness? }` | pays `keyDeposit` | stake key |
| `certificate.voteRegistrationAndDelegation` | `{ stake, drep, deposit?, witness? }` | pays `keyDeposit` | stake key |
| `certificate.stakeVoteRegistrationAndDelegation` | `{ stake, pool, drep, deposit?, witness? }` | pays `keyDeposit` | stake key |
| `certificate.poolRegistration` | `{ params: PoolParams }` | pays `poolDeposit`, none for an update | operator and owner keys |
| `certificate.poolRetirement` | `{ pool, epoch }` | none | operator key |
| `certificate.drepRegistration` | `{ drep, deposit?, anchor?, witness? }` | pays `drepDeposit` | DRep key |
| `certificate.drepUpdate` | `{ drep, anchor?, witness? }` | none | DRep key |
| `certificate.drepDeregistration` | `{ drep, refund?, witness? }` | refunds `drepDeposit` | DRep key |
| `certificate.committeeHotAuth` | `{ cold, hot, witness? }` | none | cold key |
| `certificate.committeeColdResign` | `{ cold, anchor?, witness? }` | none | cold key |
| `certificate.legacyStakeRegistration` | `{ stake }` | pays `keyDeposit` | nobody (deprecated) |
| `certificate.legacyStakeDeregistration` | `{ stake, witness? }` | refunds `keyDeposit` | stake key (deprecated) |

- `keyDeposit` and `poolDeposit` come from the protocol parameters. `drepDeposit` comes from the builder's `deposits`, or `deposit` on the part. Without an amount: `MISSING_PARAMETER`.
- `PoolParams` keeps the old Mesh shape: `pledge` and `cost` are lovelace strings, `margin` is `[numerator, denominator]`.
- `witness` is for a script credential: `{ native: script }` or `{ plutus: script, redeemer }`. A Plutus witness must be V3, except for `stakeDelegation` and `legacyStakeDeregistration`. A key credential with a witness is `WITNESS_MISMATCH`.

```typescript
import { certificate, mConStr0 } from '@meshsdk/core';

const redeemer = { data: mConStr0([]) };
const built = await builder.build(
  [
    certificate.stakeRegistration({ stake: builder.rewardAddress(stakeScript), witness: { plutus: stakeScript, redeemer } }),
    certificate.stakeVoteRegistrationAndDelegation({ stake: rewardAddress, pool: poolId, drep: 'alwaysAbstain' }),
  ],
  { payer: wallet },
);
```

---

## Parts: Votes and Proposals

```text
vote({ voter, votes, witness?, label? })
```

- `voter`: `{ drep }`, `{ pool }` or `{ committee }` (a hot credential or reward address).
- `votes`: `[{ action: { txHash, index }, vote: 'yes' | 'no' | 'abstain', anchor? }]`. One part holds all the votes of one voter.

Every proposal takes `rewardAccount`, `anchor` and an optional `deposit` (else `govActionDeposit` from `deposits`).

| Builder | Own fields |
|---------|------------|
| `proposal.info` | none |
| `proposal.treasuryWithdrawals` | `withdrawals: Record<rewardAddress, bigint>`, `guardrail?`, `policyHash?` |
| `proposal.parameterChange` | `updates` (ledger snake_case names), `guardrail?`, `policyHash?`, `previous?` |
| `proposal.hardForkInitiation` | `protocolVersion: { major, minor }`, `previous?` |
| `proposal.updateCommittee` | `quorum: { numerator, denominator }`, `add?: [{ credential, termLimit }]`, `remove?`, `previous?` |
| `proposal.newConstitution` | `constitution: { anchor, scriptHash? }`, `previous?` |
| `proposal.noConfidence` | `previous?` |

`previous` is `{ txHash, index }` of the action this one follows. Leave `guardrail` out and the build adds the constitution's guardrail script; `guardrail: null` builds without one.

```typescript
import { proposal, vote } from '@meshsdk/core';

const built = await builder.build(
  [
    vote({
      voter: { drep: drepId },
      votes: [{ action: { txHash: actionTxHash, index: 0 }, vote: 'yes', anchor }],
    }),
    proposal.info({ rewardAccount: rewardAddress, anchor, deposit: 100_000_000_000n }),
  ],
  { payer: wallet },
);
```

---

## Parts: Time, Metadata and Signers

| Part | Params | Note |
|------|--------|------|
| `validity` | `{ from?, until?, invalidBefore?, invalidHereafter? }` | `from`/`until`: POSIX ms (`number`, `bigint`, `Date`). The others: slots. One way per bound, else `INVALID_DATA`. Once per transaction |
| `metadata` | `{ metadataLabel, value }` | Text and bytes at most 64 bytes each |
| `message` | `{ text }` | Label 674 (CIP-20). Cuts long text into lines |
| `guard.pubKey` | `{ address }` or `{ keyHash }` | A required signer, visible to scripts |
| `auxiliaryScript` | `{ script }` | A `NativeScript` or `PlutusScript` in the auxiliary data |
| `donation` | `{ amount }` | Lovelace to the treasury |
| `treasuryValue` | `{ amount }` | The current treasury value, asserted |
| `networkId` | `{ network: 'mainnet' \| 'testnet' }` | The network id field of the body |

`from: Date.now()` is valid only from the next slot; for "valid from now" leave `from` out.

---

## Input Shapes

| Shape | Forms |
|-------|-------|
| A UTxO | a Mesh `UTxO` (`{ input, output }`), the builder's `Utxo` (`{ txHash, outputIndex, address, value, datum?, script? }`), or CIP-30 CBOR hex |
| An out ref | `{ txHash, outputIndex }`: looked up through the provider, or `knownUtxos` |
| A Plutus script | `{ code, version }` (`code` flat, single or double CBOR), or `{ reference: outRef, version?, scriptHash?, scriptSize? }` |
| A native script | a `NativeScript` object, its CBOR hex, or `{ reference }` |
| Data | Mesh `Data` (`mConStr0([...])`, numbers, bigints, hex strings, lists, `Map`s) or `{ type: 'Mesh' \| 'JSON' \| 'CBOR', content }` |
| A redeemer | `{ data, exUnits? }`. `data` may be a function of the final transaction. Leave `exUnits` out to evaluate |
| An anchor | `{ url, dataHash }`. `hashDrepAnchor(json)` makes the hash |

---

## BuiltTx

What `build()`, `fromCbor()` and `restore()` return.

| Member | Type | What it is |
|--------|------|------------|
| `tx` | `string` | The unsigned transaction, CBOR hex |
| `txHash` | `string` | The body hash, known before signing |
| `fee` | `bigint` | |
| `exUnits` | `{ mem, steps }` | Total execution units (`bigint`) |
| `inputs`, `selectedInputs`, `referenceInputs` | `Utxo[]` | Every input, the ones selected to pay, the reference inputs |
| `outputs`, `change` | `BuiltOutput[]` | Every output with its `label`; the change outputs |
| `collateral` | `{ inputs, total, return? }` | When a Plutus script runs |
| `redeemers` | `BuiltRedeemer[]` | `tag`, `index`, `exUnits`, `data`, `label` |
| `signers` | `TxSigners` | `keyHashes` and `keys` (`{ keyHash, roles }`) that must sign |
| `missing` | `RequiredKey[]` | The keys that have not signed yet |
| `validity` | `{ invalidBefore?, invalidHereafter?, from?, until? }` | Slots and their times |
| `warnings` | `BuildWarning[]` | See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md#build-warnings) |
| `partialTx` | `string` | The transaction with the signatures so far |
| `signedTx` | `string \| undefined` | Set once no key is missing |
| `parts`, `prototype`, `network` | | The resolved parts, the transaction as a value, the network |

| Method | What it does |
|--------|--------------|
| `sign({ signers?, partial?, signal? })` | Asks each signer, in order, for the keys still missing. Default signer: the payer. `partial: false` throws `MISSING_SIGNATURES` if a key is still missing |
| `addWitnesses(...witnesses)` | Adds witness sets or signed transactions from other parties. A witness of another body is `INVALID_WITNESS` |
| `submit({ submitter?, signal? })` | Sends the same bytes every call: the call's submitter, else the builder's, else the provider. Refuses while a key is missing |
| `awaitInclusion({ timeoutMs?, pollMs?, signal? })` | Waits until the provider finds it in a block: `{ txHash, slot?, block?, blockHeight? }`. Default timeout 120 000 ms, then `CONFIRM_TIMEOUT` |
| `toJSON()` | A record for `builder.restore()` |

```typescript
import { keySigner } from '@meshsdk/core';

await built.sign({ signers: [wallet, keySigner(process.env.PARTNER_SKEY!)], partial: false });
await built.submit({ submitter: wallet });
const inclusion = await built.awaitInclusion({ timeoutMs: 10 * 60_000 });

const saved = JSON.stringify(built); // survives a restart
const again = await builder.restore(JSON.parse(saved));
await again.submit(); // the same bytes
```

---

## Signers and Submitters

| Signer | Given as |
|--------|----------|
| A wallet | `MeshWallet`, `BrowserWallet`, a CIP-30 api, or any object with `signTx(tx, partial?)` or `signTxWitnesses(tx, keyHashes?)` |
| A private key | `keySigner(key)`: hex, a key file's `cborHex`, or bech32 (`ed25519_sk`, `addr_sk`, `stake_xsk`, `drep_sk`, ...). A mnemonic or root key goes in a `MeshWallet` |
| Your own code | `{ signTxHash({ txHash, keys, tx, signal }) }`, or that function, returning `[{ vkey, signature }]` in hex. Decline with `new TxPlanError('SIGN_DECLINED', reason)` |

A key goes only through `keySigner(key)`; `signers: key` is `INVALID_OPTION`. A browser wallet signs with a DRep key only when connected with CIP-95.

A submitter is any `ISubmitter`: a provider or a wallet. `canSubmit(api)` says whether a CIP-30 api can submit.

```typescript
import type { TxHashSigner } from '@meshsdk/core';

declare const hsm: { has(k: string): boolean; publicKey(k: string): string; sign(k: string, h: string): Promise<string> };

const service: TxHashSigner = {
  async signTxHash({ txHash, keys }) {
    const held = (keys ?? []).filter(({ keyHash }) => hsm.has(keyHash));
    return Promise.all(
      held.map(async ({ keyHash }) => ({ vkey: hsm.publicKey(keyHash), signature: await hsm.sign(keyHash, txHash) })),
    );
  },
};
await built.sign({ signers: service });
```

---

## BlindTx

`builder.fromCbor(tx, { blind: true })` reads only the bytes: no provider, no UTxOs. It has `tx`, `txHash`, `network`, `fee`, `outputs`, `validity`, `redeemers`, `signedKeyHashes` and `partialTx`, and `sign({ signers })` (signers required), `addWitnesses`, `submit`, `awaitInclusion`. It shows nothing of what the inputs hold or who must sign: use it only on a machine that signs what it is told. It has no JSON, and a plan or `after` refuses it.

---

## TxPlan

`builder.plan(steps, options)` builds every step at once and signs and sends nothing. A parts list is one step named `main`. Named steps (`{ lock: [...], unlock: [...] }`) go in key order, each after the one before is in a block, and each spends the change of the one before. A step may be `{ parts, payer, ...stepOptions }`, a `BuiltTx`, or CBOR hex from another party. At most 32 steps.

Plan options, beside the build options:

| Option | What it does | Default |
|--------|--------------|---------|
| `id` | The plan's id. Required on a builder with a `store` | none |
| `ttlMs` | How long each step is valid when its parts set no `until` | `600_000` |
| `expiryMarginMs` | Wait after the end of validity before a step is `expired` | `600_000` |
| `confirmations` | Blocks on top before a step is `final` | `30` |
| `consolidate` | Adds consolidation steps when a step's inputs do not fit; `{ maxSteps }` (1-31) or `false` | `true`, up to 4 |

| Member | What it is |
|--------|------------|
| `id`, `status` | `status`: `'pending'`, `'stopping'`, `'stopped'` or `'final'` |
| `steps`, `step(name)` | Each step: the `BuiltTx` data plus `name`, `kind?`, `status`, `missing`, `signedTx?`, `standsOn` |
| `landed`, `live`, `rest` | Steps in a block; steps that may still land; what is left to pay |
| `fee`, `until`, `replacedBy` | Fees of all steps; the last moment a step can land; the plan in its place |
| `run({ signers?, submitter?, waitFor?, timeoutMs?, pollMs?, signal? })` | Signs, sends and waits. `waitFor`: `'sent'`, `'included'` (default) or `'final'` |
| `sign({ signers? })`, `addWitnesses(...)` | Sign every step before sending; add witnesses from others |
| `refresh()` | One look at the chain. Never signs or sends |
| `add(steps)` | Adds named steps to a `pending` plan |
| `replan({ id, steps? })` | A new plan that pays what is left after a step did not land |
| `stop()` | Signs and sends nothing more |
| `toJSON()` | A record for `builder.resume()` |

Step statuses: `built`, `signed`, `sent`, `rejected`, `included`, `final`, `expired`, `failed`, `orphaned`. Release goods at `final`.

In a plan a part can name an output of an earlier step: `{ step: 'lock', output: 'vault' }` (by label or index) or, for `spend.pubKey`, `{ step: 'lock', change: true }`.

```typescript
import { mConStr0, output, spend } from '@meshsdk/core';

const lockAndUnlock = await builder.plan(
  {
    lock: output({
      address: builder.scriptAddress(script),
      value: { lovelace: 10_000_000n },
      datum: { type: 'inline', data: mConStr0([]) },
      label: 'vault',
    }),
    unlock: [
      spend.plutus({ utxo: { step: 'lock', output: 'vault' }, script, redeemer: { data: mConStr0([]) } }),
      spend.pubKey({ utxo: { step: 'lock', change: true } }),
    ],
  },
  { payer: wallet, id: 'vault-1' },
);
await lockAndUnlock.run({ waitFor: 'final' });
console.log(lockAndUnlock.status, lockAndUnlock.steps.map((s) => `${s.name}: ${s.status}`));
```

A plan needs a provider that returns block heights in `fetchLatestBlock` and `fetchTxInfo` (and `validContract` for Plutus steps). The plain `BlockfrostProvider` does not: see [PATTERNS.md](./PATTERNS.md#blockfrost-for-plans).

---

## Helpers

| Helper | What it does |
|--------|--------------|
| `toUtxo(u)`, `toMeshUtxo(u)` | Convert between Mesh `UTxO`, the builder's `Utxo` and CBOR |
| `outputOf(built, label)` | The output of a built transaction or plan step made by the part with that label |
| `utxosAfter(utxos, built, owns?)` | A UTxO list with what `built` spends removed and what it pays added |
| `minCoin(output(...), params)` | The least lovelace an output holds |
| `minFee(prototype, { params, vkeyWitnesses, inputs })` | The least fee of a transaction |
| `requiredSigners(tx, spent, { maxTxSize })` | The keys a CBOR transaction needs, with no builder |
| `assembleTxPrototype(parts, { fee })` | Puts complete parts together with no balancing |
| `signWitnesses(signer, tx)`, `addWitnesses(tx, ...ws)`, `signedKeyHashes(tx)` | Low-level signing without a builder |
| `memoryPlanStore()`, `checkPlanStore(store)` | An in-memory plan store for tests; a check for your own store |
| `unresolved(part)` | What a part still leaves open |
| `customNetwork({ systemStart, slotLengthMs, epochLength })` | A devnet for `network` (from `@meshsdk/common`, re-exported by core) |

```typescript
import { minCoin, outputOf, output, toUtxo } from '@meshsdk/core';

const vault = outputOf(built, 'vault'); // { txHash, outputIndex, address, value, ... }
const own = toUtxo(utxo);
console.log(own.value.lovelace, minCoin(output({ address: recipient, value: { [unit]: 1n } }), params));
```
