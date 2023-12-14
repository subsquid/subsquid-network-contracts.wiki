# Updating a node

It is crucial to run the most-up-date release on a worker node. Otherwise, there is a risk that the worker is excluded from serving queries and thus will get less rewards or no rewards at all.

**Current Mirovia release: 0.1.6**

## Docker installation

For workers run with docker, the update is straightforward:
1. Stop the containers with `docker compose down`
2. Download the latest `run_worker.sh` script ([here](https://github.com/subsquid/subsquid-network-contracts/wiki/Mirovia-worker-installation#steps))
3. Start the containers using the script `./run_worker.sh <DATA_DIR> up -d`

## Sources

_Note, that building from sources is recommended only for experienced node operators and Unix/Linux. The Subsquid team has limited capacity to provide support. We recommend a docker-based setup for most users_

For worker nodes built from sources, replace GITHUB_TOKEN with the token published to the Mirovia Testnet Runners TG group and run:

```
pip install --upgrade --force-reinstall "subsquid-eth-archive[p2p-worker] @git+https://GITHUB_TOKEN@github.com/subsquid/archive.py.git@0.1.6"
```

Afterwards, restart the worker. We recommend running the worker as a `systemd` service.
