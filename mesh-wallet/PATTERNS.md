# Wallet Patterns

Recipes for `@meshsdk/wallet@2.0.0` with `TxBuilder` from `@meshsdk/core@2.0.0`.

## Table of Contents

- [Browser Wallet](#browser-wallet)
  - [List and Connect](#list-and-connect)
  - [Show Wallet Info](#show-wallet-info)
  - [Connect and Send ADA](#connect-and-send-ada)
  - [Raw CIP-30 Data](#raw-cip-30-data)
- [Prove Wallet Ownership (CIP-8)](#prove-wallet-ownership-cip-8)
- [Server Wallet](#server-wallet)
  - [From a Mnemonic, Sending a Payment](#from-a-mnemonic-sending-a-payment)
  - [From cardano-cli Keys or a Root Key](#from-cardano-cli-keys-or-a-root-key)
  - [Read-Only Wallet](#read-only-wallet)
  - [Generate a New Wallet](#generate-a-new-wallet)
  - [Several Accounts from One Mnemonic](#several-accounts-from-one-mnemonic)
- [Enterprise Address](#enterprise-address)
- [Multi-Signature Witnesses](#multi-signature-witnesses)
- [React](#react)

---

## Browser Wallet

### List and Connect

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

export async function connect(preferred = "eternl"): Promise<BrowserWallet> {
  if (typeof window === "undefined") {
    throw new Error("BrowserWallet needs a browser");
  }
  const installed = await BrowserWallet.getAvailableWallets();
  if (installed.length === 0) {
    throw new Error("No CIP-30 wallet installed");
  }
  const choice = installed.find((w) => w.id === preferred) ?? installed[0];
  return BrowserWallet.enable(choice.id);
}
```

### Show Wallet Info

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

const wallet = await BrowserWallet.enable("eternl");

const [networkId, address, stake, lovelace, assets] = await Promise.all([
  wallet.getNetworkId(),
  wallet.getChangeAddress(),
  wallet.getRewardAddresses(),
  wallet.getLovelace(),
  wallet.getAssets(),
]);

console.log({
  network: networkId === 1 ? "mainnet" : "testnet",
  address, // addr1... / addr_test1...
  stakeAddress: stake[0], // stake1... / stake_test1...
  ada: Number(lovelace) / 1_000_000,
  tokens: assets.map((a) => `${a.quantity} x ${a.policyId}.${a.assetName}`),
});
```

### Connect and Send ADA

```typescript
import { BlockfrostProvider, BrowserWallet, output, TxBuilder, TxError } from "@meshsdk/core";

const provider = new BlockfrostProvider("<BLOCKFROST_PREPROD_KEY>");
const builder = new TxBuilder({ network: "preprod", provider });

export async function sendAda(walletId: string, to: string, ada: number) {
  const wallet = await BrowserWallet.enable(walletId);
  if ((await wallet.getNetworkId()) !== 0) {
    throw new Error("Switch the wallet to a testnet");
  }

  const built = await builder.build(
    output({ address: to, value: { lovelace: BigInt(Math.round(ada * 1_000_000)) } }),
    { payer: wallet }, // UTxOs and change address read from the wallet
  );

  try {
    await built.sign(); // the wallet pops up; the payer signs
    await built.submit({ submitter: wallet }); // the wallet submits
  } catch (error) {
    if (TxError.is(error, "SIGN_DECLINED")) return undefined; // user cancelled
    throw error;
  }
  return built.txHash;
}
```

To sign a transaction built elsewhere (CBOR hex), call the wallet directly:

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

declare const unsignedTx: string;
const wallet = await BrowserWallet.enable("eternl");
const signedTx = await wallet.signTx(unsignedTx); // full tx
const txHash = await wallet.submitTx(signedTx);
```

### Raw CIP-30 Data

When a library expects the CIP-30 wire formats, read them from `walletInstance` instead of converting Mesh values back:

```typescript
import { BrowserWallet } from "@meshsdk/wallet";

const wallet = await BrowserWallet.enable("eternl");
const api = wallet.walletInstance; // the extension's CIP-30 api

const utxosCbor = (await api.getUtxos()) ?? []; // TransactionUnspentOutput CBOR hex
const changeHex = await api.getChangeAddress(); // address bytes, hex
const witnessSet = await api.signTx("<tx cbor>", true); // CIP-30 signTx: witness set only
```

---

## Prove Wallet Ownership (CIP-8)

Server issues a nonce, the wallet signs it with `signData(payload, address)`, the server verifies with `checkSignature(payload, signature, address)`. Both helpers are exported by `@meshsdk/core`.

Client:

```typescript
import { BrowserWallet } from "@meshsdk/core";

export async function signIn(walletId: string) {
  const wallet = await BrowserWallet.enable(walletId);
  const address = (await wallet.getUsedAddresses())[0] ?? (await wallet.getChangeAddress());

  const { nonce } = await fetch("/api/auth/nonce", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ address }),
  }).then((r) => r.json() as Promise<{ nonce: string }>);

  const signature = await wallet.signData(nonce, address); // payload first
  return fetch("/api/auth/verify", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ address, signature }), // send the whole { signature, key }
  });
}
```

Server:

```typescript
import { checkSignature, generateNonce, type DataSignature } from "@meshsdk/core";

const nonces = new Map<string, { nonce: string; expires: number }>(); // use a database in production

export function issueNonce(address: string): string {
  const nonce = generateNonce("Sign in to MyApp: ");
  nonces.set(address, { nonce, expires: Date.now() + 5 * 60_000 });
  return nonce;
}

export async function verify(address: string, signature: DataSignature): Promise<boolean> {
  const stored = nonces.get(address);
  nonces.delete(address); // one use only, valid or not
  if (!stored || Date.now() > stored.expires) return false;
  return checkSignature(stored.nonce, signature, address);
}
```

A `MeshWallet` signs the same way: `await wallet.signData(nonce, address)`, where `address` is its base, enterprise or reward address.

---

## Server Wallet

### From a Mnemonic, Sending a Payment

```typescript
import { BlockfrostProvider, MeshWallet, output, TxBuilder } from "@meshsdk/core";

const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);
const builder = new TxBuilder({ network: "preprod", provider });

const treasury = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  submitter: provider,
  key: { type: "mnemonic", words: process.env.TREASURY_MNEMONIC!.split(" ") },
});
await treasury.init();

export async function payout(to: string, lovelace: bigint) {
  const built = await builder.build(output({ address: to, value: { lovelace } }), {
    payer: treasury,
  });
  await built.sign(); // the payer (a MeshWallet) signs in-process
  await built.submit(); // through the builder's provider
  await built.awaitInclusion();
  return built.txHash;
}
```

Keep the mnemonic out of source: read it from the environment or a secret manager.

### From cardano-cli Keys or a Root Key

```typescript
import { BlockfrostProvider, MeshWallet } from "@meshsdk/core";

const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);

// cborHex of payment.skey / stake.skey (starts with 5820)
const cliWallet = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  submitter: provider,
  key: { type: "cli", payment: process.env.PAYMENT_SKEY!, stake: process.env.STAKE_SKEY },
});
await cliWallet.init();

// Root private key, bech32 xprv1...
const rootWallet = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  submitter: provider,
  key: { type: "root", bech32: process.env.ROOT_XPRV! },
});
await rootWallet.init();
```

With a payment key only (no `stake`), the funds usually sit at the enterprise address: see [Enterprise Address](#enterprise-address).

### Read-Only Wallet

```typescript
import { BlockfrostProvider, MeshWallet } from "@meshsdk/core";

const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);
const watch = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  key: { type: "address", address: "addr_test1qpvx0sacufuypa2k4sngk7q40zc5c4npl337uusdh64kv0uafhxhu32dys6pvn6wlw8dav6cmp4pmtv7cc3yel9uu0nq93swx9" },
});
await watch.init();

