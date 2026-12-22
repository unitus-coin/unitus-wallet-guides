![Unitus Wallet download guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Wallet Download: Official Builds for Every System

Official installers for Windows, macOS and Linux in one place.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Start with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> and pick the file that matches your computer.

Short answer: Download Unitus Wallet only from the official GitHub release page. The Windows file is an EXE installer, the macOS file is a DMG image, and the Linux file is a ZIP archive. Check the SHA-256 checksum on the release page before you run any file, then follow the steps for your system.

<!-- ARTICLE-BODY-BEGIN -->

## Official Unitus Wallet downloads

Every official build is published on the project release page, and that page lists the exact file name and checksum for each system. Use that page as your single source so you always get the newest build. Install the wallet on a computer you control, and keep the file somewhere you can find it again.

## Choose the build for your system

The Windows release is a single EXE file that opens the setup wizard. On macOS you open the DMG image and move the app into Applications. The Linux release is a ZIP archive, and you extract it and start the program file from a terminal. The Windows steps are covered in the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-windows.md">Unitus Wallet Windows install guide</a>, and the other systems follow the same order: download, verify, install, then open the wallet.

## Verify before you run the file

Compare the SHA-256 value of the downloaded file with the value on the release page. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-checksum.md">checksum verification steps</a> show the exact command for Windows, macOS and Linux and what the output must look like.

When the values match, the file is the one the project published. Read the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md">Unitus Wallet safety checks</a> before you install, and never run a wallet file that came from a chat message, an advert or an unknown website.

## Start syncing after the install

When the wallet starts for the first time, it joins the UNITUS network and downloads the blockchain block by block. Leave it running until the block height matches the network, then create a receiving address and make a backup of the wallet file. A small test payment confirms that the new install can receive and send UIS.

New builds appear on the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">official Unitus Wallet release page</a> when the project publishes them.

## FAQ
### Is Unitus Wallet open source?
Yes. Unitus Wallet is open source, and the code is public on the project GitHub account.
### What is Unitus Core?
Unitus Core is the wallet and node code base, forked from Bitcoin Core 0.14.2. The desktop app is called Unitus Wallet.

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
- [install Unitus Wallet on Windows](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-windows.md)
- [Unitus Wallet safety checks](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
