![Unitus Wallet Linux install guide](assets/unitus-wallet-guide-article-banner.png)

# How to Install Unitus Wallet on Linux

Use the official ZIP archive and start the program file from a terminal.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Get <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> and pick the Linux ZIP archive.

Short answer: Download the Linux ZIP archive from the official release page and verify its SHA-256 checksum. Extract the archive into a folder you control, open a terminal there, make the program file executable, and start it. Let the full node finish syncing, then create your wallet backup.

<!-- ARTICLE-BODY-BEGIN -->

## Understand the Linux ZIP archive

The Linux release is a ZIP archive of the program files you run on your system. Because the archive does not include a launch script in the release data, you start the program file yourself after extracting it. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md">Unitus Wallet download overview</a> lists all official builds and confirms that this ZIP is the Linux release file.

## Verify and extract the archive

Compare the SHA-256 value of the downloaded ZIP with the value on the release page. Run the sha256sum command shown in the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-checksum.md">checksum verification guide</a> and make sure every character matches. Then extract the archive into a local folder, for example under your home directory, and avoid running it from a temporary or shared location.

## Start the program and sync

Open a terminal in the folder with the extracted files, make the program file executable, and start it. The wallet window opens and the node starts downloading the blockchain. Keep the wallet running until the block height matches the network. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-start.md">Unitus Wallet startup troubleshooting guide</a> covers common problems if the window closes or the program does not start.

Check the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">Unitus Wallet release files</a> for the newest Linux archive before you upgrade.

## FAQ
### Is there a .deb package for Unitus Wallet?
The official Linux download is a ZIP archive. Debian package files are not part of the current release.
### Where should I keep the extracted files?
Keep the extracted folder and the wallet data directory on a local drive you control. Back up the wallet file after the first sync.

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
- [Unitus Wallet download for every system](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md)
- [verify the Unitus Wallet checksum](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-checksum.md)
- [fix Unitus Wallet startup errors](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-start.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
