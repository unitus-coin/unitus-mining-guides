![Unitus mining alternatives comparison guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus vs Monero, Raptoreum, Verus and Myriadcoin for CPU Mining

A neutral comparison of algorithms, merge mining and hardware fit.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


The wallet you need for UNITUS mining comes from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: Unitus, Monero, Raptoreum, Verus and Myriadcoin are all proof-of-work networks that you can mine on home hardware. They differ in algorithm count, merge mining support and the hardware they favor. This article compares the facts that affect a mining setup, not prices or profit.

<!-- ARTICLE-BODY-BEGIN -->

## Unitus compared with Monero

Monero uses one CPU-friendly algorithm, RandomX, and does not support merge mining on its own. UNITUS uses five algorithms and every one supports auxiliary proof of work. With UNITUS, a miner can pick Argon2d or Yescrypt for a CPU and merge mine with a parent chain that supports it. The wallet from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> includes a full node.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md">Unitus algorithms guide</a> describes each option in detail before you pick one.

## Unitus compared with Raptoreum and Verus

Raptoreum is known for a multi-algorithm proof-of-work design and CPU mining, and Verus uses its own proof-of-work and proof-of-stake chain. UNITUS is a Bitcoin Core 0.14.2 fork with five algorithms and merge mining on all of them. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-merge-mining.md">Unitus merge mining guide</a> explains the auxiliary proof of work path that UNITUS uses.

## Unitus compared with Myriadcoin and Dogecoin

Myriadcoin also uses multiple algorithms, and Dogecoin is the common merge mining parent chain in this category. UNITUS supports AuxPoW on every algorithm, so a miner can earn Dogecoin rewards while working on UNITUS through a pool. Read the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-dogecoin-merge-mining.md">Dogecoin merge mining guide</a> for a worked pool and miner setup.

Check pool support in the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">mining pool guide</a> before you commit hardware to a coin.

| Feature | Unitus | Monero | Raptoreum | Verus | Myriadcoin | Dogecoin |
| --- | --- | --- | --- | --- | --- | --- |
| Proof of work | Yes | Yes | Yes | Yes, plus proof of stake | Yes | Yes |
| Multiple algorithms | Yes, five | No | Yes | Yes | Yes | No |
| Merge mining on each algorithm | Yes | No | Varies by pool | Yes | Yes | As parent chain |
| Full node wallet included | Yes | Separate | Separate | Separate | Separate | Separate |

## FAQ
### Which of these coins can be merge-mined with Unitus?
Unitus can be merge-mined with a parent chain that supports auxiliary proof of work, such as Dogecoin. Pool support decides which combination you can run.
### Does this article recommend a coin to mine?
No. Compare the technical facts on this page with your hardware and electricity cost, and check the current network data for each coin.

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
- [how Unitus merge mining works](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-merge-mining.md)
- [choose a Unitus mining pool](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
