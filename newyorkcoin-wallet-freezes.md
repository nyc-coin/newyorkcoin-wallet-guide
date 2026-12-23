![NewYorkCoin wallet freeze fix guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Wallet Freezes During Sync: Causes and Fixes

How to tell a slow first sync from a frozen window and restart safely.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Use the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> for a fresh sync; the v2.1.2 client includes the current chain parameters and GUI fixes.

The NewYorkCoin Qt wallet can look frozen while it validates the first blocks of the chain. A long first sync moves a large amount of data, and the window may stop repainting for several seconds at a time. Tell a freeze from a slow sync by checking whether the process is still working, then restart the wallet only after you copy the data folder.

<!-- ARTICLE-BODY-BEGIN -->

## Why the Qt wallet freezes during the first sync

The first sync downloads and checks more than 13 million blocks, starting from the March 2014 genesis block. The wallet writes the block index and the chain state to disk at the same time, and the desktop window waits on that work. A slow disk, low free space or a security scan that reads every new file makes the pauses longer.

Freezes are common on the first sync and around a rescan. A wallet that has finished its sync usually reacts at once. Write down the time, the sync percentage and the number of connections when the pause happens, so you can tell a freeze from a crash.

## Separate a freeze from a slow sync

Wait at least five minutes before you act. Watch the clock in the status bar and open the data folder: if the folder size keeps growing, the wallet is still syncing. On Windows, open Task Manager and check that the wallet process uses CPU and disk. On macOS, check Activity Monitor for the same signs.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">fix NewYorkCoin wallet sync</a> starts with the same numbers: connections, block height and progress. A freeze with progress is a performance problem. A freeze with no progress and 0 connections is a connection problem.

Check free disk space first. The full chain needs a large folder, and a drive that is almost full slows every write. Close other large programs and keep the computer awake until the sync ends. Do not run the sync on a battery that will sleep.

## Confirm the release and data folder

Open Help > Debug window > Information and read the version. The current release is v2.1.2. Install it from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> if the window shows an older build, and choose a fresh data folder for the new client.

If the wallet used a custom folder, check that the folder sits on a local drive and not in a cloud-synced directory. Cloud sync tools lock files while the wallet writes, which causes repeated stalls and, in the worst case, a corrupt block index.

## Safe steps before you restart

Close the wallet from File > Exit, or use the close button, and wait until the process ends. If the window does not respond, end the wallet process from Task Manager or Activity Monitor only after you copy the whole data folder to a second location.

Copy the data folder with the wallet closed. That copy contains `wallet.dat` and the chain data. Our guide to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">NewYorkCoin wallet backup location</a> shows where `wallet.dat` sits and which copy you need if a restart goes wrong.

Start the wallet again. It reads its block index and continues from the last saved block. If the window opens and stays responsive, let the sync finish. If the freeze repeats at the same block, start the wallet with a new empty data folder and restore your `wallet.dat` into it, as described in the restore guide.

## When the window never opens

A wallet that shows the splash screen for ten to fifteen minutes and then disappears has a startup problem rather than a sync freeze. Read <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-wont-open.md">NewYorkCoin wallet won't open fixes</a> for the startup checks, then return here if the window opens but stalls during sync.

Do not delete the data folder and do not reinstall over it before you have a copy of `wallet.dat`. A reinstall keeps your coins safe only when the wallet file is intact.

## FAQ

### Why does the NewYorkCoin Qt wallet freeze during initial sync?

The GUI waits on block validation and disk writes. Keep free space on the drive, close other heavy programs, and keep the machine awake. The window usually recovers when the batch of blocks is saved.

### Is a freeze a sign that my coins are lost?

No. A fresh wallet shows the balance only after the sync finishes. Freeze symptoms come from the first sync and do not change the wallet file.

### Should I turn off antivirus to stop the freezes?

No. Antivirus can make the first sync slower, but switching it off removes a real protection. Verify the release file instead, and read the antivirus guide if the tool blocks the wallet.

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
[NewYorkCoin wallet won't open fixes](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-wont-open.md)
[Find the NewYorkCoin wallet backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
