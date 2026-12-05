# Wallet API Reference

Complete API of `@meshsdk/wallet@2.0.0`, also re-exported by `@meshsdk/core@2.0.0`.

## Table of Contents

- [Exports](#exports)
- [BrowserWallet](#browserwallet)
- [MeshWallet](#meshwallet)
- [Using a Wallet with TxBuilder](#using-a-wallet-with-txbuilder)
- [EmbeddedWallet and WalletStaticMethods](#embeddedwallet-and-walletstaticmethods)
- [AppWallet (legacy)](#appwallet-legacy)
- [Types](#types)

---

## Exports

| Export | Kind | Purpose |
|--------|------|---------|
| `BrowserWallet` | class | CIP-30 browser extension wallet |
| `MeshWallet` | class | Wallet from a mnemonic, root key, CLI keys, bip32 bytes or a read-only address |
| `EmbeddedWallet` | class | Low-level key holder used by `MeshWallet`: derives accounts, returns raw witnesses |
| `WalletStaticMethods` | class | Static key and witness helpers (base class of `EmbeddedWallet`) |
| `AppWallet` | class | Older server wallet; prefer `MeshWallet` |
| `connect`, `login`, `register` | functions | Passkey (WebAuthn) helpers for a Mesh wallet server |
| `CreateMeshWalletOptions`, `AccountType`, `Account`, `EmbeddedWalletKeyType`, `CreateEmbeddedWalletOptions`, `AppWalletKeyType`, `CreateAppWalletOptions` | types | Option and result types |

The wallet classes of `2.0.0-beta.5` and their helpers (`InMemoryBip32`, `BaseSigner`, `CardanoAddress`, `AddressManager`) are not exported by 2.0.0: see [TROUBLESHOOTING.md](./TROUBLESHOOTING.md#is-not-exported-errors-beta-names).

---

## BrowserWallet

Connects to a CIP-30 wallet extension. Instances are created only by `BrowserWallet.enable()` (the constructor is private).

### Static Methods

```typescript
static getInstalledWallets(): Wallet[]
static getAvailableWallets(options?: { injectFn?: () => Promise<void> }): Promise<Wallet[]>
static enable(walletName: string, extensions?: Extension[]): Promise<BrowserWallet>
static getSupportedExtensions(wallet: string): { cip: number }[]
static addBrowserWitnesses(unsignedTx: string, witnesses: string): string
```

- `getInstalledWallets()` reads `window.cardano` and returns `{ id, name, icon, version }` for each wallet. Pass `id` to `enable()`.
- `getAvailableWallets()` is the async variant; `injectFn` runs first, for wallets that inject themselves late.
- `enable()` asks the user for permission. `extensions` such as `[{ cip: 95 }]` request CIP extensions. On failure it throws `[BrowserWallet] An error occurred during enable: ...`.
- `addBrowserWitnesses()` merges a CIP-30 witness set into a transaction; `signTx()` already does this for you.

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

const wallets = BrowserWallet.getInstalledWallets();
console.log(wallets.map((w) => `${w.id}: ${w.name} ${w.version}`));

const wallet = await BrowserWallet.enable(wallets[0].id);
const extensions = await wallet.getExtensions(); // e.g. [95]
```

### Account and Addresses

```typescript
getNetworkId(): Promise<number>            // 0 testnet, 1 mainnet
getChangeAddress(): Promise<string>        // bech32
getUsedAddresses(): Promise<string[]>      // bech32
getUnusedAddresses(): Promise<string[]>    // bech32
getRewardAddresses(): Promise<string[]>    // bech32 stake addresses
getExtensions(): Promise<number[]>         // CIPs the wallet enabled, e.g. [95]
```

### Balance and Assets

```typescript
getBalance(): Promise<Asset[]>                        // lovelace and every token
getLovelace(): Promise<string>                        // lovelace only
getAssets(): Promise<AssetExtended[]>                 // tokens, without lovelace
getPolicyIds(): Promise<string[]>
getPolicyIdAssets(policyId: string): Promise<AssetExtended[]>
```

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

const wallet = await BrowserWallet.enable("eternl");
const balance = await wallet.getBalance();
// [{ unit: "lovelace", quantity: "796105407" }, { unit: "<policyId><assetNameHex>", quantity: "1" }]
const ada = Number(await wallet.getLovelace()) / 1_000_000;
const assets = await wallet.getAssets();
for (const a of assets) console.log(a.policyId, a.assetName, a.fingerprint, a.quantity);
```

### UTxOs and Collateral

```typescript
getUtxos(): Promise<UTxO[]>
getCollateral(): Promise<UTxO[]>
```

`getCollateral()` asks the wallet for its collateral (CIP-30 `getCollateral`, or `experimental.getCollateral`). An empty list means the user has not set collateral in the wallet.

### Signing and Submitting

```typescript
signTx(unsignedTx: string, partialSign?: boolean, returnFullTx?: boolean): Promise<string>
signTxs(unsignedTxs: string[], partialSign?: boolean): Promise<string[]>   // experimental
signData(payload: string, address?: string, convertFromUTF8?: boolean): Promise<DataSignature>
submitTx(tx: string): Promise<string>
```

| Call | Returns |
|------|---------|
| `signTx(tx)` | Full signed transaction (CBOR hex), `partialSign = false` |
| `signTx(tx, true)` | Full transaction; the wallet does not require that it holds every needed key |
| `signTx(tx, true, false)` | Only this wallet's witness set (CBOR hex) |

`signData`:

- `payload` comes first. It is UTF-8 text by default and converted to hex for the wallet; pass `convertFromUTF8 = false` when `payload` is already hex.
- `address` is optional: the first used address, else the change address. A `drep1...` address signs through CIP-95.
- Returns `{ signature, key }` (COSE_Sign1 and COSE_Key, hex). Verify with `checkSignature` from `@meshsdk/core`.

`signTxs` works only for wallets with a batch-signing API (Typhon); other wallets throw `Wallet does not support signTxs`.

### Raw CIP-30 API

```typescript
walletInstance: WalletInstance   // the object the extension's enable() returned
```

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

const wallet = await BrowserWallet.enable("eternl");
const utxosCbor = await wallet.walletInstance.getUtxos();        // string[] | undefined, CBOR
const balanceCbor = await wallet.walletInstance.getBalance();    // CBOR value
const changeHex = await wallet.walletInstance.getChangeAddress(); // hex
```

### Governance (CIP-95)

Enable with `[{ cip: 95 }]` first.

```typescript
getDRep(): Promise<{ publicKey: string; publicKeyHash: string; dRepIDCip105: string } | undefined>
getPubDRepKey(): Promise<string | undefined>
getRegisteredPubStakeKeys(): Promise<{ pubStakeKeys: string[]; pubStakeKeyHashes: string[] } | undefined>
getUnregisteredPubStakeKeys(): Promise<{ pubStakeKeys: string[]; pubStakeKeyHashes: string[] } | undefined>
```

### cardano-sdk Object Helpers

Used by builders; most apps do not need them.

```typescript
getUsedAddress(): Promise<Address>                                  // first used address, as a core-cst Address
getUsedUTxOs(): Promise<TransactionUnspentOutput[]>
getCollateralUnspentOutput(limit?: number): Promise<TransactionUnspentOutput[]>
```

---

## MeshWallet

A wallet your code holds. Create it, then `await wallet.init()`.

### Constructor

```typescript
new MeshWallet(options: CreateMeshWalletOptions)

type CreateMeshWalletOptions = {
  networkId: 0 | 1;
  fetcher?: IFetcher;
  submitter?: ISubmitter;
  key:
    | { type: "mnemonic"; words: string[] }
    | { type: "root"; bech32: string }                 // xprv1...
    | { type: "cli"; payment: string; stake?: string } // cborHex of .skey files, 5820...
    | { type: "bip32Bytes"; bip32Bytes: Uint8Array }   // root private key bytes
    | { type: "address"; address: string };            // read-only
  accountIndex?: number;  // derivation account, default 0
  keyIndex?: number;      // derivation key index, default 0
  accountType?: "payment" | "stake" | "drep"; // key signTx() signs with, default "payment"
};
```

| Option | Needed by |
|--------|-----------|
| `fetcher` | `getUtxos`, `getUtxosHex`, `getBalance`, `getCollateral`, `getLovelace`, `getAssets`, `getUnspentOutputs`, `createCollateral` |
| `submitter` | `submitTx`, `createCollateral` |

```typescript
import { BlockfrostProvider, MeshWallet } from "@meshsdk/core";

const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);
const wallet = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  submitter: provider,
  key: { type: "mnemonic", words: process.env.MNEMONIC!.split(" ") },
  accountIndex: 0,
  keyIndex: 0,
});
await wallet.init();

const { baseAddressBech32, enterpriseAddressBech32, rewardAddressBech32 } = wallet.getAddresses();
```

### Lifecycle and Static

```typescript
init(): Promise<void>                                   // derive keys and addresses
getAddresses(): { baseAddressBech32?, enterpriseAddressBech32?, rewardAddressBech32?, baseAddress?, enterpriseAddress?, rewardAddress?, pubDRepKey?, dRepIDBech32?, dRepIDHash?, dRepIDCip105? }
addresses: /* same object, as a property */
static brew(privateKey?: boolean, strength?: number): string[] | string
```

- Async methods call `init()` themselves. The sync `getAddresses()`, `addresses` and `getUsedAddress()` are empty until `init()` has run.
- `MeshWallet.brew()` returns a new mnemonic (`string[]`, 24 words at the default strength 256). `MeshWallet.brew(true)` returns a private key (`string`). Cast the union: `MeshWallet.brew() as string[]`.

### Addresses

`addressType` is `"payment"` (the base address: payment + stake key, the default) or `"enterprise"` (payment key only). A read-only wallet made from an enterprise `address` has no base address and returns the enterprise one.

> A `cli` key without `stake` still gets a base address: the wallet fills in a placeholder stake key (`"f0".repeat(32)`). For funds at a payment-key-only address (`cardano-cli address build` without a stake key), pass `"enterprise"`.

```typescript
getChangeAddress(addressType?: "payment" | "enterprise"): Promise<string>     // bech32
getChangeAddressHex(addressType?: "payment" | "enterprise"): Promise<string>  // hex
getUsedAddresses(): Promise<string[]>       // bech32: [change address]
getUsedAddressesHex(): Promise<string[]>
getUnusedAddresses(): Promise<string[]>     // bech32: [change address]
getUnusedAddressesHex(): Promise<string[]>
getRewardAddresses(): Promise<string[]>     // bech32 stake address
getRewardAddressesHex(): Promise<string[]>
getNetworkId(): Promise<number>
getExtensions(): Promise<number[]>
getUsedAddress(addressType?: "payment" | "enterprise"): Address  // core-cst Address
```

`MeshWallet` is a single-address wallet: `getUsedAddresses()` and `getUnusedAddresses()` both return its change address.

### Balance, UTxOs, Collateral

```typescript
getBalance(): Promise<Asset[]>
getLovelace(): Promise<string>
getAssets(): Promise<AssetExtended[]>
getPolicyIds(): Promise<string[]>
getPolicyIdAssets(policyId: string): Promise<AssetExtended[]>
getUtxos(addressType?: "payment" | "enterprise"): Promise<UTxO[]>
getUtxosHex(addressType?: "payment" | "enterprise"): Promise<string[]>        // CBOR
getCollateral(addressType?: "payment" | "enterprise"): Promise<UTxO[]>
getCollateralHex(addressType?: "payment" | "enterprise"): Promise<string[]>   // CBOR
createCollateral(): Promise<string>                                           // tx hash
getUnspentOutputs(addressType?): Promise<TransactionUnspentOutput[]>
getUsedUTxOs(addressType?): Promise<TransactionUnspentOutput[]>
getCollateralUnspentOutput(addressType?): Promise<TransactionUnspentOutput[]>
```

- Without a `fetcher`, UTxO reads throw an `Error` whose `code` is `"FETCHER_REQUIRED"`.
- `getCollateral()` returns the smallest pure-ADA UTxO holding at least 5 ADA, or `[]`. The wallet is stateless, so that UTxO also appears in `getUtxos()`.
- `createCollateral()` sends 5 ADA to the wallet's own address and returns the transaction hash.

```typescript
import { BlockfrostProvider, MeshWallet } from "@meshsdk/core";

const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);
const wallet = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  submitter: provider,
  key: { type: "root", bech32: process.env.ROOT_KEY! },
});
await wallet.init();

const collateral = await wallet.getCollateral();
if (collateral.length === 0) {
  const txHash = await wallet.createCollateral();
  console.log("collateral tx", txHash);
}
const enterpriseUtxos = await wallet.getUtxos("enterprise");
```

### Signing and Submitting

```typescript
signTx(unsignedTx: string, partialSign?: boolean, returnFullTx?: boolean): Promise<string>
signTxs(unsignedTxs: string[], partialSign?: boolean, returnFullTx?: boolean): Promise<string[]>
signTxWitnesses(tx: string, keyHashes?: readonly string[]): Promise<string>
signData(payload: string, address?: string): Promise<DataSignature>
submitTx(tx: string): Promise<string>
```

- `signTx(tx)` returns the full signed transaction. With `partialSign = false` (default) it throws `Signatures already exist in the transaction in a non partial sign call` if the transaction already holds vkey witnesses: pass `true` when you add a signature to a partly signed transaction.
- `signTx(tx, partialSign, false)` returns only the wallet's witness set.
- `signTxWitnesses(tx, keyHashes)` returns the wallet's witness set (never the transaction; `"a0"` when it signed nothing). With `keyHashes` it signs with each of its payment, stake and DRep keys whose hash is listed, and no other. Without it, it signs with its `accountType` key, as `signTx` does.
- `signData(payload, address?)`: `address` defaults to the change address and must be one of the wallet's base, enterprise or reward addresses (the reward address signs with the stake key). `payload` is passed through as given.
- A wallet made from `{ type: "address" }` throws `[MeshWallet] Read only wallet does not support signing data.` on every sign call.

```typescript
import { BlockfrostProvider, MeshWallet, resolvePaymentKeyHash } from "@meshsdk/core";

declare const unsignedTx: string;
const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);
const wallet = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  submitter: provider,
  key: { type: "mnemonic", words: process.env.MNEMONIC!.split(" ") },
});
await wallet.init();

