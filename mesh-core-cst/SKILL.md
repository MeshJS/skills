---
name: mesh-core-cst
description: Use when working with low-level Cardano utilities via the MeshJS @meshsdk/core-cst 2.0 package. Covers CBOR serialization and deserialization, Plutus data conversion (Mesh, JSON, CBOR), address resolution and parsing, key hash and script hash resolvers, CIP-8 message signing and verification (signData, checkSignature, generateNonce), script parameterization with applyParamsToScript, native script hashing, CardanoSDKSerializer, and direct access to cardano-sdk types.
license: Apache-2.0
metadata:
  author: MeshJS
  version: "2.0"
---

# Mesh SDK Core CST Skill

AI-assisted low-level Cardano utilities using `@meshsdk/core-cst@2.0.0` (the version `@meshsdk/core@2.0.0` depends on).

## Package Info

```bash
npm install @meshsdk/core-cst
# or
npm install @meshsdk/core  # includes core-cst + transaction + wallet + provider
# @meshsdk/core re-exports core-cst as the namespaces `core` and `cst`,
# plus checkSignature, generateNonce, signData and applyParamsToScript at top level
```

## What is core-cst?

`@meshsdk/core-cst` provides low-level utilities for:
- **Serialization** - Convert transactions to/from CBOR
- **Resolvers** - Extract hashes, addresses, keys from various formats
- **Message Signing** - CIP-8 COSE sign and verify
- **Plutus Tools** - Apply parameters to scripts, normalize encodings
- **Data Conversion** - Plutus data ↔ JSON ↔ CBOR
- **Address Utilities** - Parse, serialize, convert address formats

## Quick Reference

### Resolvers

```typescript
import {
  resolveDataHash,
  resolvePaymentKeyHash,
  resolveStakeKeyHash,
  resolveRewardAddress,
  resolvePlutusScriptAddress,
  resolvePlutusScriptHash,
  resolveNativeScriptAddress,
  resolveNativeScriptHash,
  resolvePoolId,
  resolvePrivateKey,
  resolveTxHash,
  resolveScriptRef,
  resolveScriptHashDRepId,
  resolveEd25519KeyHash,
} from '@meshsdk/core-cst';

// Get data hash from Plutus data (Mesh Data by default; pass 'JSON' or 'CBOR' otherwise)
const hash = resolveDataHash({ alternative: 0, fields: [] });
const sameHash = resolveDataHash({ constructor: 0, fields: [] }, 'JSON');

// Get payment key hash from address
const keyHash = resolvePaymentKeyHash('addr_test1qp...');

// Get stake/reward address from base address
const rewardAddr = resolveRewardAddress('addr_test1qp...');

// Get script address from Plutus script
const scriptAddr = resolvePlutusScriptAddress(
  { code: '59...', version: 'V2' },
  0  // networkId
);

// Get tx hash from tx CBOR
declare const txCborHex: string;
const txHash = resolveTxHash(txCborHex);
```

### Message Signing (CIP-8)

```typescript
import { signData, checkSignature, type Signer } from '@meshsdk/core-cst';

// A signer is { address: Address, key: Ed25519PrivateKey }
declare const signer: Signer;

// Sign data: hex is signed as-is, other text is UTF-8 encoded first
const signature = signData('Hello Cardano!', signer);
// { key: 'a401...', signature: '845846...' }

// Verify signature
const isValid = await checkSignature(
  'Hello Cardano!',
  signature,
  'addr_test1qp...'  // optional address verification
);
```

### Plutus Tools

```typescript
import { applyParamsToScript, normalizePlutusScript } from '@meshsdk/core-cst';

declare const rawScriptHex: string; // compiledCode from an Aiken blueprint

// Apply parameters: Mesh Data by default
const appliedScript = applyParamsToScript(rawScriptHex, [
  { alternative: 0, fields: ['abc123'] },
]);
// Same parameter as cardano JSON
const appliedJson = applyParamsToScript(
  rawScriptHex,
  [{ constructor: 0, fields: [{ bytes: 'abc123' }] }],
  'JSON'
);

// Normalize script encoding
const normalized = normalizePlutusScript(appliedScript, 'DoubleCBOR');
```

