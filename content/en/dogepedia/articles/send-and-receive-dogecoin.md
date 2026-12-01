+++
title = "How do I send and receive Dogecoin?"
date = "2021-10-22"
type = "article"

[ author ]
  name = "Dogecoin"
+++

Sending and receiving Dogecoin is very easy to do. Whether you intend to send or receive Dogecoin, in both cases you will need a [wallet](/dogepedia/articles/how-do-i-get-a-wallet).

When sending Dogecoin from your wallet you will need to input a destination wallet address. This is a unique alphanumeric identifier that looks a bit like gibberish! Rest assured, though, a wallet address is certainly *not* gibberish – but specifies a unique destination on the Dogecoin blockchain to which Dogecoin can be sent and stored.  

![image info](/assets/images/dogepedia/2.png)
A lot of wallets also provide a QR code in which the destination wallet’s address is embedded into the QR code. When sending Dogecoin, it is simply a matter of scanning the QR code — or inputting the alphanumeric wallet address — entering the amount of Doge you wish to send, and then clicking ‘send’ or ‘transfer’, dependent on your wallet provider.  

If receiving Dogecoin, you will need to supply the sender with your Dogecoin wallet address and/or the QR code for your wallet.  

### Recognizing Valid Dogecoin Address Prefixes (Base58Check)

Mainnet Dogecoin addresses use **Base58Check** encoding with an embedded 4-byte double-SHA256 checksum, which catches typos before a transaction is broadcast:

- **`D` addresses (P2PKH)**: Standard single-signature addresses begin with **`D`** (version byte `0x1e` / `30`, typically 34 Base58 characters).
- **`A` or `9` addresses (P2SH)**: Pay-to-Script-Hash and multisig addresses begin with **`A`** or **`9`** (version byte `0x16` / `22`, 34 Base58 characters).

Because Base58 omits visually ambiguous characters (`0`, `O`, `I`, `l`), verifying both the prefix and the full address—either in your wallet or using an offline/open-source Base58Check validator such as [AllSwap's MIT-licensed address validator](https://allswap.io/tools/address-validator)—helps prevent accidental sends and lookalike address-poisoning errors.

One of the (many) great things about Dogecoin is that the transaction speed is significantly quicker than other cryptocurrencies – so you won't have long to wait until the transfer is confirmed. The fees to transfer are also extremely low in comparison with other cryptocurrencies. So, what are you waiting for? Send someone some Doge!
