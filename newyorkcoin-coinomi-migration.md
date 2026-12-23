![NewYorkCoin Coinomi migration guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# Moving from Coinomi to the NewYorkCoin Core Wallet

How to get NYC out of Coinomi without a web tool or a recovery phrase form.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> and let it sync before you start the move from Coinomi.

Coinomi withdrew support for NewYorkCoin, so its NYC wallet can show "NYC Not Supported", fail restores or reject sends. The safe route is to move the coins into your own NewYorkCoin Core Wallet v2.1.2: either by an on-chain send when Coinomi still broadcasts it, or by exporting the Coinomi key and importing it into the core wallet that you control. Never use a web recovery tool.

<!-- ARTICLE-BODY-BEGIN -->

## Why Coinomi says NYC is not supported

Coinomi is a multi-coin wallet that relies on its own back-end per coin. When a coin is removed from that back-end, the app can keep showing the old balance while sends are rejected and restores fail with messages such as "Error (null)". The coins are still on the NewYorkCoin chain; they do not depend on the Coinomi app.

Some guides told users to paste a Coinomi recovery phrase into a web page that claimed to restore NYC. Do not do that. An online phrase form gives the operator every coin in the wallet, on every chain.

## Prepare the NewYorkCoin core wallet first

Start with a clean install of the desktop wallet for your system. The download page lists the three official files for Windows, macOS and Linux: <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-download.md">download the NewYorkCoin core wallet</a> and check the SHA-256 value before you run it.

Take the installer only from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a>. The release page lists the SHA-256 value of each file next to its name.

Start the wallet with a fresh data folder, let it create `wallet.dat`, and wait for the sync to reach the network height. A fresh wallet downloads the chain from the 2014 genesis block, which holds more than 13 million blocks, so start it before you touch Coinomi.

Create a backup of the new wallet before it receives coins. The guide to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md">NewYorkCoin wallet backup location</a> shows where `wallet.dat` lives and how to copy it with the wallet closed.

## Send NYC on-chain from Coinomi

When the Coinomi app still lets you send NYC, use a normal on-chain transfer. Open the new core wallet, go to the Receive tab, create a fresh address and copy it. The address starts with `R`.

In Coinomi, open the NYC wallet, choose Send, paste the `R` address, and send a small test amount first. Confirm that the transaction appears on a NewYorkCoin block explorer and that the core wallet shows the coins after the next block. Then send the rest.

Keep the fee at the wallet default. If the send is rejected by network rules, the fee is the first setting to check. A test amount tells you the route works before the whole balance goes through it.

## Sweep the Coinomi key when sending is blocked

When Coinomi blocks every NYC send, export the private key for the NYC wallet from Coinomi's own wallet settings and keep it offline on paper. Do not paste it into a website, a chat, a form or a third-party web tool.

On the computer that runs your synced core wallet, open Help > Debug window > Console. Run `importprivkey "<key>" "coinomi" true` with your exported key, then let the wallet rescan. The keys are imported into your own wallet file, and the coins appear at the Coinomi addresses after the rescan finishes.

From that point the core wallet spends those coins directly. Create a new address on the Receive tab, send the full balance to it, and confirm the new address shows the coins. Delete the imported key from any temporary note you kept, and store your paper copy offline.

## If you also run an old core wallet

Moving from a 1.x NewYorkCoin core wallet follows the same idea: keep the old folder untouched, install v2.1.2, and copy `wallet.dat` across while the new wallet is closed. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-old-to-new-wallet.md">move an old wallet to the new wallet</a> lists the exact steps and the checks after the first sync.

## FAQ

### Why does Coinomi say NYC is not supported?

Coinomi removed NewYorkCoin from its supported coin list and back-end. The old balance can still show in the app, but the app cannot send or restore the coin for you.

### How do I get my NYC out of Coinomi safely?

Send it on-chain to a synced NewYorkCoin Core Wallet address, or export the Coinomi private key for NYC and import it into the core wallet console on your own machine. Never use a web recovery page.

### Why does Coinomi restore fail with Error (null)?

The restore asks Coinomi's back-end to load the coin, and that service no longer supports NYC. The error comes from the app side, not from your coins on the chain.

### Can I import my Coinomi 12-word phrase into the core wallet?

The core wallet restores from `wallet.dat` and imported private keys. Keep the Coinomi phrase offline on paper and never type it into a website, chat or form.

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
[Find the NewYorkCoin wallet backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md)
[Move an old wallet to the new wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-old-to-new-wallet.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
