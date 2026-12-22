![Unitus pool connection troubleshooting guide](assets/unitus-wallet-guide-article-banner.png)

# Unitus Pool Not Connecting: Fix Timeouts and Login Errors

Find the failed line in the miner log and reconnect.

## Downloads - v0.14.2.4

<p align="center"><a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`unitus-wallet-v0.14.2.4-win.exe`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`unitus-wallet-v0.14.2.4-macos.dmg`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`unitus-wallet-v0.14.2.4-linux.zip`](https://github.com/unitus-coin/unitus-wallet/releases/latest/download/unitus-wallet-v0.14.2.4-linux.zip) |


Keep your payout wallet current with <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a>.

Short answer: When a Unitus pool connection fails, read the miner log first. Timeouts usually come from a wrong pool address or port, an offline pool or a firewall. Authentication errors usually come from a wrong worker name or payout address. Fix the setting named in the log, restart the miner and confirm accepted shares.

<!-- ARTICLE-BODY-BEGIN -->

## Find the cause of the pool connection failure

The first error line in the miner log names the failure. A connection timeout points at the pool address, the port or the network path. An authentication error points at the worker name or the payout address. Read the exact text before you change anything, and compare it with the settings on the pool dashboard. The <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md">mining pool guide</a> lists the settings every pool asks for.

## Fix timeouts and authentication errors

Confirm the pool address and port with the pool, and check that the port belongs to the algorithm you selected. On a multi-algorithm pool, the wrong port is the most common reason shares are rejected or the connection hangs. Check that the firewall allows the miner to make outbound connections. For an authentication error, re-enter the worker name and the payout address, then check the miner configuration against the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-cpuminer.md">cpuminer setup guide</a>.

## Confirm shares after reconnecting

When the connection works, the log shows accepted shares. Watch the count for a few minutes and check the pool dashboard for the worker. If the miner reports an unknown algorithm or a wrong port, check the <a href="https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md">mining algorithms guide</a> for the correct algorithm name.

Keep the wallet from <a href="https://github.com/unitus-coin/unitus-wallet/releases/latest">the current Unitus Wallet release</a> synced so payouts appear in the history.

## FAQ
### The pool disconnects every few minutes. What should I check?
Check the network stability, the miner version and the pool status page. A pool that is offline drops connections until it returns.
### Do rejected shares mean the pool is broken?
Not always. A wrong port, a stale share or a pool restart can cause rejections. Read the log line that names the reason.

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
- [choose and check a Unitus mining pool](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-pool.md)
- [set up cpuminer for Unitus](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-cpuminer.md)
- [Unitus mining algorithms compared](https://github.com/unitus-coin/unitus-mining-guides/blob/HEAD/unitus-mining-algorithms.md)
- [current Unitus Wallet release](https://github.com/unitus-coin/unitus-wallet/releases/latest)
