# Transaction Patterns

Complete recipes with `TxBuilder`. Each one takes the safe path: a transaction is built once and a retry is the same call on the same object, a transaction from another party is read before you sign it, and transactions that depend on each other go through a plan or are chained with `after`.

The examples use `builder` (`new TxBuilder({ network: 'preprod', provider })`), `provider`, `wallet` (a `MeshWallet` after `await wallet.init()`, or a `BrowserWallet`), `partnerWallet`, `changeAddress` (the wallet's address), `recipient`, `partner`, `unit` (policy id plus asset name in hex) and `script` (a Plutus script, `{ code, version }`), which your app defines.

## Table of Contents

- [Payments](#payments)
- [Tokens and NFTs](#tokens-and-nfts)
- [Scripts](#scripts)
- [Several Parties](#several-parties)
- [Staking and Governance](#staking-and-governance)
- [Plans](#plans)
- [Servers](#servers)
- [Offline](#offline)
- [Testing on the Emulator](#testing-on-the-emulator)

---

## Payments

### Pay from a Browser Wallet

```typescript
import { BrowserWallet, output, TxError } from '@meshsdk/core';

const browserWallet = await BrowserWallet.enable('eternl'); // the wallet the user picked
const built = await builder.build(
  output({ address: recipient, value: { lovelace: 5_000_000n } }),
  { payer: browserWallet },
);
try {
  await built.sign(); // the wallet asks the user
  await built.submit({ submitter: browserWallet }); // or leave it out: the provider sends
} catch (error) {
  if (!TxError.is(error, 'SIGN_DECLINED')) throw error;
  // the user said no and nothing was sent: call sign() again on the same built, or drop it
}
```

A raw CIP-30 api from `window.cardano.<name>.enable()` also works as payer and signer. `canSubmit(api)` says whether it can submit.

### Several Outputs, Tokens and Metadata

```typescript
import { message, metadata, output } from '@meshsdk/core';

const built = await builder.build(
  [
    output({ address: recipient, value: { lovelace: 2_000_000n, [unit]: 1n } }),
    output({ address: partner, value: { [unit]: 1n } }), // no lovelace: the minimum is added
    message({ text: 'Invoice-No: 1234567890' }), // label 674
    metadata({ metadataLabel: 1234n, value: { order: '42' } }),
  ],
  { payer: wallet },
);
```

### Pay Many Recipients in Batches

```typescript
import { output } from '@meshsdk/core';

const size = 100; // outputs in one transaction
const steps: Record<string, ReturnType<typeof output>[]> = {};
for (let i = 0; i < payouts.length; i += size) {
  steps[`batch-${i / size + 1}`] = payouts
    .slice(i, i + size)
    .map(({ address, lovelace }) => output({ address, value: { lovelace } }));
}
const payroll = await builder.plan(steps, {
  payer: wallet,
  ttlMs: (Object.keys(steps).length + 10) * 60_000, // one deadline for every batch
});
console.log(payroll.steps.length, payroll.fee);
await payroll.run(); // a batch, a block, the next batch
```

A plan has at most 32 steps. If a batch does not land, `payroll.replan({ id })` pays only what is left.

### Send a Whole Wallet

```typescript
const built = await builder.build([], {
  payer: wallet,
  sendAllTo: newAddress, // every selectable UTxO, less the fee
  canSelect: (candidate) => !candidate.script, // leave deployed reference scripts
});
```

It moves UTxOs, not rewards: withdraw them first.

### Chain Payments Without Waiting

```typescript
import { output, validity } from '@meshsdk/core';
import type { BuiltTx } from '@meshsdk/core';

const ends = validity({ until: Date.now() + 30 * 60_000 }); // build() sets no deadline
const queue: BuiltTx[] = [];
for (const [address, lovelace] of [[recipient, 5_000_000n], [partner, 2_000_000n]] as const) {
  queue.push(
    await builder.build([output({ address, value: { lovelace } }), ends], {
      payer: wallet,
      after: queue, // not the inputs of the earlier ones; their change is allowed
    }),
  );
}
for (const tx of queue) {
  await tx.sign();
  await tx.submit(); // in build order
}
await Promise.all(queue.map((tx) => tx.awaitInclusion()));
```

Build one after another: builds started at once do not know about each other.

---

## Tokens and NFTs

### Mint an NFT Collection Under a Time-Locked Policy

```typescript
import { deserializeAddress, metadata, mint, resolveNativeScriptHash, stringToHex, validity } from '@meshsdk/core';
import type { NativeScript } from '@meshsdk/core';

const { pubKeyHash } = deserializeAddress(changeAddress);
const closes = builder.slotAt(Date.now() + 3_600_000); // the policy closes in an hour
const policy: NativeScript = {
  type: 'all',
  scripts: [
    { type: 'sig', keyHash: pubKeyHash },
    { type: 'before', slot: closes.toString() },
  ],
};
const policyId = resolveNativeScriptHash(policy);

const built = await builder.build(
  [
    mint.native({
      script: policy,
      assets: Object.fromEntries(items.map(({ name }) => [stringToHex(name), 1n])),
    }),
    metadata({
      metadataLabel: 721n, // CIP-25
      value: {
        [policyId]: Object.fromEntries(
          items.map(({ name, image }) => [name, { name, image, mediaType: 'image/png' }]),
        ),
      },
    }),
    validity({ invalidHereafter: closes }), // lands before the policy closes
  ],
  { payer: wallet },
);
```

Each metadata text is at most 64 bytes: split a long one into a list of strings. A collection too large for one transaction (`TX_TOO_LARGE`) is one plan step per batch.

### Mint a CIP-68 Token

```typescript
import { CIP68_100, CIP68_222, mConStr0, metadataToCip68, mint, output, resolveScriptHash, stringToHex } from '@meshsdk/core';

const nameHex = stringToHex('MyToken');
const policyId = resolveScriptHash(policyCode, 'V3');

const built = await builder.build(
  [
    mint.plutus({
      script: { code: policyCode, version: 'V3' },
      redeemer: { data: mConStr0([]) },
      assets: { [CIP68_100(nameHex)]: 1n, [CIP68_222(nameHex)]: 1n }, // one part per policy
    }),
    output({
      address: referenceAddress,
      value: { [policyId + CIP68_100(nameHex)]: 1n }, // the reference token holds the metadata
      datum: { type: 'inline', data: metadataToCip68({ name: 'MyToken', image: 'ipfs://...' }) },
    }),
    output({ address: recipient, value: { [policyId + CIP68_222(nameHex)]: 1n } }), // the user token
  ],
  { payer: wallet },
);
```

### Burn Tokens

```typescript
import { ForgeScript, mint, resolveScriptHash } from '@meshsdk/core';

const forgingScript = ForgeScript.withOneSignature(changeAddress); // the policy that minted them
const policyId = resolveScriptHash(forgingScript);
const built = await builder.build(
  mint.native({ script: forgingScript, assets: { [unit.slice(policyId.length)]: -5n } }),
  { payer: wallet },
);
```

The tokens must be in the payer's wallet, else `INSUFFICIENT_FUNDS`. A Plutus policy burns the same way, with a redeemer.

---

## Scripts

### Lock, Then Spend

```typescript
import { guard, mConStr0, output, spend } from '@meshsdk/core';

const lock = await builder.build(
  output({
    address: builder.scriptAddress(script),
    value: { lovelace: 10_000_000n },
    datum: { type: 'inline', data: mConStr0([]) },
  }),
  { payer: wallet },
);

// Later: find the output with provider.fetchAddressUTxOs(address), or name it { txHash, outputIndex }
const unlock = await builder.build(
  [
    spend.plutus({ utxo: scriptUtxo, script, redeemer: { data: mConStr0([]) }, label: 'unlock' }),
    guard.pubKey({ address: changeAddress }), // for a script that checks a signer
  ],
  { payer: wallet },
);
```

The datum is read from the output, collateral is picked from the payer, and execution units are evaluated. The unlocked assets go to the payer's change unless an `output` sends them elsewhere. For an output holding only a datum hash, add `datum: { data }` to `spend.plutus`.

### Vest Until a Deadline

```typescript
import { guard, mConStr0, spend, validity } from '@meshsdk/core';

// The datum holds the deadline in POSIX ms; the script needs a lower bound after it
const claim = await builder.build(
  [
    spend.plutus({ utxo: scriptUtxo, script, redeemer: { data: mConStr0([]) } }),
    guard.pubKey({ address: partner }),
    validity({ from: deadline + 1n }),
  ],
  { payer: partnerWallet },
);
```

A lower bound ahead of the local clock is the warning `VALID_FROM_FUTURE`. In a plan, `run()` before the start throws `NOT_YET_VALID` with `retryAfterMs` and sends nothing.

### Escrow With Two Outcomes

```typescript
import { deserializeAddress, guard, mConStr0, mConStr1, output, spend } from '@meshsdk/core';

const buyer = deserializeAddress(changeAddress).pubKeyHash;
const seller = deserializeAddress(partner).pubKeyHash;
const price = 20_000_000n;

// Lock: the datum names both parties
const lock = output({
  address: builder.scriptAddress(script),
  value: { lovelace: price },
  datum: { type: 'inline', data: mConStr0([buyer, seller]) },
  label: 'escrow',
});

// Release (redeemer 0, buyer signs) or refund (redeemer 1, seller signs)
const release = await builder.build(
  [
    spend.plutus({ utxo: scriptUtxo, script, redeemer: { data: mConStr0([]) } }),
    output({ address: partner, value: { lovelace: price } }),
    guard.pubKey({ keyHash: buyer }),
  ],
  { payer: wallet },
);
const refund = [
  spend.plutus({ utxo: scriptUtxo, script, redeemer: { data: mConStr1([]) } }),
  output({ address: changeAddress, value: { lovelace: price } }),
  guard.pubKey({ keyHash: seller }),
];
```

### Deploy a Script and Use It by Reference

```typescript
import { mConStr0, output, outputOf, spend } from '@meshsdk/core';

const deploy = await builder.build(
  output({ address: changeAddress, value: {}, scriptRef: script, label: 'code' }), // {}: the minimum
  { payer: wallet },
);
await deploy.sign();
await deploy.submit();
const code = outputOf(deploy, 'code'); // keep this out ref

const use = await builder.build(
  spend.plutus({ utxo: scriptUtxo, script: { reference: code }, redeemer: { data: mConStr0([]) } }),
  { payer: wallet, canSelect: (candidate) => !candidate.script }, // never spend the holder
);
```

### Read an Oracle Output

```typescript
import { mConStr0, referenceInput, spend } from '@meshsdk/core';

const built = await builder.build(
  [
    spend.plutus({ utxo: scriptUtxo, script, redeemer: { data: mConStr0([]) } }),
    referenceInput({ utxo: refUtxo }), // its datum is visible to the script; it stays where it is
  ],
  { payer: wallet },
);
```

---

## Several Parties

### Share a Wallet With a Native Script (2 of 2)

```typescript
import { deserializeAddress, guard, output, spend } from '@meshsdk/core';
import type { NativeScript } from '@meshsdk/core';

const keyOf = (address: string) => deserializeAddress(address).pubKeyHash;
const shared: NativeScript = {
  type: 'all', // for 2 of 3: { type: 'atLeast', required: 2, scripts }
  scripts: [
    { type: 'sig', keyHash: keyOf(changeAddress) },
    { type: 'sig', keyHash: keyOf(partner) },
  ],
};
const sharedAddress = builder.scriptAddress(shared);

// Party one builds and signs its part
const built = await builder.build(
  [
    spend.native({ utxo: sharedUtxo, script: shared }),
    output({ address: recipient, value: { lovelace: 20_000_000n } }),
    guard.pubKey({ address: partner }), // so that `missing` lists the other key
  ],
  { payer: sharedAddress }, // change goes back to the shared address
);
await built.sign({ signers: wallet });
const forPartner = built.partialTx;

// Party two reads it, checks it, signs and sends
const received = await builder.fromCbor(forPartner);
const onlyAgreed = received.outputs.every(({ address }) => address === sharedAddress || address === recipient);
if (!onlyAgreed || received.fee > 1_000_000n) throw new Error('not the agreed spend: do not sign');
await received.sign({ signers: partnerWallet });
await received.submit();
```

`missing` never lists a native script's keys: the script decides. A `guard.pubKey` makes the other key required.

### Check a Partner's Transaction Before You Sign

```typescript
import { deserializeAddress } from '@meshsdk/core';

const mine = deserializeAddress(changeAddress).pubKeyHash;
const received = await builder.fromCbor(partnerTx); // its inputs come from your provider
const net = new Map<string, bigint>();
const ours = ({ address }: { address: string }) => {
  try { return deserializeAddress(address).pubKeyHash === mine; } catch { return false; }
};
for (const [list, sign] of [[received.outputs, 1n], [received.inputs, -1n]] as const)
  for (const { value } of list.filter(ours))
    for (const [name, quantity] of Object.entries(value)) net.set(name, (net.get(name) ?? 0n) + sign * quantity);

const agreed =
  net.get(unit) === 1n && // you receive the token
  (net.get('lovelace') ?? 0n) >= -20_000_000n && // for at most 20 ada
  received.missing.every(({ keyHash }) => keyHash === mine) &&
  received.collateral === undefined &&
  received.warnings.length === 0;
if (!agreed) throw new Error('not the agreed swap: do not sign');
await received.sign({ signers: wallet }); // a transaction read from CBOR has no payer
await received.submit();
```

Never take `knownUtxos` from the party that built the transaction.

### Build Online, Sign on a Cold Machine

```typescript
import { keySigner, output, toMeshUtxo, TxBuilder } from '@meshsdk/core';

// Online: the cold address pays; nothing is signed
const built = await builder.build(
  output({ address: recipient, value: { lovelace: 5_000_000n } }),
  { payer: coldAddress },
);
const named = [...built.inputs, ...built.referenceInputs, ...(built.collateral?.inputs ?? [])];
const toCold = JSON.stringify({ tx: built.tx, utxos: named.map(toMeshUtxo) });

// Cold machine: the network alone, no provider
const sent = JSON.parse(toCold);
const cold = new TxBuilder({ network: 'preprod' });
const received = await cold.fromCbor(sent.tx, { knownUtxos: sent.utxos });
console.log(received.outputs, received.fee, received.missing); // read what you sign
await received.sign({ signers: keySigner(coldKey) });
const signed = received.partialTx;

// Back online
await built.addWitnesses(signed);
await built.submit();
```

---

## Staking and Governance

### Register, Delegate and Delegate the Vote

```typescript
import { certificate } from '@meshsdk/core';

const built = await builder.build(
  [
    certificate.stakeRegistration({ stake: rewardAddress }), // pays keyDeposit
    certificate.stakeDelegation({ stake: rewardAddress, pool: poolId }),
    certificate.voteDelegation({ stake: rewardAddress, drep: 'alwaysAbstain' }),
  ],
  { payer: wallet },
);
await built.sign(); // a MeshWallet signs with its stake key too
await built.submit();
```

The ledger refuses a withdrawal from a stake key that has not delegated its vote, so delegate it. `certificate.stakeVoteRegistrationAndDelegation` does all three in one certificate.

### Withdraw All Rewards, or Stop Staking

```typescript
import { certificate, withdrawal } from '@meshsdk/core';

const { rewards } = await provider.fetchAccountInfo(rewardAddress);
if (BigInt(rewards) > 0n) {
  const built = await builder.build(withdrawal.pubKey({ rewardAddress, amount: 'all' }), { payer: wallet });
}

// Deregister: the balance must be empty, so withdraw in the same transaction
const leave = await builder.build(
  [
    withdrawal.pubKey({ rewardAddress, amount: 'all' }),
    certificate.stakeDeregistration({ stake: rewardAddress }), // refunds keyDeposit
  ],
  { payer: wallet },
);
```

### Withdraw Through a Script Stake Credential

```typescript
import { certificate, mConStr0, withdrawal } from '@meshsdk/core';

const redeemer = { data: mConStr0([]) };
const built = await builder.build(
  [
    withdrawal.plutus({ script: stakeScript, redeemer, amount: 'all' }), // the script's own reward address
    certificate.stakeDelegation({
      stake: builder.rewardAddress(stakeScript),
      pool: poolId,
      witness: { plutus: stakeScript, redeemer },
    }),
  ],
  { payer: wallet },
);
```

`amount: 0n` runs the script without withdrawing (withdraw-zero), and works only while the balance is zero.

### Register a Pool

```typescript
import { certificate, keySigner } from '@meshsdk/core';

const built = await builder.build(
  certificate.poolRegistration({
    params: {
      operator: operatorKeyHash,
      vrfKeyHash,
      pledge: '500000000', // lovelace as text
      cost: '340000000',
      margin: [3, 100],
      owners: [ownerKeyHash],
      rewardAddress,
      relays: [{ type: 'SingleHostName', domainName: 'relay.example.com', port: 3001 }],
      metadata: { URL: 'https://example.com/pool.json', hash: metadataHash },
    },
  }),
  { payer: wallet }, // for an update: registeredPools: [operatorKeyHash]
);
await built.sign({ signers: [wallet, keySigner(operatorKey)] });
```

### Become a DRep and Vote

```typescript
import { certificate, TxBuilder, vote } from '@meshsdk/core';

const govBuilder = new TxBuilder({
  network: 'preprod',
  provider,
  deposits: { drepDeposit: 500_000_000n, govActionDeposit: 100_000_000_000n }, // your network's values
});
const drepPlan = await govBuilder.plan(
  {
    register: certificate.drepRegistration({ drep: drepId, anchor }),
    vote: vote({
      voter: { drep: drepId },
      votes: [{ action: { txHash: actionTxHash, index: 0 }, vote: 'yes' }],
    }),
  },
  { payer: wallet }, // a MeshWallet holds the DRep key; a browser wallet needs CIP-95
);
await drepPlan.run(); // register, a block, then vote
```

---

## Plans

### Blockfrost for Plans

`plan()` and `awaitInclusion()` of a Plutus transaction need block heights and the validity flag, which the plain `BlockfrostProvider` does not return (`CANNOT_OBSERVE`). Until it does, use this subclass:

```typescript
import { BlockfrostProvider } from '@meshsdk/core';
import type { BlockInfo, TransactionInfo } from '@meshsdk/core';

export class BlockfrostWithHeights extends BlockfrostProvider {
  async fetchLatestBlock(): Promise<BlockInfo> {
    const block = await super.fetchLatestBlock();
    const { height } = await this.get(`blocks/${block.hash}`);
    return { ...block, height };
  }

  async fetchTxInfo(hash: string): Promise<TransactionInfo> {
    const info = await super.fetchTxInfo(hash);
    const tx = await this.get(`txs/${hash}`);
    return { ...info, blockHeight: tx.block_height, validContract: tx.valid_contract };
  }
}
```

`TxEmulator` works for plans as it is.

### Handle a Step That Does Not Land

```typescript
import { output, TxError } from '@meshsdk/core';

const order = await builder.plan(
  {
    a: output({ address: recipient, value: { lovelace: 5_000_000n } }),
    b: output({ address: partner, value: { lovelace: 3_000_000n } }),
  },
  { id: 'order-7', payer: wallet },
);
try {
  await order.run({ waitFor: 'final' });
} catch (error) {
  if (!TxError.is(error, 'EXPIRED', 'SCRIPT_FAILED', 'ORPHANED')) throw error;
  console.log(error.step, order.landed.map((step) => step.name));
}
await order.refresh(); // one look at the chain
if (order.live.length === 0 && order.status !== 'final') {
  const next = await order.replan({ id: order.replacedBy ?? 'order-7:2' });
  await next.run(); // pays what is left, once
}
```

Never call `builder.plan(plan.rest)`: nothing keeps that plan apart from the old one. A plan is not atomic: read the status of each step.

### Many Small UTxOs

`build()` throws `TX_TOO_LARGE` with `details.cause` `'selection'` when the payer needs more inputs than one transaction holds. Give the same parts to `builder.plan()`: it puts `consolidate-1`, `consolidate-2`, ... steps before the payment. Read `plan.steps` and `plan.fee` before `run()`.

---

## Servers

### Take a Payment Without Holding a Key

```typescript
import { memoryPlanStore, output, TxBuilder } from '@meshsdk/core';

const server = new TxBuilder({ network: 'preprod', provider, store: memoryPlanStore() }); // your own store in production

export async function startOrder(orderId: string, userAddress: string, lovelace: bigint) {
  const order = await server.plan(output({ address: recipient, value: { lovelace } }), { id: orderId, payer: userAddress });
  return { tx: order.step('main').tx }; // the browser signs with api.signTx(tx, true)
}

export async function payOrder(orderId: string, witnessSet: string) {
  const order = await server.resume(orderId); // any instance
  await order.addWitnesses(witnessSet);
  await order.run({ waitFor: 'sent' });
  return { txHash: order.step('main').txHash };
}

export async function isPaid(orderId: string) {
  const order = await server.resume(orderId);
  await order.refresh();
  return order.status === 'final'; // ship now, never at included
}
```

One id is one order: the same id with the same steps returns the recorded plan, and a new id pays again. A store must do compare-and-set: run `checkPlanStore(store)` once when you set one up.

### Resume After a Crash

```typescript
const resumed = await builder.resume('payout-7', { payer: wallet }); // live objects are given again
await resumed.run({ waitFor: 'final' }); // looks first; sends the same bytes if needed
```

A plan with a redeemer function cannot be recorded (`NOT_SERIALIZABLE`).

---

## Offline

### Save and Restore a Built Transaction

```typescript
import { keySigner, output, TxBuilder } from '@meshsdk/core';

const offline = new TxBuilder({ network: 'preprod', params, costModels });
const built = await offline.build(
  output({ address: recipient, value: { lovelace: 3_000_000n } }),
  { payer: { changeAddress, utxos } },
);
await built.sign({ signers: keySigner(process.env.TREASURY_SKEY!) });
const saved = JSON.stringify(built);

// Later, in a process with a provider
const online = new TxBuilder({ network: 'preprod', provider });
const again = await online.restore(JSON.parse(saved));
await again.submit();
```

A restored object has no payer: name the signers.

---

## Testing on the Emulator

`TxEmulator` from `@meshsdk/tx-emulator` is a local ledger: a provider, submitter and evaluator whose clock moves only when the test moves it.

### Set Up

```typescript
import { MeshWallet, output, TxBuilder } from '@meshsdk/core';
import { TxEmulator } from '@meshsdk/tx-emulator';

const emulator = await TxEmulator.create({ validator, network: 'preprod' });
// No fetcher: the builder reads the wallet's UTxOs from the emulator
const testWallet = new MeshWallet({ networkId: 0, key: { type: 'mnemonic', words } });
await testWallet.init();
const testAddress = await testWallet.getChangeAddress();
emulator.fund(testAddress, { lovelace: 100_000_000n });

const testBuilder = new TxBuilder({
  network: 'preprod',
  provider: emulator,
  planDefaults: { expiryMarginMs: 0, confirmations: 0, pollMs: 10, resendMs: 10 }, // tests only
});
const built = await testBuilder.build(
  output({ address: recipient, value: { lovelace: 5_000_000n } }),
  { payer: testWallet },
);
await built.sign();
await built.submit(); // the ledger checks and applies it
console.log(emulator.utxos({ address: recipient }));
```

`validator` is a `TxValidator` of `@meshsdk/tx-emulator` (see its README).

### Check, Move Time, Fork

```typescript
import { output, validity } from '@meshsdk/core';

const later = await builder.build(
  [output({ address: recipient, value: { lovelace: 3_000_000n } }), validity({ from: emulator.time + 3_600_000 })],
  { payer: wallet },
);
await later.sign();
const early = await emulator.simulate(later.signedTx!); // changes nothing
emulator.advanceTo({ time: emulator.time + 3_700_000 });
const late = await emulator.simulate(later.signedTx!);
console.log(early.accepted, late.accepted); // false true

const branch = emulator.fork(); // an independent copy of the ledger
```

### Test That a Script Refuses, and Expected Errors

```typescript
import { mConStr0, output, outputOf, spend } from '@meshsdk/core';

const lock = await builder.plan(
  output({
    address: builder.scriptAddress(script),
    value: { lovelace: 10_000_000n },
    datum: { type: 'inline', data: mConStr0([]) },
    label: 'vault',
  }),
  { payer: wallet },
);
await lock.run({ waitFor: 'final' });

await expect(
  builder.build(
    spend.plutus({
      utxo: outputOf(lock.step('main'), 'vault'),
      script,
      redeemer: { data: mConStr0([1]) }, // the wrong redeemer
      label: 'unlock',
    }),
    { payer: wallet },
  ),
).rejects.toMatchObject({ code: 'EVALUATION_FAILED', label: 'unlock' });

await expect(
  builder.build(output({ address: recipient, value: { lovelace: 500_000_000n } }), { payer: wallet }),
).rejects.toMatchObject({ code: 'INSUFFICIENT_FUNDS', details: { unit: 'lovelace' } });
```

The builder runs scripts while it builds, so a refusing script fails the build and nothing is sent.
