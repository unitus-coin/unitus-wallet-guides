![Unitus Wallet Windows install guide](assets/unitus-wallet-guide-article-banner.png)

# How to Install Unitus Wallet on Windows

A clean Windows install from the official EXE file.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


The fastest path is <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> for Windows.

Short answer: Download the Windows EXE from the official release page, verify its SHA-256 checksum, then run the installer and finish the setup wizard. Open Unitus Wallet, wait for the first sync to finish, and create a backup of the wallet file before you receive any UIS.

<!-- ARTICLE-BODY-BEGIN -->

## Run the Windows installer

Get the Windows EXE from the release page and save it on your computer. Open the file and follow the setup wizard until it finishes. If a security prompt appears, read it first and confirm that the file comes from the official source. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md">Unitus Wallet download page overview</a> lists the file names for each system so you can be sure you picked the Windows build.

## First start and sync checks

When the wallet opens for the first time, it creates its data directory and starts downloading the blockchain. Check that the block height rises over time. Closing the window stops the node, so leave the wallet running until the sync is complete. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">first sync guide</a> explains how long the download takes and what the progress messages mean.

## Verify the file and protect the wallet

Before you run the installer, compare the file checksum with the value on the release page. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-checksum.md">checksum verification steps</a> show how to run the certutil command in Windows and compare the output. After the install, create a receiving address and make a backup of the wallet file. Keep the wallet on a computer you control, and never share the wallet file or passphrase with anyone.

Install the newest build from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">Unitus Wallet release downloads</a> and keep the installer file for later repairs.

## FAQ
### Does Unitus Wallet run on Windows 10 and Windows 11?
Yes. The official Windows build is a 64-bit EXE installer. Check the release notes for the system requirements of each release.
### The installer window does not open. What can I check?
Confirm that the download finished and that the checksum matches the release page. Then run the EXE again from a local folder instead of a compressed archive.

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
- [how long the Unitus Wallet first sync takes](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
