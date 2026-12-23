![NewYorkCoin wallet sync fix guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Wallet Not Syncing: Fix 0 Connections and Stuck Sync

What the progress screen shows and the checks that get the wallet moving.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Update to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">latest NewYorkCoin release</a> before you change sync settings; an old client can stall on the current network.

A NewYorkCoin wallet that is not syncing shows one of four signs: 0 active connections, a progress figure that does not move, a frozen window, or a balance that does not match your records. Each sign has its own cause, so note what you see before you change anything. Start with the release version, then check peers, the data folder and your firewall.

<!-- ARTICLE-BODY-BEGIN -->

## What the sync screen tells you

Open the wallet status bar and read two numbers: active connections and the blocks remaining or the sync percentage. A healthy first sync shows a rising connection count and a progress figure that moves, even slowly. A wallet at 0 connections cannot reach any peer. A wallet with connections but no progress is still validating a large chain.

The chain holds more than 13 million blocks and began in March 2014. A fresh v2.1.2 wallet downloads and verifies all of it, so a long first sync is expected. Stop waiting only when the progress figure has not moved for several hours and the connection count is zero or fixed.

## Check the release version first

Open Help > Debug window > Information and read the wallet version. The current release is v2.1.2. An old 1.x wallet can connect to stale peers or show the legacy alert warning, so do not repair it in place.

Close the old wallet, copy its data folder to a safe place, and install the current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a>. A current client uses protocol 70012 and peer-to-peer port 17020, which matches the live network.

## Fix peers with newyorkcoin.conf

If the connection count stays at zero, the peer list is the next check. The configuration file is `newyorkcoin.conf` inside the data folder: `~/.newyorkcoin/newyorkcoin.conf` on Linux and a matching path under the application folder on Windows and macOS.

The main repository README lists active mainnet nodes as `addnode` entries. Open the file, add the lines that are missing, save, and restart the wallet. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-addnode-peers.md">add working peers in newyorkcoin.conf</a> gives a sample file and shows how to confirm the connections after the restart.

Do not paste peer addresses from a forum post or a chat. Use the addresses published in the official repository, and check the date of the list.

## Check the clock, the firewall and antivirus

A wrong system clock can break validation on any blockchain, so set the date and time to update automatically. Next, check that your firewall allows the wallet to make outgoing connections on port 17020. Some antivirus tools block wallet traffic without a clear warning; check the antivirus log for the wallet file.

Do not switch off antivirus. Verify the download again, then read the guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-antivirus.md">why antivirus flags the NewYorkCoin wallet</a> if the log shows a block on the wallet process.

## Handle freezes and the legacy alert

If the window freezes during the initial sync, the chain validation is still running. Read <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-freezes.md">NewYorkCoin wallet freeze fixes</a> before you close the program, and make a copy of the data folder first.

If the wallet shows "URGENT: Alert key compromised, upgrade required", the message comes from the legacy alert system in the old client. The <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-alert-key-compromised.md">alert key compromised message guide</a> explains what it means and why the current v2.1.2 build replaces the old client. Do not follow any link in an alert window.

## When the sync stalls after a restart

Close the wallet, copy the whole data folder to a second location, then move the folder aside and start a fresh sync in a new data folder. Only do this when the wallet holds no coins yet, or when you have a tested backup of `wallet.dat`. A second sync from a clean folder separates a data problem from a network problem.

## FAQ

### Why does my wallet show 0 active connections?

The wallet cannot reach any peer. Check the release version, the `addnode` entries, your clock, the firewall and antivirus, in that order.

### How long does the first sync take?

Plan for many hours or longer on a fresh install. The chain holds more than 13 million blocks. Watch the progress figure; if it moves, let it run.

### Why does the Mac wallet take days to sync?

A Mac that sleeps, a slow disk or a firewall block each add time. Keep the machine awake and connected, and follow the same checks as on Windows and Linux.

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
[Add working peers in newyorkcoin.conf](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-addnode-peers.md)
[NewYorkCoin wallet freeze fixes](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-freezes.md)
[What the alert key compromised message means](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-alert-key-compromised.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
