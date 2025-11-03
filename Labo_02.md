

**Authors:** Rogier Noah, Kwizera Dorian, Emmanuel Narcisi, Nzeyimana Akbar  
**Group:** 06  
**Date:** October 29, 2025  

---

## Table of Contents

- [[Objective](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#objective)](#objective)
- [[Theoretical Introduction](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#theoretical-introduction)](#theoretical-introduction)
- [[Prerequisites](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#prerequisites)](#prerequisites)
- [[Network Architecture](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#network-architecture)](#network-architecture)
- [[1. Second Proxmox Installation](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#1-second-proxmox-installation)](#1-second-proxmox-installation)
- [[2. Network Configuration](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#2-network-configuration)](#2-network-configuration)
- [[3. Cluster Creation](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#3-cluster-creation)](#3-cluster-creation)
- [[4. SAN Configuration](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#4-san-configuration)](#4-san-configuration)
- [[5. Validation](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#5-validation)](#5-validation)
- [[6. Troubleshooting](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#6-troubleshooting)](#6-troubleshooting)
- [[Bibliography](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#bibliography)](#bibliography)
- [[Glossary](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#glossary)](#glossary)

---

## Objective

The objective of this laboratory is to **set up a Proxmox VE cluster** composed of two hypervisors, then **configure a SAN (Storage Area Network)** using the iSCSI protocol and a shared LVM logical volume.

### What you will accomplish

**Cluster of 2 Proxmox hypervisors** for centralized management  
**VM migration without interruption** between nodes  
**Shared storage via iSCSI** for optimal performance  
**Dedicated networks** (management, SAN, migration, VMs)  
**Foundation for High Availability (HA)** in production

---

## Theoretical Introduction

### What is a cluster?

A **cluster** is a group of multiple hypervisors that function as a single logical entity.

**Key advantages:**

| Advantage | Description | Benefit |
|----------|-------------|----------|
| **Load Balancing** | Intelligent VM distribution | CPU/RAM resource optimization |
| **High Availability** | Automatic restart of critical VMs | Service continuity in case of failure |
| **Scalability** | Easy addition/removal of nodes | Adaptation to evolving needs |
| **Centralized Management** | Single interface (no vCenter needed) | Simplified administration |

**How does it work?**

A Proxmox cluster relies on three main components:

1. **Corosync**: Inter-node communication manager
   - Sends heartbeats (life signals) between nodes
   - Ensures cluster state synchronization
   - Detects failures

2. **Quorum**: Voting mechanism for decisions
   - Requires at least 50% + 1 of nodes to be active
   - With 2 nodes: both must be active to have quorum
   - Protects against split-brain (cluster divided into 2 isolated parts)

3. **pmxcfs**: Proxmox cluster filesystem
   - Automatically synchronizes configurations between nodes
   - Stores in `/etc/pve/`
   - Guarantees data consistency

**Cluster architecture:**

```
┌──────────────────────────────────────┐
│         Proxmox Cluster              │
│                                      │
│  ┌──────────┐      ┌──────────┐    │
│  │ hyps0601 │◄────►│ hyps0602 │    │
│  └──────────┘      └──────────┘    │
│        │                 │          │
│        └────── Corosync ─┘          │
│           (Heartbeats)               │
│                                      │
│        Quorum : 2/2 = OK             │
│                                      │
│     /etc/pve/ synchronized           │
│         (pmxcfs)                     │
└──────────────────────────────────────┘
```

---

### What is a SAN?

A **Storage Area Network** is a specialized network that connects servers to shared storage resources.

**SAN vs NAS difference:**

| Aspect | SAN | NAS |
|--------|-----|-----|
| **Access level** | Block (disk sectors) | File (NFS, CIFS) |
| **Performance** | Very high | Medium |
| **Typical usage** | VMs, databases | File sharing |
| **Protocols** | iSCSI, Fibre Channel | NFS, SMB |

**SAN advantages in a cluster:**
- **Fast migration**: VMs can be moved in seconds because their disks are already on shared storage
- **Centralization**: Single point for storage management
- **Performance**: Thanks to dedicated network and MTU 9000 (jumbo frames)
- **Simplified backup**: Snapshots can be performed directly at SAN level

The SAN can use:  
- **Fibre Channel** (fast, low latency, but expensive and complex)  
- **iSCSI** (simpler to deploy, TCP/IP based, excellent price/performance ratio)  

In this lab, we will use **iSCSI** to connect our two Proxmox servers to the same storage space.

**iSCSI components:**

```
┌─────────────┐         ┌─────────────┐
│ INITIATOR   │────────>│   TARGET    │
│ (Proxmox)   │  iSCSI  │  (Storage   │
│             │<────────│   Server)   │
└─────────────┘         └─────────────┘
                              │
                        ┌─────┴─────┐
                        │    LUN    │
                        │ (Logical  │
                        │  Disk)    │
                        └───────────┘
```

- **Target**: The storage server that exposes LUNs (Logical Unit Numbers)
- **Initiator**: The client (our Proxmox hypervisors) that connects to the target
- **LUN**: A logical storage unit (comparable to a virtual disk)

---

### ZFS vs LVM

| Criterion | ZFS | LVM |
|---------|-----|-----|
| **Complexity** | Advanced | Simple |
| **Performance** | Excellent | Good |
| **RAM required** | 1GB per TB recommended | Minimal |
| **Snapshots** | Instant | Basic |
| **Compression** | Yes | No |
| **Deduplication** | Yes | No |
| **Integrated RAID** | Native | No (via mdadm) |

**For this lab**: We use **LVM** for its simplicity.

---



### Group 06 information

| Element | Value |
|---------|--------|
| **GID (Group Number)** | `06` |
| **Jump user** | `stu06` |
| **Jump password** | `Test1234!`|
| **Physical hypervisor** | `hyp-02`  |

### Addressing plan

| Equipment | Management | SAN | Migration |
|------------|------------|-----|-----------|
| **hyps0601** | 172.31.80.6 | 10.250.0.6 | 10.250.1.6 |
| **hyps0602** | 172.31.80.106 | 10.250.0.106 | 10.250.1.106 |
| **iSCSI Portal** | - | 10.250.0.2XX | - |
| **pfSense WAN** | 172.31.90.6 | - | - |
| **pfSense LAN (Mgmt)** | 172.31.80.206 | - | - |

---

## Network Architecture

```
                    Internet
                        │
                ┌───────┴───────┐
                │   pfSense     │
                │  172.31.90.6  │
                └───────┬───────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
    [stuMgm]       [stuVmNet]      [stuWan]
   172.31.80.0      (VLANs)      172.31.90.0
        │               │
   ┌────┴────┐     ┌────┴────┐
   │hyps0601│     │hyps0602 │
   │ .80.6  │     │ .80.106 │
   └────┬────┘     └────┬────┘
        │               │
        └───────┬───────┘
                │
        [stuSan - MTU 9000]
         10.250.0.0/24
                │
        ┌───────┴───────┐
        │ iSCSI Target  │
        │  10.250.0.2XX │
        └───────────────┘
```

---

## 1. Second Proxmox Installation

### Step 1: VM Access

1. Connect to **jump server** via RDP
2. Open browser: `https://hyp-01.lab.ephec-ti.be:8006`
3. Login: `stu06` / your password
4. Locate VM **hyp0602**

![VM hyp0602 in interface](image.png)  
*Figure 1 - Access to second Proxmox VM*

---

### Step 2: Proxmox Installation

**Installation parameters:**

| Parameter | Value |
|-----------|--------|
| **Target Disk** | 8GB disk |
| **Country** | Belgium |
| **Timezone** | Europe/Brussels |
| **Keyboard** | Belgian |
| **Password** | *(secure)* |
| **Email** | *(optional)* |

**Network configuration:**

WARNING: Select interface on **stuMgm** (verify MAC address)

| Parameter | Value |
|-----------|--------|
| **Hostname (FQDN)** | `hyps0602.lab.ephec-ti.be` |
| **IP Address** | `172.31.80.106/24` |
| **Gateway** | `172.31.80.254` |
| **DNS** | `172.31.80.254` |

![Proxmox installation](image.png)  
*Figure 2 - Network configuration during installation*

---

### Step 3: First Access

Once installation is complete:
1. Access: `https://172.31.80.106:8006`
2. Login: `root` / your password
3. Ignore license warning

![Proxmox hyps0602 interface](image.png)  
*Figure 3 - First access to Proxmox interface*

---

## 2. Network Configuration

### Step 1: Document Interfaces

**On each Proxmox**, go to Shell and run:

```bash
ip addr show
```

**Complete this table for hyps0601:**

| Linux Interface | MAC Address | Proxmox Bridge | Physical Network |
|-----------------|-------------|----------------|------------------|
| `ens__` | `__:__:__:__:__:__` | `vmbr0` (mgmt) | stuMgm |
| `ens__` | `__:__:__:__:__:__` | `san` | stuSan |
| `ens__` | `__:__:__:__:__:__` | `migration` | stuMig |
| `ens__` | `__:__:__:__:__:__` | `vmNet` | stuVmNet |

**Complete this table for hyps0602:**

| Linux Interface | MAC Address | Proxmox Bridge | Physical Network |
|-----------------|-------------|----------------|------------------|
| `ens__` | `__:__:__:__:__:__` | `vmbr0` (mgmt) | stuMgm |
| `ens__` | `__:__:__:__:__:__` | `san` | stuSan |
| `ens__` | `__:__:__:__:__:__` | `migration` | stuMig |
| `ens__` | `__:__:__:__:__:__` | `vmNet` | stuVmNet |

![Interface list](image.png)  
*Figure 4 - Output of `ip addr show` command*

---

### Step 2: Create Bridges

WARNING: **To be done on BOTH hypervisors!**

Go to: **Node** > **System** > **Network** > **Create** > **Linux Bridge**

---

#### Bridge 1: SAN

| Parameter | hyps0601 | hyps0602 |
|-----------|----------|----------|
| **Name** | `san` | `san` |
| **IPv4/CIDR** | `10.250.0.6/24` | `10.250.0.106/24` |
| **Bridge ports** | `ens__` (stuSan) | `ens__` (stuSan) |
| **MTU** | **9000** | **9000** |
| **VLAN aware** | No | No |
| **Autostart** | Yes | Yes |

**Why MTU 9000?**

The MTU (Maximum Transmission Unit) defines the maximum packet size:
- **Standard**: 1500 bytes
- **Jumbo frames**: 9000 bytes

**Advantages:**
- **+30% performance** on large transfers
- **Less overhead** (fewer headers)
- **Less CPU load** (fewer packets to process)

WARNING: All SAN network equipment must support MTU 9000!

![SAN bridge configuration](image.png)  
*Figure 5 - Creating SAN bridge with MTU 9000*

---

#### Bridge 2: Migration

| Parameter | hyps0601 | hyps0602 |
|-----------|----------|----------|
| **Name** | `migration` | `migration` |
| **IPv4/CIDR** | `10.250.1.6/24` | `10.250.1.106/24` |
| **Bridge ports** | `ens__` (stuMig) | `ens__` (stuMig) |
| **MTU** | 1500 | 1500 |
| **VLAN aware** | No | No |
| **Autostart** | Yes | Yes |

**Why a dedicated migration network?**

- **Performance**: No congestion with management or VM traffic
- **Security**: Isolation of sensitive flows (VM memory in transit)
- **Predictability**: Guaranteed bandwidth

![Migration bridge configuration](image.png)  
*Figure 6 - Creating Migration bridge*

---

#### Bridge 3: vmNet

| Parameter | Value (identical on both) |
|-----------|---------------------------|
| **Name** | `vmNet` |
| **IPv4/CIDR** | *(empty)* |
| **Bridge ports** | `ens__` (stuVmNet) |
| **VLAN aware** | **YES** |
| **Autostart** | Yes |

**What is VLAN aware?**

Enables **VLAN tagging (802.1Q)** on the bridge, allowing:

```
VM (VLAN 60) ──┐
VM (VLAN 70) ──┼──> Bridge vmNet ──> Physical switch
VM (VLAN 80) ──┘
```

**Advantages:**
- Multiple networks on a single physical interface
- Logical isolation between VM groups
- Saves cables and ports

![vmNet bridge configuration](image.png)  
*Figure 7 - Creating vmNet bridge with VLAN aware*

---

### Step 3: Apply Configuration

WARNING: **IMPORTANT**: Click **"Apply Configuration"** on each hypervisor!

![Apply Configuration button](image.png)  
*Figure 8 - Applying network configuration*

---

### Step 4: Test Connectivity

**From hyps0601, open Shell and test:**

```bash
# Towards hyps0602
ping -c 4 172.31.80.106  # Management
ping -c 4 10.250.0.106   # SAN
ping -c 4 10.250.1.106   # Migration

# Verify SAN bridge MTU
ip link show san | grep mtu
# Must display: mtu 9000
```

**From hyps0602, test towards hyps0601:**

```bash
ping -c 4 172.31.80.6
ping -c 4 10.250.0.6
ping -c 4 10.250.1.6
```

All pings must respond!

![Ping tests](image.png)  
*Figure 9 - Connectivity validation between nodes*

---

## 3. Cluster Creation

### CRITICAL Warning

> **STOP**: Read carefully before continuing!
>
> Once the cluster is created, it is **IMPOSSIBLE** to modify it without **completely reinstalling** both Proxmox servers.
>
> **Consequences of an error:**
> - Complete reinstallation of both hypervisors
> - Loss of all VMs (if not backed up)
> - Restart from Lab 1
>
> **Verify 3 times before clicking "Create"!**

---

### Understanding Proxmox cluster

**Cluster architecture:**

A Proxmox cluster relies on several components:

1. **Corosync**: Communication manager between nodes
   - Ensures cluster state synchronization
   - Manages heartbeats (life signals) between nodes
   - Detects failures

2. **Quorum**: Voting mechanism for decisions
   - Requires at least 50% + 1 of nodes to be active
   - With 2 nodes: both must be active to have quorum
   - Protects against split-brain

3. **pmxcfs**: Proxmox cluster filesystem
   - Automatically synchronizes configurations between nodes
   - Stores in `/etc/pve/`
   - Guarantees data consistency

**Best practices:**
- Always have an **odd number** of nodes (3, 5, 7...)
- With 2 nodes: acceptable for lab, but add QDevice in production
- Use explicit and unique cluster names
- Document cluster topology

### Pre-creation checklist

- [ ] Both Proxmox accessible via management IPs
- [ ] All bridges (san, migration, vmNet) created and configured
- [ ] Ping tests successful on **all** networks:
  - [ ] Management: `172.31.80.6` ↔ `172.31.80.106`
  - [ ] SAN: `10.250.0.6` ↔ `10.250.0.106`
  - [ ] Migration: `10.250.1.6` ↔ `10.250.1.106`
- [ ] Existing VMs backed up (if important data)
- [ ] Chosen **correct** hypervisor for cluster creation (the one with VMs)
- [ ] Cluster name is correct: `cluster-06`

**Complete connectivity test**

Before creating the cluster, run these commands from hyps0601:

```bash
# Verify DNS resolution (optional but useful)
ping -c 2 hyps0602.lab.ephec-ti.be

# Verify each network
ping -c 2 -I san 10.250.0.106
ping -c 2 -I migration 10.250.1.106

# Verify SSH works (used by cluster)
ssh root@10.250.1.106 "hostname"
# Should display: hyps0602
```

If all these commands work, you can proceed with cluster creation.

---

### Step 1: Create cluster (on hyps0601)

WARNING: **Only on the FIRST hypervisor** (the one with VMs)

1. Connect to **hyps0601** web interface
2. Go to: **Datacenter** > **Cluster** > **Create Cluster**

![Cluster menu](image.png)  
*Figure 10 - Access to cluster creation menu*

3. Fill in parameters:

| Parameter | Value |
|-----------|--------|
| **Cluster Name** | `cluster-06` |
| **Link 0 - Address** | `172.31.80.6` (auto) |
| **Cluster Network** | `10.250.1.0/24` (migration) |

![Cluster parameters](image.png)  
*Figure 11 - New cluster configuration*

4. Click **"Create"**
5. Wait 10-20 seconds

**Success message**: "Cluster created"

![Cluster created](image.png)  
*Figure 12 - Cluster created successfully*

---

### Step 2: Retrieve Join Information

1. On **hyps0601**: **Datacenter** > **Cluster** > **Join Information**
2. Click **"Copy Information"**

A window displays:
- Node IP: `172.31.80.6`
- Authentication token (very long)
- Certificate fingerprint

![Join Information](image.png)  
*Figure 13 - Information to join the cluster*

WARNING: **Do not close** this window!

---

### Step 3: Join second node (on hyps0602)

1. Connect to **hyps0602** web interface
2. Go to: **Datacenter** > **Cluster** > **Join Cluster**

![Join Cluster menu](image.png)  
*Figure 14 - Menu to join a cluster*

3. **Paste** complete information from hyps0601
4. Enter **root password of hyps0601**

| Parameter | Value |
|-----------|--------|
| **Information** | *(complete copied JSON)* |
| **Password** | Root password of hyps0601 |

![Join form](image.png)  
*Figure 15 - Parameters to join the cluster*

5. Click **"Join 'cluster-06'"**
6. Wait 30-60 seconds

**Success message**: "Cluster join task OK"

![Join successful](image.png)  
*Figure 16 - Node added to cluster successfully*

---

### Step 4: Cluster Verification

**From any node:**

1. Go to **Datacenter** > **Summary**
2. You should see **2 nodes**:
   - hyps0601 (online)
   - hyps0602 (online)

![Cluster view](image.png)  
*Figure 17 - Operational cluster with 2 nodes*

**Command line verification:**

```bash
pvecm status
```

**Expected output:**

```
Cluster information
-------------------
Name:             cluster-06
Config Version:   2
Transport:        knet
Secure auth:      on

Quorum information
------------------
Date:             Mon Nov 03 10:30:00 2025
Quorum provider:  corosync_votequorum
Nodes:            2
Node ID:          0x00000001
Ring ID:          1.6
Quorate:          Yes
```

**Quorate: Yes** = Functional cluster!

![pvecm status output](image.png)  
*Figure 18 - Cluster status verification*

---

### Step 5: Configure Migration Settings

1. From any node: **Datacenter** > **Options**
2. Double-click on **"Migration Settings"**

| Parameter | Value |
|-----------|--------|
| **Type** | `secure` |
| **Network** | `10.250.1.0/24` |

![Migration Settings](image.png)  
*Figure 19 - Migration network configuration*

3. Click **"OK"**

Migrations will now use the dedicated `migration` network!

---

## 4. SAN Configuration

### Understanding Shared Storage

**Why a SAN for the cluster?**

Without SAN:
```
hyps0601                    hyps0602
  │                           │
  ├─ VM1 (local disk)        ├─ VM2 (local disk)
  
VM1 migration → hyps0602 = Complete disk copy (slow)
```

With SAN:
```
hyps0601          hyps0602
  │                 │
  └────── SAN ──────┘
         │
      VM1, VM2

VM1 migration → hyps0602 = Just memory transfer (fast)
```

---

### Step 1: Add iSCSI Target

WARNING: **To be done from cluster interface** (any node)

1. Go to: **Datacenter** > **Storage** > **Add** > **iSCSI**

![Add iSCSI menu](image.png)  
*Figure 20 - Adding iSCSI storage*

2. Fill in parameters:

| Parameter | Value |
|-----------|--------|
| **ID** | `iscsi-groupe06` |
| **Portal** | `10.250.0.2XX` *(XX = physical hypervisor number)* |
| **Target** | `iqn.2024.be.ephec:groupe06` |
| **Nodes** | `All` |
| **Enable** | Checked |
| **Content** | *(empty)* |

**Example** for group 06 on hyp-01:
- Portal: `10.250.0.201`
- Target: `iqn.2024.be.ephec:groupe06`

![iSCSI configuration](image.png)  
*Figure 21 - iSCSI target parameters*

3. Click **"Add"**

iSCSI storage appears in the list!

![iSCSI added](image.png)  
*Figure 22 - Configured iSCSI target*

---

### Step 2: Create Shared LVM

1. Go to: **Datacenter** > **Storage** > **Add** > **LVM**

![Add LVM menu](image.png)  
*Figure 23 - Adding LVM volume*

2. Fill in parameters:

| Parameter | Value |
|-----------|--------|
| **ID** | `san-groupe06` |
| **Base storage** | `iscsi-groupe06` |
| **Base volume** | `10.250.0.2XX:...:lun-groupe-06` |
| **Volume group** | `vg-groupe06` |
| **Content** | Disk image, Container |
| **Nodes** | `All` |
| **Shared** | **CHECKED** |

WARNING: **CRITICAL**: The **"Shared"** option MUST be checked!

![LVM configuration](image.png)  
*Figure 24 - Creating shared LVM volume*

3. Click **"Add"**

Shared LVM storage is created!

![LVM created](image.png)  
*Figure 25 - LVM storage visible in cluster*

---

### Step 3: Verification

**In Proxmox interface:**

Go to **Datacenter** > **Storage**, you should see:
- `iscsi-groupe06` (Type: iSCSI Target)
- `san-groupe06` (Type: LVM, **Shared: Yes**)

![Storage list](image.png)  
*Figure 26 - Configured storage in cluster*

**Command line (on each node):**

```bash
# List Physical Volumes
pvs

# List Volume Groups
vgs

# Expected result:
#   VG           #PV #LV #SN Attr   VSize  VFree
#   vg-groupe06    1   0   0 wz--n- 15.00g 15.00g

# Verify iSCSI sessions
iscsiadm -m session
# Result: tcp: [1] 10.250.0.201:3260,1 iqn.2024.be.ephec:groupe06
```

![Command verification](image.png)  
*Figure 27 - Storage validation in CLI*

Both nodes see the same VG = Configuration OK!

---
