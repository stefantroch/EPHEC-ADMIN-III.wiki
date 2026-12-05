# Lab 2 - Proxmox Cluster and Shared Storage

**Student:** Stéfan Troch & Benjamin Junion
**Group:** 08

<details>
<summary><b>Overview</b></summary>

This lab focused on creating a Proxmox cluster with two hypervisors: `hyps0801` and `hyps0802`.

We set up the network bridges and added shared storage using iSCSI and LVM. The goal was to move virtual machines between the two nodes and keep them connected to the network.

</details>

<details>
<summary><b>Initial Setup</b></summary>

### Creating the Second Hypervisor

We installed `hyps0802` using the same steps as the first hypervisor in Lab 1. We selected the 8 GB system disk and used `nic0` for management.

| Setting | Value |
|---|---|
| Hostname | `hyps0802` |
| Management address | `172.31.80.108/24` |
| Gateway and DNS | `172.31.80.254` |
| Filesystem | `ext4` |

![Installation settings for hyps0802](https://github.com/user-attachments/assets/35c4f46c-1613-4d0c-9843-0a15073fc75b)

The hypervisor had four network cards, one for each EPHEC network: `stuMgm`, `stuVmNet`, `stuMig` and `stuSan`.

![Disks and network cards of the second hypervisor](https://github.com/user-attachments/assets/d7aa77be-6876-41ce-a250-061184542ba9)

### Creating the Second Virtual Machine

We created a second Debian VM called `Labo2`, with ID `101`. We installed it without a desktop environment because less disk space was available.

At the start, both `Labo1` and `Labo2` were running on `hyps0801`. The second hypervisor joined the cluster without any guest VM on it.

![Both Debian VMs before migration](https://github.com/user-attachments/assets/67d975d8-9b29-465a-a231-34f843a08743)

</details>

<details>
<summary><b>Network Configuration</b></summary>

### Identifying the Network Cards

We compared the MAC addresses in the parent Proxmox with the Linux interface names. We used these commands on each hypervisor:

```bash
ip -br link
ip -br addr
bridge link
```

![Initial Linux network interfaces on hyps0802](https://github.com/user-attachments/assets/ab5f4a97-ab96-47a0-b50b-688b91c94007)

The tables below show the final link between each EPHEC network, Linux interface and bridge.

**hyps0801**

| EPHEC network | MAC address | Linux interface | Linux bridge |
|---|---|---|---|
| `stuMgm` | `BC:24:11:3B:69:6C` | `nic0` | `vmbr0` |
| `stuVmNet` | `BC:24:11:B2:1F:07` | `nic1` | `vmNet` |
| `stuMig` | `BC:24:11:02:CA:62` | `nic2` | `migration` |
| `stuSan` | `BC:24:11:7E:09:AD` | `nic3` | `san` |

**hyps0802**

| EPHEC network | MAC address | Linux interface | Linux bridge |
|---|---|---|---|
| `stuMgm` | `BC:24:11:B1:33:40` | `nic0` | `vmbr0` |
| `stuVmNet` | `BC:24:11:70:79:E8` | `nic1` | `vmNet` |
| `stuMig` | `BC:24:11:70:1A:ED` | `nic2` | `migration` |
| `stuSan` | `BC:24:11:96:DC:4F` | `nic3` | `san` |

### Bridge Setup

Both hypervisors use the same bridge names:

| Bridge | Network card | Purpose | Main setting |
|---|---|---|---|
| `vmbr0` | `nic0` | Management access | Management IP address |
| `san` | `nic3` | Access to shared storage | MTU 9000 |
| `migration` | `nic2` | Cluster communication and VM migration | Network `10.250.1.0/24` |
| `vmNet` | `nic1` | VM traffic | VLAN aware, no IP address on the bridge |

| Hypervisor | Management address | Cluster-link address |
|---|---|---|
| `hyps0801` | `172.31.80.8/24` | `10.250.1.8` |
| `hyps0802` | `172.31.80.108/24` | `10.250.1.18` |

**Network configuration on hyps0801:**

![Network bridges on hyps0801](https://github.com/user-attachments/assets/292faf29-385d-4968-bc2a-caa46afd1b19)

**Network configuration on hyps0802:**

![Network bridges on hyps0802](https://github.com/user-attachments/assets/83fdfe32-193a-4b12-b21d-e250a1e1def8)

### VM Network

The Debian VMs use the `vmNet` bridge with VLAN tag **80**. Their network is `10.8.0.0/24`, and the pfSense gateway is `10.8.0.254`.

On the first hypervisor, the old bridge was called `lan`. We replaced it with `vmNet` and updated the VM network settings. Both hypervisors now use the same bridge name, which is important for migration.

</details>

<details>
<summary><b>Cluster Configuration</b></summary>

### Creating the Cluster and Joining the Second Node

We created the cluster **`cluser-8`** on `hyps0801` and selected the migration bridge for cluster communication.

We copied the join information and used it to add `hyps0802` to the same cluster. We then checked the cluster from the shell of each node:

```bash
pvecm status
```

The results showed **2 nodes**, **2 total votes**, a **quorum of 2** and **Quorate: Yes**. Both nodes were members of the same cluster and had enough votes to manage it.

**Cluster status on hyps0801:**

![Cluster status on hyps0801](https://github.com/user-attachments/assets/17638dce-e785-44cb-9d26-1b9367d03686)

**Cluster status on hyps0802:**

![Cluster status on hyps0802](https://github.com/user-attachments/assets/607d6498-ff91-424f-88c1-c70259904c45)

### Migration Settings

Under **Datacenter > Options > Migration Settings**, we selected the migration network and the secure migration type. The saved setting is:

```text
network=10.250.1.8/24,type=secure
```

With the `/24` mask, both node addresses belong to `10.250.1.0/24`. This keeps migration traffic separate from the management and SAN networks.

![Saved migration settings](https://github.com/user-attachments/assets/550ac68f-1556-45b1-a6fb-84256c5cb26e)

</details>

<details>
<summary><b>Storage Configuration</b></summary>

### iSCSI Connection

We added the storage through **Datacenter > Storage > Add > iSCSI**.

| Setting | Value |
|---|---|
| ID | `stu08` |
| Portal | `10.250.0.202` |
| Nodes | All nodes, no restrictions |
| Enable | Checked |

The target is:

```text
iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group08
```

The iSCSI connection gives both hypervisors access to the remote storage disk.

![iSCSI portal and target settings](https://github.com/user-attachments/assets/ea380c8f-a695-44da-b6f1-ee4c3ada3c7c)

### LVM Storage

We added an LVM storage layer through **Datacenter > Storage > Add > LVM**.

| Setting | Value |
|---|---|
| ID | `stu08-LVM` |
| Base storage | `stu08 (iSCSI)` |
| Base volume | `CH 00 ID 0 LUN 0` |
| Nodes | All nodes, no restrictions |
| Shared and Enable | Checked |

![LVM storage settings](https://github.com/user-attachments/assets/bc3ce764-385f-4a3b-90ad-d54bf973a621)

The storage list shows both `stu08` and `stu08-LVM` as shared and enabled. The local ZFS storage is not shared.

![Storage list showing shared iSCSI and LVM storage](https://github.com/user-attachments/assets/a91fc1a1-1aa0-49c6-8ae3-6ff3b1d2052c)

</details>

<details>
<summary><b>Validation and Testing</b></summary>

### Network Connectivity Test

From `Labo2`, we tested Internet access and DNS resolution:

```bash
ping 1.1.1.1
ping www.google.com
```

Both tests worked. Each test in the screenshot shows two packets sent and two replies received, with no packet loss.

![Successful Internet and DNS tests from Labo2](https://github.com/user-attachments/assets/36a2fbd7-0a95-439b-8b9e-48156b645dbd)

### VM Migration

We moved `100 - Labo1` from `hyps0801` to `hyps0802`.

The first attempt was blocked because a local CD/DVD was attached and the VM disk was on ZFS. This ZFS storage was not available on the second node.

We emptied the CD/DVD drive and used the shared `stu08-LVM` storage for the VM disk. The final hardware configuration shows:

| Item | Final setting |
|---|---|
| Node | `hyps0802` |
| Disk | `stu08-LVM:vm-100-disk-0` |
| Disk size | 8 GB |
| Network bridge | `vmNet` |
| VLAN tag | `80` |
| CD/DVD | Empty: `none,media=cdrom` |

![Labo1 hardware after migration](https://github.com/user-attachments/assets/711962f0-7ad7-4374-9987-0ff8dc5b25cc)

### Migration Results

After the move, `Labo1` was running on `hyps0802`, while `Labo2` stayed on `hyps0801`.

We tested communication between the two VMs after migration:

| Result | Value |
|---|---:|
| Packets sent | 4 |
| Replies received | 4 |
| Packets lost | 0 |
| Packet loss | 0% |

The ping worked even though the VMs were running on different hypervisors.

![VMs on different nodes with a successful ping after migration](https://github.com/user-attachments/assets/b33f8e2a-5f74-40ea-9d97-953052b06012)

### Post-Migration Verification

After migration, we confirmed that:

- `Labo1` was running on the second node.
- Its disk was stored on `stu08-LVM`.
- Its network card used `vmNet` and VLAN 80.
- The two Debian VMs could still communicate.

</details>

<details>
<summary><b>Tips, Troubleshooting &amp; FAQ</b></summary>

<details>
<summary><b>How to Add a SAN to the Network?</b></summary>

We use three parts: the SAN network, an iSCSI connection and an LVM storage layer.

1. Create the `san` bridge on both hypervisors and connect it to the network card for `stuSan`.
2. Set the required MTU on the bridge and its network card. In this lab, the SAN MTU is **9000**.
3. Open **Datacenter > Storage > Add > iSCSI**.
4. Enter the storage ID, portal address and target. For our group, the portal is `10.250.0.202`.
5. Open **Datacenter > Storage > Add > LVM** and choose `stu08` as the base storage.
6. Select the correct LUN, enter the volume group name and check **Shared**.

**iSCSI** gives a server access to a remote disk over an IP network. The remote disk is presented as a **LUN**. The hypervisors can use it like a connected disk.

**LVM** manages storage space and creates logical volumes for VM disks. It is a volume manager, not a filesystem such as ext4, NTFS or FAT32.

The **Shared** box tells Proxmox that the same storage is available to both nodes. The storage must already be shared through iSCSI. Checking this box does not share a local disk by itself.

Both nodes can access the storage, but they must not run two copies of the same VM using the same disk.

</details>

<details>
<summary><b>How to Migrate a VM?</b></summary>

1. Check that the target node has the same VM bridge name and VLAN configuration.
2. Remove installation media from the CD/DVD drive if it is stored only on the source node.
3. Check for local devices, such as hardware passthrough, that may block migration.
4. Right-click the VM and select **Migrate**.
5. Select the destination node and, if the disk must move, the correct target storage.
6. Start migration and check the task result.
7. Check that the VM is running on the target and that its network still works.

**Live migration - VM is ON:** Proxmox transfers the running state to the other node. Local disks can also be transferred when supported by the selected storage setup.

**Offline migration - VM is OFF:** the VM moves while stopped. The disks and storage setup must be supported by the migration process. A separate disk move may be needed first.

In our lab, the target did not have the source ZFS storage. For a running VM, live storage migration can use another target storage. For a stopped VM, another option is **Hardware > select the disk > Disk Action > Move Storage**, followed by migration to the other node.

</details>

<details>
<summary><b>Why Does Migration Take More Time with a Local Disk?</b></summary>

If the VM disk is local, Proxmox must copy its data over the network. The transfer time depends on the disk size and network speed.

If the disk is already on shared storage, both nodes can access it. Proxmox does not need to copy the whole disk again. During live migration, it still transfers memory and the CPU and device state.

A short pause can happen during the switch. Its length depends on the setup and workload. A longer disk transfer does not automatically mean a longer network interruption.

To measure the interruption, keep a ping running before, during and after migration, then check the final statistics.

</details>

<details>
<summary><b>How to Create or Join a Cluster?</b></summary>

First, prepare two Proxmox hypervisors. The node joining an existing cluster must not contain guest VMs.

**On the first hypervisor:**

1. Open **Datacenter > Cluster > Create Cluster**.
2. Enter the cluster name and select the cluster-link address.
3. Open **Join Information** and copy the join information.

**On the second hypervisor:**

1. Open **Datacenter > Cluster > Join Cluster**.
2. Paste the join information.
3. Enter the root password of the first node.
4. Select the second node's cluster-link address and join the cluster.

Finally, run `pvecm status` on the Proxmox nodes. Check that both nodes are listed and that **Quorate** is **Yes**.

</details>

<details>
<summary><b>Common Problems</b></summary>

| Problem | What to check |
|---|---|
| The SAN bridge cannot use MTU 9000 | The connected network card and network path must also support that MTU |
| No iSCSI target is found | Check the SAN connection, portal and target. Our final portal is `10.250.0.202`, not the earlier address `10.250.0.208` |
| The VM still uses the old `lan` bridge | Change its network card to `vmNet` and keep VLAN tag 80 |
| A local CD/DVD blocks migration | Select **Do not use any media** in the VM's CD/DVD settings |
| ZFS is missing on the target | Use supported target storage or move the disk to shared storage first |
| A VM does not start | Open the failed task under **Tasks > Output** and read the error |
| `pvecm` is not found | Run it in the shell of a Proxmox node, not inside a Debian guest VM |

</details>

<details>
<summary><b>Does a Cluster Automatically Provide High Availability?</b></summary>

A cluster allows shared management and VM migration. Automatic restart after a host failure needs extra HA and quorum configuration. In this lab, we tested migration and network connectivity.

</details>

</details>

<details>
<summary><b>Conclusion</b></summary>

We created a two-node Proxmox cluster and connected it to shared iSCSI and LVM storage. We moved Labo1 to the second hypervisor and confirmed that it could still communicate with Labo2.

This lab helped us understand how the bridges, VLANs, cluster settings and shared storage work together.

</details>

<details>
<summary><b>References</b></summary>

- [Proxmox cluster management and migration networks](https://github.com/proxmox/pve-docs/blob/master/pvecm.adoc)
- [Proxmox iSCSI storage](https://github.com/proxmox/pve-docs/blob/master/pve-storage-iscsi.adoc)
- [Proxmox LVM storage](https://github.com/proxmox/pve-docs/blob/master/pve-storage-lvm.adoc)
- [Proxmox VM management and migration](https://github.com/proxmox/pve-docs/blob/master/qm.adoc)

</details>
