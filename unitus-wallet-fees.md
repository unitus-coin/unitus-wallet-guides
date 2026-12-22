![Unitus Wallet fee guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Wallet Fees: The 0.01 UIS Minimum Explained

How the wallet calculates the fee and where it goes.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Fee calculation comes with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: Every UNITUS transaction pays a fee, and the network sets a minimum of 0.01 UIS. Unitus Wallet calculates the fee for you and adds it to the transaction. The fee goes to the miner who includes the transaction in a block. A transaction below the minimum is rejected by the network.

<!-- ARTICLE-BODY-BEGIN -->

## How the Unitus Wallet fee is calculated

The wallet looks at the size of the transaction and the current network rule, then sets a fee at or above the 0.01 UIS minimum. You see the amount before you confirm the transfer. A transaction that pays less than the minimum is invalid and will not be relayed. The rule exists so miners have a reason to include transfers even after the block reward has fallen.

## What happens when the fee is too low

A low fee causes the transfer to be rejected and the coins stay in your wallet. Read the error message and send again with a fee above the minimum. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-transaction-rejected.md">rejected transaction fix guide</a> lists the other common causes, including immature coins and spent inputs.

Read the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md">reward maturity guide</a> to see when mined UIS becomes spendable in your wallet.

## Fees on updates and swaps

The network fee is separate from any service fee shown in the swap screen. Before you confirm a swap, read the rate and the fee on screen and check that both match what you expect. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-swap.md">Unitus Wallet swap guide</a> walks through the steps. For ordinary transfers, keep the default fee unless the network is busy and you want faster inclusion.

Check the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">latest Unitus Wallet release</a> before you send a payment so fee rules stay current.

## FAQ
### Who receives the transaction fee?
The miner who includes the transaction in a block receives the fee. Fees go back to the people securing the network.
### Can I send a transaction with a zero fee?
No. The network rejects any transaction with a fee below 0.01 UIS. Unitus Wallet does not offer a free transaction option.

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
- [fix a rejected Unitus Wallet transaction](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-transaction-rejected.md)
- [when mined UIS becomes spendable](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md)
- [how the Unitus Wallet swap works](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-swap.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
