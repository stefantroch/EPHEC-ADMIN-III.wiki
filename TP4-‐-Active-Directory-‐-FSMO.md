# Lab 4 – Active Directory FSMO

## Overview

In this lab, we studied how the **FSMO roles** (Flexible Single Master Operations) work in practice and what happens when the DC holding them fails. The environment runs on Windows Server 2025, virtualized on Proxmox.

Our goals:

- Deploy a second domain controller in the `stu08.lab` domain.
- Check how the FSMO roles are distributed.
- Shut down the role holder and observe what stops working.
- Transfer two roles cleanly to the second DC.

| Machine | Role | IP |
|---|---|---|
| DC-01 | Primary DC (holds the 5 roles) | `10.20.0.2` |
| DC-01-Slave | Secondary DC (former client) | `10.20.0.20` |

**Reading:** [Malwarebytes – What is a domain controller](https://www.threatdown.com/glossary/what-is-a-domain-controller/) · [Varonis – 5 FSMO Roles](https://www.varonis.com/blog/fsmo-roles) · [Microsoft – FSMO roles](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles)

<img width="1211" height="427" alt="image" src="https://github.com/user-attachments/assets/afa8d88c-23b7-4ee9-b37d-4d9492d78079" />

---

## Second Domain Controller

As suggested in the lab, we reused the Windows client and promoted it as a second DC.

1. **Static IP** – a DC must have a fixed address: `10.20.0.20`, gateway `10.20.0.254`, DNS `10.20.0.2` then `127.0.0.1`.

<img width="788" height="557" alt="image" src="https://github.com/user-attachments/assets/f2e4c474-d070-4f31-b1ce-2ace975a47b6" />

2. **Log on as domain admin** – our first attempt failed because we were logged on with a standard user. The installation requires `STU08\Administrator`.

<img width="328" height="128" alt="image" src="https://github.com/user-attachments/assets/cb2d1318-c112-4904-9bf0-2f07282fb7ca" />
<img width="390" height="213" alt="image" src="https://github.com/user-attachments/assets/96f86938-5075-49fd-a390-3137cdb17201" />

3. **Install the roles** – `Manage > Add Roles and Features > AD DS + DNS` (same as the first DC).
4. **Promote** – *Add a domain controller to an existing domain* → `stu08.lab`, DNS and Global Catalog checked, replicate from DC-01.

<img width="737" height="467" alt="image" src="https://github.com/user-attachments/assets/6cc89d32-aaad-4bff-80de-f5d73fea1a96" />

> ⚠️ We first tried to clone DC-01 in Proxmox. This is a bad idea: the clone has the same name, IP, SID and AD database, which can corrupt the domain (USN rollback). We deleted it.

---

## Initial Setup & FSMO Roles

To get a baseline before the failure tests, we checked the role holders with `netdom query fsmo`. As expected on a fresh installation, **DC-01 holds all five roles**: Schema Master, Domain Naming Master, PDC Emulator, RID Master and Infrastructure Master.

<img width="461" height="140" alt="image" src="https://github.com/user-attachments/assets/0368eb40-89d4-423a-8ea8-98484a66722a" />

We also checked replication between the two DCs with `repadmin /replsummary`.

<img width="891" height="402" alt="image" src="https://github.com/user-attachments/assets/e7e88c50-7497-454a-a4b8-3e462776e0a8" />

Right after the promotion, replication showed error `1908 – Could not find the domain controller for this domain`. We fixed it by:

1. Re-registering both DCs in DNS: `ipconfig /registerdns` and `Restart-Service netlogon`.
2. Forcing replication: `repadmin /syncall /AdeP`.
3. Using `repadmin /showrepl` to find the last failing partition: **Schema**. It had failed once during the reboot and was never retried, because the schema only replicates when it changes. We forced it:

```powershell
repadmin /replicate DC-01-SLAVE DC-01 "CN=Schema,CN=Configuration,DC=stu08,DC=lab"
```

After that, both DCs showed `0 / 5` failures.

---

## Scenario 1: Schema Master

### Scenario Description
The Schema Master is the gatekeeper of the Active Directory structure. There is only one per forest. We wanted to verify that the schema becomes read-only when this DC is down.

### Procedure Performed
1. We shut down DC-01 in Proxmox.
2. We logged on to DC-01-Slave with the Administrator account.
3. We opened **ADSI Edit**, connected to the *Schema* naming context, and tried to create a new attribute (`New > Object > attributeSchema`) with the following values: `cn` and `lDAPDisplayName` = `testAttribute`, `attributeID` = `1.2.840.113556.1.8000.2554.99999`, `attributeSyntax` = `2.5.5.12`, `oMSyntax` = `64`, `isSingleValued` = `TRUE`.

<img width="417" height="232" alt="image" src="https://github.com/user-attachments/assets/7ff72898-45d7-46fd-ba38-2ffca81be3a4" />
<img width="567" height="382" alt="image" src="https://github.com/user-attachments/assets/2e234dbe-c8c3-4de8-b69f-e4e0bfbc44c5" />

### Observations
The operation was refused with error `0x202b – A referral was returned from the server`. The referral points to `e6eb4af8-54d3-44a7-82a5-7d3303e99ffa._msdcs.stu08.lab`, which is **DC-01's GUID**. In other words, DC-01-Slave answered "I am not the Schema Master, ask DC-01", and DC-01 was unreachable.

<img width="698" height="303" alt="image" src="https://github.com/user-attachments/assets/b483ce4c-da59-47ee-801f-da5a887bf325" />

> A first attempt failed with `0x57 – The parameter is incorrect`. This was a typo in the values (noVNC keyboard mapping), not the FSMO error.

### Analysis
The Schema Master role is strictly enforced: other DCs only hold a read-only copy of the schema and redirect any write to the role holder. Without it, the AD structure is **frozen**: no new classes or attributes can be added. Standard operations for existing users are not affected.

---

## Scenario 2: Domain Naming Master ⏳

### Scenario Description
The Domain Naming Master guarantees that domain names are unique in the forest. It is the only DC allowed to add or remove domains. We wanted to see if its absence affects daily operations or only the forest structure.

### Procedure Performed
<!-- TODO -->
A new domain is created by promoting a new server (a third VM, fresh install) with *Add a new domain to an existing forest* → child domain `child.stu08.lab`. We try this promotion with DC-01 shut down, then again with DC-01 online.

### Observations
<!-- TODO -->

### Analysis
<!-- TODO -->

---

## Scenario 3: RID Master

### Scenario Description
Every security object (user, group, computer) needs a unique **SID**, made of the domain SID plus a **RID** (Relative ID). The RID Master hands out blocks of RIDs (500 by default) to each DC, so that two DCs never use the same range.

If this role is unavailable for too long, the DCs will eventually run out of RIDs and will no longer be able to create objects.

### Procedure Performed
1. We confirmed with `netdom query fsmo` that DC-01 was the RID Master.
2. We shut down DC-01 in Proxmox, leaving DC-01-Slave as the only DC.
3. On DC-01-Slave, we created **10 test users** in the `users` OU with ADUC (password `MotDePasse123!`).
4. We checked the RID pool of DC-01-Slave:

```powershell
dcdiag /test:ridmanager /v
```

<img width="601" height="305" alt="image" src="https://github.com/user-attachments/assets/9fa42c69-f8d0-46f7-b946-f3496f054b72" />

### Observations
The 10 users were **created without any issue**, even with the RID Master offline. DC-01-Slave still had a reserve of RIDs in its local pool, allocated before the shutdown. It draws from this block and does not need to contact the RID Master for each creation, so SIDs stay unique.

This autonomy is temporary. If we had created objects on a large scale (for example hundreds of users with a script), the local pool would have run out. DC-01-Slave would then have asked DC-01 for a new block, the request would have failed, and object creation would have returned a RID allocation error.

### Analysis
The RID Master acts as a central distributor of identifiers. Allocating blocks avoids SID collisions while letting each DC work on its own for a long time. Its failure has **no immediate impact**: existing users keep working, and a moderate number of new objects can still be created. The problem only appears when a pool is exhausted. In production, the RID Master should be on a reliable server (often with the PDC Emulator), and RID pool consumption should be monitored.

---

## Scenario 4: PDC Emulator ⏳

### Scenario Description
The PDC Emulator is arguably the most critical FSMO role for the daily user experience. It acts as the central authority for several key functions: it manages recent password changes, handles account lockouts to prevent brute force attacks, supports legacy NT4 clients, and arguably most importantly, serves as the master time source for the entire domain.

In our infrastructure, ´´´DC-01´´´ held this role initially, ensuring that password updates were immediate and time was synchronized across all machines.

### Procedure Performed
To understand the impact of losing the PDC, we conducted a "Before vs. After" test sequence:

1.Verification: We first confirmed that ```DC-01``` was holding the PDC Emulator role using the command netdom query fsmo.

<img width="486" height="182" alt="image" src="https://github.com/user-attachments/assets/77eba294-aa88-4e90-adb1-425efb750ffc" />

2.Baseline Test (Online): While ```DC-01``` was running, we changed the password of a test user from a client machine joined to the domain. We immediately verified the login with this new user on a different session. Everything worked instantly because the PDC updated the credentials right away.

3.Simulation: We then shutdown ```DC-01``` via Proxmox, leaving ```DC-01-SLAVE```as the only available DC.


4:Degraded Mode Test (Offline): With the master offline, we repeated the operations:
We changed the password for the same user again from the client.
We attempted to log in on different machines using both the old and the new password.
We observed the behavior regarding delays or inconsistencies during authentication. (ps: screen des tentatives de changement de mot de passe et login a rajouter ici)
Time Synchronization: We also monitored the time evolution on the clients. Before the failure, they synced with DC-LAB01. After the failure, we watched to see if dcss0202 could take over or if drift occurred.

###Observations
The difference in behavior was noticeable. When DC-LAB01 (PDC Emulator) was available, password changes were applied almost instantly: after modification, the user could log in with their new password and the old one was rejected immediately. Account lockouts were also properly centralized.

After shutting down ```DC-01```:

Logins: Users could still log in using their existing passwords (thanks to dcss0202 and cached credentials).
Password Changes: This became more sensitive. Without the PDC to instantly replicate the change, we observed that the system was less responsive, with potential delays or temporary inconsistencies between the old and new password.
Time: Regarding time, while we didn't see a massive immediate drift in a short lab session, the clients lost their authoritative time source. In a longer outage, this would lead to clock drift.

###Analysis
This scenario highlights that the PDC Emulator is the "heartbeat" of the domain for users. Its failure doesn't crash the network immediately, but it significantly degrades the reliability of authentication and time synchronization.

The main risks of a prolonged PDC outage are:

Authentication issues: Password changes and account lockouts stop being centralized, leading to confusion.
Time Drift: If the PDC is down for too long, clocks will drift. Since Kerberos relies heavily on timestamps (usually within a 5-minute tolerance), this eventually causes all authentication to fail.
In a real architecture, it is best practice to host this role on a highly reliable DC (often paired with the RID Master), configure it to sync with a trusted external NTP source, and have a clear plan to transfer or seize the role to a second DC (dcss0202 in our case) if DC-LAB01 fails permanently.

### Observations
<!-- TODO -->

### Analysis
<!-- TODO -->

---

## Scenario 5: Infrastructure Master ⏳

### Scenario Description
The Infrastructure Master keeps references to objects from **other domains** up to date. For example, when a user from domain A is a member of a group in domain B, it makes sure the group shows the user's name and not a raw SID.

### Procedure Performed
<!-- TODO -->
Note: ADUC cannot move an object between two domains (*Move* only works inside a domain). A cross-domain move requires **ADMT** (Active Directory Migration Tool).

### Observations
<!-- TODO -->

### Analysis
<!-- TODO -->

---

## FSMO Role Failover ⏳

### Objective
Transfer the **PDC Emulator** and **RID Master** roles from DC-01 to DC-01-Slave.

### Transfer Procedure (GUI)
<!-- TODO: screenshots -->
1. In ADUC, right-click `stu08.lab` → **Change Domain Controller** → select DC-01-Slave.
2. Right-click `stu08.lab` → **Operations Masters**.
3. In the **RID** tab, click **Change** and confirm. Do the same in the **PDC** tab.

### Verification After Failover
<!-- TODO: screenshot -->
Run `netdom query fsmo`: PDC and RID must now show DC-01-Slave.

---

## Procedure – Switch FSMO roles between two DCs

**Before starting:** both DCs online, replication healthy (`repadmin /replsummary` = 0 failures), and an account in Domain Admins (plus Enterprise Admins for Domain Naming and Schema Admins for Schema).

**Transfer or seize?** A **transfer** is a clean hand-over, possible only when the current holder is online. A **seize** forces the takeover when the holder is dead for good. After a seize, the old DC must **never** come back online.

**Option 1 – GUI**

| Role | Console | Action |
|---|---|---|
| RID, PDC, Infrastructure | Active Directory Users and Computers | *Change Domain Controller* → target → *Operations Masters* → Change |
| Domain Naming | Active Directory Domains and Trusts | *Change AD Domain Controller* → target → *Operations Master* → Change |
| Schema | Active Directory Schema (`regsvr32 schmmgmt.dll`, then `mmc`) | *Change AD Domain Controller* → target → *Operations Master* → Change |

**Option 2 – PowerShell**

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "DC-01-Slave" -OperationMasterRole PDCEmulator, RIDMaster
# add -Force to seize
```

**Option 3 – ntdsutil**

```
ntdsutil → roles → connections → connect to server DC-01-Slave → q → transfer pdc (or seize pdc)
```

**After the transfer:** run `netdom query fsmo` and `repadmin /syncall /AdeP`. If the PDC moved, make the new PDC the external NTP source.

---

## Issues Encountered & Solutions

| Issue | Solution |
|---|---|
| Cloned DC would not start | Never clone a DC → deleted the clone, reused the client |
| Credentials refused on the client | Typo (`Administor`) and noVNC keyboard → created a `labadmin` account with a simple password |
| Replication error 1908 | Re-register DNS, restart netlogon, force replication of the Schema partition |
| ADSI Edit error `0x57` | Wrong value typed → copy/paste values from Notepad |

---

## Questions & Final Analysis

### 1. What are the impacts of each FSMO role crashing?

| Role | Impact |
|---|---|
| **Schema Master** | No schema changes (new attributes, Exchange or AD upgrades). No daily impact. |
| **Domain Naming Master** | Cannot add or remove domains. No daily impact. |
| **RID Master** | Object creation continues until the local RID pools are empty, then fails. |
| **PDC Emulator** | Most visible: time drift (Kerberos fails beyond 5 min), delayed password changes, inconsistent account lockouts. |
| **Infrastructure Master** | Cross-domain references are no longer updated. No effect in a single domain or if all DCs are Global Catalogs. |

### 2. What strategies could you put in place to minimize these impacts?

- At least **two DCs per domain**, on different physical hosts.
- **Smart role placement**: PDC and RID on the most reliable DC, forest roles on the forest root DC.
- **Monitoring**: `dcdiag`, `repadmin`, alerts on DC availability, time sync and RID pools.
- Regular **System State backups** of the DCs.
- A **documented and tested procedure** to transfer or seize roles.
- **Never clone** a DC or restore an old snapshot (USN rollback).
