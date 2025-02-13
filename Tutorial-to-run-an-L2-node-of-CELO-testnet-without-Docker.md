# 1. Introduction

If you are interested in understand by practicing how a CELO node operates, this tutorial might be for you.  It will help you to run a CELO node for testnet without Docker, to hopefully get a better idea  on how the moving parts coordinate.

Personally I wanted to run a Celo node for testnet on my operating system OpenBSD/adJ 7.6, where Docker doesn't work.  Thanks to God I was able to modify the repository https://github.com/celo-org/celo-l2-node-docker-compose in my branch `oustide-docker`  to work without Docker.

In the process I received help from the developers of the Celo blockchain and I could send 2 Pull Requests that were merged to improve the celo-org/celo-l2-node-docker-compose repository.

In this tutorial I explain how to run a node without Docker using my branch of the repository.  This procedure can be done on OpenBSD/adJ but also on Linux.


# 2. Requirements and initial configuration

As the original repository explains the hardware requirements are:
* 16GB+ RAM
* 500 GB SSD (NVME Recommended)
* 100mb/s+ Download

Regarding software go 1.23, a shell (`zsh` and `bash` tested) and either two terminals  or `tmux` with two panels (to run `op-geth` in one and `op-node` in the  other).

The following screenshots shows two platforms that we used to test:

1. OpenBSD/adJ 7.6 with `tmux`
    ![image](https://github.com/user-attachments/assets/c777ba12-7ed7-448c-8588-5273f002326b)

2. Ubuntu 20.04.6 in a CodeSpace of github with 2 terminals
    ![image](https://github.com/user-attachments/assets/d9ba501c-adac-4fd2-9e0a-d69ae69b57b8)

Clone the branch `outside-docker` of this repository:

```
git clone --branch outside-docker git@github.com:vtamara/celo-l2-node-docker-compose
cd  celo-l2-node-docker-compose
```

And prepare the `.env`:

```
cp alfajores.env .env
```

# 3. Prepare and run `op-geth`

Run the script 
```
./scripts/prepare-and-run-op-geth.sh
```

This script will:

1. If needed clones and compiles `op-geth`  in `$CELO_PATH` (`./` by default)
2. In `$CELO_PATH` it creates the directories needed (i.e. `chainconfig`,  `scripts`, `shared` and `geth`)
3. Prepares the sequence of environment variables using the files `config/alfajores/op-geth.env` and  `.env` 
4. Runs `scripts/start-op-geth.sh`  with `env` to pass the sequence of environment variables

After this, if you used the default $CELO_PATH as `./` your directory `celo-l2-node-docker-compose` will have several new directories and files including:

```
celo-l2-node-docker-compose
...
|-- chainconfig
|   |-- genesis.json
|   `-- rollup.json
...
|-- geth
|   |-- geth
|   |   |-- LOCK
|   |   |-- chaindata
|   |   |   |-- 000012.sst
...
|   |-- geth.ipc
|   `-- keystore
...
|-- op-geth
...
|   |-- build
|   |   |-- bin
|   |   |   `-- geth
...
`-- shared
    |-- jwt.txt
    `-- op-node_p2p_priv.txt
```

And the terminal of `op-geth` will have  a lot of messages, one important that you need to see to be sure that everything is goin good is:
```
...
INFO [02-13|04:01:42.257] Chain ID:  44787 (unknown)                                                                                                            
```
the log will also include some warnings to ignore for the moment:
```
...
WARN [02-13|05:06:08.582] Got error while sending a ping to InfluxDB, trying to recreate client err="Get \"http://influxdb:8086/ping\": context deadline exceeded (Client.Timeout exceeded while awaiting headers)"
...
```


# 4. Prepare and run `op-node`

Run the script
```
./scripts/prepare-and-run-op-node.sh
```

After that $CELO_PATH will have new directories including:

```
celo-l2-node-docker-compose
...
|-- opnode_discovery_db
|   |-- 000002.ldb
...
|-- opnode_peerstore_db
|   |-- 000004.log
...
|-- optimism
...
|   |-- op-node
...
|   |   |-- bin
|   |   |   `-- op-node
...
```

And the copious output will show that it is syncing as explained below.


# 5. Syncing with testnet

We noted that `op-node` doesn't require much memory but `op-node` does, in fact, for us it stopped with an error `fatal error: out of memory` that we solve by running before `op-node`:

```sh
ulimit -d 127000000
ulimit -s 10000
ulimit -l 120000
ulimit -m 12000000
```

After that we noticed that it required less than 5G of RAM to sync. While it syncs it will log several messages of the form:
```
INFO [02-13|04:09:59.807] Forkchoice requested sync to new head    number=38,482,479 hash=eb05bc..adf960
```
that after some seconds will produce in the log of `op-node` a corresponding message with the same hash:
```
INFO [02-13|04:09:59.804] Received signed execution payload from p2p id=eb05bc..adf960:38482479 peer=16Uiu2HAkxBPYJ8jA45Ys6X7B7qS1bvGuqphJLvcwAnoxrkSrQ372 txs=2
```

Less frequently in the `op-geth` log you will see percentage advanced in messages of the form:
```
INFO [02-13|05:06:08.481] Syncing: chain download in progress      synced=0.23% chain=40.45MiB headers=126,130@31.57MiB bodies=86951@1.46MiB receipts=86951@7.41MiB eta=43h23m3.208s
```

You will need to wait more than 4 hours to see a synced percentage close to 100%:
```
INFO [02-13|11:25:01.572] Syncing: chain download in progress      synced=99.98%  chain=31.91GiB   headers=38,502,346@14.51GiB  bodies=38,500,298@10.53GiB  receipts=38,500,298@6.87GiB   eta=4.801s            
```

And then it will be fully synced and will start to produce different messages while it increases the precentage of the chain index:
```
INFO [02-13|11:53:58.941] Chain head was updated                   number=38,509,831 hash=d89341..c0fcd0 root=66d7f9..465629 elapsed=131.916883ms  age=8m7s
INFO [02-13|11:53:59.525] Aborting state snapshot generation       root=367bca..5d9745 in=4d37a9..0e0a70 at=c4d3dc..2aca74 accounts=257,046             slots=6,955,533            storage=536.25MiB dangling=0 elapsed=28m56.045s    eta=1h6m59.491s
INFO [02-13|11:53:59.535] Resuming state snapshot generation       root=94f30b..647f1e in=4d37a9..0e0a70 at=c4d3dc..2aca74 accounts=257,046             slots=6,955,533            storage=536.25MiB dangling=0 elapsed=28m56.055s    eta=1h6m59.514s
INFO [02-13|11:53:59.791] Imported new potential chain segment     number=38,509,832 hash=ceb25b..8a6bf9 blocks=1         txs=1         mgas=0.044  elapsed=626.598ms     mgasps=0.070  age=8m7s    snapdiffs=3.02KiB  triediffs=1.57MiB   triedirty=919.74KiB
INFO [02-13|11:53:59.808] Chain head was updated                   number=38,509,832 hash=ceb25b..8a6bf9 root=53e66b..459a68 elapsed=16.101773ms   age=8m7s
INFO [02-13|11:54:07.618] Upgrading chain index                    type=bloombits percentage=22
```





# 6. Conclusions 
