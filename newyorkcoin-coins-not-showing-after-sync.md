![NewYorkCoin missing coins after sync guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# NewYorkCoin Coins Not Showing After Sync: What to Check

The chain is synced but a payment is missing. Check these points in order.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Update to the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">latest NewYorkCoin release</a> before a rescan; the v2.1.2 client reads and validates the chain with the current rules.

A synced wallet can still miss a payment when it holds the wrong wallet file, when the payment went to another address, or when the wallet needs to scan the blocks again. Check the sync height, look up the transaction on a block explorer, and confirm the receiving address before you touch the wallet file.

<!-- ARTICLE-BODY-BEGIN -->

## Confirm the wallet is fully synced

Read the block height in Help > Debug window > Information and compare it with the height on a public NewYorkCoin block explorer. If the wallet is thousands of blocks behind, it is still syncing and it has not reached the block that contains your payment.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">NewYorkCoin wallet sync fixes</a> lists the checks for a stalled sync. Let the wallet reach the network height before you judge the balance.

## Check the incoming transaction on a block explorer

Ask the sender for the transaction ID, the amount, the date and the address. Enter the transaction ID in the block explorer and read the confirmations and the output address. A transaction with confirmations is on the chain; the remaining question is whether your wallet holds the key for that address.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">use a NewYorkCoin block explorer</a> shows how to read a transaction, a block and an address page. Write down the block height and the transaction ID before you change anything locally.

## Check the receiving address and the wallet file

Open the Receive tab and compare its address with the address in the transaction. NewYorkCoin legacy addresses begin with `R`. If the addresses differ, the payment went to another wallet or to an address from an old wallet file that the current client did not open.

Open File > Open Wallet to check which wallet is loaded. A reset or reinstall can create a new, empty `wallet.dat`; in that case the old coins sit in the old wallet file and return after you restore it.

Take the current client from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and restore your old `wallet.dat` into a fresh data folder. The restore guide covers the step order and keeps the original backup intact.

## When coins were sent before the wallet finished syncing

A payment sent to a fresh wallet while it is syncing appears only after the wallet validates the block that contains it. Wait for the sync to finish, then check the Transactions tab again.

Do not send a second payment because the first one is missing. If the first payment is confirmed on the explorer and your synced wallet still misses it, the wallet file is the likely cause. Read <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-balance-zero.md">NewYorkCoin wallet balance zero checks</a> before you rescan or restore.

## If the explorer shows the payment but the wallet does not

Close the wallet and copy its data folder to a safe place. Then start it with the `-rescan` option or use the rescan command in the console to scan the blocks again against the loaded wallet. A rescan can take a long time on the full chain.

If a rescan does not find the payment, check that the wallet is the one that holds the receiving address. A transaction to an address from a different wallet file cannot be recovered from this wallet.

Never share `wallet.dat`, your password or a recovery phrase with anyone who offers to find missing coins. No one can promise to recover funds sent to a wrong address.

## FAQ

### I sent coins before syncing. Are they lost?

Usually no. The coins appear after the wallet validates the block that contains the transaction. Check the transaction on a block explorer and wait for the sync to finish.

### Why is my transaction missing while the explorer shows it?

The wallet does not hold the key for the receiving address, or it has not scanned that block yet. Compare the address and run a rescan on the correct wallet file.

### What if the coins went to an address from another wallet?

This wallet cannot spend them. The keys live in the wallet file that created the address, so restore that file if you have it.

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
[NewYorkCoin wallet balance zero checks](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-balance-zero.md)
[Use a NewYorkCoin block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
