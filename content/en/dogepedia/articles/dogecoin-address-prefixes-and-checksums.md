+++
title = "Dogecoin Address Prefixes and Base58Check Checksums"
date = "2026-12-18"
type = "article"

[ author ]
name = "Dogecoin"
+++

Every Dogecoin mainnet transaction sends DOGE to an alphanumeric wallet address. Understanding how Dogecoin addresses are structured and validated helps users avoid mistyped destinations and address-spoofing mistakes.

## Standard Dogecoin Mainnet Address Prefixes

Dogecoin mainnet addresses use **Base58Check** encoding, which omits visually ambiguous characters (`0`, `O`, `I`, and `l`) and prepends a 1-byte version prefix before the 20-byte public-key or script hash:

* **`D...` (Version byte `0x1e` / decimal `30`):** Standard Pay-to-Public-Key-Hash (**P2PKH**) single-signature addresses, typically 34 characters long.
* **`9...` or `A...` (Version byte `0x16` / decimal `22`):** Pay-to-Script-Hash (**P2SH**) addresses commonly used for multisignature wallets and custom spending scripts.

## How the 4-Byte Double-SHA256 Checksum Works

To prevent a single-character typo from silently sending Dogecoin to an unspendable address, Base58Check appends an error-detecting checksum at the end of every address:

1. Take the 21-byte payload (`1-byte version prefix + 20-byte hash160`).
2. Compute `SHA-256(SHA-256(payload))` (double SHA-256).
3. Append the first **4 bytes** of that digest to the 21-byte payload, forming a 25-byte buffer, and encode it in Base58.

Because changing even one character alters the decoded bytes and fails the 4-byte checksum comparison (with only a 1 in 2^32 chance of collision), compliant wallets reject mistyped addresses before broadcasting a transaction.

## Why Checking Only the First and Last Characters Is Unsafe

While Base58Check catches accidental typos, attackers sometimes execute **address-poisoning** attacks by sending dust transactions from lookalike addresses crafted to share the same starting and ending characters as a user's frequent contacts.

When copying an address from transaction history or a block explorer:

* Verify **all characters** (or check multiple middle characters), not just the `D...` prefix and final 4–6 characters.
* Use an offline address book or QR verification whenever sending larger amounts.

## Developer References

Developers building wallet integrations or CI sanity checks can inspect standalone Base58Check validation logic using the MIT-licensed C99 reference CLI ([allswap-cli-validator](https://github.com/1138014573/allswap-cli-validator)) or test mainnet prefix and checksum decoding interactively with an offline-capable [address format & checksum validator](https://allswap.io/tools/address-validator).
