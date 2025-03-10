# 1. Introduction

If you are interested in understanding more about the upcoming L2 infrastructure of CELO and how a node works on it, this tutorial might be for you.

This tutorial will help you test a CELO node with the Alfajores or Baklava as L2, Holesky as L1 and without Docker. Keep in mind that the node you run will not be production ready because it has no metrics, no health check, and no ability to run a node with historical data.

Personally, what motivated me was to test a Celo node on my OpenBSD/adJ 7.6 operating system, where Docker does not work. Thanks to God and the help of the Celo blockchain developers on [Discord](https://discord.gg/celo), I've made progress and learned by:
* Slightly modifying the <https://github.com/celo-org/celo-l2-node-docker-compose> repo in my [oustide-docker](https://github.com/vtamara/celo-l2-node-docker-compose/tree/outside-docker) branch.
* Porting the `just` tool to adJ/OpenBSD (see [PR 2497](https://github.com/casey/just/pull/2497) and [PR 2659](https://github.com/casey/just/pull/2659) )
* Proposing 2 small pull requests for `celo-l2-node-docker` that got merged:
  * https://github.com/celo-org/celo-l2-node-docker-compose/pull/24
  * https://github.com/celo-org/celo-l2-node-docker-compose/pull/33
* Studying Ethereum, op-stack, eigenda-proxy and CELO.


# 2. Concepts

A blockchain (like Bitcoin) is a public ledger where transaction history (states) are maintained in blocks, linking one block to the next with cryptographic functions to ensure their validity and security. The state includes the balance of each wallet/address and is public and available with a blockchain explorer.

In practice this allows for example Alice to send 5 coins from her wallet (using her private key) with balance 10 to Bob's wallet (knowing his public key/address) with initial balance 3, and that after the transaction, it will be verifiable that Alice's wallet ends up with 5 coins and Bob's wallet ends up with 8 coins minus transaction fees (assuming no one else interacted with Alice's and Bob's wallets), and the transaction will be visible with a blockchain explorer as well as their balances and transaction history.

In Ethereum and blockchains that work with Proof-of-Stake, the validity of the sequence of blocks and transactions is certified by several validators/computers that execute each transaction independently to ensure that they all obtain the same state. In addition, as described in the [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf), as part of the Ethereum state, there are contracts/programs that can be called by transactions and are executed by the EVM (Ethereum Virtual Machine) every time a new state must be calculated and these programs can modify the state.  We find helpful the following diagram from [Armstrong](https://www.scss.tcd.ie/Donal.OMahony/bfg/202021/TCD-SCSS-FYP-2021-008.pdf)

![image](https://github.com/user-attachments/assets/cb68ec2d-1e83-4179-8862-9f4d04da6d61)

In practice, this allows Alice, for example, to interact with Uniswap contracts to invest part of her coins in a liquidity pool, and then to be able to withdraw her liquidity with interest.

The popularity of these tools has brought slow transactions and increased transaction costs. The op-stack is a proposal to solve these two problems with an optimistic rollup protocol and an open source software stack used by several blockchains (including CELO, Base, Optimism among others) to run their own blockchain with their own governance as quasi-ethereums (called L2s) but connected to Ethereum (called L1) to use its consesus mechanism and allowing cheaper and safer bridging between the L1 and the L2. According to [Optimism Docs](https://docs.optimism.io/stack/rollup/overview) any blockchain based on the op-stack includes these components:
* `op-geth` based on Ethereum's `geth` tool, which is the execution engine (EVM to calculate the state and make consensus between validators of the L2) but which runs independently of Ethereum at the speed of its validators and for exampl charging the fees/gas that its governance decides.
* `op-node`, the rollup node that sends blocks to `op-geth` and derives L2 (Celo) blocks from the L1 (Etherum).
* The sequencer that produces and executes L2 blocks and submits users transactions to L1 as blobs that are in a compressed format and directed to a non-contract address to minimize gas.

According to [The EigenDA Overview](https://docs.eigenda.xyz/overview) The EigenDA Proxy sits between the sequencer and Etherum distributing the storage of the blobs crytographically among its own network of validators to reduce costs and to give faster availability of the L2's data to the L2, as the followin diagram from the same site shows.

![image](https://github.com/user-attachments/assets/a63fc92d-d65c-4ab9-888e-bb9b39bbf752)

The CELO blockchain as L2 uses EigenDA Proxy and uses a modified `op-geth` and a modified `op-node`, as described at [Overview of CELO L1 to Ethereum L2](https://docs.celo.org/cel2.html) at the moment of this writing, it uses one sequencer but it plans to replace it in future for a consensus between validators.  
The modifications of `op-geth` consist of changes in 122 source files allowing:
* Token duality of CELO as native token and as ERC-20 Token
* Alternative fee currencies that are implemented specially in go with several modifications along the sources and also a small part as smartcontracts.
The modifications of `op-node` consist of changes to 220 source files that include:
* Migration of old data of L1 to L2
* Usage of alternative fee currencies


# 3. Our modification to the `celo-l2-node-docker-composer` repository

Of the 8 Docker components in the original `celo-l2-node-docker-compose` repository, we simply "undockerized" 3 in our branch:

| Docker component | Undockerized | Why |
|---|---|---|
| op-geth | Yes | L2 execution |
| op-node | Yes | L1 to L2 rollup |
| eigenda-proxy | Yes | Data availability store of L2 |
| healthcheck | No | Docker-specific, not needed for testing |
| prometheus | No | Metrics only, not needed for testing |
| grafana | No | Metrics only, not needed for testing |
| influxdb | No | Metrics only, not needed for testing |
| historical-rpc-node | No | Not needed for new nodes or testing |

We slightly modified the existing scripts from <https://github.com/celo-org/celo-l2-node-docker-compose> to have more generic main directory, binaries locations and host names and added 3 scripts to emulate the corresponding sections of `docker-compose.yml`: `scripts/prepare-and-run-op-geth.sh`, `scripts/prepare-and-run-op-node.sh`, `scripts/prepare-and-run-eigenda-proxy.sh`


# 4. Requirements and initial setup

As the original repo explains the hardware requirements are:
* 16 GB+ RAM
* 500 GB SSD (NVME recommended)
* 100 MB/s+ Download

As for software:
* go 1.23,
* a shell (`zsh` and `bash` tested) and
* either some terminals or `tmux` with several panels (to run `op-geth`, `op-node` and maybe `htop`).

The following screenshots show two platforms we used for testing:

1. Ubuntu 20.04.6 on a Github CodeSpace with 2 terminals
![image](https://github.com/user-attachments/assets/d9ba501c-adac-4fd2-9e0a-d69ae69b57b8)

2. OpenBSD/adJ 7.6 with `tmux`
![image](https://github.com/user-attachments/assets/c777ba12-7ed7-448c-8588-5273f002326b)

Clone the `outside-docker` branch from this repository:

```
git clone --branch outside-docker git@github.com:vtamara/celo-l2-node-docker-compose
cd celo-l2-node-docker-compose
```

And prepare the `.env` file either with:

```
cp alfajores.env .env
```

or

```
cp baklava.env .env
```
according with the testnet you want to use (alfajors for contracts and baklava for validators).

# 5. Prepare and run `op-geth`

Run the script
```
./scripts/prepare-and-run-op-geth.sh
```

This script will do the following:

1. If necessary, clone and compile `op-geth` into `$CELO_PATH` (`./` by default). The version it runs matches the one in `docker-compose.yml` which references an image on Google Cloud, by browsing that image you can see the tag or commit of the source in the repository.
2. In `$CELO_PATH` create the necessary directories (i.e. `chainconfig`, `scripts`, `shared`, and `geth`)
3. Prepare the environment variable stream using the `config/alfajores/op-geth.env` and `.env` files
4. Run `scripts/start-op-geth.sh` with `env` to pass the environment variable stream

After this, if you used the default $CELO_PATH as `./` your `celo-l2-node-docker-compose` directory will have several new directories and files, including:

```
$CELO_PATH
...
|-- chainconfig
| |-- genesis.json
| `-- rollup.json
...
|-- geth
| |-- geth
| | |-- LOCK
| | |-- chaindata
| | | |-- 000012.sst
...
| |-- geth.ipc
| `-- keystore
...
|-- op-geth
...
| |-- build
| | |-- bin
| | | `-- geth
...
`-- shared
|-- jwt.txt
`-- op-node_p2p_priv.txt
```

And the `op-geth` terminal will have a lot of messages trying to sync with other nodes running on Alfajores, one important message you should see to make sure everything is going well is:
```
...
INFO [02-13|04:01:42.257] Chain ID: 44787 (unknown)
```

Because 44787 is the Alfajores network ID.

# 6. Prepare and run `op-node`

Run the script
```
./scripts/prepare-and-run-op-node.sh
```

After that $CELO_PATH will have new directories including:

```
$CELO_PATH
...
|-- opnode_discovery_db
| |-- 000002.ldb
...
|-- opnode_peerstore_db
| |-- 000004.log
...
|-- optimism
...
| |-- op-node
...
| | |-- bin
| | | `-- op-node
...
```

And the abundant output will show that it is synchronizing.

# 7. Prepare and run `eigenda-proxy`

Run the script
```
./scripts/prepare-and-run-eigenda-proxy.sh
```

After $CELO_PATH will have new directories and files:

```
$CELO_PATH
...
|-- eigenda-data
|-- eigenda-proxy
...
| | |-- bin
| | | `-- eigenda-proxxy
```

# 8. Synchronization with testnet

We noticed that `op-node` doesn't require much memory but `op-geth` does, in fact, for us it stopped with a `fatal error: out of memory` error that we solved by running before `op-geth`:

```sh
ulimit -d 127000000
ulimit -s 10000
ulimit -l 120000
ulimit -m 12000000
```
In our tests we noticed that it required less than 5G of RAM.

The synchrontization requires both `op-geth` and `op-node` running and cooperating.   `op-geth` should start first but if it starts after `op-node` (or if it is stopped and restarted) they will wait for the other and continue.

During syncronization, `op-node` will log several messages like:

```
INFO [03-10|09:02:37.670] Received signed execution payload from p2p id=753c2e..412225:40656437 peer=16Uiu2HAmAko2Kr3eAjM7tnshtEhYrxQYfKUvN2kwiygeFoBAoi8S txs=1
INFO [03-10|09:02:37.670] Optimistically inserting unsafe L2 execution payload to drive EL sync id=753c2e..412225:40656437                                      
```
followed by `op-geth` message with the same hash:
```
INFO [03-10|09:02:37.673] Forkchoice requested sync to new head    number=40,656,437 hash=753c2e..412225
```
and then again by `op-node` with the same hash:
```
INFO [03-10|09:02:37.674] Inserted new L2 unsafe block (synchronous) hash=753c2e..412225 number=40,656,437 newpayload_time=2.692ms   fcu2_time=1.053ms     total_time=3.746ms   mgas=0.044 mgasps=11.684                                                                                                                        
INFO [03-10|09:02:37.674] Sync progress                            reason="new chain head block" l2_finalized=000000..000000:0 l2_safe=000000..000000:0 l2_pending_safe=000000..000000:0 l2_unsafe=753c2e..412225:40656437 l2_backup_unsafe=000000..000000:0 l2_time=1,741,611,757
```

Less frequently, in the `op-geth` log you will see the percentage completed on messages like:
```
INFO [03-10|08:58:34.153] Syncing: chain download in progress  synced=48.67%  chain=16.69GiB headers=19,822,546@7.57GiB bodies=19,789,394@4.92GiB receipts=19,789,394@4.20GiB eta=1h38m15.329s
```

And then when it syncs fully, new messages with a common hash will be produced, first by `op-node`:

```
INFO [03-10|10:37:03.654] Received signed execution payload from p2p id=06226c..b6bddf:40662103 peer=16Uiu2HAm1SZBDSugT5MMu7vBY8auDgfZFNhoDeXPLc9Me5FsAxwT txs=1
...
INFO [03-10|10:37:22.499] Optimistically queueing unsafe L2 execution payload id=06226c..b6bddf:40662103
...
```

Then by `op-geth` 
```
INFO [03-10|10:37:22.506] Imported new potential chain segment     number=40,662,103 hash=06226c..b6bddf blocks=1          txs=1          mgas=0.044 elapsed=5.351ms      mgasps=8.182  snapdiffs=426.37KiB triediffs=1.44MiB    triedirty=809.57KiB           
INFO [03-10|10:37:22.507] Chain head was updated                   number=40,662,103 hash=06226c..b6bddf root=79a506..7ebc15 elapsed="237.227µs"
```
And again by `op-node`
```
INFO [03-10|10:37:22.507] Inserted new L2 unsafe block (synchronous) hash=06226c..b6bddf number=40,662,103 newpayload_time=6.995ms   fcu2_time=1.032ms     total_time=8.029ms   mgas=0.044 mgasps=5.453                                                                                                                         
INFO [03-10|10:37:22.507] Sync progress                            reason="new chain head block" l2_finalized=3b702b..23d252:40660848 l2_safe=3b702b..23d252:40660848 l2_pending_safe=3b702b..23d252:40660848 l2_unsafe=06226c..b6bddf:40662103 l2_backup_unsafe=000000..000000:0 l2_time=1,741,617,423                         
INFO [03-10|10:37:22.507] successfully processed payload           ref=06226c..b6bddf:40662103 txs=1
...
```

# 8. Test suite

We
 

# 10. Conclusions 

We were able to syncronize with testnet and operate there with under 5GB or RAM, the processor usage is also low, using less than 50% of half of the cores.
