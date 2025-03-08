# 1. Introduction

If you are interested in understanding more about CELO, its upcoming L2 infrastructure and how a CELO node works by doing, this tutorial might be for you. It will help you to test a CELO node for testnet Alfajores without Docker.

Our experiment  just allows to test a CELO node in Alfajores, not to put one into production, because it doesn't have metrics, neither healthcheck, neither allows to run a node with historical data.

Personally, what mobtivated me was testing a Celo node on my OpenBSD/adJ 7.6 operating system, where Docker does not work. Thanks to God and some help of the Celo blockchain developers in [Discord](https://discord.gg/celo), I've advanced and learned by:
* Slightly modifying the <https://github.com/celo-org/celo-l2-node-docker-compose> repository in my [oustide-docker](https://github.com/vtamara/celo-l2-node-docker-compose/tree/outside-docker) branch.
* Porting the tool `just` to adJ/OpenBSD
* Proposing 2 small Pull Requests for the upstream repository that were merged:
  * https://github.com/celo-org/celo-l2-node-docker-compose/pull/24
  * https://github.com/celo-org/celo-l2-node-docker-compose/pull/33
* Studying ethereum, op-stack and eigenda-proxy.


# 2. Concepts

A blockchain (like Bitcoin) is a public ledger where the history of transactions/states and maintained in blocks, joining one block to the next one with cryptographic functions to ensure its validity and security.    The state includes the balance of each wallet/address and is public and available with a blockchain explorer.

In the practice this allows for example that Alice sends 5 coins from her wallet (using her private key) with balance 10 to the wallet of Bob (knowing his public key/address) with inital balance 3, and that after the transaction, all the validators will agree that the Alice wallet has 5 coins and that Bob's wallet ends with 8 coins minus transaction fees (supposing no one else interacted with Alice's and Bob's wallets during that transaction), and the transaction will be visible with a blockchain explorer as well as their balances and history of transactions.

In Ethereum and the blockchains that work with Proof-of-Stake the validity of the sequence of blocks and transactions is certified by several validators/computers that execute the transactions independently to ensure that all of them obtain the same state.  Besides as described in the {Ethereum Yellow Paper} as part of the state of Ethereum there are contracts/programs that can be called by the transactions and are executed by the EVM (Ethereum Virtual Machine) each time a new state must be calculated and that modify the state.

In the practice this allows for example that Alice interacts with the contracts of Uniswap to invest part of her coins in a liquidity pool, and later that she can wihtdraw her liquidity with interest.  

The popularity of these tools has brought slow transactions and increased transaction costs.  The op-stack is a proposal to solve these two problems, the op-stack it is an open source stack of software used by several blockchains (including CELO, Base, Optimism) to run their own blockchain with its own governance as quasi-ethereums called L2 but connected to Ethereum called L1. According to https://docs.optimism.io/stack/rollup/overview any blockchain based on the op-stack has has 2 very important components:
* `op-geth` based on ethereum tool geth, that is the execution engine (EVM to calculate state and do consensus betweeen validators) but runs independently of Ethereum at the speed of their validatos and the prices that their governance decide.
* `op-node`, the rollup node that does the interaction between L1 (Etherum) and L2 (e.g. Celo), compressing information sent to L1 and sending in economical ways.


# 3. Our modification to the `celo-l2-node-docker-composer` repository

Out of the 8 docker components of the original `celo-l2-node-docker-compose` repository we just "de-dockerized" 3 in our branch:

| Docker component | De-dockerized | Why |
|---|---|---|
| op-geth | Yes | Execution of the L2 |
| op-node | Yes | Roll up L1-L2 |
| eigenda-proxy | Yes |  Proxy and cache to make faster operations |
| healthcheck | No | Specific for Docker, not needed for testing.|
| prometheus | No | Just for metrics, not needed for testing |
| grafana | No | Just for metrics, not needed for testing |
| influxdb | No | Just for metrics, not needed for testing |
| historical-rpc-node | No | Not needed for new nodes, neither for testing |

We modified slightly the existing scripts of <https://github.com/celo-org/celo-l2-node-docker-compose> to have more generic directory and binaries locations and added 3 scripts to emulate the corresponding sections of `docker-compose.yml`: `scripts/prepare-and-run-op-geth.sh`, `scripts/prepare-and-run-op-node.sh`, `scripts/prepare-and-run-eigenda-proxy.sh`


# 4. Requirements and initial configuration

As the original repository explains the hardware requirements are:
* 16GB+ RAM
* 500 GB SSD (NVME Recommended)
* 100mb/s+ Download

Regarding software:
* go 1.23, 
* a shell (`zsh` and `bash` tested) and 
* either some terminals  or `tmux` with several panels (to run `op-geth`, `op-node` and maybe `htop`).

The following screenshots shows two platforms that we used to test:

1. Ubuntu 20.04.6 in a CodeSpace of github with 2 terminals
    ![image](https://github.com/user-attachments/assets/d9ba501c-adac-4fd2-9e0a-d69ae69b57b8)

2. OpenBSD/adJ 7.6 with `tmux`
    ![image](https://github.com/user-attachments/assets/c777ba12-7ed7-448c-8588-5273f002326b)


Clone the branch `outside-docker` of this repository:

```
git clone --branch outside-docker git@github.com:vtamara/celo-l2-node-docker-compose
cd  celo-l2-node-docker-compose
```

And prepare the `.env` file:

```
cp alfajores.env .env
```

# 4. Prepare and run `op-geth`

Run the script 
```
./scripts/prepare-and-run-op-geth.sh
```

This script will:

1. If needed clone and compiles `op-geth`  in `$CELO_PATH` (`./` by default).  The version that it runs matches the one of `docker-compose.yml` that references an image in Google Cloud, browsing that image it is possible to see the tag or commit of the source in the repository.
2. In `$CELO_PATH` it creates the directories needed (i.e. `chainconfig`,  `scripts`, `shared` and `geth`)
3. Prepares the sequence of environment variables using the files `config/alfajores/op-geth.env` and  `.env` 
4. Runs `scripts/start-op-geth.sh`  with `env` to pass the sequence of environment variables

After this, if you used the default $CELO_PATH as `./` your directory `celo-l2-node-docker-compose` will have several new directories and files including:

```
$CELO_PATH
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

And the terminal of `op-geth` will have  a lot of messages trying to synchronize with other nodes running in Alfajores, one important message that you need to see to be sure that everything is goin good is:
```
...
INFO [02-13|04:01:42.257] Chain ID:  44787 (unknown)                                                                                                            
```

Because 44787 is the id of the Alfajores network.


# 4. Prepare and run `op-node`

By default the `op-node` of the repository is configured to look for its `op-geth` running in a host called `op-geth` for that reason it is necessary to edit `/etc/hosts` and add:
```
127.0.0.1 op-geth
```

After that, run the script
```
./scripts/prepare-and-run-op-node.sh
```

After that $CELO_PATH will have new directories including:

```
$CELO_PATH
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

We noted that `op-node` doesn't require much memory but `op-geth` does, in fact, for us it stopped with an error `fatal error: out of memory` that we solve by running before `op-geth`:

```sh
ulimit -d 127000000
ulimit -s 10000
ulimit -l 120000
ulimit -m 12000000
```

After that we noticed that it required less than 5G of RAM to sync with Alfaores. While it syncs it will log several messages of the form:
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

Once the chain index is completed the log of `op-node` shows that it receives several signed execution payloads like:
```
INFO [02-13|16:53:03.864] Received signed execution payload from p2p id=e1d144..a12cd3:38528263 peer=16Uiu2HAkzc9mMbR9acg9HvoRutNYQvJ7uMVg7MTdanoLNmKw9FPo txs=1
INFO [02-13|16:53:04.864] Received signed execution payload from p2p id=60e821..ca216e:38528264 peer=16Uiu2HAkzc9mMbR9acg9HvoRutNYQvJ7uMVg7MTdanoLNmKw9FPo txs=1
INFO [02-13|16:53:05.763] Received signed execution payload from p2p id=95d944..5831d1:38528265 peer=16Uiu2HAmAko2Kr3eAjM7tnshtEhYrxQYfKUvN2kwiygeFoBAoi8S txs=1
...
```

Then it stops for a moment both and in `op-node`, and the processor usage increases slightly, possibly it calculates and updates the state. And then in the log of `op-node`:
```
INFO [02-13|16:53:33.339] Optimistically queueing unsafe L2 execution payload id=e1d144..a12cd3:38528263                                                        
```
and right away in `op-geth` log:
```
INFO [02-13|16:53:33.402] Imported new potential chain segment     number=38,528,263 hash=e1d144..a12cd3 blocks=1         txs=1         mgas=0.044  elapsed=62.403ms      mgasps=0.702  snapdiffs=2.99MiB    triediffs=1.63MiB   triedirty=3.52MiB
INFO [02-13|16:53:33.404] Chain head was updated                   number=38,528,263 hash=e1d144..a12cd3 root=2a5729..4e2b6d elapsed="581.812µs"                INFO 
```
That seems to show a correct calculation of the state equal to the produced by the validators.

And again in `op-node`:
```
INFO [02-13|16:53:33.405] Sync progress                            reason="new chain head block" l2_finalized=22bdcc..958043:38508600 l2_safe=22bdcc..958043:38508600 l2_pending_safe=22bdcc..958043:38508600 l2_unsafe=e1d144..a12cd3:38528263 l2_backup_unsafe=000000..000000:0 l2_time=1,739,483,583                         
INFO [02-13|16:53:33.405] successfully processed payload           ref=e1d144..a12cd3:38528263 txs=1 
```

That seems to correspond to sending compressed data to the L1.

During this operation we notice it also uses less than 5GB of memory, and the usage of the processor is also low.


# 6. eigenda-proxy

 

# 7. Conclusions 

We were able to syncronize with testnet and operate there with under 5GB or RAM, the processor usage is also low, using less than 50% of half of the cores.




# 8. References

* {Ethereum Yellow Paper 2025}. ETHEREUM: A SECURE DECENTRALISED GENERALISED TRANSACTION LEDGER
SHANGHAI VERSION efc5f9a – 2025-02-04. https://ethereum.github.io/yellowpaper/paper.pdf
* {} Ethereum, Smart Contracts and the Optimistic
Roll-up. Matthew Armstrong. https://www.scss.tcd.ie/Donal.OMahony/bfg/202021/TCD-SCSS-FYP-2021-008.pdf