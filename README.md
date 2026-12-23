![NewYorkCoin wallet guides](assets/newyorkcoin-wallet-guide-hub-banner.png)

# NewYorkCoin Wallet Guides: Setup, Sync, Backup and Recovery

Step-by-step guides for the official NewYorkCoin Core Wallet v2.1.2.

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


> Sixteen practical guides that take a NewYorkCoin wallet from download to first payment, and fix it when something breaks.

## What these NewYorkCoin wallet guides cover

The NewYorkCoin Core Wallet is a full-node desktop wallet for the NewYorkCoin (NYC) network, forked from Litecoin Core v0.21.4 and published under the MIT License. This repository collects the walkthroughs that go with it: how to pick the right v2.1.2 file, check its SHA-256 value, choose a data folder and let the first sync finish.

The guides then cover the tasks that follow. You will find the peer settings in `newyorkcoin.conf`, the backup and restore steps for `wallet.dat`, the way to move a 2014-era wallet or a Coinomi balance into v2.1.2, and the checks to run when a send fails or a payment takes time to confirm. Each guide starts with a short answer, then the steps, then the next action. The download page and the checksums stay on the release page of the main repository, and every guide links back there for the current build.

## Wallet guides by task

### Install and first run

- [NewYorkCoin Wallet Download: Windows, macOS and Linux Builds](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-download.md) - pick the v2.1.2 file for your system, check its hash and run the installer.
- [How to Set Up the NewYorkCoin Core Wallet After Download](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md) - choose a data folder, wait for the first sync and make the first backup.

### Sync and connections

- [NewYorkCoin Wallet Not Syncing: Fix 0 Connections and Stuck Sync](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md) - read the status bar, then check the release, peers, clock and firewall in order.
- [NewYorkCoin Addnode and newyorkcoin.conf: Fix Peer Connections](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-addnode-peers.md) - add the repository peer lines, restart the client and confirm the connections.
- [NewYorkCoin Wallet Freezes During Sync: Causes and Fixes](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-freezes.md) - tell a slow first sync from a frozen window and restart without losing data.
- [NewYorkCoin Wallet Won't Open: Fix the Splash Screen and Startup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-wont-open.md) - read the log, clear a second running wallet and repair a damaged data folder.
- [NewYorkCoin Alert Key Compromised, Upgrade Required: What It Means](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-alert-key-compromised.md) - what the legacy warning is and why v2.1.2 replaces the old client.

### Backup, restore and migration

- [NewYorkCoin Wallet Backup Location: Find and Copy wallet.dat](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-backup-location.md) - where wallet.dat lives on each system and how to copy and test it.
- [How to Restore a NewYorkCoin Wallet from a wallet.dat Backup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-restore-wallet-dat.md) - put a saved file into a fresh install and check the balance after the sync.
- [NewYorkCoin Wallet Balance Zero: What to Check After a Reset](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-balance-zero.md) - confirm the sync state and the wallet file before you change anything.
- [NewYorkCoin Coins Not Showing After Sync: What to Check](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-coins-not-showing-after-sync.md) - trace a missing payment on a block explorer and the right wallet file.
- [How to Move from an Old NewYorkCoin Wallet to the New Wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-old-to-new-wallet.md) - bring a 2014-era wallet.dat into v2.1.2 with a clean data folder.
- [Moving from Coinomi to the NewYorkCoin Core Wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-coinomi-migration.md) - move NYC out of Coinomi without a web tool or a phrase form.

### Sending, fees and payments

- [NewYorkCoin Cannot Send: Fix Send Errors and Stuck Transactions](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-cannot-send.md) - read the send error, check sync, balance and fee, and handle a stuck payment.
- [NewYorkCoin Confirmation Time: How Long a Transaction Takes](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md) - 30-second blocks, confirmation counts and the causes of delay.
- [How to Accept NewYorkCoin Payments: A Merchant Checklist](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-accept-payments.md) - request a fresh address per sale, set a confirmation policy and keep records.

## Common wallet problems and where to start

| Symptom | Start with |
| --- | --- |
| 0 connections or progress that never moves | [Fix wallet sync](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md) |
| Window frozen during the first sync | [Fix wallet freezes](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-freezes.md) |
| Splash screen closes with no window | [Fix wallet startup](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-wont-open.md) |
| Zero balance after a reset or restore | [Check a zero balance](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-balance-zero.md) |
| Send fails or stays unconfirmed | [Fix a failed send](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-cannot-send.md) |
| Payment missing after the sync | [Find missing coins](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-coins-not-showing-after-sync.md) |
| Old wallet shows the urgent alert | [Alert key compromised explained](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-alert-key-compromised.md) |
| Coins stuck in Coinomi | [Move from Coinomi](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-coinomi-migration.md) |

The first fix for every problem is the same: install the current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin release page</a> and start from a fresh data folder after you copy `wallet.dat`.

## Questions about the NewYorkCoin wallet

### Which wallet version should I download?

The current release is v2.1.2 for Windows, macOS and Linux. The download guide matches each file to its system and links to the SHA-256 value on the release page.

### How do I back up the wallet?

Close the wallet, copy `wallet.dat` from the `wallets` folder inside the data folder to an external drive, and test that the copy opens. The backup location guide lists the default folder for each system.

### How long does the first sync take?

The chain holds more than 13.2 million blocks, so a fresh data folder needs a long sync. Keep the computer awake and watch the progress figure; if it stops moving, the sync guide lists the checks.

### Can I move coins from Coinomi or an old wallet?

Yes. Send coins on-chain to a synced v2.1.2 address, or copy an old `wallet.dat` into a fresh data folder. The migration guides cover both routes step by step.

## About these guides and license

These guides are published by the `nyc-coin` account under the MIT License for NewYorkCoin (NYC). They describe the desktop wallet as it ships in release v2.1.2. The [main repository](https://github.com/nyc-coin/newyorkcoin-wallet) holds the source code and releases, and the [safety guide hub](https://github.com/nyc-coin/newyorkcoin-safety-guide) and [mining guide hub](https://github.com/nyc-coin/newyorkcoin-mining-guide) cover verification, supply, fees and mining.
