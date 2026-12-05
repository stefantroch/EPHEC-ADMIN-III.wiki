**Student:** Stéfan Troch & Benjamin Junion
**Group:** 08

# Lab 3 – Active Directory

<details>
<summary><b>Overview</b></summary>

This lab covers the deployment of a full Active Directory infrastructure on **Windows Server 2025** inside our Proxmox cluster:

- A **Domain Controller** (`DC-01`) with AD DS, DNS, DHCP and File Services
- A **client** (`DC-01-Slave`) joined to the domain `stu08.lab`
- Centralized management with **GPOs** (NTP, password policy, RDP)

| Machine | Role | IP |
|---|---|---|
| `DC-01` | Domain Controller / DNS / DHCP | `10.20.0.2` |
| `DC-01-Slave` | Client workstation | DHCP (was `10.20.0.3`) |
| pfSense | Gateway (VLAN 20) | `10.20.0.254` |

<img width="1617" height="732" alt="image" src="https://github.com/user-attachments/assets/8345924b-fabb-4b14-bc37-e156ee260a7a" />

</details>

<details>
<summary><b>Prerequisites and Storage Configuration</b></summary>

### 1. Remove the ZFS storage

```
Datacenter → Storage → stu08 (ZFS) → Remove
hyps0801 → Disks → ZFS → select pool → More → Destroy
hyps0801 → Disks → select the freed disk → Wipe Disk
```

<img width="1242" height="773" alt="image" src="https://github.com/user-attachments/assets/6962e380-63e9-4b66-9bb5-f2863795fb94" />

### 2. Create the Directory storage

```
hyps0801
 └─ Disks
     └─ Directory → Create: Directory
         ├─ Disk : freed disk
         ├─ Filesystem : ext4
         └─ Name : DirData
```

<img width="848" height="700" alt="image" src="https://github.com/user-attachments/assets/23176d01-a33e-441c-80e7-670b14b2bdcd" />

> The directory is created on the first hypervisor; since we are in a cluster, it is then available at the Datacenter level. Make sure the **ISO image** content type is enabled.

### 3. Download the ISOs

```
DirData → ISO Images → Download from URL
 ├─ Windows Server 2025 ISO
 └─ virtio-win.iso
```

<img width="1005" height="812" alt="image" src="https://github.com/user-attachments/assets/acf9e53a-ebf4-4ac3-adff-195d7cb7bfb0" />

</details>

<details>
<summary><b>Virtual Machine Creation</b></summary>

- Disk: **50 GB max**, VirtIO SCSI
- CD 1: Windows Server 2025 ISO
- CD 2: `virtio-win.iso` (drivers)
- Network: bridge `vmNet`, **VLAN tag 20**

<img width="762" height="273" alt="image" src="https://github.com/user-attachments/assets/45efbda7-9351-4e50-af1b-97738ba76862" />

<img width="751" height="482" alt="image" src="https://github.com/user-attachments/assets/319fd9a1-26c0-4b3c-b47a-290460f34b0d" />

</details>

<details>
<summary><b>Windows Server Installation</b></summary>

- Choose the **Desktop Experience** edition (otherwise you only get PowerShell).
- Windows does not detect the VirtIO disk natively → **Load driver** from the virtio CD:

```
Load driver → virtio CD → vioscsi\2k25\amd64
```

<img width="712" height="552" alt="image" src="https://github.com/user-attachments/assets/a01cf03e-e3bc-41c6-b89f-04e4f604b28e" />

The disk is then visible and can be selected.

> Credentials: `Administrator` / `Administrator1234!`

</details>

<details>
<summary><b>Domain Controller Configuration</b></summary>

### 1. Rename the server → `DC-01`

<img width="227" height="86" alt="image" src="https://github.com/user-attachments/assets/761d926f-2fcb-496c-8579-e0122b6eaa8a" />

### 2. Static IP address

```
Settings → Network & internet → Ethernet → IP assignment → Edit
 ├─ IP      : 10.20.0.2
 ├─ Mask    : 255.255.255.0
 └─ Gateway : 10.20.0.254
```

<img width="986" height="655" alt="image" src="https://github.com/user-attachments/assets/1c04940c-72e4-4363-aaf4-e108466e2274" />

> Internet access required a **VLAN 20 interface on pfSense** (`10.20.0.254/24`) plus a firewall rule on that interface (see *Troubleshooting*).

### 3. Install the roles

```
Server Manager → Manage → Add Roles and Features
 ├─ Active Directory Domain Services
 ├─ DNS Server
 ├─ DHCP Server
 └─ File and Storage Services
```

