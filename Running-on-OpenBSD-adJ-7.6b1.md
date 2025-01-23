
# 1. Notes of usage on Linux

```
$ uname -a
Linux servidor-j 6.8.0-51-generic #52-Ubuntu SMP PREEMPT_DYNAMIC Thu Dec  5 13:09:44 UTC 2024 x86_64 x86_64 x86_64 GNU/Linux
$ lsb_release --all
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.1 LTS
Release:        24.04
Codename:       noble
$ git --version
git version 2.43.0
$ node --version
v20.17.0
```

According to <https://docs.celo.org/cel2/l2-operator-guide> we cloned <https://github.com/celo-org/celo-l2-node-docker-compose> and made few improvements that were merged: <https://github.com/celo-org/celo-l2-node-docker-compose/pull/24>.  In a first Linux where we tried it didn't present any progress.

From this second attemp we notice 8 docker containers running in parallel:
* op-geth
* eigenda-proxy
* prometheus
* grafana
* healthcheck
* op-node
* influxdb
* historical-rpc-node

By default in runs a "Snap sync node".

It stopped due to low disk space (under 2G).

Stopped with
```
docker compose down
```
Anyway log saved.

Reading https://docs.optimism.io/builders/node-operators/tutorials/mainnet I think it should be nough to run op-geth and then op-node with the correct parameters.


# 2. Attempting to run on OpenBSD `op-geth` 

I created the following directory strucuture:

```
.
|-- celo-l2-node-docker-compose #clone of github.com:vtamara/celo-l2-node-docker-compose
|-- celo-op-geth    # clone of github.com:vtamara/celo-op-geth
`-- celo-optimism   # clone of github.com:celo-org/optimism.git
```

# Changes to mimic docker of op-geth

`docker-compose.yml` includes:

```
  op-geth:
    platform: linux/amd64
    image: us-west1-docker.pkg.dev/devopsre/celo-blockchain-public/op-geth:celo-v2.0.0-rc1
    restart: unless-stopped
    stop_grace_period: 5m
    entrypoint: /scripts/start-op-geth.sh
    env_file:
      - ./envs/${NETWORK_NAME}/op-geth.env
      - .env
    volumes:
      - ./envs/${NETWORK_NAME}/config:/chainconfig
      - ./scripts/:/scripts
      - shared:/shared
      - ${DATADIR_PATH}:/geth
    ports:
      - ${PORT__OP_GETH_HTTP:-9993}:8545
      - ${PORT__OP_GETH_WS:-9994}:8546
      - ${PORT__OP_GETH_P2P:-39393}:${PORT__OP_GETH_P2P:-39393}/udp
      - ${PORT__OP_GETH_P2P:-39393}:${PORT__OP_GETH_P2P:-39393}/tcp
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

We want to run from the directory `celo-l2-node-docker-composer`, from there we run:

```
cat alfajores.env envs/alfajores/op-geth.env > .env
ln -s envs/alfajores/config chainconfig
mkdir shared
mkdir geth
```

The script `scripts-adJ/start-op-geth.sh` was modified to load the environment. Environment changed to use ./geth instead of /geth

And run with
./scripts-adJ/start-op-geth.sh

# Compilation of celo-op-geth

# Compilation of op-node of celo-optimism

# Running scripts 

In `celo-l2-node-docker-compose` we changed the script to use the binaries produced