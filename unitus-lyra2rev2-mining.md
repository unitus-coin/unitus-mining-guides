![Unitus Lyra2REv2 mining guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Lyra2REv2 Mining: GPU and CPU Setup

Use a Lyra2REv2 miner and connect to a pool that pays UIS.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Create your payout address with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: Lyra2REv2 replaced Blake256 on UNITUS in February 2016 and is one of the five current algorithms. It targets a block every five minutes and has CPU and GPU miners available. Set up a miner with Lyra2REv2 support, choose a pool that lists the algorithm, and enter your wallet payout address.

<!-- ARTICLE-BODY-BEGIN -->

## Lyra2REv2 on the Unitus network

Lyra2REv2 has secured UNITUS blocks since the February 2016 hard fork, and it remains one of the five algorithms today. Each algorithm has its own block target and difficulty, so your Lyra2REv2 miner competes only with other miners on the same algorithm. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md">Unitus mining algorithms guide</a> shows how the five targets fit together.

## Prepare the miner and wallet

Download a miner that lists Lyra2REv2 support and check its source before you run it. On the wallet side, install the build from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>, let the node sync and copy a receiving address from the receive screen.

Back up the wallet file before you mine. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-cpuminer.md">cpuminer guide</a> covers common miner options such as threads and pool settings.

## Join a Lyra2REv2 pool

Create a worker on a pool that supports Lyra2REv2 and enter the pool address and port in your miner. Point the miner at your wallet payout address and start with a low intensity or thread count. Check the log for accepted shares and fix rejected shares before you leave the miner running. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">mining pool guide</a> lists the questions to ask before you choose a pool.

## FAQ
### Does Lyra2REv2 work better on a GPU or a CPU?
GPUs usually win on Lyra2REv2, but a modern CPU can still mine it. Compare accepted shares on the hardware you have.
### When did Unitus switch to Lyra2REv2?
Lyra2REv2 replaced Blake256 in February 2016. The network later added Argon2d in June 2017.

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
- [set up cpuminer for Unitus](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-cpuminer.md)
- [choose a Unitus mining pool](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