const signedTx = await wallet.signTx(unsignedTx);
const witnessSet = await wallet.signTx(unsignedTx, true, false);
const paymentKeyHash = resolvePaymentKeyHash(await wallet.getChangeAddress());
const onlyPayment = await wallet.signTxWitnesses(unsignedTx, [paymentKeyHash]);
const txHash = await wallet.submitTx(signedTx);
```

### Governance

```typescript
getDRep(): Promise<{ publicKey: string; publicKeyHash: string; dRepIDCip105: string } | undefined>
getPubDRepKey(): { pubDRepKey?: string; dRepIDBech32?: string; dRepIDHash?: string; dRepIDCip105?: string } // sync
getRegisteredPubStakeKeys(): Promise<{ pubStakeKeys: string[]; pubStakeKeyHashes: string[] } | undefined>
getUnregisteredPubStakeKeys(): Promise<{ pubStakeKeys: string[]; pubStakeKeyHashes: string[] } | undefined>
```

---

## Using a Wallet with TxBuilder

`TxBuilder` (from `@meshsdk/transaction@2.0.0`, re-exported by `@meshsdk/core`) takes either wallet class directly:

| Role | Where | Wallet behaviour |
|------|-------|------------------|
| Payer | `builder.build(parts, { payer: wallet })` | Its change address and UTxOs are read at each build |
| Signer | `built.sign()` (payer signs) or `built.sign({ signers: wallet })` / `signers: [a, b]` | Signs the keys still missing |
| Submitter | `built.submit({ submitter: wallet })` or `new TxBuilder({ ..., submitter: wallet })` | `wallet.submitTx()` sends it; without one the provider sends |

```typescript
import { BlockfrostProvider, MeshWallet, output, TxBuilder } from "@meshsdk/core";

