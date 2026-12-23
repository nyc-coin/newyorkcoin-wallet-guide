![NewYorkCoin wallet zero balance guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Wallet Balance Zero: What to Check After a Reset

Why a restored or reset wallet can show no coins, and what to check first.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> before you judge a zero balance; an old client can stall before it reaches your coins.

A zero balance after a reset, reinstall or restore usually means the wallet is still syncing or it opened a new, empty `wallet.dat`. Your coins do not leave the chain because a local file changed. Check the sync state, confirm which wallet file is open, and restore the old `wallet.dat` if the wallet created a new one.

<!-- ARTICLE-BODY-BEGIN -->

## Check the sync state first

The balance stays at zero while the wallet is behind the network. Read the connection count and the sync percentage in the status bar. A fresh data folder starts again from the March 2014 genesis block, so the first sync takes a long time.

Use <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">NewYorkCoin wallet sync fixes</a> when the connection count is zero or the progress figure does not move. Let the sync reach the network height before you change the wallet file.

## Confirm which wallet file the client opened

A reset can move or replace the data folder, and the wallet then creates an empty `wallet.dat`. Open File > Open Wallet or the wallet selector to see which wallet is loaded. Then open Settings and compare the data folder path with the path you used before the reset.

Look for a `wallet.dat` file in the old folder or backups. Its date and size help you tell the old file from the new, empty one. Do not delete any data folder until you have a full copy of it.

## Bring the old wallet file back

Close the wallet and copy the current data folder to a safe place. Then follow the steps in <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-restore-wallet-dat.md">restore a NewYorkCoin wallet.dat backup</a>: install v2.1.2 with a fresh data folder, copy the old `wallet.dat` into the `wallets` folder with the wallet closed, and start it again.

If the old wallet was encrypted, enter the same password to unlock it. A wrong password does not delete the keys. Keep the old folder untouched until the restored wallet shows the expected balance.

Take the current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> when you restore. Old 1.x builds use the older data folder layout and can open the wrong file.

## When coins still do not appear after the sync

A synced wallet that still misses coins can be reading the wrong wallet file or an old backup taken before the coins arrived. Compare a recent receive address from your records with the addresses listed on the Receive tab.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-coins-not-showing-after-sync.md">NewYorkCoin coins not showing after sync</a> shows how to look up the incoming transaction on a block explorer and confirm the address that received it.

## Protect the wallet during recovery

Do not send a replacement payment from another wallet while you check. Do not type a recovery phrase or private key into a website that offers to recover a zero-balance wallet. No exchange, support agent or project member can restore coins from a website form.

Keep the passwords and phrases offline and separate from the `wallet.dat` copies. The security guide covers the rest of the checks after a restart or restore.

## FAQ

### Is my balance zero because the coins are gone?

Usually no. The wallet is syncing or it opened an empty wallet file. Check the sync state, confirm the wallet path, and restore the old `wallet.dat` if needed.

### I reset my computer. Where do I find the old wallet?

Look in your file backups for the `NewYorkCoin` data folder and copy the whole folder before you open anything. The `wallets` subfolder holds `wallet.dat`.

### How long after a restore does the balance show?

The balance appears after the restored wallet syncs to the network height. On a fresh data folder that takes a long time because the chain holds more than 13 million blocks.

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
[Fix NewYorkCoin wallet sync](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md)
[Restore a NewYorkCoin wallet.dat backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-restore-wallet-dat.md)
[NewYorkCoin coins not showing after sync](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-coins-not-showing-after-sync.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
