![NewYorkCoin wallet setup guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# How to Set Up the NewYorkCoin Core Wallet After Download

First launch, data folder, first sync and the first backup in order.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Start from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin wallet release</a> so the setup steps match the version you run.

Setting up the NewYorkCoin core wallet takes a few minutes, then the clock starts on the first sync. The wallet downloads the chain from March 2014, so keep the computer awake and connected until the sync reaches the network height. Make your first backup before you send or receive coins.

<!-- ARTICLE-BODY-BEGIN -->

## Before the first launch

Install only a file whose SHA-256 value matches the release page. If you have not installed the wallet yet, start with the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-download.md">NewYorkCoin wallet download page</a> and follow it back to this guide.

You need a computer you control, enough free disk space for the chain, and a stable internet connection. Do not set up a wallet on a shared computer or in a cloud-synced folder. Cloud tools can lock or rewrite files while the wallet runs.

## Open the wallet and choose a data folder

Start the wallet from the Start menu or Applications folder. On first launch the window opens a data folder for the chain and the wallet file. To use a custom folder, relaunch the wallet with the start option `-datadir=<path>`, where `<path>` is an empty folder you created for this wallet.

Use a fresh folder for the v2.1.2 wallet and do not copy files from an older installation into it. A clean folder makes the first sync easier to diagnose and keeps old wallet files separate. The default folders are `%APPDATA%\NewYorkCoin` on Windows, `~/Library/Application Support/NewYorkCoin` on macOS and `~/.newyorkcoin` on Linux.

The wallet file is `wallet.dat`. Current builds keep it in the `wallets` folder inside the data folder. The settings screen shows the data folder in use, so confirm the path rather than assuming a default.

## Wait for the first sync to finish

The status bar shows connections and a sync progress figure. A fresh wallet downloads the whole chain, which currently holds more than 13 million blocks at 30-second targets. Read the connection count and the block height before you change anything.

The current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> connects to peers on port 17020 and starts validating blocks from the 2014 genesis block. Keep the machine awake, keep the connection open, and let the progress figure move.

When the count stays at zero, use <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">NewYorkCoin wallet sync fixes</a> to check the release, the peer list and your firewall.

## Check the balance after the sync

When the sync reaches the network height, open the Transactions tab and confirm the history. Coins sent to your address while the wallet was syncing appear only after it catches up. Do not send a second payment because the first balance is still missing.

Create the first receiving address on the Receive tab and compare it with the address you will share. NewYorkCoin legacy addresses start with `R`. A payment request also uses the `newyorkcoin:` URI scheme.

## Back up the wallet before you send coins

Close the wallet, then use File > Backup wallet to save a dated copy of `wallet.dat` to an external drive. Keep a second copy somewhere safe and offline. A backup must be made from a closed wallet, because a file copied while the wallet writes can be incomplete.

The guide to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">NewYorkCoin wallet backup location</a> shows where the file lives on each system and how to test that the copy opens. Do this before the first transfer, not after.

## FAQ

### How long does the first sync take?

It depends on your disk, CPU, network and peers. The chain holds more than 13 million blocks, so plan for a long first sync. The progress figure should move over time; a figure that never moves needs the sync checks.

### Do I need to write down a recovery phrase?

Back up `wallet.dat` and keep the file offline. When the wallet presents a recovery phrase during setup, write it on paper and store it offline. Never type a recovery phrase or private key into a website, a chat or a form. No one from the project will ask for it.

### Can I reuse a data folder from an old wallet?

Use a fresh data folder for the new wallet. To bring old coins across, keep the old folder untouched first, then follow the migration steps in the wallet guides.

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
[NewYorkCoin wallet download page](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-download.md)
[Fix NewYorkCoin wallet sync](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md)
[Find the NewYorkCoin wallet backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md)
[Get the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
