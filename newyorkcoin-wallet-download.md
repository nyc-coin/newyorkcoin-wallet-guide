![NewYorkCoin wallet download guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Wallet Download: Windows, macOS and Linux Builds

Current v2.1.2 files, checksums and first steps for every system.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install the current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">official NewYorkCoin wallet release</a> before you change any setting.

The current NewYorkCoin Core Wallet release is v2.1.2. Pick the file for your operating system, check its SHA-256 value, and keep the download in a folder you control. The wallet is a desktop full-node wallet for NewYorkCoin (NYC), built for Windows, macOS and Linux.

<!-- ARTICLE-BODY-BEGIN -->

## Which NewYorkCoin file to download

Open the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">official NewYorkCoin release page</a> and match the file name to your system. The release page is the only download source this guide uses, and the file names below match the v2.1.2 release.

| System | File | Type |
| --- | --- | --- |
| Windows | NewYorkCoin-core-wallet-v2.1.2-win-setup.exe | Installer |
| macOS | NewYorkCoin-core-wallet-v2.1.2-macos.dmg | Disk image |
| Linux | NewYorkCoin-core-wallet-v2.1.2-linux.zip | Archive |

The wallet runs on Windows 10 (1909) or later 64-bit, macOS 12 or later, and Linux x64 (Ubuntu 20.04 or later, or an equivalent distribution). Make sure the drive has space for the full chain, which holds more than 13 million blocks.

Do not install a wallet file that came from a forum post, a chat message or a file-sharing link. A file with the right name can still be a different file.

## Check the file before you run it

Each release page lists a SHA-256 value for every file. After the download finishes, run the checksum tool for your system and compare every character with the value on the release page.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md">verify a NewYorkCoin download</a> gives the exact command for Windows, macOS and Linux. If the values differ, delete the file and download it again from the release page. A matching value shows that your copy matches the published file.

## What to do when antivirus flags the setup file

Antivirus tools sometimes flag wallet installers because they open network connections and handle keys. Do not switch off your antivirus and do not add a broad exception. Read <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-antivirus.md">why antivirus flags the NewYorkCoin wallet</a>, check the hash again, and record the flag name before you decide the next step.

## Run the installer and start setup

On Windows, open the setup file and finish the short installer. On macOS, open the disk image and drag the app to Applications. On Linux, extract the zip archive, make the launch file executable if your system asks for it, and run it.

When the installer closes, continue with <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md">setting up the NewYorkCoin core wallet</a>. Setup covers the first launch, the data folder and the first sync.

## FAQ

### Which NewYorkCoin wallet version is current?

The current release is v2.1.2, published on 20 December 2026. The download table above lists the three v2.1.2 files.

### Does NewYorkCoin have a mobile wallet?

The desktop wallet for Windows, macOS and Linux is the current release. The main repository README also lists an Android companion wallet for light use. Use only links from the official nyc-coin GitHub account.

### Can I install the wallet from a link in a forum post?

No. Use the official release page, check the SHA-256 value, and ignore other download links. A checksum copied from a forum post proves nothing about the file it came with.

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
[Verify the NewYorkCoin download](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-verify-download.md)
[Set up the NewYorkCoin core wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md)
[Why antivirus flags the NewYorkCoin wallet](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-antivirus.md)
[Get the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
