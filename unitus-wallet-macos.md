![Unitus Wallet macOS install guide](assets/unitus-wallet-guide-article-banner.png)

# How to Install Unitus Wallet on macOS

Open the DMG, move the app to Applications and start your node.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Use <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> for the macOS build.

Short answer: Download the macOS DMG from the official release page, verify its SHA-256 checksum, open the disk image and drag Unitus Wallet into Applications. On first launch, open the app, let the full node sync, and back up the wallet file before you hold any UIS.

<!-- ARTICLE-BODY-BEGIN -->

## Prepare the macOS download

Get the DMG from the release page and compare its checksum first. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-checksum.md">Unitus Wallet checksum guide</a> shows the shasum command for macOS and the value format you must see. When the checksum matches, the file is the official build and you can open it. Do not open a copy that arrived by message, email or a site other than the project release page.

## Move the app into Applications

Open the DMG image and drag Unitus Wallet into the Applications folder. Eject the disk image when the copy has finished. On first launch, macOS may ask you to confirm that you want to open the app. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md">official download overview</a> lists the exact macOS file name so you can confirm you have the right build.

## Sync and first backup on macOS

The first start creates the data directory and downloads the whole blockchain. Keep the app open while the block height climbs, because the balance is only complete after the sync finishes. After the sync, create a receiving address and make a backup of the wallet file. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">Unitus Wallet backup steps</a> explain what to copy and where to keep it.

Keep a copy of the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet macOS release</a> together with your backup notes.

## FAQ
### Which macOS version does Unitus Wallet need?
The wallet runs on current 64-bit macOS systems. Check the release notes for the exact minimum version of each release.
### Can I move the wallet to a new Mac?
Yes. Copy the wallet file to the new computer and restore it in the current release. Keep the backup on a drive that only you control.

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
- [verify the Unitus Wallet checksum](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-checksum.md)
- [Unitus Wallet download for every system](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md)
- [how to back up Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