<img width="720" height="488" alt="image" src="https://github.com/user-attachments/assets/f65359a0-5d3e-43ba-9b55-12d3c47eaa0e" />

</details>

<details>
<summary><b>Promote the server as Domain Controller</b></summary>

```
Server Manager → flag ⚠ → Promote this server to a domain controller
 ├─ Deployment : Add a new forest
 ├─ Root domain : stu08.lab
 ├─ DNS server + Global Catalog : checked
 ├─ DSRM password
 └─ Install → automatic reboot
```

> "Add a new forest" is the right choice: there is no existing domain yet, this creates the first one.

<img width="677" height="313" alt="image" src="https://github.com/user-attachments/assets/3aa3ccc0-78d2-4c0b-89bc-eb397e490299" />

The prerequisites check failed because the local Administrator had **no password**. Fix:

```powershell
net user Administrator MotDePasse123!
```

<img width="747" height="535" alt="image" src="https://github.com/user-attachments/assets/7c46de71-19f6-406d-97c8-2b9b1a9799c4" />

<img width="546" height="233" alt="image" src="https://github.com/user-attachments/assets/c705eb23-e71a-46d9-9963-e4b8fada54d0" />

Check the installation:

```powershell
dcdiag
dcdiag /test:DNS
```

</details>

<details>
<summary><b>DNS</b></summary>

- The DC's network card uses itself as DNS: **`127.0.0.1`** (Alternate DNS left empty).
- External resolution through a forwarder:

```
Tools → DNS → right-click DC-01 → Properties → Forwarders → 1.1.1.1
```

</details>

<details>
<summary><b>DHCP</b></summary>

```powershell
# Authorize the DHCP server in Active Directory
Add-DhcpServerInDC -DnsName "DC-01.stu08.lab" -IPAddress 10.20.0.2

# Create the DHCP scope
Add-DhcpServerv4Scope `
  -Name "Lab-Clients" `
  -StartRange 10.20.0.100 `
  -EndRange 10.20.0.150 `
  -SubnetMask 255.255.255.0 `
  -State Active

# Options: gateway, DNS, domain
Set-DhcpServerv4OptionValue -ScopeId 10.20.0.0 `
  -Router 10.20.0.254 `
  -DnsServer 10.20.0.2 `
  -DnsDomain "stu08.lab"

# Verify
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 10.20.0.0
```

</details>

<details>
<summary><b>Managing AD with ADUC</b></summary>

```
Server Manager → Tools → Active Directory Users and Computers
 └─ stu08.lab                 ← right-click → New → Organizational Unit
     ├─ users                 ← right-click → New → User (Stefan)
     ├─ Groups                ← right-click → New → Group (Students)
     └─ Computers             ← client moved here
```

### OU `users` + user Stefan

<img width="953" height="653" alt="image" src="https://github.com/user-attachments/assets/dc05b44f-5eb9-4bc1-99db-a186ef7999cd" />

<img width="897" height="690" alt="image" src="https://github.com/user-attachments/assets/583df311-1aff-4c0a-b7af-59dd4a3d54a5" />

> User `Stefan` / `Test1234!`

<img width="457" height="386" alt="image" src="https://github.com/user-attachments/assets/664bcee1-eedb-4891-ad6c-b8df23abbbf5" />

### OU `Groups` + group Students

<img width="442" height="375" alt="image" src="https://github.com/user-attachments/assets/4d5c0dc2-8480-4361-a5d3-2c570b600671" />

### OU `Computers`

<img width="535" height="406" alt="image" src="https://github.com/user-attachments/assets/b436a7c0-3ef3-49bb-ad47-b9374d90d591" />

### Add Stefan to Students

```
right-click Stefan → Add to a group… → Students
```

<img width="386" height="152" alt="image" src="https://github.com/user-attachments/assets/30279552-c0f4-44dc-952e-0aba3e22bb97" />

</details>

<details>
<summary><b>Client Workstation</b></summary>

### 1. Storage issue

The VM went into `io-error` (storage full). I had to create a new storage and migrate the disk. While migrating, I noticed that creating a disk storage was duplicating the space used.

<img width="1592" height="815" alt="image" src="https://github.com/user-attachments/assets/eaf70de6-0745-43a4-873f-a7158bdbdf36" />

### 2. Configuration

- Name: `DC-01-Slave`
- IP: `10.20.0.3` at first, then switched back to **DHCP**
- DNS: **`10.20.0.2`** (the DC – not `127.0.0.1`)
- Time zone: **UTC+01:00 Brussels** (required: Kerberos rejects a clock offset > 5 min)

