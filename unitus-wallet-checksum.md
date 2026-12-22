![Unitus Wallet checksum verification guide](assets/unitus-wallet-guide-article-banner.png)

# How to Verify a Unitus Wallet Download with SHA-256

Match the file hash with the value on the release page.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


The SHA-256 values sit on <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> page.

Short answer: Copy the SHA-256 value for your file from the release page, run the checksum command on the downloaded file, and compare every character. If the two values match, the file is the official build. If they differ, delete the file and download it again from the release page.

<!-- ARTICLE-BODY-BEGIN -->

## Get the checksum from the release page

Open the release page and find the SHA-256 table. It lists one hash for the Windows EXE, one for the macOS DMG and one for the Linux ZIP. Keep the page open while you check the file so you compare against the correct line. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md">Unitus Wallet download overview</a> explains which file belongs to each system.

## Check the file on Windows, macOS and Linux

On Windows, open a command prompt in the download folder and run `certutil -hashfile unitus-wallet-v0.14.2.4-win.exe SHA256`. On macOS, run `shasum -a 256 unitus-wallet-v0.14.2.4-macos.dmg` in Terminal. On Linux, run `sha256sum unitus-wallet-v0.14.2.4-linux.zip`. Compare the output with the release page, ignoring spaces and upper or lower case. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-update.md">Unitus Wallet update guide</a> shows why you repeat this check on every new release.

## What to do when the values differ

A different hash means the file is not the one the project published. Delete it and download again from the release page, then check the new download. Never run an installer from another source, even if the file name looks right. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md">Unitus Wallet safety checks</a> list the official sources and the warning signs of a fake copy.

Download the file again from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">official Unitus Wallet release page</a> if the checksum does not match.

## FAQ
### Do spaces and letter case matter in the checksum output?
No. Compare the letters and digits only, and treat upper and lower case as equal.
### Can I verify the checksum after I install the wallet?
Yes. The hash stays the same as long as the file has not changed. Checking before you run the file is the safest order.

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
- [Unitus Wallet download overview](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md)
- [how to update Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-update.md)
- [Unitus Wallet safety checks](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
