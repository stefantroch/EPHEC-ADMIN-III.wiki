**Student:** Stéfan Troch & Benjamin Junion
**Group:** 08

<details>
<summary><b>  Intro</b></summary>

During this lab we discover ProxMox environement.
Proxmox is an hypervisor and he is used to run VM's
ProxMox is very similar to Debian's network logic

**During this Lab, we're going to discover this environment and also configure:**
* a firewall (pfsense)
* a proxmox 
* configure VLAN
* and install a VM on Debian and be able to access to the internet with it

</details>
<details>
<summary><b>Startup Config </b></summary>


We connected to the ProxMox [proxmox](https://hyp-01.lab.ephec-ti.be/#v1:0:18:4:::::::) using credentials stu08/Test1234!.
We accepted the security certificate and immediately changed the default password.

<img width="520" height="248" alt="image" src="https://github.com/user-attachments/assets/9308d426-2e8a-433a-8b36-0c27fe74377c" />

after that we started  on the `hyp-02`the `fwns0801`

To access to the Jump server you need to be on the EPHEC Network or to use the [VDI](https://vdi.ephec.be/)
the address of the jump server is  `193.190.65.82:33892` we also access to the jump server with your HE and a pwd

</details>
<details>
<summary><b>PfSense Firewall </b></summary>


## Firewall Pfsense  `fwns0801`

### Installation

Before the installation, we noted the mac address of the interface attached to stuWan (Hardware)


| Network | Interface | Mac address |
|---------|---------|----------------|
| stuWan | net0 | BC:24:11:EE:CD:A4 |

We launched the pfSense installer from the Console tab and used Shift + U and arrow keys to navigate through the NetGate installer menus.

During installation, we configured the WAN interface:

* Selected the interface matching the stuWan MAC address
* Set Static IP : `172.31.90.8/24`
* Gateway : `172.31.90.254`
* DNS : `172.31.90.254`

The LAN is for later, we don't touch it for the moment.

After that we use de CLI to configure : 
<img width="1122" height="308" alt="image" src="https://github.com/user-attachments/assets/e3d8e580-6820-4957-a3b8-d768faf6ad20" />

* WAN: Interface attached to stuWan
* LAN: Interface attached to stuMgm → IP 172.31.80.208/24
* OPT1: Remaining interface

We've not enable the DHCP

### GUI Installation
user : `admin`
pwd : `pfsense`
Access to the GUI via the Jump server (via the VDI if you're working from home)

* IP Address : `https://172.31.80.208`

we confiure the differents interface and attached them to the correct network
<img width="1315" height="317" alt="image" src="https://github.com/user-attachments/assets/3e75b6b0-a83a-4748-835d-edf16d3ca93f" />

### VLAN

We created a vlan 
* Parent : `Vtnet2(opt1)`
<img width="1441" height="97" alt="image" src="https://github.com/user-attachments/assets/f79ffba1-74dc-4e28-89b5-2bc5c9a0c6f0" />

We configured OPT2
ip : `10.8.0.254/24`
<img width="1491" height="827" alt="image" src="https://github.com/user-attachments/assets/8343ac43-cd5d-42fc-9570-617f82c63bc2" />
We add a rule : 
* allow any/any on OPT2 to permit all traffic
<img width="1493" height="393" alt="image" src="https://github.com/user-attachments/assets/35b85f42-2606-4d93-bb03-5b004966faa0" />
DHCP is also setted on it

<img width="1447" height="242" alt="image" src="https://github.com/user-attachments/assets/a7490d08-69db-42ac-a86f-b910343440aa" />


### TESTS

<img width="1382" height="697" alt="image" src="https://github.com/user-attachments/assets/a5f29797-7ef4-4209-b62d-79001d5e5411" />


</details>
<details>
<summary><b>PROXMOX INSTALLATION</b></summary>

### Configuration

| User | Pwd | connexion type |
|---------|---------|----------------|
| root | Classic pwd | use proxmox connexion |


We started the VM `hyp0801` on `https://hyp-01.lab.ephec-ti.be` with graphical installation?

* 8gb
* IP 172.31.80.8
* GW 172.31.80.254
* DNS 172.31.80.254
* FQDN  hyps0801.lab.ephec-ti.be

### Linux Bridge

<img width="758" height="250" alt="image" src="https://github.com/user-attachments/assets/c2cf545f-0410-4481-a4c6-7795e4d6d1fc" />

We've configured a Bridge Linux. with no IP, vlan enabled and linked with the physical port StuVmNet .



### Volume for the VM 

We've created a ZFS disk RAID 1 with the 2 available disks

We've also download de iso debian-13.7

 after that we've temporarly connected our proxmox into stuVMNet gateway

<img width="602" height="315" alt="image" src="https://github.com/user-attachments/assets/20f05c68-4b28-46f5-91bc-212d192a0a91" />




</details>


<details>
<summary><b>My first VM</b></summary>

### configuration



We follow the step of the TP

<img width="766" height="566" alt="image" src="https://github.com/user-attachments/assets/166c2e86-8bc0-4825-a4eb-68646c61cd91" />

big attention on the disk, the network configuration also. no firewall, and indicate de n of the vlan


<img width="617" height="427" alt="image" src="https://github.com/user-attachments/assets/be712a80-20ca-4471-9e6e-86f14c21d175" />

pwd of the user Benja

### TEST

<img width="1093" height="707" alt="image" src="https://github.com/user-attachments/assets/247c57d8-604d-4592-bc08-30a235de5134" />

Ce qui conclut ce premier TP

</details>

<details>
<summary><b>My Network</b></summary>

## My Networks

| Network | Purpose | Current status |
|---------|---------|----------------|
| stuMgm | pfSense and Proxmox management | Currently in use |
| stuWan | pfSense WAN / Internet access | Currently in use |
| stuVmNet | VM network | In use with VLAN 70 |
| stuMig | Migration between hypervisors | Planned for later |
| stuSAN | Shared storage / SAN | Planned for later |

## Important IP Addresses

| Machine | Interface / Network | IP Address | Notes |
|---------|---------------------|------------|-------|
| Jump server | ens18 / stuMgm | 172.31.80.152/24 | Remote access host |
| pfSense fwns0801 | WAN / stuWan | 172.31.90.8/24 | Internet access |
| pfSense fwns0801 | MGM / stuMgm | 172.31.80.208/24 | Management interface |
| pfSense fwns0801 | OPT2 / VLAN 70 | 10.7.0.254/24 | VM gateway |
| Proxmox hyps0801 | NIC1 / stuMgm | 172.31.80.8/24 | Proxmox web interface |
| Proxmox hyps0801 | vmnets.80 | 10.8.0.253/24 | Temporary test IP address |
| Future VM | ens18 / VLAN 80 | 10.8.0.51/24 | IP address shown in my diagram |
</details>