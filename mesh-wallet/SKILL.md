---
name: mesh-wallet
description: Use when connecting or using a Cardano wallet with MeshJS (@meshsdk/wallet 2.0, @meshsdk/core 2.0). Covers BrowserWallet for CIP-30 browser wallets (Eternl, Lace, Vespr, Typhon, Yoroi) - list installed wallets, enable/connect, read balance, UTxOs, collateral and addresses; MeshWallet for server-side, headless, backend or CLI wallets from a mnemonic, root private key (xprv), cardano-cli signing keys, raw bip32 bytes or a read-only address; signing transactions (full tx vs witness set, partial sign for multi-sig), CIP-8 signData message signing to prove wallet ownership, enterprise vs base addresses, Mesh format (bech32, UTxO[], Asset[]) vs raw CIP-30 CBOR/hex, passing a wallet as payer and signer to TxBuilder, and fixing "is not exported" errors or renamed methods (getUtxosMesh, signTxReturnFullTx, getChangeAddressBech32) left over from the 2.0 beta.
license: Apache-2.0
metadata:
  author: MeshJS
  version: "2.0"
---

# Mesh SDK Wallet Skill

Cardano wallet integration with `@meshsdk/wallet@2.0.0`. Everything here is also re-exported by `@meshsdk/core@2.0.0`.

## Package Info

```bash
npm install @meshsdk/wallet
# or the full SDK: wallet + TxBuilder + providers + core-cst
npm install @meshsdk/core
```

`import { BrowserWallet, MeshWallet } from "@meshsdk/core"` and `from "@meshsdk/wallet"` give the same classes.

## Two Wallet Classes

| Class | Use case | Environment |
|-------|----------|-------------|
| `BrowserWallet` | Connect the user's CIP-30 extension (Eternl, Lace, Vespr, Typhon, Yoroi...) | Frontend (browser) |
| `MeshWallet` | A wallet your code holds: mnemonic, root key, CLI keys, bip32 bytes, or a read-only address | Backend, scripts, bots, tests |

Both implement the same core API and return **Mesh format** by default: bech32 addresses, `UTxO[]` and `Asset[]`.

> Class names from the `2.0.0-beta.5` prerelease, and methods such as `getUtxosMesh()` or `signTxReturnFullTx()`, belong to that prerelease only and are not exported by `@meshsdk/wallet@2.0.0`. See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md#is-not-exported-errors-beta-names) for the old-to-new map.

## Quick Reference

### Browser Wallet (CIP-30)

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

// Installed wallets: [{ id, name, icon, version }]
const installed = BrowserWallet.getInstalledWallets();
// Async variant, for wallets injected late
const available = await BrowserWallet.getAvailableWallets();

// Connect: prompts the user. Pass the id from getInstalledWallets()
const wallet = await BrowserWallet.enable("eternl");
// With CIP-95 (governance) support
const govWallet = await BrowserWallet.enable("eternl", [{ cip: 95 }]);

// Mesh format by default
const networkId = await wallet.getNetworkId(); // 0 testnet, 1 mainnet
const changeAddress = await wallet.getChangeAddress(); // bech32
const usedAddresses = await wallet.getUsedAddresses(); // bech32[]
const rewardAddresses = await wallet.getRewardAddresses(); // stake... bech32[]
const utxos = await wallet.getUtxos(); // UTxO[]
const balance = await wallet.getBalance(); // Asset[]
const lovelace = await wallet.getLovelace(); // "796105407"
const collateral = await wallet.getCollateral(); // UTxO[]

// Raw CIP-30 (hex addresses, CBOR) via the wallet's own API
const utxosCbor = await wallet.walletInstance.getUtxos();
const changeAddressHex = await wallet.walletInstance.getChangeAddress();
```

### Headless Wallet (Server-Side)

```typescript
import { BlockfrostProvider, MeshWallet } from "@meshsdk/core";

const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);

const wallet = new MeshWallet({
  networkId: 0, // 0 = testnets, 1 = mainnet
  fetcher: provider, // needed by getUtxos(), getBalance(), getCollateral()
  submitter: provider, // needed by submitTx()
  key: { type: "mnemonic", words: process.env.MNEMONIC!.split(" ") },
});
await wallet.init(); // derive keys and addresses

const address = await wallet.getChangeAddress(); // base address, bech32
const enterprise = await wallet.getChangeAddress("enterprise"); // payment key only
const utxos = await wallet.getUtxos(); // UTxO[]
const utxosCbor = await wallet.getUtxosHex(); // string[] CBOR
```

Other `key` types:

```typescript
import { hexToBytes, MeshWallet } from "@meshsdk/core";

const fromRoot = new MeshWallet({
  networkId: 0,
  key: { type: "root", bech32: "xprv1..." },
});
const fromCli = new MeshWallet({
  networkId: 0,
  key: { type: "cli", payment: "5820...", stake: "5820..." }, // stake optional
});
const fromBytes = new MeshWallet({
  networkId: 0,
  key: { type: "bip32Bytes", bip32Bytes: hexToBytes("<root-key-hex>") },
});
const readOnly = new MeshWallet({
  networkId: 0,
  key: { type: "address", address: "addr_test1..." }, // cannot sign
});

