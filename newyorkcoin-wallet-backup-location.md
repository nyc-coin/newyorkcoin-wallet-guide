![NewYorkCoin wallet backup location guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Wallet Backup Location: Find and Copy wallet.dat

Where wallet.dat lives on Windows, macOS and Linux, and how to copy it safely.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Use the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> so that the data folder and wallet file paths match this guide.

Your NewYorkCoin coins are controlled by the keys inside `wallet.dat`. That file sits in the wallet's data folder, inside a `wallets` subfolder on current builds. Close the wallet before you copy it, keep the copy outside the computer, and test the copy before you rely on it.

<!-- ARTICLE-BODY-BEGIN -->

## What to back up

Back up `wallet.dat` from the data folder the wallet actually uses. The data folder also holds the blockchain index, the logs and `newyorkcoin.conf`, but the wallet file is the piece that holds your keys. You do not need to copy the whole chain to keep the keys.

Also keep the wallet password in a separate safe place if you encrypted the wallet. The password does not open a copy of `wallet.dat` without the file, and the file needs the password to send coins.

If the wallet shows a recovery phrase during setup, write it on paper and keep it offline with the backup. Never type a recovery phrase or private key into a website, a chat or a form.

## NewYorkCoin data folder on each system

| System | Default data folder | Wallet file |
| --- | --- | --- |
| Windows | %APPDATA%\NewYorkCoin | wallets\wallet.dat |
| macOS | ~/Library/Application Support/NewYorkCoin | wallets/wallet.dat |
| Linux | ~/.newyorkcoin | wallets/wallet.dat |

The wallet also supports a custom folder. When you start it with `-datadir=<path>`, the files live in that folder instead. Our setup guide explains <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md">how to choose a NewYorkCoin data folder</a> and confirm the path in Settings.

Open Settings in the running wallet to see the data folder in use. Do not guess the folder from the default table if you installed the wallet earlier or moved it to another drive.

## Copy wallet.dat with the wallet closed

Close the wallet from File > Exit and wait until the process ends. Copy the `wallets` folder, not only a shortcut or a renamed copy, to a second drive. Then copy it to an external drive you keep offline. Name the copy folder with the date, for example `newyorkcoin-backup-2026-12-23`.

A file copied while the wallet is writing can be incomplete. A backup taken from a closed wallet opens cleanly.

Install the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> before you take the backup if the version report shows an older build. The current client writes the wallet to the same data folder layout and keeps the backup compatible with the restore steps.

## Restore the copy into a test folder

A backup you never opened is not yet a backup. Close the wallet, create an empty test folder, and copy `wallet.dat` into its `wallets` subfolder. Start the wallet with `-datadir=<test folder>`. Do not connect the test wallet to your main data folder at the same time.

When the wallet opens and lists your addresses, the copy is readable. Close the test wallet and delete the test folder so that only your controlled copies remain. Never send test coins from the test wallet while your main wallet runs.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-restore-wallet-dat.md">restore a NewYorkCoin wallet.dat backup</a> shows the full restore order when you need to move the backup into a real wallet.

## Protect the backup file

Treat `wallet.dat` as cash. Do not email it, upload it to a cloud drive, or post it in a support chat. An encrypted backup is safer than an unencrypted one, so set a wallet password before you copy the file.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md">NewYorkCoin wallet security checks</a> covers verification of the client, offline storage and the warning signs of a scam request. No one from the project will ask for `wallet.dat`, your password, or a recovery phrase.

## FAQ

### How do I back up my wallet?

Close the wallet, copy the `wallets` folder that holds `wallet.dat` to an external drive, and test that the copy opens in a new data folder.

### Where is the wallet data folder?

The default is `%APPDATA%\NewYorkCoin` on Windows, `~/Library/Application Support/NewYorkCoin` on macOS and `~/.newyorkcoin` on Linux. Settings shows the folder in use.

### Do I need to back up before changing settings?

Yes. Close the wallet and copy `wallet.dat` before any upgrade, reinstall or settings change. A current copy protects against a failed change.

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
[Set up the NewYorkCoin core wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md)
[Keep the NewYorkCoin wallet safe](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
