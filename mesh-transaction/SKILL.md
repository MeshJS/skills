---
name: mesh-transaction
description: Use when building, sending, signing or testing Cardano transactions with the Mesh SDK (MeshJS) TxBuilder from @meshsdk/transaction or @meshsdk/core. Covers sending ADA and tokens, minting and burning NFTs and tokens (native and Plutus, CIP-25, CIP-68), locking at and spending from Plutus and native scripts, reference scripts, staking, delegation, rewards withdrawal, DRep registration, governance votes and proposals, and multi-sig. Explains the payer, parts (output, spend, mint, certificate, vote, withdrawal, validity, metadata), build() or plan(), sign(), submit(), awaitInclusion(), TxError codes, and testing on the TxEmulator.
license: Apache-2.0
metadata:
  author: MeshJS
  version: "2.0"
---

# Mesh SDK Transaction Skill

Build Cardano transactions with `TxBuilder` from `@meshsdk/transaction`.

A transaction is a list of parts, such as `output(...)` or `mint.native(...)`, and a payer. The builder selects inputs, adds change and sets the fee. For scripts it also adds collateral and execution units. Then you sign and submit.

`MeshTxBuilder`, the old fluent chain, is deprecated. Write new code with `TxBuilder`. [LEGACY-MESHTXBUILDER.md](./LEGACY-MESHTXBUILDER.md) is only for existing `MeshTxBuilder` code; to port it, use the `mesh-tx-builder-migration` skill.

## Package Info

```bash
npm install @meshsdk/core  # TxBuilder, wallets, providers, data helpers
# or
npm install @meshsdk/transaction
npm install -D @meshsdk/tx-emulator  # local ledger for tests
```

Import every name from `@meshsdk/core`. It re-exports `@meshsdk/transaction`.

## Quick Reference

| Task | Part |
|------|------|
| Send ADA and tokens | `output({ address, value: { lovelace: 5_000_000n, [unit]: 1n } })` |
| Spend a given UTxO | `spend.pubKey({ utxo })` |
| Mint or burn (native) | `mint.native({ script, assets: { [nameHex]: 1n } })` (negative burns) |
| Mint or burn (Plutus) | `mint.plutus({ script: { code, version: 'V3' }, redeemer: { data }, assets })` |
| Lock at a script | `output({ address: builder.scriptAddress(script), value, datum: { type: 'inline', data } })` |
| Spend from a script | `spend.plutus({ utxo, script, redeemer: { data } })`, `spend.native({ utxo, script })` |
| Read an output | `referenceInput({ utxo })` |
| Stake | `certificate.stakeRegistration`, `certificate.stakeDelegation({ stake, pool })` |
| Withdraw rewards | `withdrawal.pubKey({ rewardAddress, amount: 'all' })` |
| DRep and votes | `certificate.drepRegistration`, `certificate.voteDelegation`, `vote({ voter, votes })` |
| Proposals | `proposal.info`, `proposal.treasuryWithdrawals`, ... |
| Metadata | `metadata({ metadataLabel: 721n, value })`, `message({ text })` (CIP-20) |
| Validity | `validity({ from?, until? })` in POSIX ms, or `invalidBefore` / `invalidHereafter` in slots |
| Required signer | `guard.pubKey({ address })` or `guard.pubKey({ keyHash })` |
| Collateral | automatic; `collateral({ utxo })` to choose it |

Every part is in [TRANSACTION.md](./TRANSACTION.md).

## Constructor and Options

```typescript
import { BlockfrostProvider, TxBuilder } from '@meshsdk/core';

const provider = new BlockfrostProvider('<YOUR_API_KEY>');
const builder = new TxBuilder({
  network: 'preprod', // required: 'mainnet', 'preprod', 'preview' or customNetwork(...)
  provider,           // reads UTxOs, parameters, cost models; submits
  // submitter, evaluator, params, costModels, deposits, planDefaults, store
});
```

