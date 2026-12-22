![Unitus Wallet swap safety guide](assets/unitus-wallet-guide-article-banner.png)

# Is the Unitus Wallet Swap Safe? Fees, Limits and Risks

Read the quote, the fee and the limit before you confirm a swap.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Use only <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the official Unitus Wallet release</a> for swaps.

Short answer: The Unitus Wallet swap is safe when you run the official release and read the quote before you confirm. The screen shows the rate, the fee and the limits for the pair. Check all three, confirm that the destination address belongs to you, and start with a small amount before a large swap.

<!-- ARTICLE-BODY-BEGIN -->

## Fees and limits before you swap

The swap window shows the amount you send, the rate, the fee and the amount you receive. The network fee for the UIS transaction is separate from the swap service fee, so read each line. Limits apply to each swap and appear in the window before you confirm. Values move with the market, so the quote you see is the one that counts for that swap. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-swap.md">Unitus Wallet swap guide</a> walks through the full flow.

## Is the Unitus swap legit?

A swap is only as safe as the software you run and the address you use. Download the wallet from the official release page, verify its checksum and never use a swap link sent by a message or an advert. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md">Unitus Wallet safety checks</a> show how to confirm the official sources. If a site promises a fixed rate or asks for your wallet file or passphrase, stop and close it.

## Keep the swap safe

Set the destination address carefully and check it twice before you confirm. Start with a small test amount to confirm that the destination receives the result. Keep the wallet encrypted and your backup current. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-fees.md">fee guide</a> explains the 0.01 UIS minimum on the network side. If the swap window shows an error, do not repeat the swap until the first attempt clears.

Use only the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">official Unitus Wallet release</a> when you run a swap.

## FAQ
### What are the Unitus swap limits?
The swap window shows the minimum and maximum for the selected pair before you confirm. Limits can change with market conditions.
### Can a swap be reversed?
No. A confirmed swap is final. Check the address, the amount and the rate before you confirm, and test with a small amount first.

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
- [how to swap UIS in Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-swap.md)
- [Unitus Wallet safety checks](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md)
- [Unitus Wallet fees and minimum fee](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-fees.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
