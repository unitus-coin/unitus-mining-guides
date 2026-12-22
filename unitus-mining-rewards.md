![Unitus mining rewards and maturity guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Mining Rewards: When Can You Spend Mined UIS?

Understand confirmations, immature balances and spendable coins.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


See your real balance in <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: Mined UIS needs 180 confirmations before the reward can be spent, about three hours at one block a minute. Until then the wallet shows the coins as immature. Pool payouts follow the same rule once the pool sends them to your address. After the reward matures, you can send it and pay the 0.01 UIS minimum fee.

<!-- ARTICLE-BODY-BEGIN -->

## The 180-confirmation maturity rule

A block reward is credited to the miner only after 180 blocks build on top of the block that was found. The rule protects the network from blocks that are later removed. At one block a minute on average, that wait is about three hours. The wallet shows the reward in the transaction history and marks it as immature until the confirmation count reaches the limit.

## Track immature and spendable UIS

Open the transaction history and find the mined reward entry. A reward with fewer than 180 confirmations is not yet spendable, and a transfer that tries to spend it is rejected. Wait for the confirmation count to reach the limit, then send the coins normally. The <a href="https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-block-reward.md">block reward guide</a> explains how much each block pays.

The <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-receive.md">receiving and sending guide</a> shows the full send flow with the fee step.

## Fees and pool payouts

Every transfer pays a fee of at least 0.01 UIS, and the fee goes to the miner who includes the transaction. If a transaction fails with a fee or input error, read the error and follow the <a href="https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-transaction-rejected.md">rejected transaction guide</a>.

A pool first collects your share balance and then sends UIS to your address when the balance passes the payout threshold. Keep the wallet current from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> so payouts sync correctly.

## FAQ
### Why are my mined UIS immature?
The block reward needs 180 confirmations before it can be spent. At one block a minute that takes about three hours.
### Do pool payouts need 180 confirmations too?
Once the pool sends a payout to your address, the coins are treated as a received payment. They are spendable after enough confirmations for the amount you send.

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
- [Unitus block reward and emission schedule](https://github.com/unitus-coin/unitus-node-guides/blob/HEAD/unitus-block-reward.md)
- [create a receiving address in Unitus Wallet](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-receive.md)
- [fix a rejected Unitus Wallet transaction](https://github.com/unitus-coin/unitus-wallet-guides/blob/HEAD/unitus-wallet-transaction-rejected.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
