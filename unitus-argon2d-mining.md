![Unitus Argon2d mining guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Argon2d Mining: CPU Settings and Threads

Set up cpuminer for Argon2d, tune threads and watch accepted shares.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Use <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> to create and protect your payout address.

Short answer: Argon2d is the CPU algorithm on UNITUS, also listed as argon2d-uis or argon2d4096. Create a wallet address, install a cpuminer build that supports Argon2d, and point it at a pool address and port. Start with a conservative thread count and raise it while the hashrate improves and the CPU stays cool.

<!-- ARTICLE-BODY-BEGIN -->

## What Argon2d mining does on Unitus

Argon2d is one of the five algorithms that secure the UNITUS network, and it targets one block every five minutes. Because it is designed for CPU mining, it lets people mine with ordinary computers instead of specialized hardware. The wallet from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a> creates the payout address and lets the node sync the reward history.

## Set up cpuminer for Argon2d

Download a cpuminer build that supports the Argon2d algorithm and check its source and checksum before you run it. Configure the pool address, port, worker name and your wallet payout address. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-cpuminer.md">Unitus cpuminer guide</a> explains each option and the Windows build notes.

Pick a pool from the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">mining pool guide</a> and confirm that it supports Argon2d before you start.

## Tune threads for your CPU

The thread count changes the hashrate on most CPUs. Start with one thread below the number of cores, watch accepted shares and temperature, and add threads while the results improve. Community guides from the early days noted that the best setting depends on the CPU model, so test on your own machine rather than copying a number. Keep the miner running long enough to compare averages.

## FAQ
### How many threads should I use for Argon2d?
Start with the number of physical cores or one less, then test one step at a time. Stop raising threads when the hashrate stops improving or the CPU overheats.
### When can I spend the UIS I mined?
Mined rewards need 180 confirmations, about three hours, before the coins become spendable. The pool also has its own payout rules.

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
- [set up cpuminer for Unitus](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-cpuminer.md)
- [choose a Unitus mining pool](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md)
- [Unitus mining rewards and maturity](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
