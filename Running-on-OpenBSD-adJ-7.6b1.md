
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

Using  <https://docs.celo.org/cel2/l2-operator-guide> we cloned <https://github.com/celo-org/celo-l2-node-docker-compose> and made few improvements that were merged: <https://github.com/celo-org/celo-l2-node-docker-compose/pull/24>.  In a first Linux where we tried it didn't present any progress.

From this second attemp we notice 8 docker containers running in parallel:
* op-geth
* eigenda-proxy
* prometheus
* grafana
* healthcheck
* op-node
* influxdb
* historical-rpc-node



Después se intentó con las instrucciones de https://docs.celo.org/network/node/run-alfajores que resultaron simples y directas.  Tras estas se ve progreso en sincronización porque https://celo-alfajores.blockscout.com/ muestra casi 36'000.000 de bloques y se ve:
```
$ docker ps
...
$ docker logs 651669648da3
...
INFO [01-14|18:39:42.519] Imported new chain segment               blocks=1254 txs=516 mgas=158.018 elapsed=8.005s      mgasps=19.738 number=1574 hash=bbc5c5..0075c9 age=4y6mo3w dirty=1.21MiB
...
INFO [01-14|18:47:25.664] Imported new chain segment               blocks=1271 txs=8   mgas=0.453   elapsed=8.000s      mgasps=0.057  number=73271 hash=dcf964..9b9706 age=4y6mo2w dirty=1.71MiB
```

por lo que se puede aproximar:

```
números por segundo = (73271-1574)/(47*60+25-(39*60+42)) = 154
```

Y el tiempo de completación en 64 horas o 3 días.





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