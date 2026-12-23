![validity-UTXO_server UTXO index and chain data server](assets/validity-wallet-desktop-staking-download-app-banner.png)

# validity-UTXO_server

The UTXO index and server for Validity chain data used by wallet tools. The downloads below are the companion Validity Wallet desktop app.

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


## What this repository does
validity-UTXO_server provides the UTXO index and server side for Validity chain data. A UTXO index tracks unspent transaction outputs so a wallet or a network tool can look up which coins exist at an address and which outputs a new transaction may spend. The server exposes that indexed view to Validity tools, which lets a desktop client or a companion service answer balance and history questions from one consistent source.

Validity Wallet is the official desktop client for the Validity (VAL) proof-of-stake network. It keeps keys in wallet.dat on the user's computer and downloads and verifies the chain itself. The wallet tools around it use indexed chain data when they need a fast lookup away from the local node. The companion app on this page is the wallet that end users install on Windows, macOS and Linux for receiving, sending, staking and the VAL to USDT swap.

The Validity network began as Radium (RADS) and became Validity (VAL) at a 1:1 rate, announced on 21-22 December 2020. The current desktop release is v13.2.1.1 and carries the fee fix near block 5312140.

## Who uses it
Wallet developers use validity-UTXO_server when they need an indexed view of unspent outputs instead of walking the full chain for every lookup. Node operators and infrastructure teams run the server to support local tools, block explorers and wallet workflows that ask about balances and transactions. Support teams use it to compare what a user sees in a wallet with the indexed chain data behind a transaction.

The server is infrastructure, not a place for private keys. Users keep keys in the official Validity Wallet desktop client under a password they choose, and they back up wallet.dat to an offline drive. A test server can run on a development machine, while a public server belongs on a host with a stable connection and enough disk for the chain index.

## Setup
To run the UTXO server, start with a machine that can reach the Validity network and a Validity chain data source you control. Set up the runtime and build steps listed in this repository for your operating system, then start the indexer and let it read the chain data and build its index. Once the index is current, point your wallet tool or explorer at the server address you configured.

Keep the UTXO data on reliable disk with free space for growth. For the companion wallet, install the current release from the official release page, let the full-node sync finish and back up wallet.dat before you move funds.

When the chain data changes after a repair or a reindex, let the indexer read the new data and catch up before you restart the server. The companion wallet and the server should follow the same main chain; if a wallet shows an old balance while a block explorer shows a newer one, check which side is behind before you change either setup. The wallet itself checks every block as a full node, so a stalled local wallet can be fixed on the wallet side with the current release, peers and the reindex prompt.

Keep test data separate from any index built for real users, and record the chain height when you take a backup of the index. Document the server address and the data source for the people who connect tools to it, because a wallet or explorer that points at an old address will look out of date even when the chain data is current.

## Contents
The repository holds the indexing code that reads Validity chain data into unspent transaction outputs, the server code that answers lookup requests, the configuration samples that set the data source and listen address, and the build and packaging files. Documentation in the repository covers the setup path and the request format that connected tools use.

The guides in the Validity hubs explain the user-facing tasks that depend on this data: checking a transaction in the Validity explorer, understanding a balance while the wallet syncs and confirming a withdrawal from an exchange. Each guide links the current wallet release so a tool setup and a user setup stay aligned.

## Documentation and license
The main documentation for end users is the Validity Wallet README at <a href="https://github.com/validitycoin/validity-wallet">validitycoin/validity-wallet</a>. The companion app downloads are listed in the download block above, and every release file is published with its SHA-256 value on the <a href="https://github.com/validitycoin/validity-wallet/releases/latest">release page</a>.

The Validity Wallet desktop app is free and open source under the MIT licence, and the full licence text sits in the main repository. For wallet tasks in plain words, start with the <a href="https://github.com/validitycoin/validity-wallet-guide">Validity Wallet guide hub</a> and the <a href="https://github.com/validitycoin/validity-core-help">Validity Core help hub</a>.
