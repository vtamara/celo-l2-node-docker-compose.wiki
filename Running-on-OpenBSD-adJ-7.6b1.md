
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

## 1.1 Running `op-node` alone

```
$ docker run --env GETH_NETWORK_ID=44787 us-west1-docker.pkg.dev/devopsre/celo-blockchain-public/op-geth:celo-v2.0.0-rc1 
WARN [01-23|13:46:40.580] Unknown config environment variable      envvar=GETH_NETWORK_ID
...
$ docker run --env GETH_NETWORKID=44787 us-west1-docker.pkg.dev/devopsre/celo-blockchain-public/op-geth:celo-v2.0.0-rc1 
INFO [01-23|13:48:39.374] Config environment variable found        envvar=GETH_NETWORKID               
...
INFO [01-23|13:55:49.648] Chain ID:  1 (mainnet)
```

GETH_NETWORKID is not enough.


# 2. Running minimally on OpenBSD

Reading https://docs.optimism.io/builders/node-operators/tutorials/mainnet I think it should be nough to run op-geth and then op-node with the correct parameters.

I created the following directory strucuture with the idea of running from `celo-l2-node-docker-compose`:

```
.
|-- celo-l2-node-docker-compose #clone of github.com:vtamara/celo-l2-node-docker-compose modified
|-- celo-op-geth    # clone of github.com:vtamara/celo-op-geth
`-- celo-optimism   # clone of github.com:celo-org/optimism.git
```

## 2.1 op-geth

### 2.1.1 Compilation

```
cd celo-op-geth
gmake
```

The binary will be at `build/bin/geth`


### 2.1.2 Usage and first tests

The `docker-compose.yml` of `celo-l2-node-docker-compose` includes:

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

We emulated the volumes with the We want to run from the directory `celo-l2-node-docker-composer`, from there we run:

```
ln -s envs/alfajores/config chainconfig
mkdir shared
mkdir geth
```

And we emulated the environment with:

```
cat alfajores.env envs/alfajores/op-geth.env > .env
```
and changed `.env` to use ./geth instead of `/geth`

The script `scripts-adJ/start-op-geth.sh` was modified to load the environment and use the directory structure.

And run with

```
./scripts-adJ/start-op-geth.sh
```

Once running we were able to attach with and start diagnosing with:
```
../celo-op-geth/build/bin/geth attach geth/geth.ipc

> eth.syncing                                       
{                                                   
  currentBlock: 0,                                  
  healedBytecodeBytes: 0,                           
  healedBytecodes: 0,                               
  healedTrienodeBytes: 0,               
  healedTrienodes: 0,                   
  healingBytecode: 0,                               
  healingTrienodes: 0,                              
  highestBlock: 0,                                  
  startingBlock: 0,                                 
  syncedAccountBytes: 0,                
  syncedAccounts: 0,                                
  syncedBytecodeBytes: 0,                           
  syncedBytecodes: 0,                               
  syncedStorage: 0,       
  syncedStorageBytes: 0,                
  txIndexFinishedBlocks: 0,                         
  txIndexRemainingBlocks: 1                         
}                                                   
>
```

However we noticed that in its logs it includes:

```
...
WARN [01-23|06:00:42.100] Unknown config environment variable      envvar=GETH_NETWORK_ID
...
INFO [01-23|06:00:42.335] Chain ID:  1 (mainnet)
..
```

But `op-node` expects the chain-id 44787.

We found that the .env file has GETH_NETWORK_ID=44787 but `op-geth` expects `GETH_NETWORKID` it could be a different branch, based on the image name of `docker-compose.yml` we tried `op-geth` with `git checkout celo-v2.0.0-rc1` but after compiling it also presents:

```
% ./build/bin/geth --help | grep NETWORK
    --networkid value                   (default: 0)                       ($GETH_NETWORKID)
