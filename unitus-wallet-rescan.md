![Unitus Wallet rescan guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Wallet Rescan: When to Rescan Transactions

Rebuild the transaction index after a restore or a missing payment.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Run a rescan on <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> after you make a fresh backup.

Short answer: A rescan makes the wallet read the blockchain again and rebuild its list of transactions. Use it after a restore, when a payment is missing, or when the balance looks wrong after the sync finishes. Back up wallet.dat first, because a rescan reads the chain and a mistake should never cost you the file.

<!-- ARTICLE-BODY-BEGIN -->

## When a Unitus Wallet rescan helps

A rescan helps when the chain is complete and the wallet still shows the wrong balance or misses a transaction. It can also help after you copy a wallet file into a new data directory. A rescan does not repair a damaged wallet file and does not bring back coins that were never received at your addresses. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-restore.md">Unitus Wallet restore steps</a> cover the normal copy-and-start path first.

## Back up and run the rescan

Close the wallet and copy wallet.dat to a separate drive before you start. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">backup guide</a> shows how to copy the file while the wallet is closed. Then open the wallet and choose the rescan option from the command line or the wallet tools menu. Keep the program running while it reads the chain, because closing it stops the scan.

## Reindex and resync as next steps

If a rescan does not fix the balance, the next step is a reindex of the blockchain, which rebuilds the chain index from scratch and takes much longer. Check that the node has finished syncing before you start either operation. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">sync guide</a>.

The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-not-syncing.md">sync fix guide</a> explain how to read the block height and peer status.

Use the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> so the rescan runs with the latest chain rules.

## FAQ
### Does a rescan delete my coins?
No. A rescan only rereads the chain and rebuilds the wallet transaction list. The wallet file and keys stay the same.
### How long does a rescan take?
It depends on the size of the chain and the speed of your disk. A reindex takes longer than a rescan.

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
- [restore Unitus Wallet from backup](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-restore.md)
- [back up Unitus Wallet first](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [fix a stalled Unitus Wallet sync](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-not-syncing.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
