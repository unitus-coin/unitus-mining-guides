![Unitus Skein mining guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Skein Mining Setup Guide

Mine Skein blocks, track your shares and collect the rewards.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Get the wallet for payouts from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: Skein is one of the five UNITUS mining algorithms and targets one block every five minutes. Use a miner that supports Skein, connect it to a pool that pays UIS for Skein shares, and use a receiving address from your own wallet. Keep the miner running long enough to see stable accepted shares before you judge the result.

<!-- ARTICLE-BODY-BEGIN -->

## Skein mining on Unitus explained

Skein has been part of the UNITUS network alongside the other algorithms, and every Skein block adjusts its difficulty after it is found. The algorithm has its own share of the network and its own target time, so Skein miners compete with each other rather than with the whole network. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md">mining algorithms guide</a> compares Skein with Argon2d, Yescrypt, Lyra2REv2 and X11.

## Set up Skein mining step by step

Install the wallet from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>, sync the node and create a receiving address.

Download a miner with Skein support and enter the pool address, port, worker name and payout address. Start with a modest thread or intensity setting, then check the log for accepted shares. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">Unitus mining pool guide</a> explains how to confirm that a pool lists Skein before you connect.

## Track shares and rewards

The miner log shows accepted and rejected shares, and the pool dashboard shows your balance. Accepted shares earn a share of the pool payout, and the pool sends UIS to your address when the balance passes its threshold. Mined coins then need 180 confirmations before they can be spent, as the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md">reward maturity guide</a> explains.

## FAQ
### Can Skein be merge-mined?
Yes. Every algorithm on UNITUS supports merge mining with a parent chain that supports auxiliary proof of work.
### Why are my Skein shares rejected?
Check the pool port, the algorithm name and the worker name. A wrong port on a multi-algorithm pool is the most common cause.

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
- [Unitus mining algorithms compared](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md)
- [choose a Unitus mining pool](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md)
- [Unitus mining rewards and maturity](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
