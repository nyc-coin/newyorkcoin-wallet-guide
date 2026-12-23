![NewYorkCoin wallet startup fix guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Wallet Won't Open: Fix the Splash Screen and Startup

What to check when the wallet shows a splash screen and never opens a window.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> to rule out an old client before you touch the data folder.

When the NewYorkCoin wallet shows a splash screen for ten to fifteen minutes and then closes, the program started and stopped before it drew the main window. Common causes are an old release, a damaged or incomplete data folder, a locked wallet file, or antivirus blocking the program. Keep the data folder untouched until you copy `wallet.dat` to a safe place.

<!-- ARTICLE-BODY-BEGIN -->

## What the splash screen delay means

On first start the wallet prepares the data folder, loads the block index and opens the wallet file. On a new install the splash screen can stay for a while. If it disappears without a window, the program wrote a message to `debug.log` in the data folder and then closed.

Read that log before you delete anything. Open the data folder, find `debug.log`, and look at the last lines. A message about a corrupt block index, a locked file or a permissions error points to the next step. Do not post a full log in public without removing any address or key first.

## Check the release and the startup

Open Task Manager on Windows or Activity Monitor on macOS and check whether a second wallet process is still running. Two wallets that point at the same data folder lock each other, and the second one closes. End the extra process from the system tool, then start the wallet again.

Install the current release from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a>. Old 1.x builds can stop on a damaged index or show a legacy alert window. If the new build opens, let it sync and do not restore anything.

If the window still closes, read <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-freezes.md">NewYorkCoin wallet freeze fixes</a> to learn how to tell a startup failure from a sync freeze. A freeze keeps the process alive; a startup failure ends it.

## Copy the data folder before any repair

Close the wallet and copy the whole data folder to an external drive. Keep the copy exactly as it is. Your coins are in `wallet.dat`, and the copy gives you a safe point to return to if the next steps fail.

Our guide to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">NewYorkCoin wallet backup location</a> shows the default data folder on each system, the `wallets` folder and the `wallet.dat` file you need to keep. Do not rename `wallet.dat` and do not edit it.

## Repair a damaged data folder

With the wallet closed and a copy safe, move the old data folder aside and start the wallet with a new, empty data folder. On Windows, rename the folder under `%APPDATA%\NewYorkCoin`. On macOS, rename the folder under `~/Library/Application Support/NewYorkCoin`. On Linux, rename `~/.newyorkcoin`.

If the wallet now opens, close it and copy your saved `wallet.dat` into the `wallets` folder of the new data folder. Start the wallet and wait for the sync. The chain will download again from the genesis block, so this takes time. If the old folder held a damaged block index, the new folder removes the cause.

## If the window opens with a zero balance

A wallet that opens with a zero balance may be reading a new, empty `wallet.dat` instead of your old one. Do not send any coins and do not delete the old folder. Read <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-balance-zero.md">NewYorkCoin wallet balance zero fixes</a> and compare the data folder path with the one shown in Settings.

If the wallet asks for a recovery phrase, type it only into the wallet window itself. Never enter a recovery phrase or private key on a website, in a chat, or in a pop-up that opened on its own.

## FAQ

### Why does the wallet close after the splash screen?

The most common causes are a second running wallet, an old release, a damaged block index or a blocked program. Read `debug.log`, confirm v2.1.2, and try a fresh data folder after copying the old one.

### Can I reinstall the wallet without losing my coins?

Yes, if you keep the data folder and `wallet.dat` intact. Uninstalling the program does not delete the data folder. Copy the folder to an external drive before you reinstall.

### Where is the wallet log file?

It is `debug.log` in the data folder the wallet uses. Open Settings to confirm which folder is active, or check the folder shown in the error window.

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
[Fix NewYorkCoin wallet sync](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-freezes.md)
[NewYorkCoin wallet balance zero fixes](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-balance-zero.md)
[Find the NewYorkCoin wallet backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
