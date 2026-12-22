![Unitus Wallet encryption guide](assets/unitus-wallet-guide-article-banner.png)

# How to Encrypt Your Unitus Wallet and Set a Passphrase

Protect the wallet file with a strong passphrase.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Encrypt with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> and keep a backup copy of the encrypted file.

Short answer: Open Unitus Wallet, go to the encrypt wallet option in the settings, choose a strong passphrase and confirm it. From then on the wallet asks for the passphrase when you send or change settings. Keep the passphrase offline and never share it with anyone.

<!-- ARTICLE-BODY-BEGIN -->

## Why encrypt the Unitus Wallet file

The wallet file holds the private keys for every address in the wallet. Encryption turns the file into data that cannot be used without the passphrase, so a stolen copy is much harder to use. The passphrase is also the one thing that cannot be reset. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">Unitus Wallet backup steps</a> explain how to keep a copy of the encrypted file on an offline drive.

## Set and confirm the passphrase

Use a long passphrase that you do not use anywhere else, and write it down in a safe place that is not stored next to the backup. Type it carefully in both fields and confirm the change. The wallet closes and reopens, and the encrypted wallet file stays in the same data directory. After the change, the backup you made before encryption is now different from the new file, so make a fresh backup. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-restore.md">restore guide</a> covers what happens when you bring the encrypted file to another computer.

## Keep the wallet encrypted in daily use

Unlock the wallet only when you send UIS or change settings, and lock it when you leave the computer. Never share the passphrase in a chat, an email or a support request. If the wallet asks for the passphrase on start, check that the keyboard layout is correct before you try again. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md">Unitus Wallet safety guide</a> lists the other daily habits that protect your coins.

Keep the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">latest Unitus Wallet release</a> installer handy in case you need a clean reinstall on the new machine.

## FAQ
### What if I forget the passphrase?
The passphrase cannot be recovered. Without it, the encrypted wallet file cannot be opened, which is why a written copy in a safe place matters.
### Can I remove the passphrase later?
You can change the passphrase in the wallet settings. You still need the old passphrase to make that change.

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
- [back up the encrypted Unitus Wallet file](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [restore an encrypted wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-restore.md)
- [Unitus Wallet safety checks](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
