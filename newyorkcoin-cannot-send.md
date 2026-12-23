![NewYorkCoin send error fix guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Cannot Send: Fix Send Errors and Stuck Transactions

Read the error, check sync and fee, then get the payment moving again.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Retry from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> after you install it; an old 1.x client can fail at the send step on the current network.

A send fails for one of four reasons: the wallet is not synced, the coins are not confirmed yet, the fee is too low, or the wallet is locked or the address is wrong. Read the exact message on screen, fix that cause, and send once. Do not send a second payment while the first one is still unconfirmed.

<!-- ARTICLE-BODY-BEGIN -->

## Read the send error first

The Send tab shows a message under the amount fields when a send fails. "Insufficient funds" means the wallet counts only confirmed coins that are not already spent. "Transaction creation failed" points to a locked wallet, a fee below the minimum or a dust amount below the network limit. "Invalid address" means the address failed the checksum.

Write the message down. Each message points to one of the sections below, so you do not need to change several things at once.

Install the current client from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> if Help > Debug window > Information shows 1.x. Old builds use different fee rules and peer lists.

## Check that the wallet is synced

Open the status bar and confirm that the sync percentage has reached 100 percent and the connection count is above zero. A wallet that is behind the chain can spend only the coins it has already validated, so recent incoming payments do not count.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">NewYorkCoin wallet sync fixes</a> lists the checks for 0 connections and a stalled sync. Let the wallet catch up, then try the send again.

## Check the balance, the amount and the fee

Coins with zero confirmations can be spent only when the transaction that paid them allows it, and the Send tab may show a smaller spendable balance than the total. Open the Transactions tab and confirm that the incoming payment has at least one confirmation.

Then compare your amount with the network fee. The wallet shows the fee field in the Send dialog. A fee that is too low, or a very small output, makes the node reject the transaction.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-fee.md">NewYorkCoin fees and the zero-fee claim</a> explains how the fee is set and how to check the fee on a real transaction. Do not assume a zero fee; set the fee the wallet suggests.

## Fix a locked wallet or a wrong address

An encrypted wallet asks for its passphrase when you send. Enter the passphrase in the wallet dialog only. If you do not know it, stop; the wallet file is still safe and a wrong passphrase does not destroy anything.

NewYorkCoin legacy addresses start with `R`. The wallet also handles bech32 addresses with the `nyc` prefix. Copy the full address from the buyer or exchange and check the first and last characters before you click Send. A single wrong character can send the coins to an address that no one owns.

## When the transaction is stuck or missing

A transaction that appears in the Transactions tab with 0 confirmations is broadcast but not yet mined. Leave it alone and let the network confirm it. If the transaction does not appear at all, the node did not broadcast it; restart the wallet, check connections, and send again once.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md">NewYorkCoin confirmation time</a> explains how long a transaction takes and what delays it. Open the transaction details, copy the transaction ID, and check it on a block explorer before you retry.

## FAQ

### Why can't I send my NYC to another address?

Read the error on the Send tab. The usual causes are a sync that is not finished, unconfirmed coins, a low fee, a locked wallet or a wrong address.

### What does "Insufficient funds" mean when I see a balance?

The wallet counts only confirmed coins that are not already spent, minus the fee. Wait for incoming payments to confirm, then try again.

### My transaction is stuck at 0 confirmations. What now?

Leave it in the Transactions tab and check the transaction ID on a block explorer. A low fee can delay a transaction when the network is busy. Do not send a replacement payment until you know the first one is not in any block.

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
[NewYorkCoin confirmation time explained](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md)
[NewYorkCoin fees and the zero-fee claim](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-fee.md)
[Fix NewYorkCoin wallet sync](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
