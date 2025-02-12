# 1. Introduction

I wanted to run a Celo node for testnet on my operating system OpenBSD/adJ 7.6

Since Docker doesn't work there, thanks to God I was able to modify the repository vtamara/celo-l2-node-docker-compose not to use Docker.

In this tutorial I explain how to run a node without Docker, procedure that can be used on OpenBSD/adJ but also on Linux.


# 2. Requirements and initial configuration

As the original repository explains the hardware requirements are:
* 16GB+ RAM
* 500 GB SSD (NVME Recommended)
* 100mb/s+ Download

Regarding software go 1.23, a shell (we used zsh and bash without issue).

The following screenshots shows two example platforms we used to test:

Either two terminals to run `op-geth` in one and `op-node` in the  other or `tmux` with two panels.


1. OpenBSD/adJ 7.6 with `tmux`
    ![image](https://github.com/user-attachments/assets/c777ba12-7ed7-448c-8588-5273f002326b)

2. Linux en CodeSpace de github con 2 terminales
    ![image](https://github.com/user-attachments/assets/be122c8e-68da-4cf2-b02f-ba92ec144caa)

Clone the branch `outside-docker` of the repository like this:

```
git clone --branch outside-docker git@github.com:vtamara/celo-l2-node-docker-compose
cd  celo-l2-node-docker-compose
```

Then prepare the `.env` file:

```
cp alfajores.env .env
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