### Data Conversion

```typescript
import {
  toPlutusData,
  fromBuilderToPlutusData,
  fromPlutusDataToJson,
  parseDatumCbor,
} from '@meshsdk/core-cst';

// Mesh Data → PlutusData (strings are hex bytes)
const plutusData = toPlutusData({ alternative: 0, fields: ['68656c6c6f', 42] });

// BuilderData → PlutusData (handles Mesh/JSON/CBOR)
const data = fromBuilderToPlutusData({ type: 'JSON', content: { int: 42 } });

// PlutusData → JSON
const json = fromPlutusDataToJson(plutusData);

// Parse datum CBOR to cardano JSON
type MyDatumType = { constructor: number; fields: { bytes: string }[] };
declare const datumCborHex: string;
const datum = parseDatumCbor<MyDatumType>(datumCborHex);
```

### Address Utilities

```typescript
import {
  deserializeBech32Address,
  serializeAddress,
  scriptHashToBech32,
  addrBech32ToPlutusDataHex,
} from '@meshsdk/core-cst';

// Deserialize address to components
const { pubKeyHash, scriptHash, stakeCredentialHash } =
  deserializeBech32Address('addr_test1qp...');

// Components back to bech32
const rebuilt = serializeAddress({ pubKeyHash, stakeCredentialHash }, 0);

// Script hash to bech32 address
const addr = scriptHashToBech32(scriptHash, stakeCredentialHash, 0);

// Address to Plutus data (for on-chain use)
const addrPlutusHex = addrBech32ToPlutusDataHex('addr_test1qp...');
```

### CardanoSDKSerializer

```typescript
import { CardanoSDKSerializer } from '@meshsdk/core-cst';
import type { Protocol, TransactionPrototype } from '@meshsdk/common';

declare const protocolParams: Protocol;
declare const txPrototype: TransactionPrototype;
declare const privateKeyHex: string;

const serializer = new CardanoSDKSerializer(protocolParams);

// Serialize a transaction prototype (serializeTxBody of a MeshTxBuilderBody is deprecated in 2.0)
const txCbor = serializer.serializeTxPrototype(txPrototype);

// Add signing keys to transaction
const signedTx = serializer.addSigningKeys(txCbor, [privateKeyHex]);

// Serialize data
const dataCbor = serializer.serializeData({ type: 'Mesh', content: { alternative: 0, fields: [] } });

// Serialize address from components
const addr = serializer.serializeAddress({
  pubKeyHash: '...',
  stakeCredentialHash: '...',
}, 0);
```

## Files

- [CORE-CST.md](./CORE-CST.md) - Complete API reference
- [PATTERNS.md](./PATTERNS.md) - Common usage patterns
- [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) - Error solutions

## Areas

| Area | Purpose |
|--------|---------|
| `resolvers` | Hash/address resolution functions |
| `serializer` | CardanoSDKSerializer class |
| `message-signing` | CIP-8 COSE utilities |
| `plutus-tools` | Script parameterization |
| `utils` | Data, address, encoding utilities |
| `types` | Re-exports from @cardano-sdk/core |

## Important Notes

1. **This is a low-level package** - Most users should build with `TxBuilder` from `@meshsdk/transaction` (or `@meshsdk/core`) instead
2. **Used internally by Mesh** - Powers `TxBuilder` and wallet serialization; `@meshsdk/core` re-exports it as `core` / `cst`
3. **Mesh Data vs JSON** - Mesh Data constructors are `{ alternative, fields }` with hex strings for bytes; cardano JSON is `{ constructor, fields }` with `{ bytes }` / `{ int }`. Functions that take a `type` default to `'Mesh'`
4. **Requires understanding of Cardano primitives** - CBOR, Plutus data, addresses
5. **Re-exports cardano-sdk** - Access via `Cardano`, `Serialization`, `Crypto`, `CardanoSDK`, `CardanoSDKUtil` exports
