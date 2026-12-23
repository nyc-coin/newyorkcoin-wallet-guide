![NewYorkCoin addnode peer guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Addnode and newyorkcoin.conf: Fix Peer Connections

Where the config file lives, which peers to add, and how to confirm connections.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> before you edit the configuration file; the v2.1.2 client reads the file the same way on every system.

When a NewYorkCoin wallet shows 0 connections or stale nodes, the peer list is often empty. `newyorkcoin.conf` sets the peers with `addnode` lines. Open the file in the data folder, add addresses published in the official repository, save, and restart the wallet.

<!-- ARTICLE-BODY-BEGIN -->

## Where newyorkcoin.conf lives

The wallet reads `newyorkcoin.conf` from the data folder. On Linux the default path is `~/.newyorkcoin/newyorkcoin.conf`. On Windows and macOS the file sits in the same data folder the wallet uses for the chain; open Settings to see that folder. If you started the wallet with `-datadir=<path>`, the file is in that custom folder.

Confirm the data folder before you edit anything. Our setup guide covers <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md">where the NewYorkCoin data folder is created</a> and how to choose a custom path. Stop the wallet before you change the file.

## Sample newyorkcoin.conf entries

The main repository README publishes active mainnet nodes. Add each address on its own `addnode` line:

```ini
addnode=24.52.248.184
addnode=37.59.20.42
addnode=66.70.182.1
addnode=85.19.25.38
```

These nodes are dated April 2026 in the README. The wallet accepts several `addnode` lines and tries them on startup. Keep the lines you already trust and add the ones that are missing. Never add an address from a forum post, a chat message or a screenshot; stale and hostile nodes are a known risk.

Ports are fixed by the network: peer-to-peer port 17020 on mainnet and RPC port 17021. You do not need to type a port next to an `addnode` address.

## Restart the wallet and confirm connections

Save `newyorkcoin.conf` as plain text with no extension, then start the wallet again. Wait a minute for the client to open the connections and check the connection count in the status bar.

For a detailed view, open Help > Debug window > Peers. The list shows each connected peer, its direction and the protocol version. A healthy connection shows protocol 70012. If the window is still at 0 connections, the full sequence in <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">NewYorkCoin wallet sync fixes</a> checks the release, the clock, the firewall and antivirus.

Install the current client from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> if the version report shows an older build. The old 1.x client used a different peer list and produced the "Alert key compromised" warning.

## When a full node is the better test

A full node runs the daemon `nycd` and the CLI `nyc-cli` without the desktop window. If the desktop wallet still cannot connect, run a node on a second machine or a headless server with the same `addnode` lines. If the node connects and the desktop wallet does not, the problem is local to the desktop, usually a firewall or antivirus block.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-full-node.md">run a NewYorkCoin full node</a> lists the binaries, the config file and the commands that show peer connections and block height.

## Keep the list current

Peer addresses change over time. Check the date of the node list in the official repository when the wallet has been offline for months, and update your file from that source only. A wallet with a correct release and a current peer list connects on its own; you do not need extra addon tools.

## FAQ

### Why does my old wallet show 0 connections and stale nodes?

Old clients carry an outdated peer list. Install v2.1.2 and add the current `addnode` entries from the repository README to `newyorkcoin.conf`.

### Where is the newyorkcoin.conf file on Windows?

It is in the NewYorkCoin data folder, normally `%APPDATA%\NewYorkCoin\newyorkcoin.conf`. Open Settings in the wallet to confirm the folder in use.

### Does addnode replace the wallet's peer discovery?

No. `addnode` adds extra peers to try. DNS-based discovery is a separate setting, and the README lists the current state of DNS seeds.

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
[Run a NewYorkCoin full node](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-full-node.md)
[Set up the NewYorkCoin core wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
