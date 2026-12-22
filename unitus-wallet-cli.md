![Unitus CLI guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus CLI: unitus-cli Commands and Options

Drive your node and wallet from the command line.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


unitus-cli ships with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: unitus-cli is the command-line client that talks to a running Unitus node, usually the unitusd daemon or the wallet window. Use it for balances, addresses, sending UIS and checking node status. Keep the RPC port closed to the internet and never put your passphrase or private keys in a script.

<!-- ARTICLE-BODY-BEGIN -->

## Get unitus-cli from the release

The official release contains the desktop wallet unitus-qt, the node daemon unitusd and the command-line client unitus-cli. Install the release, then open a terminal in the program folder or use the full path to unitus-cli. The client connects to the node over RPC, so the node must be running first. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md">unitus.conf guide</a> shows the RPC settings the client uses.

## Common unitus-cli commands

Use `getblockcount` to read the current block height, `getbalance` to see the wallet balance and `getnewaddress` to create a receiving address. Use `gettransaction` with a transaction ID to inspect a transfer, and `sendtoaddress` to send UIS after you review the amount and fee. Add `-rpcport` or `-rpcuser` and `-rpcpassword` when the node uses custom values. Always keep the RPC port bound to localhost.

## Connect the CLI to your node

Start unitus-qt or unitusd and wait for the node to sync. Then run unitus-cli with the same configuration file or the same RPC port as the node. If the client cannot connect, confirm that the daemon is still running and that the port in unitus.conf matches. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-rpc.md">Unitus RPC guide</a> lists the port setting and common calls.

The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md">download overview</a> shows which release file contains the binaries for your system.

Download the binaries from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">Unitus Wallet release page</a> and check the checksum before you run them.

## FAQ
### Does Unitus Wallet support Electrum?
No. Unitus Wallet is a full node wallet and connects to the UNITUS network directly, not to Electrum servers.
### Can I use unitus-cli while the desktop wallet is open?
Yes. unitus-cli talks to the same node over RPC, so you can read balances and create addresses while the window is open.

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
- [Unitus RPC port and JSON-RPC calls](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-rpc.md)
- [configure unitus.conf for your node](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-node-config.md)
- [Unitus Wallet download overview](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-download.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