Create one builder and reuse it. Build options go in the second argument of `build()`: `payer` (required), `canSelect`, `coinSelection`, `sendAllTo`, `fee`, `after`, `knownUtxos`, `topUpCollateral`, `collateralReturn`, `signal`, `trace`. All of them are in [TRANSACTION.md](./TRANSACTION.md#build-options).

## Send ADA

```typescript
import { output } from '@meshsdk/core';

const built = await builder.build(
  output({ address: recipient, value: { lovelace: 5_000_000n } }),
  { payer: wallet }, // a MeshWallet, a BrowserWallet, a CIP-30 api, an address, or { changeAddress, utxos }
);
await built.sign();           // the payer signs
await built.submit();         // through the provider
const { slot } = await built.awaitInclusion(); // found in a block
console.log(built.txHash, built.fee);
```

## Mint a Token

```typescript
import { ForgeScript, metadata, mint, resolveScriptHash, stringToHex } from '@meshsdk/core';

const forgingScript = ForgeScript.withOneSignature(changeAddress);
const policyId = resolveScriptHash(forgingScript);

const minted = await builder.build(
  [
    mint.native({ script: forgingScript, assets: { [stringToHex('MeshToken')]: 1n } }),
    metadata({
      metadataLabel: 721n,
      value: { [policyId]: { MeshToken: { name: 'Mesh Token', image: 'ipfs://...' } } },
    }),
  ],
  { payer: wallet },
);
```

## Lock and Spend at a Script

```typescript
import { mConStr0, output, spend } from '@meshsdk/core';

// Lock: an ordinary output at the script's address, with an inline datum
const lock = await builder.build(
  output({
    address: builder.scriptAddress(script), // script is { code, version: 'V3' }
    value: { lovelace: 10_000_000n },
    datum: { type: 'inline', data: mConStr0([]) },
  }),
  { payer: wallet },
);

// Spend: the datum is read from the output; collateral and execution units are added
const unlock = await builder.build(
  spend.plutus({ utxo: scriptUtxo, script, redeemer: { data: mConStr0([]) } }),
  { payer: wallet },
);
```

## Key Concepts

### The Payer

The payer pays the fee and gets the change. There is no default: a build without one is `MISSING_PAYER`. A wallet is read for its UTxOs and change address and signs by default. An address is read through the provider and cannot sign. `{ changeAddress, utxos }` reads nothing.

### Parts

Give one part or a list. Nested lists are flattened, and `false`, `null` and `undefined` are skipped, so `condition && output(...)` works. Outputs, certificates and proposals keep their order. One item is one part: an input with its script, datum and redeemer is one `spend.plutus`, and every asset of one policy goes in one `mint` part. Every part takes a `label`, which errors repeat.

### build() or plan()

| | `build()` | `plan()` |
|---|-----------|----------|
| Returns | a `BuiltTx` | a `TxPlan` of one or several steps |
| Finish | `sign()`, `submit()`, `awaitInclusion()` | `run()`, or `run({ waitFor: 'final' })` |
| Provider | any, or none with `params` | must return block heights, else `CANNOT_OBSERVE` |
| Use for | one transaction | dependent transactions, waiting for blocks, crash-safe retries, consolidation |

The plain `BlockfrostProvider` does not return block heights. See [PATTERNS.md](./PATTERNS.md#plans) for plans and the provider subclass they need.

### Data

`data` (datums and redeemers) takes Mesh `Data`, such as `mConStr0([42, 'deadbeef'])`, or `{ type: 'JSON' | 'Mesh' | 'CBOR', content }`. A JSON-format value from `conStr0()`, `integer()` or `byteString()` must be wrapped: `{ type: 'JSON', content: conStr0([...]) }`. See [AIKEN-MAPPING.md](./AIKEN-MAPPING.md).

### Errors

Every error is a `TxError` with a `code`. Check it with `TxError.is(error, 'INSUFFICIENT_FUNDS')`, which also types `error.details`. Build errors mean nothing was sent. After the build, never build again to retry: call `submit()` or `awaitInclusion()` again on the same `BuiltTx`. See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md).

## Files

- [TRANSACTION.md](./TRANSACTION.md) - Full `TxBuilder` API: builder, parts, `BuiltTx`, `TxPlan`, signers, helpers
- [PATTERNS.md](./PATTERNS.md) - Recipes: payments, tokens, scripts, several parties, staking, governance, plans, servers, tests
- [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) - Error codes, which are retryable, and build warnings
- [AIKEN-MAPPING.md](./AIKEN-MAPPING.md) - Aiken types to Mesh data, in `TxBuilder` parts
- [LEGACY-MESHTXBUILDER.md](./LEGACY-MESHTXBUILDER.md) - Only for existing `MeshTxBuilder` code. Prefer `TxBuilder`; see `mesh-tx-builder-migration` to port

## Important Notes

1. **Amounts are `bigint`** - `5_000_000n`, not `'5000000'`. A string or number is `INVALID_VALUE` at the part call.
2. **`network` is required** - and every address, wallet and provider must be on it (`NETWORK_MISMATCH`).
3. **`build()` signs and sends nothing** - `built.tx` is the unsigned CBOR and `built.txHash` is known at once.
4. **Leave `lovelace` out** of an output and it holds the minimum it needs.
5. **No built-in deposits** - DRep registrations and proposals need `deposits: { drepDeposit, govActionDeposit }` on the builder or `deposit` on the part, else `MISSING_PARAMETER`.
6. **`build()` sets no deadline** - add `validity({ until })` when the transaction must expire. A plan sets one itself.
7. **Pay at `final`, not `included`** - a rollback can undo a block. Plans report `final` after `confirmations` blocks.
8. **Default to Plutus V3** for new scripts: `{ code, version: 'V3' }`.