```

And running it again has same result. Even changing in `.env` `GETH_NETWORK_ID` for `GETH_NETWORKID` and even changing `scripts-adJ/start-op-geth.sh` to add `--networkid 44787` will produce:

```
Chain ID:  1 (Ethereum)
```

Checking the log in Linux it has:
```
Chain ID:  44787 (unkown)
```

We posted question: https://github.com/celo-org/op-geth/issues/319 and in discord and found that the chain id is from the genesis file.

But that was not enough, we explored in detail in a codespace of github and found that the way that Docker sets the environment must be replicated correctly and that is with `env` and passing the sequence of environment variables required (from the files `config/alfajores/op-geth.env` and `.env`).  I guess must be done this way because the script `scripts/start-op-geth.sh` uses `exec`.

We proposed improvent for portability in <https://github.com/celo-org/celo-l2-node-docker-compose/pull/33> that was accepted and in the  branch <https://github.com/vtamara/celo-l2-node-docker-compose/tree/outside-docker> we modified slightly `scripts/start-op-geth.sh`
and created the script `scripts/prepare-and-run-op-geth.sh` that works on OpenBSD and Linux.

After that it runs in the correct chain id, and its log includes:

```
...
INFO [02-12|05:38:34.660] Chain ID:  44787 (unknown)
...
ERROR[02-12|05:34:30.380] Error trying to get fee currency context in txpool. cause="failed to get registered tokens: no contract code at given address"
...
INFO [02-12|05:34:30.431] New local node record                    seq=1,739,287,358,960 id=8f6c60be979a730c ip=127.0.0.1 udp=30303 tcp=30303
...
INFO [02-12|05:34:30.435] HTTP server started                      endpoint=0.0.0.0:8545 auth=false prefix= cors=* vhosts=*
INFO [02-12|05:34:30.435] WebSocket enabled                        url=ws://0.0.0.0:8546
INFO [02-12|05:34:30.435] WebSocket enabled                        url=ws://0.0.0.0:8551
INFO [02-12|05:34:30.435] HTTP server started                      endpoint=0.0.0.0:8551 auth=true  prefix= cors=localhost vhosts=*
```

that is like the log in Linux with Docker.

Regarding ports it opens:

```
% fstat | grep geth | grep internet | grep -v "[>]"      
vtamara  geth       41344   55* internet stream tcp 0x0 *:30303
vtamara  geth       41344   57* internet dgram udp *:30303
vtamara  geth       41344   66* internet stream tcp 0x0 *:8545
vtamara  geth       41344   67* internet stream tcp 0x0 *:8546
vtamara  geth       41344   68* internet stream tcp 0x0 *:8551
```

From the docker-compose we see:

| Port | Protocol | Usage | 
|---|---|---|
| 30303 | TCP and UDP | P2P |
| 8545 | TCP | HTTP |
| 8546 | TCP | WebSocket |
| 8551 | TCP | HTTP |



## 2.2 op-node

### 2.2.1 Compilation

```
cd ../celo-optimism/op-node
gmake
```

It will produce the binary `bin/op-node`

###  2.2.2 Usage and first tests

`docker-composer.yml`  includes:

```
  op-node:                                                                                                                                                      
    platform: linux/amd64                                                                                                                                       
    image: us-west1-docker.pkg.dev/blockchaintestsglobaltestnet/dev-images/op-node:b41faa95a0eaa0550ddcf4742ca8abf7b940b901                                     
    restart: unless-stopped                                                                                                                                     
    stop_grace_period: 5m                                                                                                                                       
    entrypoint: /scripts/start-op-node.sh                                                                                                                       
    env_file:                                                                                                                                                   
      - ./envs/${NETWORK_NAME}/op-node.env                                                                                                                      
      - .env                                                                                                                                                    
    volumes:                                                                                                                                                    
      - ./envs/${NETWORK_NAME}/config:/chainconfig                                                                                                              
      - ./scripts/:/scripts                                                                                                                                     
      - shared:/shared                                                                                                                                          
    ports:                                                                                                                                                      
      - ${PORT__OP_NODE_P2P:-9003}:9003/udp                                                                                                                     
      - ${PORT__OP_NODE_P2P:-9003}:9003/tcp                                                                                                                     
      - ${PORT__OP_NODE_HTTP:-9545}:9545                                                                                                                        
    extra_hosts:                                                                                                                                                
      - "host.docker.internal:host-gateway"                                                                                                                     
                                    