<img width="813" height="560" alt="image" src="https://github.com/user-attachments/assets/304de43d-719a-4721-a044-27e02797daa3" />

### 3. Join the domain

```
Server Manager → Local Server → Workgroup → Change…
 ├─ Domain : stu08.lab
 ├─ Credentials : Administrator
 └─ Reboot
```

<img width="1020" height="450" alt="image" src="https://github.com/user-attachments/assets/c919fadc-31b4-414c-8ecb-10eb5af792ac" />

<img width="1026" height="777" alt="image" src="https://github.com/user-attachments/assets/b64538a3-f1b2-4304-9aa9-09729f1df236" />

> Just typing `Administrator` as username worked.

<img width="288" height="156" alt="image" src="https://github.com/user-attachments/assets/69aefaed-b809-4f27-b45f-2983c71386c7" />

<img width="660" height="426" alt="image" src="https://github.com/user-attachments/assets/6c389a82-d8e2-4338-8a87-88dadecba867" />

### 4. Move the client to the `Computers` OU

```
ADUC → Computers (default container) → right-click DC-01-SLAVE → Move… → OU Computers
```

### 5. Log in with Stefan

<img width="698" height="542" alt="image" src="https://github.com/user-attachments/assets/c20fb08f-f8ec-44af-a540-b4cb7683b076" />

> The forced password change kept failing (likely noVNC keyboard mapping). Fix from the DC: **Reset Password** → `Test1234!` and uncheck *User must change password at next logon*.

</details>

<details>
<summary><b>Domain Management – GPOs</b></summary>

All GPOs are managed from:

```
Server Manager → Tools → Group Policy Management
 └─ Forest: stu08.lab
     └─ Domains
         └─ stu08.lab                 ← NTP-Clients
             ├─ Default Domain Policy ← Password policy
             ├─ Computers (OU)        ← RDP-Students
             ├─ Domain Controllers    ← NTP-DC
             ├─ Groups
             ├─ users
             └─ Group Policy Objects
```

### 1. NTP

**Step 1 – Create the GPOs**

```
stu08.lab
 ├─ Domain Controllers  ← right-click → Create a GPO… → NTP-DC
 └─ stu08.lab           ← right-click → Create a GPO… → NTP-Clients
```

**Step 2 – Edit them** (right-click GPO → Edit)

```
Computer Configuration
 └─ Policies
     └─ Administrative Templates
         └─ System
             └─ Windows Time Service
                 └─ Time Providers
                     ├─ Configure Windows NTP Client
                     │    ├─ NTP-DC      : NtpServer = pool.ntp.org,0x8 / Type = NTP
                     │    └─ NTP-Clients : Type = NT5DS (sync from the domain)
                     ├─ Enable Windows NTP Client  → Enabled
                     └─ Enable Windows NTP Server  → Enabled (NTP-DC only)
```

<img width="486" height="467" alt="image" src="https://github.com/user-attachments/assets/0f3513ad-f6be-4be2-aabd-2c44e8bb9625" />

<img width="955" height="478" alt="image" src="https://github.com/user-attachments/assets/9dbd36c0-5c16-4123-9a30-559c0fb566ee" />

### 2. Password complexity

**Step 1 – Edit the existing domain GPO** (password policy must be set at domain level)

```
stu08.lab
 └─ Default Domain Policy  ← right-click → Edit
```

**Step 2 – Settings**

```
Computer Configuration
 └─ Policies
     └─ Windows Settings
         └─ Security Settings
             └─ Account Policies
                 └─ Password Policy
                     ├─ Password must meet complexity requirements → Enabled
                     └─ Minimum password length → increased by one character
```

<img width="1085" height="638" alt="image" src="https://github.com/user-attachments/assets/e852a65d-c044-46a4-ab88-bfe3dc8c1175" />

### 3. RDP for the Students group

**Step 1 – Create the GPO on the client OU**

```
stu08.lab
 └─ Computers (OU)  ← right-click → Create a GPO in this domain, and Link it here… → RDP-Students
```

**Step 2 – Enable Remote Desktop**

```
Computer Configuration
 └─ Policies
     └─ Administrative Templates
         └─ Windows Components
             └─ Remote Desktop Services
                 └─ Remote Desktop Session Host
                     └─ Connections
                         └─ Allow users to connect remotely by using RDS → Enabled
```

<img width="613" height="451" alt="image" src="https://github.com/user-attachments/assets/8221035e-10f8-4d19-9250-43b63afd978e" />

**Step 3 – Open the firewall**

