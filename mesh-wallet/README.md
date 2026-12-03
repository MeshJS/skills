# Wallet Skill

AI assistant skill for Cardano wallet integration with `@meshsdk/wallet@2.0.0`.

Part of [@meshsdk/ai-skills](../README.md).

## Coverage

- BrowserWallet - CIP-30 browser wallet connection
- MeshWallet - Server-side wallet from a mnemonic, root key, CLI keys, bip32 bytes or a read-only address
- EmbeddedWallet - Low-level key derivation and witnesses
- Using a wallet as payer and signer with TxBuilder
- Migration from the 2.0 beta wallet class and method names
- Common patterns and error solutions

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main entry - overview, quick reference |
| `WALLET.md` | Complete API documentation |
| `PATTERNS.md` | Common wallet recipes with code |
| `TROUBLESHOOTING.md` | Error solutions and debugging |

## Example Prompts

- "How do I connect to a browser wallet?"
- "Create a headless wallet from mnemonic"
- "How do I sign a transaction with Mesh?"
- "Sign data for authentication (CIP-8)"
- "Why is my beta wallet class 'not exported' in @meshsdk/wallet 2.0?"
- "Why am I getting 'User declined to sign'?"
- "Show me how to get wallet balance"

## Related Packages

- `@meshsdk/wallet` - The SDK package this skill documents
- `@meshsdk/core` - Full SDK (includes wallet + transaction + provider)
- `@meshsdk/transaction` - Transaction building with TxBuilder (see transaction skill)

## License

Apache-2.0
