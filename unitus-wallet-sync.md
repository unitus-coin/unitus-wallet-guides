![Unitus Wallet sync guide](assets/unitus-wallet-guide-article-banner.png)

# How Long Does Unitus Wallet Take to Sync?

What the first start does, and how to read sync progress.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Start with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> and leave it running.

Short answer: The first Unitus Wallet sync downloads and checks the whole UNITUS blockchain, so it takes time and depends on your connection, disk and CPU. The wallet is ready when the block height matches the network. Do not trust the balance or send large amounts until the sync finishes.

<!-- ARTICLE-BODY-BEGIN -->

## Why the Unitus Wallet first sync takes time

Unitus Wallet is a desktop wallet and a full node in one program. On first start it downloads every block and validates the chain itself, block by block. That work is the reason the wallet does not rely on a third-party server for balances. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-full-node.md">Unitus full node guide</a> explains what the node checks during this process and why it matters for your coins.

## How to read block height and progress

The wallet shows the current block height and whether it is catching up. A healthy node connected to peers shows a height that rises over time. When the height stops rising and matches the network, the sync is complete. Closing the wallet early does not damage the data, but the sync resumes from where it stopped the next time you open it. It also stops receiving coins while it is closed, so leave the window open during the first sync.

## Keep the sync moving

Check that the computer has enough free disk space for the blockchain and that the firewall allows the wallet to connect to peers. Avoid storing the data directory in a cloud-synchronised folder while the wallet runs, because the sync tool can copy the file while it is being written. If the height stops for a long time, the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-not-syncing.md">Unitus Wallet not syncing fix</a> lists the first checks and the peer settings to review.

Use the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">latest Unitus Wallet release</a> so the node has the current sync and peer fixes.

## FAQ
### Can I use the wallet while it is syncing?
You can open the window and see progress, but the balance is not complete until the sync finishes. Wait for the height to match the network before you send or receive large amounts.
### Does closing the wallet damage the blockchain data?
No. The node resumes from the last complete block the next time it starts. Keep the wallet running when you can so it does not fall behind.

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
- [what a Unitus full node does](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-full-node.md)
- [fix a stalled Unitus Wallet sync](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-not-syncing.md)
- [speed up the blockchain download with bootstrap](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-bootstrap.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