```

We followed what we did to run `op-get.sh` and it started, however it trys a connection that canot resolve:
```
WARN [02-12|05:30:09.409] failed to dial address, but may connect later addr=http://op-geth:8551
```


We didn't see initially in the env files how to change the host where op-geth runs, so initally added `127.0.0.1 op-geth` to `/etc/hosts` and saw them running.



## 2.3 `op-geth` and `op-node` togheter

Modifying `scripts/start-op-geth.sh` and `scripts/start-op-node.sh`  and creating the scripts `scripts/prepare-and-run-op-geth.sh`  and `scripts/prepare-and-run-op-node.sh` as described in this comparision <https://github.com/celo-org/celo-l2-node-docker-compose/compare/main...vtamara:celo-l2-node-docker-compose:outside-docker?expand=1#files_bucket> and adding `127.0.0.1 op-geth` to `/etc/resolv.conf`  allowed me to run both as the following screenshot shows:

![image](https://github.com/user-attachments/assets/5e528e16-704d-4aaa-b813-ee98fb712423)


however after some time (less than 2 minutes) `op-geth` stopped with `fatal error: out of memory`

The configuration where this happened was:

* Processor: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz
* RAM: 16GB bu available 8GB
* Hard disk: 1T but available in the partition where I was testing 7G

I will try in another machine with more resources.

* AMD Ryzen 5 4600G with Radeon Graphics, 3700.01 MHz, 17-60-01, patch 08600106
* RAM: 16GB, 13GB available
* Hard disk: 55G available


The same happened:

```
INFO [02-13|04:49:37.976] Forkchoice requested sync to new head    number=38,484,857 hash=3053c2..7af884                                                        
INFO [02-13|04:49:38.874] Forkchoice requested sync to new head    number=38,484,858 hash=3fc949..c9fe8f                                                        
WARN [02-13|04:49:38.988] Unable to send to InfluxDB               err="Post \"http://influxdb:8086/write?consistency=&db=opgeth&precision=ns&rp=\": context dea
dline exceeded (Client.Timeout exceeded while awaiting headers)"                                                                                                
INFO [02-13|04:49:39.435] Syncing: state download in progress      synced=1.13% state=98.37MiB accounts=9757@2.18MiB   slots=356,048@76.26MiB codes=2698@19.93Mi
B eta=1h17m18.171s                                                                                                                                              
fatal error: out of memory                                                                                                                                      
                                                                                                                                                                
goroutine 253921 gp=0xc000c04380 m=7 mp=0xc0004b2008 [running]:
```

Memory checked with htop will come to 2.8G with more than 11GB free.

Probando se usa un máximo cercano al máximo posible de ulimit:
```sh
ulimit -d 127000000
ulimit -s 10000
ulimit -l 120000
ulimit -m 12000000
```

After this it has been running long time and using less than 5GB of RAM.

![image](https://github.com/user-attachments/assets/2bc6b916-5c21-4186-a209-484837dcffa8)


## 2.4 `influxdb` 

The repository doesn't have a script to start it. The docker-composer.yml is:
```
  influxdb:                                                                                                                                                     
    platform: linux/amd64                                                                                                                                       
    image: influxdb:${IMAGE_TAG__INFLUXDB:-1.8}                                                                                                                 
    restart: unless-stopped                                                                                                                                     
    env_file:                                                                                                                                                   
      - ./envs/common/influxdb.env                                                                                                                              
    volumes:                                                                                                                                                    
      - ./docker/influxdb/influx_init.iql:/docker-entrypoint-initdb.d/influx_init.iql                                                                           
      - influxdb_data:/var/lib/influxdb                                                                                                                         
    ports:                                                                                                                                                      
      - ${PORT__INFLUXDB:-8086}:8086    
```

So we assume that container already starts the database.  
`envs/common/influxdb.env is just 
```
INFLUXDB_HTTP_AUTH_ENABLED=false
```
ln -s /var/influxdb influxdb_data

Since according to https://docs.influxdata.com/influxdb/v2/install/use-docker-compose/ "Runs any custom initialization scripts mounted inside the container’s /docker-entrypoint-initdb.d/ path."

And the contents of docker/influxdb/influx_init.iql is
```
CREATE DATABASE "historical-rpc-node"
CREATE DATABASE "opgeth
```

We run:
```sh
$ curl http://localhost:8086/api/v2/setup \
  --data '{
            "username": "usuario",
            "password": "clavelarga",
            "token": "TOKEN",
            "bucket": "BUCKET_NAME",
            "org": "ORG_NAME"
        }'
```

And then from http://localhost:8086 I logged in and created a bucket of name `opgeth`

In `op-geth/metrics/config.go` veo valores por defecto:

```
InfluxDBDatabase: "geth",                                                                                                                                     
InfluxDBUsername: "test",                                                                                                                                     
InfluxDBPassword: "test",                                                                                                                                     
InfluxDBTags:     "host=localhost",                                                                                                                           
                                                                                                                                                                
// influxdbv2-specific flags                                                                                                                                  
EnableInfluxDBV2:     false,                                                                                                                                  
InfluxDBToken:        "test",  
InfluxDBBucket:       "geth",                                                                                                                                 
InfluxDBOrganization: "geth",    
```

We notice it is configured to run with influxdb v1, but on OpenBSD/adJ the package is v2, so we prefer to omit metrics initially.