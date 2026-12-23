![NewYorkCoin old wallet to new wallet guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# How to Move from an Old NewYorkCoin Wallet to the New Wallet

A safe migration path from a 1.x wallet or a 2014 wallet.dat to v2.1.2.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> as the destination client before you move the old wallet file.

An old NewYorkCoin 1.x wallet can move to the v2.1.2 client because both run on the same NewYorkCoin chain. The keys in `wallet.dat` recreate your addresses and balance in the new client. Keep the old data folder untouched, work from a copy, and let the new client finish its sync before you stop using the old one.

<!-- ARTICLE-BODY-BEGIN -->

## Before you touch the old wallet

Close the old wallet completely and copy its whole data folder to an external drive. Make a second copy in another place. The old folder holds `wallet.dat` and the old chain state; the second copy protects against a drive problem during the move.

Find the old data folder first. Our guide to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">NewYorkCoin wallet backup location</a> lists the default folders and shows how to read the path in Settings. The wallet file sits in the `wallets` subfolder on current builds and in the data folder root on some 1.x installs.

If the old wallet was encrypted, confirm you know the password before you start. The password unlocks the restored wallet after the move.

## Install v2.1.2 with a new data folder

Download the current client for your system from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and check its SHA-256 value. Install it and start it once with a fresh, empty data folder. Pass `-datadir=<new folder>` at launch if you want the folder in a custom path.

Do not point v2.1.2 at the old data folder for the first start. A fresh folder gives the new client a clean block index and separates the old chain state from the new one. The new client is forked from Litecoin Core v0.21.4 and uses protocol 70012 with peer-to-peer port 17020.

## Bring the old wallet.dat across

1. Close the new wallet from File > Exit.
2. Open the new data folder and the `wallets` subfolder.
3. Copy the old `wallet.dat` into `wallets`, replacing the empty file the new wallet created.
4. Start v2.1.2 and wait for the sync.

Do not copy the old `database` folder, the old `blocks` folder or the old `chainstate` folder. The new client rebuilds the chain from the blocks and validates it on its own. Only the wallet file carries your keys.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-restore-wallet-dat.md">restore a NewYorkCoin wallet.dat backup</a> gives the full restore order and a test step for the copy.

## Check the balance and retire the old wallet

After the new wallet starts, read the connection count and the sync percentage. A fresh sync from the 2014 genesis block takes a long time because the chain holds more than 13 million blocks. Let it finish before you judge the balance.

When the sync completes, compare the addresses and the transaction history with the old wallet. If the connection count stays at zero, use <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">NewYorkCoin wallet sync fixes</a> to check the peer list and the firewall. If the balance stays at zero, confirm that the client opened the restored wallet file.

Keep the old install and its backup offline for at least one full sync cycle. Do not run the old and new wallets against the same data folder at the same time; two processes on one wallet file can lock each other out.

## Moving from a third-party wallet

Coinomi and other third-party wallets do not use the NewYorkCoin core data folder. Moving coins out of them follows a different route that never needs a recovery phrase on a website. The separate Coinomi migration guide in this hub covers the export steps and the checks for a rejected send.

## FAQ

### Can I open an old 1.x wallet.dat in v2.1.2?

Yes. Copy the old `wallet.dat` into the `wallets` folder of a fresh v2.1.2 data folder while the new wallet is closed, then start it and let the sync finish.

### Do I need to send a transaction to move my coins?

No. The keys move with `wallet.dat`, so the same addresses and balance open in the new client. A transaction only costs a fee and adds risk.

### What about the old "Alert key compromised" warning?

That warning comes from the old 1.x alert system. The v2.1.2 client replaces that codebase, so the message stops after the move.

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
[Restore a NewYorkCoin wallet.dat backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-restore-wallet-dat.md)
[Find the NewYorkCoin wallet backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md)
[Fix NewYorkCoin wallet sync](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md)
[Move from Coinomi to the NewYorkCoin core wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-coinomi-migration.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
