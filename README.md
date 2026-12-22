![Unitus mining guides banner](assets/unitus-wallet-guide-hub-banner.png)

# Unitus Mining Guides: Mine UIS with CPU, GPU and Pools

Step-by-step guides for mining UNITUS (UIS) on the five proof-of-work algorithms.

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


> Pick an algorithm, configure the miner and get paid to your Unitus Wallet address.

## What this guide set solves

UNITUS (UIS) is a fair-launch, multi-algorithm proof-of-work coin with no premine. The network accepts work on five algorithms: Argon2d, Yescrypt, Lyra2REv2, Skein and X11. Each algorithm targets one block every five minutes, so the network targets one block a minute overall, and difficulty adjusts after every block for each algorithm. Every algorithm can be merge-mined with a supported parent chain. This guide set shows how to start mining on a home computer, which algorithm fits your hardware, how to configure cpuminer, how to connect to a pool, how merge mining works, how the mining calculator works and when a mined reward becomes spendable. Every problem guide points back to the current release, because the wallet that receives your payouts and the node rules come from that build. Start with the how-to guide, pick one algorithm, run a short test with a low thread count and check the accepted shares before you commit more hardware.

## Mining setup guides

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/how-to-mine-unitus.md">how to mine Unitus guide</a> walks through the full setup from wallet address to accepted shares.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md">mining algorithms guide</a> compares Argon2d, Yescrypt, Lyra2REv2, Skein and X11 for different hardware.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-cpuminer.md">cpuminer guide</a> covers the miner setup, thread settings and Windows notes.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-argon2d-mining.md">Argon2d guide</a> explains CPU settings and thread counts for the Argon2d algorithm.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-yescrypt-mining.md">Yescrypt guide</a> explains the CPU setup for Yescrypt.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-lyra2rev2-mining.md">Lyra2REv2 guide</a> explains the GPU and CPU setup for Lyra2REv2.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-skein-mining.md">Skein guide</a> explains the miner setup for the Skein algorithm.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-x11-mining.md">X11 guide</a> explains the miner setup for the X11 algorithm.

## Pool, merge mining and reward guides

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">mining pool guide</a> explains how to choose a pool and what to check before you join one.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-pool-not-connecting.md">pool connection fix guide</a> explains how to fix timeouts and login errors.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-solo-mining.md">solo mining comparison</a> explains the difference between solo mining and pool mining.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-merge-mining.md">merge mining explainer</a> explains how auxiliary proof of work works on UNITUS.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-dogecoin-merge-mining.md">Dogecoin merge mining guide</a> walks through a merged mining setup with Dogecoin.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-calculator.md">mining calculator guide</a> explains what a Unitus mining calculator needs and how to read its results.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md">mining rewards guide</a> explains the 180-confirmation maturity rule and spendable coins.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-alternatives.md">mining alternatives comparison</a> compares Unitus with Monero, Raptoreum, Verus and Myriadcoin.

## Common problems and quick fixes

A miner that cannot connect usually has the wrong pool address, port or algorithm name. Read the first error line in the log, then compare it with the pool dashboard. A share that is rejected on a multi-algorithm pool often comes from the wrong port. A mined reward that cannot be spent yet is immature and needs 180 confirmations, about three hours at one block a minute. A worker that shows no accepted shares needs the firewall and the payout address checked. For every problem, start from the release linked in the downloads block above.

## Questions people ask

### Which algorithm should a beginner choose?
Start with Argon2d or Yescrypt if you mine on a CPU. Both are designed for ordinary processors and the guides give starter settings. Compare them with the other options in the algorithms guide before you install a GPU miner.

### Can I mine UIS without a pool?
Yes. Solo mining gives the full block reward and transaction fees to your own node when it finds a block, but blocks are rare for a small miner. Compare both paths in the solo mining comparison.

## About and license

These guides are part of the Unitus Wallet project. The main application lives in [unitus-wallet](https://github.com/unitus-coin/unitus-wallet), and the companion guides cover the wallet and node. The miner build information lives in [unitus-cpuminer](https://github.com/unitus-coin/unitus-cpuminer). The software is governed by the open-source license in the unitus-wallet repository; read the license file before you redistribute it.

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

