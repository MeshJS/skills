# Transaction Skill

AI assistant skill for building Cardano transactions with `TxBuilder` from `@meshsdk/transaction`.

Part of [@meshsdk/ai-skills](../README.md).

## Coverage

- `TxBuilder`: the payer, parts, `build()` and `plan()`
- Signing, submitting and waiting: `sign()`, `submit()`, `awaitInclusion()`, plans and stores
- Recipes: payments, tokens and NFTs, scripts, several parties, staking, governance, servers
- Error codes, retries and build warnings
- Testing on `TxEmulator`
- A legacy reference for existing `MeshTxBuilder` code

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main entry - parts, constructor, canonical snippets |
| `TRANSACTION.md` | Full `TxBuilder` API |
| `PATTERNS.md` | Recipes with code |
| `TROUBLESHOOTING.md` | Error codes, retries, warnings |
| `AIKEN-MAPPING.md` | Aiken types to Mesh data |
| `LEGACY-MESHTXBUILDER.md` | The deprecated `MeshTxBuilder`, for existing code only |

## Example Prompts

- "Build a transaction that sends 5 ADA to this address"
- "How do I mint an NFT with Mesh?"
- "Lock funds at my Aiken validator and spend them with a redeemer"
- "Why does my build throw `INSUFFICIENT_COLLATERAL`?"
- "Register my stake key and delegate to a pool"
- "Test my script on the emulator"

## Related Packages

- `@meshsdk/transaction` - The SDK package this skill documents
- `@meshsdk/core` - Full SDK (includes transaction)
- `@meshsdk/tx-emulator` - Local ledger for tests

## License

Apache-2.0
