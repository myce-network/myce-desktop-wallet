![MYCE WALLET desktop wallet for YCE](assets/myce-wallet-download-app-banner.png)

# MYCE WALLET: Official Desktop Wallet for MYCE (YCE)

Hold, send, receive and stake YCE on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) | `5f3e9c1aa522c33076e610a8d334dbf6964d8c16714d19de93169219da0128e5` |
| [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) | `49e1413d7de88fb80fbbca92ac2e5ad5ed61acbd3117fd27daa28e47fe6f2883` |
| [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) | `8b6403f8c12245543769ba537136b777ea4dc326dd07a7f1ebca7c1143b410fe` |
<!-- SHA256-END -->


> MYCE WALLET keeps your YCE keys on your own computer and connects straight to the MYCE chain.

## What MYCE WALLET does for YCE holders

MYCE WALLET is the official desktop wallet for the MYCE (YCE) network, published in the myce-network GitHub account under the MIT license. It runs on Windows, macOS and Linux and keeps your keys in a wallet.dat file on your own computer. You do not create an account with anyone to hold or send YCE.

The wallet shows your balance and history, sends YCE to an address you checked, receives YCE on your own address and stakes YCE while the computer stays online. The built-in exchange screen shows the amount, the fee and the rate before you approve a swap. Wallet > File > Backup Wallet saves a wallet.dat copy that restores the wallet on a new computer.

The MYCE chain behind the wallet uses Scrypt, adds a block about every 60 seconds, has a 6-hour staking age, 100,000 YCE masternode collateral and a maximum supply of 250,000,000 YCE. The wallet reads that chain, so the current release v3.0.5 is the right base for every task described here.

## Wallet tasks, guide by guide,

Start with the [MYCE WALLET download guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md) to pick the file for your platform, and check the SHA-256 value before you run it. The [MYCE WALLET requirements page](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-requirements.md) lists the system each file needs: Windows 10 (1909) or later in 64-bit, macOS 12 or later, and x64 Linux with Ubuntu 20.04 or later.

- [MYCE WALLET setup steps](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md) cover the first window, the password, the wallet.dat backup and the first sync.
- [MYCE WALLET backup guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md) shows how to save wallet.dat with Wallet > File > Backup Wallet and where to keep the file.
- [MYCE WALLET restore guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md) moves your wallet.dat backup to a new computer and checks the balance after the sync.
- [MYCE WALLET send guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-send-yce.md) walks through the address check and the confirmation screen.
- [MYCE WALLET receive guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-receive-yce.md) shows your receiving address and how to verify a payment with the sender.
- [MYCE WALLET fees guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-fees.md) explains the network fee that every send carries.
- [MYCE WALLET update guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md) installs a new version over the old one and keeps your wallet data.
- [MYCE WALLET v3.0.5 release details](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-v3-0-5.md) lists the three files and the chain rules for the current version.

On the network side, the [MYCE staking guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md) explains how an open, synced wallet earns rewards, and the [MYCE masternode guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode.md) covers the 100,000 YCE collateral and the node side.

## Fixes for common wallet problems

When the wallet stops syncing, the [MYCE WALLET sync troubleshooting steps](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md) give the order that works: the current release first, then the system clock, disk space and a restart. If the app will not open at all, the [MYCE WALLET startup fix guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-opening.md) checks the install, the platform and the clock.

A balance that reads zero after a payment usually means the sync has not finished; the [MYCE WALLET balance guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-balance-zero.md) shows the checks in order. A send that waits belongs to the [MYCE WALLET pending transaction guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-pending-transaction.md), which explains how to read the status without sending twice.

For a forgotten password, the [MYCE WALLET password guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-password.md) shows the safe restore path from your wallet.dat backup. If staking does not start, the [MYCE WALLET staking fixes](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking-not-working.md) list the checks for the stake minter.

## Questions holders ask

### Is MYCE WALLET free to use?
Yes. Download the wallet from the official release page and run it on your own computer. The only cost of a send is the network fee in YCE, explained in the [MYCE WALLET fees guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-fees.md).

### Which file do I install?
Choose the Windows EXE, the macOS DMG or the Linux ZIP for your system. The [MYCE WALLET download guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md) matches each file to its platform, and the [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md) verifies it before the first run.

### Can I move my wallet to another computer?
Yes. Back up wallet.dat on the old computer with Wallet > File > Backup Wallet and load it on the new one, as the [MYCE WALLET restore guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md) describes.

### Where do I check a YCE transaction?
Copy the transaction ID from the wallet and paste it into the MYCE block explorer; the [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md) explains the page.

### Does the wallet hold other coins?
MYCE WALLET holds MYCE (YCE). Its exchange screen reviews swaps into other assets, and the [MYCE WALLET exchange guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-exchange.md) shows how to read that screen.

## Keep the wallet safe

Never share your wallet.dat file, your password or recovery words with anyone. The [MYCE WALLET security checklist](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md) lists the habits that keep a wallet safe, and the [MYCE WALLET scam guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-scam.md) shows how a fake support request looks. Report a fake page through the myce-network GitHub account.

## How to install MYCE WALLET

### Windows
Quick install (CMD, PowerShell or Git Bash):

```cmd
curl.exe -fLo setup.exe https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe
powershell.exe -NoProfile -Command "Start-Process ./setup.exe"
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe">myce-wallet-v3.0.5-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5f3e9c1aa522c33076e610a8d334dbf6964d8c16714d19de93169219da0128e5`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg">myce-wallet-v3.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `49e1413d7de88fb80fbbca92ac2e5ad5ed61acbd3117fd27daa28e47fe6f2883`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install (no quick install command for this file):
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip">myce-wallet-v3.0.5-linux.zip</a>.
2. Extract the ZIP archive to a folder you control.
3. Open the extracted folder and start the MYCE WALLET program.

Check the download: run the command below and compare the result with `8b6403f8c12245543769ba537136b777ea4dc326dd07a7f1ebca7c1143b410fe`.

```bash
sha256sum myce-wallet-v3.0.5-linux.zip
```


## About and license

MYCE WALLET is the official desktop wallet for the MYCE chain, in the myce-network GitHub account. The source code in this repository is published under the MIT license; read the LICENSE file for the full terms. The chain began as Mycellium in December 2017 and renamed to MYCE (YCE) in May 2018.
