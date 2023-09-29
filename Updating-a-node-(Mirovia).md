# Updating a node

It is crucial to run the most-up-date release on a worker node. Otherwise, there is a risk that the worker is excluded from serving queries and thus will get less rewards or no rewards at all.

**Current Mirovia release: 0.1.4**

## Docker installation

For workers run with docker, the update is straightforward:

```
docker pull subsquid/p2p-worker:mirovia
docker pull subsquid/rpc-node:mirovia
docker compose up -d --force-recreate worker
```

## Sources

_Note, that building from sources is recommended only for experienced node operators and Unix/Linux. The Subsquid team has limited capacity to provide support. We recommend a docker-based setup for most users_

For worker nodes built from sources, replace GITHUB_TOKEN with the token published to the Mirovia Testnet Runners TG group and run:

```
pip install --upgrade --force-reinstall "subsquid-eth-archive[p2p-worker] @git+https://GITHUB_TOKEN@github.com/subsquid/archive.py.git@mirovia"
```

Afterwards, restart the worker. We recommend running the worker as a `systemd` service.
