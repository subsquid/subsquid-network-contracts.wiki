Worker installation instructions
================================

## Building from sources

1. Install prerequisites (Python, Rust, Protobuf).

```bash
apt install python3.11 python3.11-venv gcc protobuf-compiler
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

2. Clone & build network node.  
We recommend using GitHub tokens for downloading sources. You can generate it [here](https://github.com/settings/tokens).

```bash
git clone https://<YOUR_GITHUB_TOKEN>@github.com/subsquid/subsquid-network.git
cd subsquid-network/transport
cargo build --release --features rpc --bin node
```


3. Create a new Python virtual env and install the worker package.

```bash
python3.11 -m venv env
. env/bin/activate
pip install -U "subsquid-eth-archive[p2p-worker] @ git+https://<YOUR_GITHUB_TOKEN>@github.com/subsquid/archive.py.git"
```


4. Run the network node (assuming you are in the `subsquid-network/transport` directory). The command below uses `nohup`, you may also consider running it with `systemd`. The keyfile will be created at the provided path. The libp2p port, specified by the `--listen` flag, should be open (in the reference command below the node listens on `12345`):

```bash
nohup cargo run --release --features rpc --bin node -- --listen /ip4/0.0.0.0/tcp/12345 --key </path/where/you/want/to/store/your/network/key> --boot-nodes '12D3KooWSRvKpvNbsrGbLXGFZV7GYdcrYNh4W2nipwHHMYikzV58 /ip4/95.216.112.42/tcp/12345' --bootstrap --mode rpc > network.log 2>&1 &
```
Copy the peer ID that will be printed in the console. It will be needed for on-chain registration.

```
2023-06-21T08:58:23.042Z INFO  [node] Local peer ID: <THIS IS WHAT YOU NEED TO COPY>
```
If you see the error below in the console, ignore it.

```
2023-06-21T08:59:52.427Z ERROR [subsquid_network_transport::transport] Error broadcasting message: InsufficientPeers
```

5. Get some tSQD and register your peer ID on chain. First, insall `nodejs` version `12.x+` and `npm`. The recommended option is to install with [`nvm`](https://github.com/nvm-sh/nvm)

```bash
apt update
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash 
source ~/.bashrc  
nvm install --lts 
```
Clone the repo with scripts:

```bash
git clone https://<YOUR_GITHUB_TOKEN>@github.com/subsquid/subsquid-network-contracts.git
cd subsquid-network-contracts
npm ci
```

Register the worker using the private key of the wallet and the peer ID from Step 4.
The wallet must hold at least `100_000` tSQD and some `AGOR` for gas fees.

Run the worker registration script:

```bash
RPC_PROVIDER_URL=https://arbitrum-goerli.public.blastapi.io NETWORK_NAME=arbitrum-goerli npm run register-worker <peerID> <wallet key>
```

6. Setup read data access credentials via env variables:

```bash
cat <<EOF > .s3-access
export AWS_ACCESS_KEY_ID=66dfc7705583f6fd9520947ac10d7e9f
export AWS_SECRET_ACCESS_KEY=a68fdd7253232e30720a4c125f35a81bd495664a154b1643b5f5d4a4a5280a4f
export AWS_S3_ENDPOINT=https://7a28e49ec5f4a60c66f216392792ac38.r2.cloudflarestorage.com
export AWS_REGION=auto
EOF

source .s3-access
```

7. Run the worker process (in the console where you have your virtualenv active). You may run it with `systemd` instead of `nohup` to tolerate server restarts.

```bash
nohup python -m etha.worker.p2p --router-id 12D3KooWQER7HEpwsvqSzqzaiV36d3Bn6DZrnwEunnzS76pgZkMU --data-dir </path/where/you/want/to/store/downloaded/data> --proxy localhost:50051 > worker.log 2>&1 &
```

## Running using Docker

TBD
