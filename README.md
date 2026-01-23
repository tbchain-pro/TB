# TBChain Node Deployment Guide

This document describes how to deploy and run a **TBChain node** on **Linux** and **Windows** systems. The directory structure, configuration format, and runtime behavior are consistent across platforms unless otherwise noted.

---

## 1. Directory Structure

### Linux

```bash
peer1/
├── peer_root
├── conf/
│   ├── config.json
│   └── nodeEntry.json
```

### Windows

```text
peer1\
├── peer_root.exe
├── conf\
│   ├── config.json
│   └── nodeEntry.json
```

> **Note**: The only difference between Linux and Windows is the executable name.

---

## 2. Deployment Steps (Single Node)

### Step 1: Create Node Directory

Create a new directory for the node (example: `peer1`) and copy the executable into it:

- Linux: `peer_root`
- Windows: `peer_root.exe`

---

### Step 2: Create Configuration Directory

Inside the node directory, create the configuration folder:

```text
peer1/conf
```

---

### Step 3: Create `config.json`

Create `conf/config.json` with the following example content:

```json
{
  "AreaName": "TBtest",
  "ip": "0.0.0.0",
  "port": 19981,
  "WebAddr": "0.0.0.0",
  "WebPort": 2081,
  "WebStatic": "./static",
  "WebViews": "./views",
  "RpcServer": true,
  "RpcUser": "xxx",
  "RpcPassword": "xxx",
  "miner": true,
  "NetType": "not release",
  "AddrPre": "TEST",
  "end": 0
}
```

---

## 3. Configuration Parameters

| Parameter | Description |
|---------|-------------|
| `AreaName` | Network area name. All nodes must share the same value to connect |
| `ip` | Node IP address (use public IP for internet deployment) |
| `port` | P2P network listening port |
| `WebAddr` | RPC service listening address |
| `WebPort` | RPC service port |
| `WebStatic` | Path to web static files |
| `WebViews` | Path to web template files |
| `RpcServer` | Enable or disable RPC service |
| `RpcUser` | RPC authentication username |
| `RpcPassword` | RPC authentication password |
| `miner` | Whether the node acts as a miner / witness |
| `NetType` | Network type: `release` or `not release` |
| `AddrPre` | Address prefix for TBChain |
| `end` | Reserved parameter (keep as `0`) |

---

## 4. Discovery Node Configuration (`nodeEntry.json`)

Create `conf/nodeEntry.json`:

```json
{
  "discovery.tbchain.io:19981": ""
}
```

This file defines **discovery (bootstrap) nodes** used for peer discovery.

---

## 5. Node Startup

> ⚠️ **Important**: TBChain nodes require **interactive startup** due to keystore password input.

---

### 5.1 Linux Startup

```bash
cd peer1
./peer_root
```

#### Interactive Startup Requirement

- On **every startup**, the node prompts for the keystore password
- Password input is **interactive only**
- Password **cannot** be passed via CLI arguments
- Password **cannot** be stored in configuration files

This behavior is **intentional and mandatory for security reasons**.

---

### Recommended Linux Runtime Tools

Because background-only startup is not supported, use one of the following:

#### Option 1: `screen` (Recommended)

```bash
screen -S tbchain-node
./peer_root
```

Detach:

```text
Ctrl + A, then D
```

Reattach:

```bash
screen -r tbchain-node
```

#### Option 2: `tmux`

```bash
tmux new -s tbchain-node
./peer_root
```

Detach:

```text
Ctrl + B, then D
```

Reattach:

```bash
tmux attach -t tbchain-node
```

#### Option 3: SSH Foreground

```bash
./peer_root
```

> ⚠️ If the SSH session disconnects, the node process will exit.

---

### Not Supported on Linux

The following methods are **not supported**:

- `systemd`
- `supervisor`
- `nohup`
- Daemon mode without TTY

---

### 5.2 Windows Startup

```bat
cd peer1
peer_root.exe
```

#### Windows Interactive Requirement

- Interactive password input is required on **every startup**
- Password cannot be passed as parameters
- Password cannot be stored in files

#### Supported Windows Methods

- Command Prompt (CMD)
- PowerShell
- Windows Terminal

> Keep the terminal window open while the node is running.

#### Not Supported on Windows

- Windows Services
- Task Scheduler
- Background execution
- Auto-start at boot without user login

---

## 6. Keystore Password (Critical)

### First Startup

On the **first startup**, the node will prompt you to **set a keystore password**:

```text
Enter keystore password:
Confirm keystore password:
```

- Password must be entered **twice**
- Used to encrypt the node keystore
- **Cannot be recovered** if lost

---

## 7. Genesis / Initial Node (First Time Only)

```bash
./peer_root init
```

⚠️ **Warning**:
- Only for initial (genesis) node creation
- Overwrites existing blockchain and wallet data
- **Do NOT run on an active node**

---

## 8. Generated Files After Startup

### Keystore File

```text
conf/wallet.bin
```

- Stores node identity
- Must be backed up securely
- Loss is irreversible

### Blockchain & Wallet Data

```text
peer1/wallet/
```

- Stores blockchain data
- Miner nodes participate in block production

---

## 9. RPC Interface

RPC endpoint:

```text
http://<WebAddr>:<WebPort>
```

Authentication is required using `RpcUser` and `RpcPassword`.

---

## 10. Network Deployment Recommendations

| Scenario | NetType | IP Setting |
|--------|--------|------------|
| Local / LAN testing | `not release` | Private IP |
| Public network | `release` | Public IP |

---

## 11. Important Notes

- All nodes must use the same `AreaName`
- All nodes must use the same `NetType`
- Each node must use **unique** `port` and `WebPort`
- `wallet.bin` is critical and cannot be recovered

---

© TBChain Project

