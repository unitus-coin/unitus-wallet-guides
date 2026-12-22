![Legacy Unitus Wallet upgrade guide](assets/unitus-wallet-guide-article-banner.png)

# Legacy Unitus Wallets Before 0.9.7: Upgrade Steps

Back up the old wallet file and move your coins into the current release.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Upgrade to <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> after you back up the old file.

Short answer: Unitus changed its mining algorithms in 2016 and 2017, and release 0.9.7.1 disconnected wallets older than 0.9.7 from the network. If you still hold an older wallet file, back it up first, install the current release, restore the wallet.dat file and let the node sync. Test a small transfer before you move the full balance.

<!-- ARTICLE-BODY-BEGIN -->

## Which Unitus wallets count as legacy

The network replaced Blake256 with Lyra2REv2 in February 2016 and replaced Qubit with Argon2d in June 2017. Release 0.9.7.0 carried the June 2017 change, and release 0.9.7.1 disconnected wallets older than 0.9.7. Wallets from those earlier versions cannot follow the current chain, so they cannot show your current balance or send valid transactions. Keep the old wallet file safe, and read the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">backup guide</a> before you change anything.

## Back up the old wallet file first

Copy the old wallet.dat file from the old data directory to an offline drive and give it a dated name. Keep the original file in place as well until the upgrade is complete. Do not delete the old data directory and do not run the old and new versions on the same data directory at the same time. A wallet.dat file holds the keys, so store every copy in a place only you control.

## Move the wallet into the current release

Install the current release on a computer you control, close it after the first start, and copy the old wallet.dat into the new data directory. Start the wallet and let the node sync to the network height. The addresses should appear with the balance from the chain. If the balance is missing after the sync, run a rescan as described in the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-rescan.md">rescan guide</a>.

Follow the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-restore.md">restore steps</a> to bring the old wallet file into the new install safely.

Use the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">sync guide</a> to check that each stage finishes before you spend coins.

Install the upgrade from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">latest Unitus Wallet release</a> before you copy the old wallet file.

## FAQ
### Can I still spend coins from a pre-0.9.7 wallet?
Yes, when the wallet file opens in the current release and the node syncs. Send a small test amount first to confirm that the keys are right.
### Do I need the old software to upgrade?
No. Keep the old wallet.dat file and open it in the current release. The old program is not needed to read the keys.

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
- [back up the old Unitus Wallet file](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [restore Unitus Wallet from a backup](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-restore.md)
- [rescan Unitus Wallet transactions](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-rescan.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
