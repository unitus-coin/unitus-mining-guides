![Unitus Dogecoin merge mining guide](assets/unitus-wallet-guide-article-banner.png)

# How to Merge Mine Unitus with Dogecoin

Use one mining setup and collect rewards from both chains.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Create your Unitus payout address with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: Merge mining UNITUS with Dogecoin means your miner works on Dogecoin and UNITUS at the same time. Use a pool that supports merged mining for both chains, enter a Dogecoin address and a Unitus address, and choose an algorithm that both networks share. Each chain pays its own reward into its own address.

<!-- ARTICLE-BODY-BEGIN -->

## What you need for Dogecoin merge mining

You need a Unitus Wallet address from the release at <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>, a Dogecoin wallet address, and a miner that supports merged mining.

Dogecoin uses Scrypt while UNITUS uses Argon2d, Yescrypt, Lyra2REv2, Skein and X11, so merged mining runs through the auxiliary proof of work path in the pool. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-merge-mining.md">Unitus merge mining guide</a> explains how auxiliary proof of work combines the two chains.

## Connect the miner and check both payouts

Pick a pool that lists merged mining for Dogecoin from the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">mining pool guide</a>. Create a worker, enter both payout addresses and start the miner with a modest thread or intensity setting. Watch the log for accepted shares, then check both pool dashboards to confirm that the shares register under each chain. Fix rejected shares before you leave the miner running.

## Track maturity on both chains

Dogecoin and UNITUS each have their own confirmation and maturity rules. On the Unitus side, mined rewards need 180 confirmations before they can be spent, as the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md">reward maturity guide</a> explains. The Dogecoin payout follows the parent chain rules and the pool threshold. Keep both wallet files backed up and let both nodes sync before you check balances.

## FAQ
### Can any algorithm be merge-mined with Dogecoin?
Merge mining depends on the pool and the parent chain support. All five UNITUS algorithms support auxiliary proof of work, so check the pool list for the supported combinations.
### Does merge mining double my electricity cost?
No. The miner does one job and submits the result to both chains. The second reward is extra work output from the same mining session, not a second mining session.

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
- [how Unitus merge mining works](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-merge-mining.md)
- [choose a Unitus mining pool](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md)
- [Unitus mining rewards and maturity](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
