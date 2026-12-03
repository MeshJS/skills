# Aiken to TxBuilder Mapping Guide

Reference for turning Aiken smart contract types into datums and redeemers for `TxBuilder` parts.

## Two Data Formats

Every `data` field (an output's `datum`, a redeemer, a `spend.plutus` datum) takes `PlutusDataInput`:

| Format | Shape | Helpers | How to pass it |
|--------|-------|---------|----------------|
| **Mesh** | `{ alternative: 0, fields: [...] }`, numbers, bigints, hex strings, lists | `mConStr0()`, `mConStr1()`, `mPubKeyAddress()`, ... | as it is: `data: mConStr0([])` |
| **JSON** (cardano-cli) | `{ constructor: 0, fields: [{ int: 42 }] }` | `conStr0()`, `integer()`, `byteString()`, `pubKeyAddress()`, ... | wrapped: `data: { type: 'JSON', content: conStr0([...]) }` |
| **CBOR** | hex | | wrapped: `data: { type: 'CBOR', content: hex }` |

A bare JSON-format value is a type error: `conStr0()` returns `{ constructor, fields }`, which is not Mesh `Data`. Pick one format per value and pass it the matching way.

Mesh format is the shortest for most contracts. JSON format reads closer to the Aiken type when fields are addresses, values or options.

```typescript
import {
  // Mesh format: pass as it is
  mConStr0, mConStr1, mConStr2, mConStr3, mConStr, // mConStr(N, fields) for any index
  mPubKeyAddress, mScriptAddress, mOutputReference, mTxOutRef, mAssetClass,
  mOption, mSome, mNone, mBool,
  // JSON format: wrap in { type: 'JSON', content }
  conStr0, conStr1, conStr2, conStr3, conStr,
  integer, byteString, builtinByteString, bool,
  pubKeyAddress, scriptAddress, outputReference, txOutRef, assetClass,
  currencySymbol, tokenName, policyId, assetName, posixTime, pubKeyHash, scriptHash,
  option, some, none, value, dict, tuple, pairs, assocMap, list,
  // Reading datums and parameterising scripts
  deserializeDatum, serializeAddressObj, applyParamsToScript, stringToHex,
} from '@meshsdk/core';
```

---

## Aiken Type Mapping Table

### Primitive Types

| Aiken Type | Mesh format | JSON format |
|------------|-------------|-------------|
| `Int` | `42` or `42n` | `integer(42)` |
| `ByteArray` | `'deadbeef'` (hex string) | `byteString('deadbeef')` |
| `Bool` | `mBool(true)`, or `mConStr1([])` / `mConStr0([])` | `bool(true)`, or `conStr1([])` / `conStr0([])` |
| `Void` / `()` | `mConStr0([])` | `conStr0([])` |
| `String` (as bytes) | `stringToHex('text')` | `byteString(stringToHex('text'))` |
| `List<a>` | `[a, b]` | `list([a, b])` |
| `POSIXTime` (ms) | `1735689600000n` | `posixTime(1735689600000)` |

### Constructor Types (Enums and Records)

Variants map to constructor indices in definition order, from 0. A record is constructor 0 with its fields in order.

```
1st variant -> mConStr0(fields) -> conStr0(fields)
2nd variant -> mConStr1(fields) -> conStr1(fields)
3rd variant -> mConStr2(fields) -> conStr2(fields)
Nth variant -> mConStr(N, fields) -> conStr(N, fields)
```

### Addresses, Options and Compound Types

| Aiken Type | Mesh format | JSON format |
|------------|-------------|-------------|
| `Address` (key) | `mPubKeyAddress(keyHash, stakeKeyHash?)` | `pubKeyAddress(keyHash, stakeKeyHash?)` |
| `Address` (script) | `mScriptAddress(scriptHash, stakeHash?)` | `scriptAddress(scriptHash, stakeHash?)` |
| `Some(x)` / `None` | `mSome(x)` / `mNone()` | `some(x)` / `none()` |
| `OutputReference` (V3) | `mOutputReference(txHash, index)` | `outputReference(txHash, index)` |
| `OutputReference` (V2, wrapped `TransactionId`) | `mTxOutRef(txHash, index)` | `txOutRef(txHash, index)` |
| `(PolicyId, AssetName)` | `mAssetClass(policyId, nameHex)` | `assetClass(policyId, nameHex)` |
| `Value` | none | `value(assets)` |
| `Dict<k, v>` / `Pairs<k, v>` | a `Map` | `dict(entries)` / `pairs(entries)` |
| `(a, b)` | `[a, b]` | `tuple(a, b)` |

Key hashes come from `deserializeAddress(address).pubKeyHash` and `.stakeCredentialHash`.

---

## Constructor Index Rules

```aiken
type Action {
  Mint                                   // 0
  Burn                                   // 1
  Transfer { to: ByteArray, amount: Int } // 2
}
```

```typescript
import { byteString, conStr2, integer, mConStr0, mConStr1, mConStr2 } from '@meshsdk/core';

const mintAction = { data: mConStr0([]) };
const burnAction = { data: mConStr1([]) };
const transfer = { data: mConStr2([recipientPkh, 1_000n]) };
// The same in JSON format
const transferJson = { data: { type: 'JSON' as const, content: conStr2([byteString(recipientPkh), integer(1_000)]) } };
```

These are `redeemer` values for `spend.plutus`, `mint.plutus` and `withdrawal.plutus`.

---

## Script Parameterization

Apply parameters to a blueprint's `compiledCode`, then use `{ code, version }` as the script. `code` may be the single-CBOR `compiledCode`: the part normalises it, so hashes and addresses match the blueprint.

```typescript
import { applyParamsToScript, byteString, integer } from '@meshsdk/core';
import type { PlutusScript } from '@meshsdk/core';

const code = applyParamsToScript(compiledCode, [byteString(ownerPkh), integer(42)], 'JSON');
const script: PlutusScript = { code, version: 'V3' };
const address = builder.scriptAddress(script);

const plain: PlutusScript = { code: applyParamsToScript(compiledCode, []), version: 'V3' }; // no params
```

---

## Reading On-Chain Datums

A `Utxo` from `built.outputs`, `toUtxo()` or `outputOf()` holds an inline datum as `datum.data.content` (CBOR hex). A Mesh `UTxO` from a provider holds it as `output.plutusData`. Decode either with `deserializeDatum`, which returns JSON format.

```typescript
import { deserializeDatum, serializeAddressObj, toUtxo } from '@meshsdk/core';

const own = toUtxo(scriptUtxo);
if (own.datum?.type === 'inline') {
  const datum = deserializeDatum(own.datum.data.content); // { constructor, fields }
  const price = BigInt(datum.fields[1].int); // fields follow the Aiken record order
  const seller = serializeAddressObj(datum.fields[0], 0); // networkId 0 for test networks
}
```

You rarely need the datum to spend: `spend.plutus` reads it from the output. Decode it to build the next datum or to check the price.

---

## Complete Examples

### Vesting

```aiken
type VestingDatum { beneficiary: Address, deadline: Int }
type VestingRedeemer { Cancel  Collect }
```

```typescript
import { guard, integer, mConStr1, conStr0, output, pubKeyAddress, spend, validity } from '@meshsdk/core';

// Lock: JSON-format datum
const lock = await builder.build(
  output({
    address: builder.scriptAddress(script),
    value: { lovelace: 10_000_000n },
    datum: {
      type: 'inline',
      data: { type: 'JSON', content: conStr0([pubKeyAddress(beneficiaryPkh), integer(Number(deadline))]) },
    },
  }),
  { payer: wallet },
);

// Collect: VestingRedeemer::Collect is index 1
const collect = await builder.build(
  [
    spend.plutus({ utxo: scriptUtxo, script, redeemer: { data: mConStr1([]) } }),
    guard.pubKey({ keyHash: beneficiaryPkh }),
    validity({ from: deadline + 1n }), // the script sees a lower bound after the deadline
  ],
  { payer: wallet },
);
```

### Minting Policy With an Action

```aiken
type MintAction { MintTokens { count: Int }  BurnTokens }
```

```typescript
import { mConStr0, mConStr1, mint, output, resolveScriptHash, stringToHex } from '@meshsdk/core';

const policy = { code: policyCode, version: 'V3' as const };
const policyId = resolveScriptHash(policyCode, 'V3');
const nameHex = stringToHex('Token');

const minted = await builder.build(
  [
    mint.plutus({ script: policy, redeemer: { data: mConStr0([5]) }, assets: { [nameHex]: 5n } }),
    output({ address: recipient, value: { [policyId + nameHex]: 5n } }),
  ],
  { payer: wallet },
);

const burnt = await builder.build(
  mint.plutus({ script: policy, redeemer: { data: mConStr1([]) }, assets: { [nameHex]: -5n } }),
  { payer: wallet },
);
```

### Marketplace With a Compound Datum

```aiken
type ListingDatum { seller: Address, price: Int, policy_id: ByteArray, asset_name: ByteArray }
type MarketAction { Buy  Cancel  UpdatePrice { new_price: Int } }
```

```typescript
import { byteString, conStr0, guard, integer, mConStr0, mConStr2, output, pubKeyAddress, spend } from '@meshsdk/core';

const listing = (price: bigint) => ({
  type: 'JSON' as const,
  content: conStr0([pubKeyAddress(sellerPkh), integer(Number(price)), byteString(nftPolicyId), byteString(nftAssetNameHex)]),
});
const market = builder.scriptAddress(script);
const nft = nftPolicyId + nftAssetNameHex;

// List
const list = await builder.build(
  output({ address: market, value: { [nft]: 1n }, datum: { type: 'inline', data: listing(50_000_000n) } }),
  { payer: wallet },
);

// Buy: MarketAction::Buy is index 0; pay the seller, the NFT goes to the buyer's change
const buy = await builder.build(
  [
    spend.plutus({ utxo: listingUtxo, script, redeemer: { data: mConStr0([]) } }),
    output({ address: partner, value: { lovelace: 50_000_000n } }), // the seller's address
  ],
  { payer: wallet },
);

// UpdatePrice { new_price }: index 2, re-list with a new datum
const update = await builder.build(
  [
    spend.plutus({ utxo: listingUtxo, script, redeemer: { data: mConStr2([75_000_000n]) } }),
    output({ address: market, value: { [nft]: 1n }, datum: { type: 'inline', data: listing(75_000_000n) } }),
    guard.pubKey({ keyHash: sellerPkh }),
  ],
  { payer: wallet },
);
```

### Spend and Burn in One Transaction

```typescript
import { mConStr0, mConStr1, mint, output, spend } from '@meshsdk/core';

const built = await builder.build(
  [
    spend.plutus({ utxo: scriptUtxo, script, redeemer: { data: mConStr0([]) } }),
    mint.plutus({
      script: { code: policyCode, version: 'V3' },
      redeemer: { data: mConStr1([]) },
      assets: { [nftAssetNameHex]: -1n },
    }),
    output({ address: recipient, value: { lovelace: 5_000_000n } }),
  ],
  { payer: wallet }, // one collateral and one evaluation for both scripts
);
```

Parts have no order to keep: the builder sorts inputs, policies and redeemers by the ledger's rules and sets each redeemer's index.
