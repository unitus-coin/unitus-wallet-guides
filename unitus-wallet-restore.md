![Unitus Wallet restore guide](assets/unitus-wallet-guide-article-banner.png)

# How to Restore Unitus Wallet from a Backup

Bring a saved wallet file back into the current release.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Restore into <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> so the node and wallet file match.

Short answer: Install the current Unitus Wallet release, close it, copy your backed-up wallet.dat into the data directory, and start the wallet again. Wait for the full sync, then check your addresses and balance. If the balance is missing, run a rescan after making a fresh backup.

<!-- ARTICLE-BODY-BEGIN -->

## Prepare the current release and data directory

Download and install the current release on the computer where you want your wallet. Close the wallet once so it creates the data directory. Copy the backed-up wallet.dat into that folder and replace the empty or old wallet file there. Do not edit files inside the data directory by hand, because some files hold the blockchain and others hold the wallet. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">Unitus Wallet backup guide</a> describes how the copy was made and where it belongs.

## Restore the wallet file

Start Unitus Wallet and let it open the wallet file. The node begins syncing if the blockchain is not complete. Your receiving addresses appear in the receive screen, and the balance updates after the sync reaches the network height. If you backed up an encrypted wallet, enter the same passphrase you used on the original computer. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-encrypt.md">encryption guide</a> explains how the passphrase works.

## When the balance is missing

Wait until the block height matches the network before you worry about a missing balance. If the sync is complete and transactions are still missing, run a rescan. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-rescan.md">rescan guide</a> shows how to back up the restored file first and then rebuild the transaction index. Never send your wallet file or passphrase to anyone for help.

Always get the restore build from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">official Unitus Wallet release page</a> before you copy the file back.

## FAQ
### Can I restore without a backup?
If you have the private key or the old wallet file, that is the backup. Without either, coins cannot be recovered, and no service can recover them from a public address alone.
### Can I restore an old wallet file from before 0.9.7?
Files from old releases need extra care because the network changed its algorithms and disconnected old wallets. Follow the legacy wallet upgrade steps instead of loading the file into a test setup.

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
- [how to back up Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [encrypt your Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-encrypt.md)
- [rescan Unitus Wallet after a restore](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-rescan.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
