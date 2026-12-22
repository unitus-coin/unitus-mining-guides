![Unitus mining algorithms guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Mining Algorithms: Which One Fits Your Hardware

Compare Argon2d, Yescrypt, Lyra2REv2, Skein and X11.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


The wallet for your payout address comes from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: UNITUS uses five proof-of-work algorithms, and each one targets a block every five minutes with its own difficulty adjustment. Argon2d and Yescrypt are designed for CPU mining, while Lyra2REv2, Skein and X11 also have GPU miners. All five algorithms can be merge-mined. Choose one that matches the hardware you already own.

<!-- ARTICLE-BODY-BEGIN -->

## The five Unitus mining algorithms

The network secures blocks with Argon2d, Yescrypt, Lyra2REv2, Skein and X11. Each algorithm has its own chain of blocks and its own difficulty, and the network targets one block a minute across all five. That means no single algorithm controls the timing of the chain. The node enforces the rules for every algorithm, and the wallet from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> carries those rules.

## Match the algorithm to your hardware

Argon2d, also seen in older listings as argon2d-uis or argon2d4096, is the CPU-friendly option that community guides tuned on home computers. Yescrypt is another CPU choice with good results on modern processors. Lyra2REv2, Skein and X11 are older algorithms with GPU miners available. Read the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-argon2d-mining.md">Argon2d mining guide</a>.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-yescrypt-mining.md">Yescrypt mining guide</a> for CPU setups before you pick one.

## Watch network hashrate and difficulty

The hashrate and difficulty of each algorithm change with the miners who join or leave it. A rise in miners usually raises the difficulty on that algorithm, so your share of the rewards changes with the network. Check current figures on the explorer or a pool stats page before you calculate profit. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">mining pool guide</a> explains how pool shares and payouts work.

## FAQ
### Which Unitus algorithm is best for a CPU?
Argon2d and Yescrypt are the main CPU algorithms. Try both and compare your accepted shares before you settle on one.
### Where can I check the current hashrate?
Pool stats pages and network explorers list the current hashrate and difficulty for each algorithm.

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
- [Unitus Argon2d mining setup](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-argon2d-mining.md)
- [Unitus Yescrypt mining setup](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-yescrypt-mining.md)
- [how to choose a Unitus mining pool](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