const balance = await watch.getBalance(); // works
// await watch.signTx(tx) throws "[MeshWallet] Read only wallet does not support signing data."
```

### Generate a New Wallet

```typescript
import { MeshWallet } from "@meshsdk/core";

const words = MeshWallet.brew() as string[]; // 24 words
const fresh = new MeshWallet({ networkId: 0, key: { type: "mnemonic", words } });
await fresh.init();
console.log(await fresh.getChangeAddress()); // fund this address from a faucet
```

### Several Accounts from One Mnemonic

```typescript
import { MeshWallet } from "@meshsdk/core";

const words = process.env.MNEMONIC!.split(" ");
const accounts = await Promise.all(
  [0, 1, 2].map(async (accountIndex) => {
    const w = new MeshWallet({ networkId: 0, key: { type: "mnemonic", words }, accountIndex });
    await w.init();
    return { accountIndex, address: await w.getChangeAddress() };
  }),
);
```

---

## Enterprise Address

An enterprise address has a payment key and no stake key. `MeshWallet` methods take `"enterprise"`:

```typescript
import { BlockfrostProvider, MeshWallet, output, TxBuilder } from "@meshsdk/core";

const provider = new BlockfrostProvider(process.env.BLOCKFROST_KEY!);
const builder = new TxBuilder({ network: "preprod", provider });
const wallet = new MeshWallet({
  networkId: 0,
  fetcher: provider,
  submitter: provider,
  key: { type: "cli", payment: process.env.PAYMENT_SKEY! },
});
await wallet.init();

