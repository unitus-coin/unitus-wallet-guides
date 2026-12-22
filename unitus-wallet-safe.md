![Unitus Wallet safety guide](assets/unitus-wallet-guide-article-banner.png)

# Is Unitus Wallet Safe and Legit?

Official sources, key safety and the current status of the project.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Download only from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the official Unitus Wallet release</a> page.

Short answer: Unitus Wallet is an official open-source wallet and full node for UNITUS (UIS), built on the Bitcoin Core 0.14.2 code base. Its safety depends on where you download it and how you protect the wallet file. Use the official release page, verify the checksum, encrypt your wallet and never share your keys or passphrase.

<!-- ARTICLE-BODY-BEGIN -->

## Official sources for Unitus Wallet

The release page on the project GitHub account is the source for every official build. Each release lists the file names and SHA-256 values, so you can confirm the download. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-checksum.md">Unitus Wallet checksum guide</a> shows how to compare the hash. Do not run a file sent by chat, email, an advert or a video, and do not trust a site that copies the look of the official page.

## Protect your keys and passphrase

The wallet file holds the private keys that control your coins. Encrypt the wallet with a passphrase, keep a backup copy somewhere safe, and never share the wallet file, private keys, recovery words or passphrase with anyone. No member of the project will ever ask for them. Follow the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-encrypt.md">Unitus Wallet encryption steps</a> to protect the wallet file with a passphrase.

Read the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md">backup guide</a> for the daily habits that keep the wallet safe.

## Is Unitus maintained?

Yes. Unitus Wallet is an actively maintained project with public code, release notes and a support page. The release history goes back to the early years of the coin, and the project continues to publish builds and documentation. If you find a security issue, report it privately through the process on the Security page instead of opening a public issue.

Get every installer from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">Unitus Wallet release page</a> and ignore copies from any other source.

## FAQ
### Is Unitus a scam?
No. Unitus is a long-running proof-of-work network with an open-source wallet. Scams use the name to sell fake wallets or fake swap sites, so confirm that every file and link comes from the official account.
### Is Unitus Wallet linked to Unitus Community Credit Union?
No. The credit union is a separate organisation in the United States and has no link to the UNITUS cryptocurrency project.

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
- [encrypt your Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-encrypt.md)
- [back up the Unitus Wallet file](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-backup.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