```
Computer Configuration
 └─ Policies
     └─ Administrative Templates
         └─ Network
             └─ Network Connections
                 └─ Windows Defender Firewall
                     └─ Domain Profile
                         └─ Allow inbound Remote Desktop exceptions → Enabled
```

**Step 4 – Add Students to Remote Desktop Users**

```
Computer Configuration
 └─ Preferences
     └─ Control Panel Settings
         └─ Local Users and Groups  ← right-click → New → Local Group
             ├─ Action : Update
             ├─ Group  : Remote Desktop Users (built-in)
             └─ Members: STU08\Students
```

<img width="405" height="480" alt="image" src="https://github.com/user-attachments/assets/5b27e4d4-07c8-44f0-b8b1-b69d53f59f35" />

**Step 5 – Apply on the client**

```powershell
gpupdate /force
```

### 4. Tests

<img width="647" height="618" alt="image" src="https://github.com/user-attachments/assets/dda22d18-823b-43d5-8cdd-ba0cedbe8a41" />

<img width="1245" height="753" alt="image" src="https://github.com/user-attachments/assets/99426341-bf4b-44b6-b58a-892766e1d297" />

Other useful checks:

```powershell
gpresult /r              # applied GPOs
w32tm /query /source     # should return DC-01.stu08.lab on the client
```

</details>

<details>
<summary><b>Tips, Troubleshooting & FAQ</b></summary>

| Problem | Cause | Fix |
|---|---|---|
| No internet on the VM, `Destination host unreachable` | No gateway `10.20.0.254` existed | Create VLAN 20 on pfSense (`vtnet2`, parent of `stuVmNet`) with IP `10.20.0.254/24` |
| Gateway OK but no internet | pfSense rule limited to **TCP** → ICMP, DNS (UDP) and NTP (UDP) blocked | Set the interface rule to **Protocol: Any** |
| `w32tm /resync` fails on DC | First DC has no time source above it | NTP-DC GPO with `pool.ntp.org` |
| Promotion prerequisites fail | Local Administrator password empty | `net user Administrator <password>` |
| `dcdiag` fails *SystemLog* | Errors logged during the reboot after promotion | Normal; other tests pass |
| Client cannot contact the DC | Client DNS set to `127.0.0.1` | Client DNS = `10.20.0.2` |
| Domain join error | Client clock 9 h off (wrong time zone) | Set time zone to UTC+01:00 |
| VM in `io-error` | Storage full | Free space / migrate the disk, then Stop → Start |
| GPOs not found in ADUC | Wrong console | Use **Group Policy Management**, not ADUC |

</details>

<details>
<summary><b>Questions</b></summary>

### 1. What does FSMO stand for? Briefly explain the concept.

**FSMO = Flexible Single Master Operations.**

AD uses multi-master replication (every DC can write), but some operations must be handled by **one DC only** to avoid conflicts. These are the 5 FSMO roles:

| Scope | Role | Purpose |
|---|---|---|
| Forest | **Schema Master** | Only DC allowed to modify the AD schema |
| Forest | **Domain Naming Master** | Adds/removes domains in the forest |
| Domain | **RID Master** | Distributes RID pools used to create unique SIDs |
| Domain | **PDC Emulator** | Password changes, account lockouts, time source of the domain |
| Domain | **Infrastructure Master** | Updates references to objects from other domains |

By default, all 5 roles are held by the first DC of the forest (here `DC-01`). They can be transferred to another DC.

### 2. What is a GPO? What is it for?

A **Group Policy Object** is a set of settings applied centrally to **users** and/or **computers** of the domain. It is linked to a site, a domain or an OU, and applies to all objects inside it.

It is used to:
- Enforce security (password policy, lockout, firewall)
- Configure systems (NTP, RDP, drives, printers)
- Deploy software and scripts
- Standardize the user environment

**Processing order:** Local → Site → Domain → OU (the last applied wins).

### 3. Security Group vs Distribution Group – scopes

| Type | Purpose |
|---|---|
| **Security group** | Has a SID → used to grant **permissions** (files, shares, rights). Can also be used for email. |
| **Distribution group** | No SID → only used for **email lists** (e.g. Exchange). Cannot grant permissions. |

**Security group scopes:**

| Scope | Members can come from | Can be used for permissions in |
|---|---|---|
| **Domain Local** | Any domain of the forest (or trusted domains) | Its own domain only |
| **Global** | Its own domain only | Any domain of the forest |
| **Universal** | Any domain of the forest | Any domain of the forest |

> Best practice (**AGDLP**): **A**ccounts → **G**lobal groups → **D**omain **L**ocal groups → **P**ermissions.

</details>
