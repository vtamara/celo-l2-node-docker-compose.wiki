# 1. Introduction

I wanted to run a Celo node on my operating system OpenBSD/adJ 7.6

Since Docker doesn't work there, thanks to God I was able to modify the repository vtamara/celo-l2-node-docker-compose not to use Docker.

In this tutorial I explain how to run it without Docker, procedure that can be used on OpenBSD/adJ but also on Linux.

# 2. Requirements and initial configuration

Clone the branch `outside-docker` of the repository like this:

```
git clone --branch outside-docker git@github.com:vtamara/celo-l2-node-docker-compose
cd  celo-l2-node-docker-compose
```

# 3. Prepare and run op-geth

```
./scripts/prepare-and-run-op-geth.sh
```

# 4. Prepare and run op-node

```
./scripts/prepare-and-run-op-geth.sh
```


# 5. Conclusions 