const changeAddress = await wallet.getChangeAddress("enterprise");
const utxos = await wallet.getUtxos("enterprise");

// `payer: wallet` reads the base address; give the enterprise address and UTxOs instead
const built = await builder.build(
  output({ address: "addr_test1...", value: { lovelace: 2_000_000n } }),
  { payer: { changeAddress, utxos } },
);
await built.sign({ signers: wallet }); // same payment key signs
await built.submit();
```

`wallet.getAddresses().enterpriseAddressBech32` gives the same address synchronously after `init()`.

---

## Multi-Signature Witnesses

### Several Signers in One Program

```typescript
import { BlockfrostProvider, BrowserWallet, guard, MeshWallet, output, TxBuilder } from "@meshsdk/core";

const provider = new BlockfrostProvider("<BLOCKFROST_KEY>");
const builder = new TxBuilder({ network: "preprod", provider });

const user = await BrowserWallet.enable("eternl");
const cosigner = new MeshWallet({
  networkId: 0,
  key: { type: "mnemonic", words: process.env.COSIGNER_MNEMONIC!.split(" ") },
});
await cosigner.init();

const built = await builder.build(
  [
    output({ address: "addr_test1...", value: { lovelace: 5_000_000n } }),
    guard.pubKey({ address: await cosigner.getChangeAddress() }), // cosigner must sign
  ],
  { payer: user },
);
await built.sign({ signers: [user, cosigner], partial: false }); // MISSING_SIGNATURES if any key is missing
console.log(built.missing); // [] once every key signed
await built.submit({ submitter: user });
```

### Signers in Different Programs

Hand over `built.partialTx`; the other party returns a signed transaction or a witness set, and `addWitnesses()` takes either.

```typescript
import { BlockfrostProvider, BrowserWallet, output, TxBuilder } from "@meshsdk/core";

declare function sendToPartner(tx: string): Promise<string>;
const provider = new BlockfrostProvider("<BLOCKFROST_KEY>");
const builder = new TxBuilder({ network: "preprod", provider });
const wallet = await BrowserWallet.enable("eternl");

const built = await builder.build(
  output({ address: "addr_test1...", value: { lovelace: 5_000_000n } }),
  { payer: wallet },
);
await built.sign(); // this wallet's signature
const fromPartner = await sendToPartner(built.partialTx); // partner: await theirWallet.signTx(tx, true)
await built.addWitnesses(fromPartner);
await built.submit();
```

### Without TxBuilder

Each party adds its signature with `partialSign = true`; the full transaction passes from one to the next:

```typescript
import { BrowserWallet, MeshWallet } from "@meshsdk/core";

declare const unsignedTx: string;
const userWallet = await BrowserWallet.enable("eternl");
const serverWallet = new MeshWallet({
  networkId: 0,
  key: { type: "mnemonic", words: process.env.SERVER_MNEMONIC!.split(" ") },
});
await serverWallet.init();

const signedByUser = await userWallet.signTx(unsignedTx, true);
const signedByBoth = await serverWallet.signTx(signedByUser, true); // true: signatures already present
const txHash = await userWallet.submitTx(signedByBoth);
```

To collect witness sets separately, use `wallet.signTx(tx, true, false)` (browser or Mesh wallet) or `meshWallet.signTxWitnesses(tx, keyHashes)` to sign with chosen keys only, then merge with `built.addWitnesses(witnessSet)`.

---

## React

`@meshsdk/react@2.0.0-beta.2` (the current `latest`) depends on `@meshsdk/wallet@2.0.0-beta.5`: `useWallet().wallet` is the beta browser wallet, with the beta method names (`getChangeAddressBech32()`, `signData(address, payload)`...). Until a React release built on `@meshsdk/wallet@2.0.0` is out, either code against the beta names inside React components, or hold a 2.0 `BrowserWallet` yourself:

```tsx
import { useState } from "react";
import { BrowserWallet } from "@meshsdk/core";

export function useBrowserWallet() {
  const [wallet, setWallet] = useState<BrowserWallet | null>(null);
  const [error, setError] = useState<Error | null>(null);

  async function connect(id: string) {
    try {
      setWallet(await BrowserWallet.enable(id));
      setError(null);
    } catch (e) {
      setError(e as Error);
    }
  }

  return { wallet, error, connect, disconnect: () => setWallet(null) };
}
```

Mark components that call `BrowserWallet` as client-only (`"use client"` in Next.js app router, or `dynamic(..., { ssr: false })`).
