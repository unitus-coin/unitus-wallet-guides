![Unitus Wallet receiving address guide](assets/unitus-wallet-guide-article-banner.png)

# How to Create a Receiving Address and Send UIS in Unitus Wallet

Create an address, receive a test payment and send UIS correctly.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Install <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> before you create an address.

Short answer: Open the receive screen in Unitus Wallet and create a new address. Share that address to receive UIS, then ask the sender to send a small test amount first. When you want to send, open the send screen, paste the address, enter the amount and check the fee before you confirm.

<!-- ARTICLE-BODY-BEGIN -->

## Create a receiving address in Unitus Wallet

Open the receive screen and choose the option to create a new address. Each address has a label you can edit, so give it a name that reminds you what it is for. An address is safe to share with anyone who sends you UIS. The wallet file, the private keys, the passphrase and any recovery words are not safe to share with anyone. Before you rely on the address for a large amount, make a fresh backup as described in the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">Unitus Wallet backup guide</a>.

## Send a small test payment first

Ask the sender to send a small amount and check that it appears in your transaction history. A received coin can show as immature if it came from a mined block, and it becomes spendable after enough confirmations. For your own transfers, open the send screen, paste the destination address, enter the amount and check the fee before you confirm. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-fees.md">fee guide</a> explains the 0.01 UIS minimum and how the wallet calculates it.

## Read transactions and confirmations

The transaction history lists every incoming and outgoing transfer with its status and the number of confirmations. A payment is final enough for you when it has the confirmations you need for that amount. The balance is only reliable after the node has finished syncing, so read the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">Unitus Wallet sync guide</a> if the block height is still catching up. Never send a large amount before the test payment confirms.

Use the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> so the address and history screens match this guide.

## FAQ
### How do I send UIS from Unitus Wallet?
Open the send screen, paste the receiving address, enter the amount, review the fee and confirm the transaction. A rejected transfer was not sent, so your coins stay in the wallet.
### Can I reuse an old receiving address?
Yes, an address can receive more than one payment. Creating a new address for each purpose keeps your history easier to read.

<!-- ARTICLE-BODY-END -->

## How to install Unitus Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe">unitus-wallet-v0.14.2.4-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg">unitus-wallet-v0.14.2.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install:
1. Download <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip">unitus-wallet-v0.14.2.4-linux.zip</a>.
2. Extract the archive with your archive tool.
3. Open a terminal in the folder with the extracted files.
4. Make the program file executable: `chmod +x <program-file>`.
5. Start the program: `./<program-file>`.

Check the download: the SHA-256 checksum is on the [release page](https://github.com/unitus-coin/unitus-wallet/releases/latest).

```bash
sha256sum unitus-wallet-v0.14.2.4-linux.zip
```


## Related guides
- [back up Unitus Wallet before you receive funds](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [Unitus Wallet fees and the minimum fee](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-fees.md)
- [how long the Unitus Wallet sync takes](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
