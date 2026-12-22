![Unitus cpuminer setup guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus cpuminer: Setup, Threads and Windows Notes

Get the miner binary, point it at a pool and tune the threads.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Use <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> for the wallet that receives your pool payouts.

Short answer: cpuminer is the CPU miner family used for the Argon2d and Yescrypt algorithms on UNITUS. Download a build that supports the algorithm and check its source and checksum, then point it at a pool address and port with your payout address. Start with a conservative thread count and raise it while accepted shares improve.

<!-- ARTICLE-BODY-BEGIN -->

## Get cpuminer and check the binary

Download cpuminer from its official repository or from a build linked by the project, and check the checksum of the file before you run it. Antivirus programs sometimes flag mining software as a false positive because of its behavior. When that happens, consult the security vendor's documentation and confirm the file source rather than adding an exception for an unknown file. For the algorithm setup itself, follow the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-argon2d-mining.md">Argon2d mining guide</a>.

## Point cpuminer at a Unitus pool

Enter the pool address and port, a worker name and your wallet payout address in the miner configuration. The pool must list the algorithm you chose, and a wrong port on a multi-algorithm pool is the most common reason for rejected shares. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-yescrypt-mining.md">Yescrypt mining guide</a> covers the other CPU algorithm.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">Unitus mining pool guide</a> explains how to check pool support for the algorithm you chose.

## Tune threads and read errors

Set a thread count around the number of physical cores, then watch hashrate, temperature and accepted shares. Add threads only while the hashrate improves and the processor stays cool. Read the first error line in the miner log when shares are rejected, and check the pool dashboard for your balance. Keep the wallet on the release from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the Unitus Wallet release page</a> and let the node sync so you can see payouts arrive.

## FAQ
### How do I mine Unitus on Windows?
Use a cpuminer build that supports Windows and the algorithm you picked. The Argon2d setup guide covers the wallet side and the pool settings in order.
### Why does antivirus flag cpuminer?
Mining software uses CPU resources and can trigger heuristic detection. Check the file source and checksum, and follow the vendor's guidance instead of disabling protection.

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
- [choose a Unitus mining pool](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