const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);
const builder = new TxBuilder({ network: "preprod", provider });
const wallet = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  submitter: provider,
  key: { type: "mnemonic", words: process.env.MNEMONIC!.split(" ") },
});
await wallet.init();

const built = await builder.build(
  output({ address: "addr_test1...", value: { lovelace: 2_000_000n } }),
  { payer: wallet },
);
await built.sign({ signers: wallet, partial: false }); // MISSING_SIGNATURES if a key is still missing
await built.submit();
const { slot } = await built.awaitInclusion();
```

See the transaction skill for parts, plans and errors.

---

## EmbeddedWallet and WalletStaticMethods

`EmbeddedWallet` holds the keys behind `MeshWallet`. Use it when you need per-account keys or raw `VkeyWitness` objects.

```typescript
new EmbeddedWallet({ networkId: number, key: EmbeddedWalletKeyType }) // mnemonic | root | cli | bip32Bytes
init(): Promise<void>
getAccount(accountIndex?: number, keyIndex?: number): Account
getNetworkId(): number
signData(address: string, payload: string, accountIndex?: number, keyIndex?: number): DataSignature  // note: address first, sync
signTx(unsignedTx: string, accountIndex?: number, keyIndex?: number, accountType?: "payment" | "stake" | "drep"): VkeyWitness
```

`Account` has `baseAddressBech32`, `enterpriseAddressBech32`, `rewardAddressBech32`, the `Address` objects, `paymentKey`, `stakeKey`, `paymentKeyHex`, `stakeKeyHex`, and the DRep fields.

Static helpers (`WalletStaticMethods`, inherited by `EmbeddedWallet`):

```typescript
static generateMnemonic(strength?: number): string[]
static mnemonicToPrivateKeyHex(words: string[]): string
static privateKeyBech32ToPrivateKeyHex(bech32: string): string
static bip32BytesToPrivateKeyHex(bip32Bytes: Uint8Array): string
static signingKeyToHexes(paymentKey: string, stakeKey: string): [string, string]
static addWitnessSets(txHex: string, witnesses: VkeyWitness[]): string   // add witnesses, body bytes kept
```

```typescript
import { EmbeddedWallet } from "@meshsdk/wallet";

