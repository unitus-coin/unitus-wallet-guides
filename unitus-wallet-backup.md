![Unitus Wallet backup guide](assets/unitus-wallet-guide-article-banner.png)

# How to Back Up Unitus Wallet and Find Its Data Directory

Copy the wallet file, store it safely and test a restore.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Use <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> when you make and test a backup.

Short answer: Find the Unitus Wallet data directory, close the wallet, and copy the wallet.dat file to a safe location such as an offline drive. Keep at least two copies, encrypt the wallet with a strong passphrase, and test a restore on a second computer before you hold a large balance.

<!-- ARTICLE-BODY-BEGIN -->

## Find the Unitus Wallet data directory

On first start the wallet creates a data directory in your user application data folder. That folder holds the blockchain, the unitus.conf configuration file, the debug log and the wallet.dat file. Keep a note of its path. The wallet window shows the data directory location in its information menu, and the path is also written near the top of the debug log.

## Copy the wallet file safely

Close Unitus Wallet completely before you copy wallet.dat. Copy the file to an offline drive or another computer that only you control, and give the copy a dated name so you know when it was made. Do not store the only copy in a cloud-synchronised folder, because the sync tool can copy the file while the wallet is writing to it. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-encrypt.md">Unitus Wallet encryption guide</a> explains how a passphrase protects the file.

The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-restore.md">restore steps</a> show how to bring the copy back.

## Test the backup on a second machine

A backup is only useful if it restores. Install the current release on a second computer, copy the backup into its data directory and start the wallet. Confirm that the addresses appear and that the balance matches after the sync finishes. If you change the data directory location later, keep the same backup routine and record the new path in your notes.

Keep the installer from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> with your backup notes so a restore is quick.

## FAQ
### Should I back up the blockchain folder too?
No. The blockchain data is public and downloads again from the network. The wallet.dat file is the part you cannot replace.
### How often should I back up the wallet?
Make a new backup after every new receiving address, after an encryption change and before every update. Keep the old copies until the new one is tested.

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
- [encrypt your Unitus Wallet file](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-encrypt.md)
- [how to restore Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-restore.md)
- [rescan Unitus Wallet transactions](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-rescan.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
