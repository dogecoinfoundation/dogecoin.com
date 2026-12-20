+++
title = "Why do Dogecoin addresses start with D, 9, or A?"
date = "2026-12-20"
type = "faq"

[ author ]
  name = "Dogecoin Community"
+++

Dogecoin mainnet addresses use **Base58Check** encoding, which embeds both a network version byte (determining the leading character) and a 4-byte double-SHA-256 checksum to catch typos before broadcasting a transaction.

- **Standard single-signature addresses (`D...`)**: Pay-to-Public-Key-Hash (P2PKH) addresses use version byte `0x1e` (decimal `30`), which always encodes to a leading capital **`D`** in Base58Check (34 characters).
- **Script / multisig addresses (`9...` or `A...`)**: Pay-to-Script-Hash (P2SH) addresses use version byte `0x16` (decimal `22`), which encodes to a leading **`9`** or **`A`**.

### Preventing Wrong-Network Transfers

Because Base58Check omits visually ambiguous characters (`0`, `O`, `I`, `l`) and appends a 4-byte checksum, wallets reject almost all mistyped Dogecoin addresses automatically. However, if you ever paste an EVM (`0x...`) or Bitcoin (`bc1...` / `1...`) address into a Dogecoin withdrawal form, checking the leading prefix (`D`, `9`, or `A`) and validating the Base58Check checksum offline (for example via open-source libraries such as [multichain-memo-address-validator](https://github.com/naonao7k7k-cloud/multichain-memo-address-validator)) helps prevent accidental wrong-network transfers.
