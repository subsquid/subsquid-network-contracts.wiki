
#  Worker installation instructions
================================
## Requirements

To run a single worker you need:

* 4 vCPU
* 16GB RAM
* 1TB SSD 
* Stable 24/7 Internet connection, at least 1Gbit
* public IP and two ports open for incoming TCP traffic (default is 12345 and 9090, but can be changed)
* `100_000` `tSQD` tokens
* Some `AGOR` (Arbitrum Goerli) 

A single account can register multiple workers.

There are two options two run the worker:
1. using Docker,
2. from sources.

Please refer to the appropriate section for further instructions.

## FAQ

### Where do I find PEER_ID ?

It is printed when you run `keygen` (see steps for running worker).

I is also in the first line of the worker log output. For docker setup, check the container `docker contrainer ls` and inspect the 
`rpc_node` container logs with `docker logs -f <rpc_node_container_id>`

If you install from service, check `network.log` file to where the logs are written.

In both cases, the log line you are looking for should look like this

```
INFO  [subsquid_network_transport::transport] Local peer ID: <THIS IS WHAT YOU NEED TO COPY>
```

### How do I get `tSQD` tokens ?

Fill the form and follow the emails and announcements. We will reach out via e-mail or TG to confirm address.

### I see `Insufficient peers...` error in the worker logs

Just ignore it

### Can I move my worker to another server

Yes, copy the key file (located in the `key` file located at `KEY_PATH`) to the new working directory before starting. You don't need to re-register your worker.

### I have just started my worker but see no logs

This is normal. Wait for a few minutes and the logs should show the incoming data being downloaded.

### Should I build it from source or run with Docker?

Docker is easier to setup. Building from sources is suitable only for experienced Linux/Unix users.

### How do I check that my worker is updated to the latest version?

