![Unitus Wallet swap guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Wallet Swap: Convert UIS to BTC or USDT

Swap from inside the wallet with the rate shown before you confirm.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Open the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> to use the swap screen.

Short answer: Unitus Wallet includes a swap screen that converts UIS to BTC or USDT inside the app. Enter the amount, read the rate and the fee on screen, then confirm the swap. The result goes to the address shown in the swap window. Check the rate, the fee and the limits before you confirm any large amount.

<!-- ARTICLE-BODY-BEGIN -->

## How the Unitus Wallet swap works

The swap screen quotes a rate for UIS to BTC or USDT and shows the fee before you confirm. The wallet prepares the transaction and sends the UIS from your own wallet, so your keys stay on your computer. The service that fills the other side of the swap receives the UIS and sends the result to the address in the swap window. Read the amount you will receive and the fee carefully before you press confirm.

## Steps for a UIS to BTC or USDT swap

Open the swap tab, choose the direction, enter the amount and check the rate and limits. Add a destination address if the window asks for one, then review the summary. When the numbers look right, confirm the swap and enter your passphrase if the wallet is encrypted. Keep the window open until the status shows that the swap is complete. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-swap-safety.md">swap safety guide</a> lists the fees, limits and risk points to check first.

## After the swap completes

Check your balance and the transaction history for the UIS side, and confirm that the BTC or USDT arrives at the address you set. If the swap window reports an error, check the wallet version and note the message before you try again. The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-receive.md">receiving and sending guide</a> explains how to read the transaction list.

For general safety habits, read the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md">Unitus Wallet safety checks</a> before you connect a wallet to any service.

Get the swap build from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">official Unitus Wallet release page</a> and check its checksum first.

## FAQ
### Which pairs does the Unitus Wallet swap support?
The swap screen converts UIS to BTC or USDT and shows the available direction and limit before you confirm.
### Do I need a separate exchange account for the swap?
No. The swap runs from the wallet on your own computer, to the address shown in the swap window.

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
- [Unitus Wallet swap fees, limits and risks](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-swap-safety.md)
- [create a receiving address in Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-receive.md)
- [Unitus Wallet safety checks](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-safe.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
