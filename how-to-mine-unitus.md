![Unitus mining getting started guide](assets/unitus-wallet-guide-article-banner.png)

# How to Mine Unitus (UIS) on Your Computer

Choose an algorithm, set up a wallet and connect a miner to a pool.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Get the wallet for your mining payout from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> page.

Short answer: UNITUS is a proof-of-work coin that you can mine on a CPU or GPU depending on the algorithm. Pick one of the five algorithms for your hardware, create a wallet address for payouts, and connect a miner program to a pool or solo node. Mined rewards need 180 confirmations before you can spend them.

<!-- ARTICLE-BODY-BEGIN -->

## Pick an algorithm for your hardware

The network uses Argon2d, Yescrypt, Lyra2REv2, Skein and X11, and every algorithm targets a block every five minutes. Argon2d and Yescrypt work well on CPUs, while the other algorithms also run on GPUs. Read the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md">Unitus mining algorithms guide</a> before you download a miner, because the algorithm you choose decides which miner program and pool port you need.

## Set up a Unitus wallet for payouts

Create a receiving address in the wallet you installed from the <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">current Unitus Wallet release</a>.

Use that address as the payout address on your pool account, and back up the wallet file before you mine. Wait for the node to finish syncing so the first reward shows up with the right balance. You can also merge mine supported algorithms with a parent chain, as described in the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-merge-mining.md">merge mining guide</a>.

## Connect a miner to a pool

Create an account or worker on a pool that supports the algorithm you chose, then point your miner at the pool address and port. Start with a low thread count and check the log for accepted shares. When the shares flow, the pool pays your accumulated balance to your wallet address. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">Unitus mining pool guide</a> lists what to check before you commit hardware.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md">reward maturity guide</a> explains when the payout becomes spendable in your wallet after it arrives.

## FAQ
### Can I mine Unitus on a laptop?
Yes, with Argon2d or Yescrypt on the CPU. Watch the temperature and the electricity cost, and lower the thread count if the laptop gets too hot.
### Do I need a full node to mine?
No. Pool mining only needs a wallet address. Solo mining needs a synced full node and a block template from it.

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
- [when mined UIS becomes spendable](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