Check the [pings endpoint](https://scheduler.testnet.subsquid.io/workers/pings) and locate the version by the PeerID.

### Which Linux distro is recommended?

We recommend Ubuntu 22.04 LTS

### I see `error from daemon in stream: Error grabbing logs`

This is a docker issue, not a problem with the worker. Look at [this GitHub issue](https://github.com/docker/for-linux/issues/140) and [this Stackoverflow thread](https://stackoverflow.com/questions/46843711/docker-error-grabbing-logs-invalid-character-x00-looking-for-beginning-of-v) for more context.

### How do I check if my worker is up-to-date and runnning?

Copy your peer ID, and look for an entry on [this page](https://scheduler.testnet.subsquid.io/workers/pings). If the last ping timestamp is <1 minute ago, and the listed version is recent, you should be good. Alternatively, you can use [this Python script](https://gist.github.com/Wiezzel/6e7577ee439b055a28d6980b0a217aa4).

## Running using Docker

#### Prerequisites
* Docker engine (tested with version 24.0.4)
* Docker compose (tested with version 2.19.1)

#### Steps


1. Create a new directory and save this `run_worker.sh` script in it.
```bash
#!/usr/bin/env sh

docker compose --version >/dev/null || (echo "Docker compose not installed"; exit 1)

if [ ! -d "$1" ]
then
    echo "Provided data directory ($1) does not exist. Usage: $0 <DATA_DIR> <DOCKER_COMPOSE_ARGS>"
    exit 1
fi

# Get absolute path
DATA_DIR="$(cd "$(dirname -- "$1")" >/dev/null; pwd -P)/$(basename -- "$1")"
echo "Using data dir $DATA_DIR"
shift

export USER_ID=$(id -u)
export GROUP_ID=$(id -g)

cat <<EOF > docker-compose.yml
version: "3.8"

services:

  rpc_node:
    image: subsquid/rpc-node:0.1.6
    environment:
      P2P_LISTEN_ADDR: /ip4/0.0.0.0/tcp/${LISTEN_PORT:-12345}
      RPC_LISTEN_ADDR: 0.0.0.0:50051
      BOOT_NODES: >
        12D3KooWSRvKpvNbsrGbLXGFZV7GYdcrYNh4W2nipwHHMYikzV58 /dns4/testnet.subsquid.io/tcp/22345,
        12D3KooWQC9tPzj2ShLn39RFHS5SGbvbP2pEd7bJ61kSW2LwxGSB /dns4/testnet.subsquid.io/tcp/22346
      KEY_PATH: /app/data/key
    volumes:
      - ./:/app/data
    user: "${USER_ID}:${GROUP_ID}"
    ports:
      - "${LISTEN_PORT:-12345}:${LISTEN_PORT:-12345}"

  worker:
    depends_on:
      rpc_node:
        condition: service_healthy
    image: subsquid/p2p-worker:0.1.6
    environment:
      PROXY_ADDR: rpc_node:50051
      SCHEDULER_ID: 12D3KooWQER7HEpwsvqSzqzaiV36d3Bn6DZrnwEunnzS76pgZkMU
      LOGS_COLLECTOR_ID: 12D3KooWC3GvQVqnvPwWz23sTW8G8HVokMnox62A7mnL9wwaSujk
      AWS_ACCESS_KEY_ID: 66dfc7705583f6fd9520947ac10d7e9f
      AWS_SECRET_ACCESS_KEY: a68fdd7253232e30720a4c125f35a81bd495664a154b1643b5f5d4a4a5280a4f
      AWS_S3_ENDPOINT: https://7a28e49ec5f4a60c66f216392792ac38.r2.cloudflarestorage.com
      AWS_REGION: auto
      SENTRY_DSN: https://3d427b41736042ae85010ec2dc864f05@o1149243.ingest.sentry.io/4505589334081536
      RPC_URL: https://arbitrum-goerli.publicnode.com/
      MAX_GET_LOG_BLOCKS: 49000
    volumes:
      - ${DATA_DIR}:/app/data
    ports:
      - "${PROMETHEUS_PORT:-9090}:9090"
    user: "${USER_ID}:${GROUP_ID}"
    deploy:
      resources:
        limits:
          memory: 16G
EOF

exec docker compose "$@"
```

2. Generate your `key` file by running the following command in the newly created directory. It will display your peer ID – please copy this ID, as it will be needed for on-chain worker registration.
    ```
    $ docker run --rm subsquid/rpc-node:0.1.6 keygen >key
    Your peer ID: <THIS IS WHAT YOU NEED TO COPY>
    ```
    ⚠️ **Note:** Please make sure the generated file is safe and secure (i.e. it will not be deleted accidentally and cannot be accessed by unauthorized parties).

3. Get `100_000` tSQD and some `AGOR` and register your peer ID on chain.
    ```
    docker run --rm subsquid/worker-registration:mirovia <PEER_ID> <WALLET_PRIVATE_KEY>
    ```

4. Make the `run_worker.sh` script executable and run `./run_worker.sh <DATA_DIR> up -d` to start the node. `<DATA_DIR>` is a directory where the downloaded data will be stored – please make sure it exists and can accommodate up to 1 TB of data. If you want to use a different port than the default 12345, set `LISTEN_PORT` environment variable.

5. Check the container statuses with `docker contrainer ls`. Check the worker logs using `docker logs -f worker-1`. After some time the worker should output the downloaded data chunks. See [Docker docs](https://docs.docker.com/engine/reference/commandline/logs/) for a reference of Docker commands.

## Building from sources

1. Install prerequisites (Python, Rust, Protobuf).

    ```bash
    apt install python3.11 python3.11-venv gcc protobuf-compiler
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
    ```

2. Clone & build network node. Obtain `GITHUB_TOKEN` in the private node operator chat.

    ```bash
    git clone --branch 0.1.6 https://GITHUB_TOKEN@github.com/subsquid/subsquid-network.git
    cd subsquid-network/transport
    cargo build --release --bin node
    ```

3. Create a new Python virtual env and install the worker package. Use the same GITHUB_TOKEN as on the previous step.

    ```bash
    python3.11 -m venv env
    . env/bin/activate
    pip install -U "subsquid-eth-archive[p2p-worker] @ git+https://GITHUB_TOKEN@github.com/subsquid/archive.py.git@0.1.6"
    ```

4. Generate your key file by running the following command (assuming you are in the `subsquid-network/transport` directory). It will display your peer ID – please copy this ID, as it will be needed for on-chain worker registration.
    ```bash
    cargo run --bin keygen > <FILE PATH WHERE YOUR KEY WILL BE SAVED>
    Your peer ID: <THIS IS WHAT YOU NEED TO COPY>
    ```


5. Get some tSQD and register your peer ID on chain. First, insall `nodejs` version `12.x+` and `npm`. The recommended option is to install with [`nvm`](https://github.com/nvm-sh/nvm)

    ```bash
    apt update
    curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash 
    source ~/.bashrc  
    nvm install --lts 
    ```

    Register the worker using the private key of the wallet and the peer ID from Step 4.
    The wallet must hold at least `100_000` tSQD and some `AGOR` for gas fees.

    Run the worker registration script using [subsquid-network package](https://www.npmjs.com/package/subsquid-network):

    ```bash
    npm i -g subsquid-network
    RPC_PROVIDER_URL=https://arbitrum-goerli.public.blastapi.io NETWORK_NAME=arbitrum-goerli npx subsquid-network-register <peerID> <wallet key>
    ```

6. Run the network node (assuming you are in the `subsquid-network/transport` directory). The command below uses `nohup`, you may also consider running it with `systemd`. The keyfile will be created at the provided path. The libp2p address and port, specified by the `--p2p-listen-addr` flag, should be open (in the reference command below the node listens on `12345`):

    ```bash
    nohup cargo run --release --bin node -- \
        --p2p-listen-addr /ip4/0.0.0.0/tcp/12345 \
        --key <FILE PATH WHERE YOUR KEY IS SAVED> \
        --boot-nodes '12D3KooWSRvKpvNbsrGbLXGFZV7GYdcrYNh4W2nipwHHMYikzV58 /dns4/testnet.subsquid.io/tcp/22345' \
        --boot-nodes '12D3KooWQC9tPzj2ShLn39RFHS5SGbvbP2pEd7bJ61kSW2LwxGSB /dns4/testnet.subsquid.io/tcp/22346' \
        --bootstrap \
        --mode rpc \
        > network.log 2>&1 &
    ```

    If you see the error below in the console, ignore it.

    ```
    2023-06-21T08:59:52.427Z ERROR [subsquid_network_transport::transport] Error broadcasting message: InsufficientPeers
    ```


7. Setup read data access credentials, sentry, and RPC via env variables:

    ```bash
    cat <<EOF > .worker-env
    export AWS_ACCESS_KEY_ID=66dfc7705583f6fd9520947ac10d7e9f
    export AWS_SECRET_ACCESS_KEY=a68fdd7253232e30720a4c125f35a81bd495664a154b1643b5f5d4a4a5280a4f
    export AWS_S3_ENDPOINT=https://7a28e49ec5f4a60c66f216392792ac38.r2.cloudflarestorage.com
    export AWS_REGION=auto
    export SENTRY_DSN=https://3d427b41736042ae85010ec2dc864f05@o1149243.ingest.sentry.io/4505589334081536
    export MAX_GET_LOG_BLOCKS=49000
    EOF

    source .worker-env
    ```

8. Run the worker process (in the console where you have your virtualenv active). You may run it with `systemd` instead of `nohup` to tolerate server restarts.

    ```bash
    nohup python -m sqa.worker.p2p \
        --scheduler-id 12D3KooWQER7HEpwsvqSzqzaiV36d3Bn6DZrnwEunnzS76pgZkMU \
        --logs-collector-id 12D3KooWC3GvQVqnvPwWz23sTW8G8HVokMnox62A7mnL9wwaSujk \
        --data-dir </path/where/you/want/to/store/downloaded/data> \
        --proxy localhost:50051 \
        --prometheus-port <port_on_which_you_want_to_expose_prometheus_metrics> \
        --rpc-url https://arbitrum-goerli.publicnode.com/ \
        > worker.log 2>&1 &
    ```

## Retiring the worker
Withdrawing an active worker is done in 2 steps:

1. Execute this command to unregister the worker.
    ```
    docker run subsquid/worker-registration:mirovia <PEER_ID> <WALLET_PRIVATE_KEY> deregister
    ```

2. Wait for an epoch to end (currently max 30 minutes) and execute this command. The bond will immediately be transferred back to your wallet.
    ```
    docker run subsquid/worker-registration:mirovia <PEER_ID> <WALLET_PRIVATE_KEY> withdraw
    ```