declare const unsignedTx: string;
const embedded = new EmbeddedWallet({
  networkId: 0,
  key: { type: "mnemonic", words: EmbeddedWallet.generateMnemonic() },
});
await embedded.init();

const account1 = embedded.getAccount(1, 0); // account index 1
console.log(account1.baseAddressBech32);
const witness = embedded.signTx(unsignedTx, 1, 0); // VkeyWitness of account 1
const signedTx = EmbeddedWallet.addWitnessSets(unsignedTx, [witness]);
```

---

## AppWallet (legacy)

`AppWallet` predates `MeshWallet` and takes `{ networkId, fetcher?, submitter?, key }` with `root`, `cli` or `mnemonic` keys. Its getters take `accountIndex`/`keyIndex` per call and return core-cst objects. Use `MeshWallet` for new code; it implements `IWallet` and works as a TxBuilder payer.

---

## Types

From `@meshsdk/common` (re-exported by `@meshsdk/core`):

```typescript
type Wallet = { id: string; name: string; icon: string; version: string };
type Extension = { cip: number };
type DataSignature = { signature: string; key: string };
type Asset = { unit: string; quantity: string };   // unit: "lovelace" or policyId + assetNameHex
type UTxO = {
  input: { outputIndex: number; txHash: string };
  output: {
    address: string;
    amount: Asset[];
    dataHash?: string;
    plutusData?: string;
    scriptRef?: string;
    scriptHash?: string;
  };
};
```

`AssetExtended` adds `assetName`, `fingerprint` and `policyId` to `Asset`.
