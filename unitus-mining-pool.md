![Unitus mining pool guide](assets/unitus-wallet-guide-article-banner.png)

# How to Choose a Unitus Mining Pool

Check the algorithm, the payout rules and the pool status.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Get a payout address from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> before you join a pool.

Short answer: A mining pool combines the work of many miners and splits the rewards. Choose a pool that supports your algorithm, shows its payout threshold and fees, and has working connections. Check payout rules for each algorithm before you commit hardware. Keep in mind that pools are run by third parties, so check that a pool is available before you start.

<!-- ARTICLE-BODY-BEGIN -->

## What a Unitus mining pool does

A pool accepts shares from your miner and pays your balance to the wallet address you set. The pool handles reward distribution and lets small miners earn steady payouts instead of waiting for a solo block. The wallet that receives the payouts comes from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>, and you need one address for each algorithm's pool account.

## Questions to ask before you join a pool

Check that the pool lists the algorithm you mine and that it supports merged mining if you want it. Read the fee, the minimum payout and the payout schedule. Look at recent blocks and pool status so you know the pool is active. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md">reward maturity guide</a> explains the 180-confirmation rule that applies after the pool pays you.

## Switch pools without losing work

If a pool stops connecting, you can move to another pool with the same worker name and payout address. Check the pool status before you move, because pools are run by third parties and can be offline. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-pool-not-connecting.md">pool connection fix guide</a> shows how to diagnose a failed connection.

The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-solo-mining.md">solo mining comparison</a> explains when mining without a pool makes sense.

## FAQ
### Which Unitus mining pool pays UIS?
Use a pool that lists UNITUS and the algorithm you mine. Pool availability changes, so check the pool status before you connect.
### Do I need an account on the pool?
Most pools ask for a worker name and a payout address. The worker name can be a label you choose, and the address receives the rewards.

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
- [fix a Unitus pool connection error](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-pool-not-connecting.md)
- [Unitus mining rewards and maturity](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-rewards.md)
- [Unitus solo mining vs pool mining](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-solo-mining.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
