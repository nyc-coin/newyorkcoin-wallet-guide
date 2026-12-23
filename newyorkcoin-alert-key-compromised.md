![NewYorkCoin alert key compromised guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Alert Key Compromised, Upgrade Required: What It Means

Why old wallets show the urgent warning and which client replaces it.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Move to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> to leave the legacy alert system behind.

The message "URGENT: Alert key compromised, upgrade required" is a network alert from the old 1.x NewYorkCoin codebase. It does not mean that the keys in your wallet file leaked. It tells you that the client is running old code with an old alert system. The current NewYorkCoin Core Wallet v2.1.2 replaces that codebase, so the fix is to back up your wallet and move to the current release.

<!-- ARTICLE-BODY-BEGIN -->

## What the message actually is

Bitcoin Core and Litecoin Core once carried a signed alert system. A holder of the alert key could send a message to every connected wallet, and the wallet showed it as a pop-up. NewYorkCoin 1.x inherited that system in 2014.

The alert key was a network-wide key, not a key from your wallet. When it was retired or lost control of, an old client kept showing the last signed alert. The warning text "upgrade required" refers to the client software, not to your private keys.

Do not click any link inside an alert window and do not download software from it. Close the window and check the official source instead.

## Why it appears on an old wallet

The alert lives in the 1.x client, so the window keeps showing it on each start, even after a fresh download of the old file. Old 1.x builds also use a source base from the Bitcoin Core 0.10 era, long before current peer and signature rules.

The <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-github.md">NewYorkCoin official GitHub repository</a> holds the current source code and the release list. Compare the version in Help > Debug window > Information with the version on the release page. If the window shows 1.x, the wallet is old.

## Move to the v2.1.2 client

Close the old wallet and copy its data folder to an external drive. You need the copy in case the upgrade is interrupted. The guide to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">NewYorkCoin wallet backup location</a> shows where the wallet file sits on each system.

Download the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> for your system, check its SHA-256 value, and install it. On the first start, point the new wallet at a fresh data folder, then copy your old `wallet.dat` into the `wallets` folder while the wallet is closed. The restore guide gives the full step order.

The v2.1.2 client is a full-node wallet forked from Litecoin Core v0.21.4. It keeps the NewYorkCoin chain parameters, the `R` address prefix and the 30-second block target, and it removes the legacy alert window from normal use.

## Check the chain and the wallet after the upgrade

When the new window opens, read the connection count and the sync progress. A fresh data folder starts a new sync from the 2014 genesis block, so let it run. If the status bar stays at 0 connections, use <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">NewYorkCoin wallet sync fixes</a> to check the peer list and the firewall.

After the upgrade, confirm the balance and recent transactions. If the size of your old wallet file is intact and the password is correct, the same addresses and keys open in v2.1.2. The guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md">keep the NewYorkCoin wallet safe</a> lists the checks that matter after a client change: verify the download, keep `wallet.dat` offline, and never share a recovery phrase or private key.

## FAQ

### Can I hide the "Alert key compromised" warning?

The warning comes from the old alert system. v2.1.2 does not show it on normal start, so the reliable way to remove it is to move to the current release.

### Does the warning mean my private keys leaked?

No. The alert was a signed message sent to the whole network, not a report about your wallet file. Still verify your download and check the address balances after the upgrade.

### The new wallet still shows the message. What now?

Check Help > Debug window > Information. If the version is still 1.x, the old program is running. Close it, confirm the v2.1.2 installer finished, and start the new program from its own shortcut.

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
[NewYorkCoin official GitHub repository](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-official-github.md)
[Keep the NewYorkCoin wallet safe](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
