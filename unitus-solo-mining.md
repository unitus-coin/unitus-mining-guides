![Unitus solo mining vs pool mining guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Solo Mining vs Pool Mining

Mine blocks yourself or share the work with a pool.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


A solo miner needs the full node from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: Solo mining gives your miner the full block reward when it finds a block, but blocks are rare. Pool mining pays small, steady shares of every block the pool finds. Solo mining needs a synced full node and a miner connected to it. Choose based on your hashrate, your patience and how much you want to manage yourself.

<!-- ARTICLE-BODY-BEGIN -->

## How solo mining works on Unitus

In solo mining, your miner works against your own node. When a miner on your machine finds a valid block, the full block reward and the transaction fees go to your wallet. Because UNITUS targets one block a minute across five algorithms, the chance that a single home miner finds the next block on an algorithm depends on its share of that algorithm's hashrate.

## What solo mining needs

You need a synced full node from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>, a miner that can use the node as its block source, and a wallet address that belongs to you.

The node must stay online and current. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-full-node.md">Unitus full node guide</a> explains what the node does.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md">reward maturity guide</a> explains why a solo reward stays immature until it has confirmations.

## Compare solo and pool mining

A pool pays shares more often and needs less setup, but takes a fee and pays out at its threshold. Solo mining keeps the full reward but can go a long time between blocks. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">mining pool guide</a> lists the pool questions to check. Test your hardware on a pool first, then decide whether solo mining fits the hashrate you have.

## FAQ
### Do I get the transaction fees in a solo block?
Yes. The block reward and the fees of the transactions in the block go to the miner that found it.
### Can I run a pool miner and a solo miner with the same wallet?
You can use the same receiving address for both. Point the pool miner at the pool and the solo miner at your own node.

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
- [what a Unitus full node does](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-full-node.md)
- [choose a Unitus mining pool](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md)
- [Unitus mining rewards and maturity](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
