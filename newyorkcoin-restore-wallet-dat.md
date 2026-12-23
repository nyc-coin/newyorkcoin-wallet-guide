![NewYorkCoin restore wallet.dat guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# How to Restore a NewYorkCoin Wallet from a wallet.dat Backup

Put a saved wallet file into a fresh v2.1.2 install and get your balance back.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> into a fresh data folder before you restore, so the restored file opens in the current client.

Restoring a NewYorkCoin wallet means placing a saved `wallet.dat` into the data folder of a fresh install and letting the chain sync. The keys in the file recreate your addresses and balance. Keep the original backup untouched, work on a copy, and never type a recovery phrase or private key into a website.

<!-- ARTICLE-BODY-BEGIN -->

## What you need before you start

You need the `wallet.dat` backup, the wallet password if the file was encrypted, and a computer you control with free space for the chain. Put the backup copy in a folder outside the wallet data folder so that you always keep an original.

The restore steps use only the wallet file. Ignore any website or chat that offers to restore a wallet from a recovery phrase. Anyone who asks you to type a phrase into a site is trying to take your funds.

## Find the original data folder path

If you still have the old computer or drive, check where the backup came from before you restore it. Our guide to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">NewYorkCoin wallet backup location</a> lists the default data folder and the `wallets` subfolder on each system, and shows how to confirm the folder in Settings.

Copy the whole old data folder to a second location first. That copy keeps the original backup and the old chain state together while you work on the new install.

## Restore wallet.dat into a fresh install

1. Install the current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a>.
2. Start the wallet once and let it create a fresh data folder, or pass `-datadir=<new folder>` at launch.
3. Close the wallet from File > Exit.
4. Open the new data folder and create the `wallets` folder if the wallet did not create it.
5. Copy your saved `wallet.dat` into `wallets`, replacing the empty file the wallet created there.
6. Start the wallet again and wait for the sync to reach the network height.

Do not copy the old chain data into the new data folder. A new chain sync from the 2014 genesis block is slower, but it removes a damaged index as a cause of failure.

## Wait for the sync and check the balance

At the start the balance can remain zero while the block index catches up. Watch the status bar until connections are above zero and the sync percentage reaches 100 percent. Then open the Transactions tab and compare the history with your records.

If the balance stays at zero after a full sync, read <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-balance-zero.md">NewYorkCoin wallet balance zero checks</a> before you change the file. The most common cause is a wallet that opened an empty file instead of your restored `wallet.dat`.

## Moving from an old wallet to v2.1.2

A 2014-era 1.x wallet file uses a data folder layout from the older client. Restore into the v2.1.2 client with a fresh data folder, then copy the old `wallet.dat` into `wallets`. The chain is the same NewYorkCoin chain, so the keys keep the same `R` addresses and balance.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-old-to-new-wallet.md">move an old wallet to the new wallet</a> covers the extra checks for a 1.x folder, including how to keep the old install offline until the new one is synced.

## Export a private key as an offline backup

The desktop wallet can print the private key of one of your own addresses. Open Help > Debug window > Console, then run `dumpprivkey <R address>` with an address from your Receive tab. The console shows the key on your own screen, and you write it on paper and store it offline.

This is an advanced backup option for a single address, not a replacement for the `wallet.dat` copy. Never type the exported key into a website, a chat, a form or a web tool; anyone who gets it can spend the coins at that address. On Windows, the same console is under Help > Debug window > Console.

## Recovery phrase safety

If you also have a recovery phrase for the wallet, keep it on paper and offline. This guide restores from `wallet.dat` and does not ask for the phrase. Never enter a recovery phrase or private key on a website, in a chat, in a form or in a pop-up that opened on its own.

## FAQ

### Where do I restore a wallet.dat backup on Mac?

Open the data folder at `~/Library/Application Support/NewYorkCoin`, create or open the `wallets` folder, and copy `wallet.dat` into it while the wallet is closed.

### Can I restore a NewYorkCoin wallet from a recovery phrase?

This guide uses the `wallet.dat` backup. Keep any recovery phrase on paper and offline, and type it only into the wallet window itself if the wallet offers that option. Never enter it on a website.

### What happens if I restore on a new computer?

The restoring wallet starts a new sync and shows the balance after it reaches the network height. Do not run the old and new wallets against the same data folder at the same time.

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
[Find the NewYorkCoin wallet backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md)
[Move an old wallet to the new wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-old-to-new-wallet.md)
[NewYorkCoin wallet balance zero checks](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-balance-zero.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
