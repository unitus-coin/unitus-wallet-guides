![Unitus Wallet sync troubleshooting guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Wallet Not Syncing: How to Fix a Stalled Sync

Check peers, firewall and disk first, then let the sync finish.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Make sure you run <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> before you troubleshoot.

Short answer: When Unitus Wallet stops syncing, the node usually has no working peers or is still busy validating blocks. Check the block height, confirm the internet connection and firewall, and read the debug log. If the chain is already downloaded, run a rescan after backing up the wallet file.

<!-- ARTICLE-BODY-BEGIN -->

## First checks when Unitus Wallet stops syncing

Look at the block height and the status line. A height that does not move for a few minutes can be normal while the node validates a large batch of blocks. A height that stays still for hours usually means the node lost its peers. Read the first error in the debug log, check that the data directory is readable, and make sure only one copy of the wallet is running. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md">Unitus Wallet sync guide</a> describes what a healthy first sync looks like.

## Fix peer and firewall problems

Check that your internet connection works and that the system firewall allows the wallet to make outbound connections. If the node has no peers, add a few working peer addresses to the configuration and restart the wallet. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-peers.md">Unitus node peer fix</a>.

The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-addnode.md">addnode guide</a> show where peers are listed and how to restart the node safely.

## Handle a balance that looks wrong

If the height matches the network but the balance or a transaction is missing, back up the wallet file first and then run a rescan. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-rescan.md">Unitus Wallet rescan steps</a> explain when a rescan helps and why a reindex is a bigger operation. Keep the backup until the balance is correct and the missing transaction appears.

If the old build keeps stalling, install the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> and start again.

## FAQ
### Why does the sync stop at a high percentage?
The remaining blocks can take as long as the early ones because each block is validated. Check for peer connections and disk activity before you assume a fault.
### Can I use a bootstrap file to catch up?
A bootstrap copy of the blockchain can reduce the download time. Only use a copy from an official source and verify it before you place it in the data directory.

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
- [how the Unitus Wallet sync works](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-sync.md)
- [fix Unitus node peers](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-peers.md)
- [rescan Unitus Wallet transactions](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-rescan.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