// New 24-word mnemonic
const words = MeshWallet.brew() as string[];
```

### Send ADA with TxBuilder

A wallet is the `payer` of `build()` and, by default, the signer of `sign()`.

```typescript
import { BlockfrostProvider, BrowserWallet, output, TxBuilder } from "@meshsdk/core";

const provider = new BlockfrostProvider("<BLOCKFROST_KEY>");
const builder = new TxBuilder({ network: "preprod", provider });
const wallet = await BrowserWallet.enable("eternl");

const built = await builder.build(
  output({ address: "addr_test1...", value: { lovelace: 5_000_000n } }),
  { payer: wallet }, // its change address and UTxOs are read
);
await built.sign(); // the payer wallet signs
// or name signers explicitly: await built.sign({ signers: wallet });
await built.submit({ submitter: wallet }); // or omit: the provider submits
console.log(built.txHash);
```

### Sign a Transaction Directly

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

declare const unsignedTx: string; // CBOR hex from your builder
const wallet = await BrowserWallet.enable("eternl");

// Full signed transaction (default)
const signedTx = await wallet.signTx(unsignedTx);
// Multi-sig: other keys still have to sign
const partlySigned = await wallet.signTx(unsignedTx, true);
// Only this wallet's witness set
const witnessSet = await wallet.signTx(unsignedTx, true, false);

const txHash = await wallet.submitTx(signedTx);
```

### Sign Data (CIP-8)

Payload first, address second (optional).

```typescript
import { BrowserWallet, checkSignature, generateNonce } from "@meshsdk/core";

const wallet = await BrowserWallet.enable("eternl");
const address = (await wallet.getUsedAddresses())[0];

// Server issues a nonce
const nonce = generateNonce("Sign in to MyApp: ");
// Client signs it
const signature = await wallet.signData(nonce, address); // { signature, key }
// Server verifies
const ok = await checkSignature(nonce, signature, address);
```

## Mesh Format vs Raw CIP-30

| Data | `BrowserWallet` / `MeshWallet` | Raw: `BrowserWallet.walletInstance` | Raw: `MeshWallet` |
|------|------------------|-------------------------|-------------------|
| Change address | `getChangeAddress()` bech32 | `getChangeAddress()` hex | `getChangeAddressHex()` |
| Used/unused addresses | `getUsedAddresses()` bech32[] | `getUsedAddresses()` hex[] | `getUsedAddressesHex()` |
| Reward addresses | `getRewardAddresses()` bech32[] | `getRewardAddresses()` hex[] | `getRewardAddressesHex()` |
| UTxOs | `getUtxos()` `UTxO[]` | `getUtxos()` CBOR[] | `getUtxosHex()` |
| Collateral | `getCollateral()` `UTxO[]` | `getCollateral()` CBOR[] | `getCollateralHex()` |
| Balance | `getBalance()` `Asset[]` | `getBalance()` CBOR | - |
| Sign tx | `signTx(tx)` full tx | `signTx(tx, partial)` witness set | `signTx(tx, p, false)` witness set |

## Files

- [WALLET.md](./WALLET.md) - Complete API reference (BrowserWallet, MeshWallet, EmbeddedWallet, types)
- [PATTERNS.md](./PATTERNS.md) - Recipes: connect and send, prove ownership, server wallet, multi-sig, enterprise address
- [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) - Errors, beta-name migration, signData order, CBOR vs Mesh

## Important Notes

1. **`BrowserWallet.enable()` prompts the user** and only works in a browser (`window.cardano`). Guard it in SSR frameworks.
2. **`new MeshWallet(...)` then `await wallet.init()`**. Async methods also call `init()` themselves, but the sync `getAddresses()` and `addresses` are empty until it has run.
3. **MeshWallet needs a `fetcher`** for `getUtxos()`, `getBalance()`, `getCollateral()`; without one they throw an error with `code: "FETCHER_REQUIRED"`. `submitTx()` needs a `submitter`.
4. **`signTx` returns the full transaction** by default. Pass `returnFullTx = false` (third argument) to get only the witness set.
5. **`signData(payload, address?)`**: payload first. The beta had `(address, payload)`.
6. **Network ID**: `0` for preprod/preview, `1` for mainnet. It must match the builder's `network`.
7. **MeshWallet collateral**: the smallest pure-ADA UTxO of at least 5 ADA; `[]` when there is none. `createCollateral()` sends 5 ADA to itself.
8. **`@meshsdk/react@2.0.0-beta.2`** (current `latest` tag) still depends on `@meshsdk/wallet@2.0.0-beta.5`, so `useWallet().wallet` is the beta browser wallet with the beta method names. See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md#react-usewallet-returns-the-beta-wallet).
