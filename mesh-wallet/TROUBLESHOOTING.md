# Wallet Troubleshooting

Errors and fixes for `@meshsdk/wallet@2.0.0` (`BrowserWallet`, `MeshWallet`).

## Table of Contents

- [Migration from the 2.0 Beta](#migration-from-the-20-beta)
  - ["is not exported" errors (beta names)](#is-not-exported-errors-beta-names)
  - [signData argument order](#signdata-argument-order)
  - [React useWallet returns the beta wallet](#react-usewallet-returns-the-beta-wallet)
- [Format Confusion (CBOR vs Mesh)](#format-confusion-cbor-vs-mesh)
- [Connection Errors](#connection-errors)
- [Signing Errors](#signing-errors)
- [MeshWallet Errors](#meshwallet-errors)
- [Network and Address Mistakes](#network-and-address-mistakes)

---

## Migration from the 2.0 Beta

### "is not exported" errors (beta names)

**Errors:**
```
Module '"@meshsdk/wallet"' has no exported member 'MeshCardanoBrowserWallet'.
SyntaxError: The requested module '@meshsdk/core' does not provide an export named 'MeshCardanoHeadlessWallet'
Property 'getUtxosMesh' does not exist on type 'BrowserWallet'.
```

**Cause:** The code was written for `@meshsdk/wallet@2.0.0-beta.5`. The stable `2.0.0` exports `BrowserWallet` and `MeshWallet` instead, and their default methods already return Mesh format.

**Classes:**

| Beta (`2.0.0-beta.5`) | Stable (`2.0.0`) |
|-----------------------|------------------|
| `MeshCardanoBrowserWallet`, `CardanoBrowserWallet` | `BrowserWallet` |
| `MeshCardanoHeadlessWallet`, `CardanoHeadlessWallet` | `MeshWallet` |
| `InMemoryBip32`, `BaseSigner`, `AddressManager`, `CardanoAddress` | No equivalent. Use `EmbeddedWallet` for keys, `keySigner(key)` from `@meshsdk/core` to sign with a raw key in TxBuilder, core-cst address helpers for addresses |
| `ICardanoWallet` type | `IWallet` from `@meshsdk/common` |

**Construction:**

| Beta | Stable |
|------|--------|
| `await MeshCardanoBrowserWallet.enable("eternl")` | `await BrowserWallet.enable("eternl")` |
| `MeshCardanoBrowserWallet.getInstalledWallets()` | `BrowserWallet.getInstalledWallets()` |
| `await MeshCardanoHeadlessWallet.fromMnemonic({ mnemonic, networkId, walletAddressType, fetcher, submitter })` | `const w = new MeshWallet({ networkId, fetcher, submitter, key: { type: "mnemonic", words: mnemonic } }); await w.init();` |
| `fromMnemonic({ ..., password })` | No BIP39 passphrase option in `MeshWallet` |
| `fromBip32Root({ bech32 })` | `key: { type: "root", bech32 }` |
| `fromBip32RootHex({ hex })` | `key: { type: "bip32Bytes", bip32Bytes: hexToBytes(hex) }` |
| `fromCredentialSources({ paymentCredentialSource, ... })` | No equivalent. Payment/stake signing keys: `key: { type: "cli", payment, stake }`. Any other signer: pass it as `signers` to TxBuilder `sign()` |
| `walletAddressType: "Enterprise"` | Pass `"enterprise"` to `getChangeAddress`, `getUtxos`, `getCollateral` |

**Methods:**

| Beta | Stable |
|------|--------|
| `getUtxosMesh()` | `getUtxos()` |
| `getCollateralMesh()` | `getCollateral()` |
| `getBalanceMesh()` | `getBalance()` |
| `getChangeAddressBech32()` | `getChangeAddress()` |
| `getUsedAddressesBech32()` | `getUsedAddresses()` |
| `getUnusedAddressesBech32()` | `getUnusedAddresses()` |
| `getRewardAddressesBech32()` | `getRewardAddresses()` |
| `getUtxos()` (CBOR) | `BrowserWallet`: `walletInstance.getUtxos()`. `MeshWallet`: `getUtxosHex()` |
| `getChangeAddress()` (hex) | `BrowserWallet`: `walletInstance.getChangeAddress()`. `MeshWallet`: `getChangeAddressHex()` |
| `getBalance()` (CBOR) | `BrowserWallet`: `walletInstance.getBalance()` |
| `signTxReturnFullTx(tx, partial)` | `signTx(tx, partial)` |
| `signTx(tx, partial)` (witness set) | `signTx(tx, partial, false)` |
| `signData(address, payload)` | `signData(payload, address)` |
| `fetchAccountUtxos()` | `getUtxos()` |

```typescript
import { BlockfrostProvider, BrowserWallet, MeshWallet } from "@meshsdk/core";

// Before (beta):
//   const wallet = await MeshCardanoBrowserWallet.enable("eternl");
//   const utxos = await wallet.getUtxosMesh();
//   const signed = await wallet.signTxReturnFullTx(tx);
const wallet = await BrowserWallet.enable("eternl");
const utxos = await wallet.getUtxos();

// Before (beta):
//   const server = await MeshCardanoHeadlessWallet.fromMnemonic({
//     mnemonic: words, networkId: 0, walletAddressType: "Base", fetcher: provider, submitter: provider,
//   });
const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);
const server = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  submitter: provider,
  key: { type: "mnemonic", words: process.env.MNEMONIC!.split(" ") },
});
await server.init();
```

---

### signData argument order

**Symptoms:**
- `MeshWallet`: `[EmbeddedWallet] Address: <your message> doesn't belong to this account.`
- `BrowserWallet`: an address-parsing error, or the wallet signs the address text as the message.
- `checkSignature` returns `false`.

**Cause:** In 2.0 the payload comes first: `signData(payload, address?)`. The beta and the raw CIP-30 API take `(address, payload)`.

```typescript
import { BrowserWallet } from "@meshsdk/core";

const wallet = await BrowserWallet.enable("eternl");
const address = await wallet.getChangeAddress();

// Wrong (beta order): await wallet.signData(address, "Hello");
const signature = await wallet.signData("Hello", address);
```

`BrowserWallet.signData` hex-encodes the payload as UTF-8 by default. If your payload is already hex, pass `false` as the third argument: `signData(hexPayload, address, false)`.

---

### React useWallet returns the beta wallet

**Symptom:** In a React app, `useWallet().wallet.getUtxos()` returns CBOR strings, `getChangeAddress()` returns hex, `signTx()` returns a witness set, or TypeScript reports `Property 'getLovelace' does not exist on type 'MeshCardanoBrowserWallet'`.

**Cause (known issue):** `@meshsdk/react@2.0.0-beta.2`, the current `latest` tag on npm, depends on `@meshsdk/wallet@2.0.0-beta.5`. Its `useWallet()` returns `wallet: MeshCardanoBrowserWallet`, not the 2.0.0 `BrowserWallet`, and it re-exports the beta classes. The meshjs.dev React pages describe `wallet` as a `BrowserWallet`; with this release that is not yet the case.

**Fix:** Inside components that use `useWallet()`, use the beta method names (`getUtxosMesh()`, `getChangeAddressBech32()`, `signTxReturnFullTx()`, `signData(address, payload)`). Or connect a 2.0 `BrowserWallet` yourself with `BrowserWallet.enable(id)` (see [PATTERNS.md](./PATTERNS.md#react)). Do not mix the two objects in one flow. Check `npm view @meshsdk/react dependencies` for a newer release.

---

## Format Confusion (CBOR vs Mesh)

**Symptoms:**
- `utxo.input` / `utxo.output.amount` is `undefined`: you have CBOR strings, not `UTxO` objects.
- `balance.find is not a function`: `getBalance()` returned a CBOR string (raw CIP-30 or beta).
- An address starting with `00`/`01`/`60`... where `addr1`/`addr_test1` was expected: hex, not bech32.
- A transaction with no signatures submitted, or "missing vkey witness": a witness set was submitted as if it were the transaction.

**Which call returns what (2.0):**

| Call | Format |
|------|--------|
| `wallet.getUtxos()`, `wallet.getCollateral()` | `UTxO[]` objects |
| `wallet.getBalance()` | `Asset[]` |
| `wallet.getChangeAddress()`, `getUsedAddresses()`, `getRewardAddresses()` | bech32 |
| `browserWallet.walletInstance.*` | Raw CIP-30: CBOR hex, hex addresses, `signTx` returns a witness set |
| `meshWallet.get*Hex()` | CBOR hex / hex addresses |
| `wallet.signTx(tx)` | Full signed transaction |
| `wallet.signTx(tx, partial, false)`, `meshWallet.signTxWitnesses(tx)` | Witness set only |

Submit the full transaction. A witness set goes to `built.addWitnesses(witnessSet)` (TxBuilder) or `BrowserWallet.addBrowserWitnesses(tx, witnessSet)`. Do not merge the result of a default `signTx(tx)` again: it is already the full transaction.

---

## Connection Errors

### "[BrowserWallet] An error occurred during enable"

**Causes:**
- The wallet id is wrong or the extension is not installed: use an `id` from `BrowserWallet.getInstalledWallets()`.
- The user rejected the connection prompt.
- The wallet is locked or has no account selected.

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

const installed = BrowserWallet.getInstalledWallets();
const target = installed.find((w) => w.id === "eternl");
if (!target) {
  console.log("Install Eternl or choose one of:", installed.map((w) => w.id));
} else {
  try {
    const wallet = await BrowserWallet.enable(target.id);
  } catch (error) {
    console.log("Connection refused or wallet locked:", (error as Error).message);
  }
}
```

### `window is not defined` / `Cannot read properties of undefined (reading 'eternl')`

**Cause:** `BrowserWallet` ran on the server (Node.js, SSR, Next.js server components) or before the extension injected `window.cardano`.

**Fix:** Run it only in the browser (`"use client"`, `dynamic(() => import("./Wallet"), { ssr: false })`, or `typeof window !== "undefined"`). For wallets that inject late, use `await BrowserWallet.getAvailableWallets()`.

### Wallet missing from `getInstalledWallets()`

The extension is disabled, was installed after the page loaded (reload), or injects after your call. Try `await BrowserWallet.getAvailableWallets()` after the page has loaded.

---

## Signing Errors

### User declined to sign

The wallet rejects the `signTx` / `signData` promise. With TxBuilder this is a `TxError` with code `SIGN_DECLINED`; nothing was sent, and you may call `built.sign()` again on the same `built`.

```typescript
import { TxError } from "@meshsdk/core";

declare const built: { sign(): Promise<unknown> };
try {
  await built.sign();
} catch (error) {
  if (TxError.is(error, "SIGN_DECLINED")) {
    console.log("Signing cancelled");
  } else {
    throw error;
  }
}
```

### "Signatures already exist in the transaction in a non partial sign call"

**Cause:** `MeshWallet.signTx(tx)` was given a transaction that already holds signatures, with `partialSign = false` (the default).

**Fix:** `await wallet.signTx(tx, true)`.

### `MISSING_SIGNATURES` from TxBuilder

A key the transaction needs has not signed. `error.details.missing` / `built.missing` lists them. Add the missing party to `signers`, or hand `built.partialTx` to them and `addWitnesses()` their answer. See [PATTERNS.md](./PATTERNS.md#multi-signature-witnesses).

### `SIGNER_FAILED` with `details.reason: "accountChanged"`

The user switched accounts in the extension after the transaction was built from the first account's UTxOs. Connect again (`BrowserWallet.enable`) and build again with the new wallet as payer.

### Invalid witness after signing

The transaction bytes changed after signing (re-serialized, rebuilt or edited). Sign the exact bytes you submit; never rebuild a transaction to retry it.

---

## MeshWallet Errors

### "[MeshWallet] Fetcher is required to fetch UTxOs" (`code: "FETCHER_REQUIRED"`)

`getUtxos`, `getBalance`, `getCollateral` and friends need a `fetcher`:

```typescript
import { BlockfrostProvider, MeshWallet } from "@meshsdk/core";

const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);
const wallet = new MeshWallet({
  networkId: 0,
  fetcher: provider, // add this
  submitter: provider,
  key: { type: "mnemonic", words: process.env.MNEMONIC!.split(" ") },
});
await wallet.init();

try {
  await wallet.getUtxos();
} catch (error) {
  if ((error as { code?: string }).code === "FETCHER_REQUIRED") {
    console.log("Configure a fetcher");
  }
}
```

As a TxBuilder payer, a `MeshWallet` without a fetcher is read at its change address through the builder's provider, so it still works there.

### "[MeshWallet] Submitter is required to submit transactions"

Add `submitter: provider`, or submit with TxBuilder (`built.submit()` uses the builder's provider).

### "[MeshWallet] Read only wallet does not support signing data."

The wallet was made from `{ type: "address" }`. Use a key type (`mnemonic`, `root`, `cli`, `bip32Bytes`) to sign.

### "[EmbeddedWallet] Address: ... doesn't belong to this account."

`signData(payload, address)` got an address that is not this wallet's base, enterprise or reward address for its `accountIndex`/`keyIndex`, or the arguments are in beta order. Omit `address` to use the change address.

### Addresses or `getAddresses()` empty

`init()` has not run. Call `await wallet.init()` after `new MeshWallet(...)`. Async methods call it themselves; the sync `getAddresses()`, `addresses` and `getUsedAddress()` do not.

### Invalid mnemonic / key

- Mnemonic: an array of words (`"a b c".split(" ")`), BIP39 English, usually 24 words.
- Root key: bech32 starting with `xprv1`.
- CLI keys: the `cborHex` field of the `.skey` JSON (starts with `5820`), not the file path or the whole JSON.

### Collateral is empty

`MeshWallet.getCollateral()` returns `[]` when there is no pure-ADA UTxO of at least 5 ADA. Run `await wallet.createCollateral()` (needs fetcher and submitter) and wait for it to confirm. TxBuilder picks collateral from the payer's UTxOs by itself.

---

## Network and Address Mistakes

### `NETWORK_MISMATCH` from TxBuilder

The wallet's network differs from the builder's `network`. A `MeshWallet` with `networkId: 0` gives testnet addresses (`addr_test1`); `1` gives mainnet (`addr1`). For a browser wallet, ask the user to switch networks and check `await wallet.getNetworkId()` first.

### Funds not found at a CLI wallet

A `cli` key without `stake` still gets a base address built with a placeholder stake key. Funds sent to the payment-key-only address from `cardano-cli address build` are at the enterprise address: `await wallet.getChangeAddress("enterprise")`, `await wallet.getUtxos("enterprise")`.

### Forgetting `await`

Every wallet method except `getAddresses()`, `getUsedAddress()` and `getPubDRepKey()` on `MeshWallet` is async. `if (wallet.getBalance())` is always truthy.
