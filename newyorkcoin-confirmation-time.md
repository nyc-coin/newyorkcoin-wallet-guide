![NewYorkCoin confirmation time guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Confirmation Time: How Long a Transaction Takes

Block targets, confirmations and what delays a NewYorkCoin payment.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Broadcast from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> so your payment carries the current fee and protocol rules.

NewYorkCoin targets one block every 30 seconds, so a transaction with a normal fee usually gets its first confirmation within a block or a few. The chain retargets difficulty every block with Kimoto Gravity Well, and a swing in total hashrate can stretch the gap between blocks. For a large payment, wait for several confirmations.

<!-- ARTICLE-BODY-BEGIN -->

## How fast are NewYorkCoin transactions

The network targets 30-second blocks. A wallet broadcasts a signed transaction to its peers, and miners include it in the next block they find. One block gives the transaction its first confirmation.

That target is an average. A period with lower total scrypt hashrate produces longer gaps between blocks, and a busy mempool adds waiting time before the next block. The 30-second figure describes block production, not a deadline for any single payment.

Send from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> for the current relay rules. The wallet shows each transaction in the Transactions tab with its confirmation count.

## How many confirmations to wait for

For small amounts, one confirmation is common. For a large payment, or a sale where you hand over goods at once, wait for six confirmations. Exchanges set their own confirmation count for deposits, so check the venue page before you send.

A transaction with zero confirmations sits in the mempool. It can still be replaced or dropped before a miner includes it, so zero-confirmation acceptance carries risk. The seller or buyer decides how much risk to take; the network does not enforce a confirmation rule. For a sale, write the confirmation policy down before the first customer.

## What delays a NewYorkCoin payment

A fee below the relay minimum, a large transaction, a busy mempool or a wallet that is not connected can each delay a payment. The fee field in the Send dialog controls priority: a standard fee moves with the next blocks, and a very low fee can sit unconfirmed.

Coin selection matters too. A wallet that spends many small incoming outputs creates a larger transaction and needs a larger fee. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-fee.md">NewYorkCoin fees and the zero-fee claim</a> shows how to read the fee and check what a real transaction paid.

## Watch the payment on a block explorer

Copy the transaction ID from the wallet and open it on a block explorer. The explorer shows whether the transaction is in the mempool, which block included it and how many confirmations it has. Compare the output address and amount with your records.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">use a NewYorkCoin block explorer</a> explains each field on the transaction page. If the explorer lists the transaction and the wallet still shows 0 confirmations, the wallet is behind the chain; sync the client before you worry.

When the explorer does not list the transaction at all, the wallet did not relay it. Read <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-cannot-send.md">NewYorkCoin cannot send fixes</a> before you send a replacement payment.

## FAQ

### How long does a NewYorkCoin transaction take?

The chain targets 30-second blocks, so the first confirmation usually arrives within a block or a few. Hashrate changes and mempool congestion can make the wait longer.

### How fast is a NewYorkCoin send?

A send appears as unconfirmed as soon as peers receive it. Confirmation depends on the next block, not on the wallet.

### Why is my transaction unconfirmed after an hour?

Check the transaction ID on a block explorer. A low fee, a busy mempool or a wallet with 0 connections can each delay confirmation.

### Are zero-confirmation payments safe?

They carry risk. A payment with no confirmation can still be replaced or dropped. For larger amounts, wait for confirmations set by the receiver.

<!-- ARTICLE-BODY-END -->

## How to install NewYorkCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe">NewYorkCoin-core-wallet-v2.1.2-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `e0acd97ae2baeb5f9eca95f6b85b17709fc169c339503dd9e1ff52103ef4e6aa`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg">NewYorkCoin-core-wallet-v2.1.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `656f8525b925f762f585f25af4011f231e4fd3c3a10601850d0d7adb9ce973b9`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip && unzip -o app.zip && chmod +x newyorkcoin-qt && ./newyorkcoin-qt
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip">NewYorkCoin-core-wallet-v2.1.2-linux.zip</a>.
2. Extract the archive.
3. Run `newyorkcoin-qt`.

Check the download: run the command below and compare the result with `5dd3691e4c29e8d5fb4d51aeeb7dacd4cb9831f75a405bc336f67d70a19280e1`.

```bash
sha256sum app.zip
```


## Related guides
[NewYorkCoin cannot send fixes](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-cannot-send.md)
[Use a NewYorkCoin block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md)
[NewYorkCoin fees and the zero-fee claim](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-fee.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
