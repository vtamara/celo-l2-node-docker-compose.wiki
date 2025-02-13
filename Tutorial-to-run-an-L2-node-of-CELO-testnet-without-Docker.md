# 1. Introduction

I wanted to run a Celo node for testnet on my operating system OpenBSD/adJ 7.6, where Docker doesn't work.  Thanks to God I was able to modify the repository https://github.com/celo-org/celo-l2-node-docker-compose in my branch `oustide-docker`  of my fork to work without Docker.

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

Run the script to do it with:
```
./scripts/prepare-and-run-op-geth.sh
```

This script will:

1. If needed clones and compiles `op-geth`  in `$CELO_PATH` (`./` by default)
2. In `$CELO_PATH` it creates the directories needed (i.e. `chainconfig`,  `scripts`, `shared` and `geth`)
3. Prepares the sequence of environment variables using the files `config/alfajores/op-geth.env` and  `.env` 
4. Runs `scripts/start-op-geth.sh`  with `env` to pass the sequence of environment variables

Of the default directory structure I want to emphazise on:

```
celo-l2-node-docker-compose
|- .op-geth-exp.env
|- op-geth
|   |- build
|     |- bin
|       |- geth
|-  
```

On its default operation you will end with a `geth` binary at `op-geth/build/bin/geth`

The last step will start an `op-geth` and some important things that you should be able to seen in its copious out are the following:
```
...
INFO [02-13|04:01:42.257] Chain ID:  44787 (unknown)                                                                                                            
INFO [02-13|04:01:42.257] Consensus: Optimism     
```

# 4. Prepare and run `op-node`


# 5. Sync

Initially log of `op-geth` will include several like:
```
INFO [02-13|04:09:59.807] Forkchoice requested sync to new head    number=38,482,479 hash=eb05bc..adf960
```
intermixed with fewer:
```
INFO [02-13|05:06:08.481] Syncing: chain download in progress      synced=0.23% chain=40.45MiB headers=126,130@31.57MiB bodies=86951@1.46MiB receipts=86951@7.41MiB eta=43h23m3.208s
```

Ignore the errors like:
```
WARN [02-13|05:06:08.582] Got error while sending a ping to InfluxDB, trying to recreate client err="Get \"http://influxdb:8086/ping\": context deadline exceeded (Client.Timeout exceeded while awaiting headers)"
```

while `op-node` will include later:
```
INFO [02-13|04:09:59.804] Received signed execution payload from p2p id=eb05bc..adf960:38482479 peer=16Uiu2HAkxBPYJ8jA45Ys6X7B7qS1bvGuqphJLvcwAnoxrkSrQ372 txs=2
INFO [02-13|04:09:59.804] Optimistically inserting unsafe L2 execution payload to drive EL sync id=eb05bc..adf960:38482479                                      
INFO [02-13|04:09:59.808] Sync progress                            reason="new chain head block" l2_finalized=000000..000000:0 l2_safe=000000..000000:0 l2_pending_safe=000000..000000:0 l2_unsafe=eb05bc..adf960:38482479 l2_backup_unsafe=000000..000000:0 l2_time=1,739,437,799 
```

# 5. Conclusions 