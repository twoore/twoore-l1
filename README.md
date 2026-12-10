# Twoore L1

Peer-to-peer private cash. Fair launch. No premine. No ICO.

## What it is

Twoore L1 is a privacy-preserving blockchain built on ring-signature
cryptography. Every transaction hides the sender behind decoy signatures.
Every coin that exists was mined — there is no premine, no ICO, no
founders allocation.

## Network parameters

| Parameter | Value |
|-----------|-------|
| Algorithm | ASIC-resistant proof-of-work |
| Block time | 120 seconds |
| Address prefix | `Be...` |
| RPC port | 9342 (localhost only) |
| P2P port | 9343 |
| Coinbase maturity | 60 confirmations |
| Premine | None |

## Build from source

### Prerequisites

**macOS:**

1. Install Xcode Command Line Tools:
   ```bash
   xcode-select --install
   ```

2. Two options for dependencies:

   **Option A — Prebuilt binaries (fastest):**
   Download from [Releases](https://github.com/twoore/twoore-l1/releases/latest)
   and skip to "Run a full node" below.

   **Option B — Build from source:**
   Install dependencies using MacPorts:
   ```bash
   sudo port install cmake boost libevent openssl pkgconfig autoconf automake libtool
   ```

**Linux (Ubuntu / Debian):**

```bash
sudo apt update
sudo apt install -y build-essential cmake pkg-config libboost-all-dev libssl-dev libzmq3-dev libunbound-dev libsodium-dev libunwind8-dev liblzma-dev libreadline6-dev libldns-dev libexpat1-dev git autoconf automake libtool
```

### Build

```bash
git clone https://github.com/twoore/twoore-l1.git
cd twoore-l1
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF
make -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)
```

Binaries:

- `build/src/twoored` — full node
- `build/src/miner` — CPU miner
- `build/src/simplewallet` — wallet CLI

## Run a full node

```bash
mkdir -p ~/.twoore-v1
~/twoore-l1/build/src/twoored --data-dir ~/.twoore-v1 --p2p-bind-port 9343 --rpc-bind-port 9342 --add-peer PEER_IP:9343 --detach
```

Replace `PEER_IP` with a current peer. Peer list: https://twoore.org

Check sync:

```bash
curl -s http://127.0.0.1:9342/getheight | python3 -m json.tool
```

## Create a wallet

```bash
~/twoore-l1/build/src/simplewallet --daemon-address 127.0.0.1:9342 --generate-new-wallet ~/.twoore-v1/wallets/mywallet.wallet
```

Choose a password and write down the 25-word seed. The seed is the only recovery — lose it and the coins are gone.

The wallet prints its address (starting with `Be...`). Save it.

**Back up immediately:**

```bash
cp -a ~/.twoore-v1/wallets ~/twoore-l1-wallet-backup-$(date +%Y%m%d)
```

## Mine to your own address

```bash
~/twoore-l1/build/src/miner --address YOUR_V1_ADDRESS --daemon-address 127.0.0.1:9342 --threads 4
```

Leave running. It reports blocks found and hash rate.

## Check balance

```bash
~/twoore-l1/build/src/simplewallet --daemon-address 127.0.0.1:9342 --wallet-file ~/.twoore-v1/wallets/mywallet.wallet
```

Inside the wallet, run `refresh` then `balance`. Coins unlock after 60 confirmations.

## License

See [LICENSE](LICENSE).
