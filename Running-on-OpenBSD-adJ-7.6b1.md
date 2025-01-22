
# Notes of usage on Linux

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


I created the following directory strucuture:

```
.
|-- celo-l2-node-docker-compose #clone of github.com:vtamara/celo-l2-node-docker-compose
|-- celo-op-geth    # clone of github.com:vtamara/celo-op-geth
`-- celo-optimism   # clone of github.com:celo-org/optimism.git
```
# Compilation of celo-op-geth

# Compilation of op-node of celo-optimism

# Running scripts 

In `celo-l2-node-docker-compose` we changed the script to use the binaries produced