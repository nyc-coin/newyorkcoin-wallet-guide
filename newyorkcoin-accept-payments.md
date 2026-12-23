![NewYorkCoin merchant payments guide](assets/newyorkcoin-wallet-guide-article-banner.png)

# How to Accept NewYorkCoin Payments: A Merchant Checklist

Addresses, payment requests, confirmation policy and safe record keeping.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Run the receiving wallet from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> so requests, fees and confirmations follow the current rules.

To accept NewYorkCoin, run the desktop wallet on a computer you control, create a fresh payment request for each sale, and wait for the confirmation count you set before you hand over goods. The wallet holds the keys, so the person at the till never needs a recovery phrase, a private key or an online account.

<!-- ARTICLE-BODY-BEGIN -->

## Get the receiving wallet ready

Install the desktop wallet on a dedicated computer and start it with a fresh data folder. Let the sync reach the network height before the first sale; a wallet that is still syncing does not see incoming payments.

Take the installer from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and check the SHA-256 value before you run it. A copy from any other source does not belong on the counter.

The setup guide covers <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md">set up the NewYorkCoin core wallet</a> with a new data folder, a first backup and the first sync. Keep the machine awake, connected and on mains power during opening hours.

Make a dated copy of `wallet.dat` to an offline drive before the first sale, and refresh it after each busy day. An encrypted wallet asks for its passphrase when the computer restarts.

## Create a payment request for each sale

Open the Receive tab and use the Request payment form. Enter the amount, a label such as the order number, and an optional message. The wallet creates a fresh address for that sale and a payment request that other wallets read through the `newyorkcoin:` URI scheme.

Give the customer the address or the QR code. One address per sale makes the match between a payment and an order simple: when the coins arrive, the label shows the order number in the Transactions tab. NewYorkCoin legacy addresses begin with `R`.

Write down the request amount and the address on the order record. If a customer sends a different amount, you can see it at once.

## Set a confirmation policy before the first sale

NewYorkCoin targets one block every 30 seconds. Your policy decides how many confirmations a payment needs before you release goods or a service.

A common policy is one confirmation for small amounts and six confirmations for larger ones. A zero-confirmation payment can still be replaced or dropped, so it carries risk and suits only low-value sales where you accept that risk. Put the policy on the receipt or the checkout page so the customer knows what to expect.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md">NewYorkCoin confirmation time</a> explains confirmations and the delays a low fee or a busy network can cause. The wallet shows the confirmations for each transaction in the Transactions tab.

## Keep the receiving wallet safe

The computer at the counter holds the keys. Keep it for the wallet only, use a strong password on the wallet and on the system account, and install software updates for the operating system. Do not install browser extensions or remote-access tools on that machine.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md">NewYorkCoin wallet security checks</a> covers download checks, backups and the requests to refuse. No customer, exchange or support agent needs your `wallet.dat`, your password or a recovery phrase.

## Refunds and record keeping

To refund a payment, open the transaction in the Transactions tab, copy the address that paid you, and send the refund to that address minus the network fee. Wait for the refund to confirm like any other payment.

Record the order number, the payment address, the transaction ID, the amount in NYC and the confirmation count. For each month, copy the wallet file to the offline backup and keep the transaction list with your accounts. A block explorer shows the same transaction from the public side if a customer asks for proof.

## FAQ

### How do I accept NewYorkCoin payments?

Run the desktop wallet on a synced computer, create a payment request on the Receive tab for each sale, watch the transaction until it reaches your confirmation policy, and keep the wallet file backed up offline.

### How many confirmations should I wait for?

Set the number yourself in your policy. One confirmation suits small sales; six confirmations suit larger ones. Zero-confirmation payments carry replacement risk.

### Can I reuse one receiving address?

A fresh address per sale makes matching payments to orders easy and keeps the public history of each order separate. Use the Request payment form to create one.

### How do I refund a customer?

Send the amount back to the address that paid, minus the network fee, and record the refund transaction ID with the order.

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
[Set up the NewYorkCoin core wallet](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-setup.md)
[NewYorkCoin confirmation time explained](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md)
[NewYorkCoin wallet security checks](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-wallet-safe.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
