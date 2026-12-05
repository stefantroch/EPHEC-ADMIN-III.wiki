**Student:** Stéfan Troch & Benjamin Junion
**Group:** 08

# Lab 4 – Active Directory FSMO

<details>
<summary><b>Overview</b></summary>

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

</details>

<details>
<summary><b>Second Domain Controller</b></summary>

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

</details>

<details>
<summary><b>Initial Setup & FSMO Roles</b></summary>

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

</details>

<details>
<summary><b>Scenario 1: Schema Master</b></summary>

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

</details>

<details>
<summary><b>Scenario 2: Domain Naming Master</b> </summary>

### Scenario Description
The Domain Naming Master guarantees that domain names are unique in the forest. It is the only DC allowed to add or remove domains. We wanted to see if its absence affects daily operations or only the forest structure.

### Procedure Performed

A new domain is created by promoting a new server (a third VM, fresh install, WinCLient) with *Add a new domain to an existing forest* → child domain `child.stu08.lab`. We try this promotion with DC-01 shut down, then again with DC-01 online.

### Observations
1. With The DC ```DC-01``` offfline
So I created the new vm, I installed the AD options and when I tried to add a child domain this wizard appared

<img width="1008" height="816" alt="image" src="https://github.com/user-attachments/assets/aa1c0797-8f0d-4b79-897a-8da6c56de0c6" />

Observations The wizard failed almost immediately during this attempt It displayed an error message indicating that the Domain Naming Master could not be contacted.

<img width="958" height="228" alt="image" src="https://github.com/user-attachments/assets/36917a5c-da38-4a70-b886-c566f3123187" />


2. With The DC ```DC-01``` online

Everything works perfectly.

### Analysis
This test highlights that the Domain Naming Master is not critical for minute-by-minute operations. Its failure effectively freezes the forest topology—preventing the addition or removal of domains—but does not impact authentication or GPOs within existing domains. In a production environment, this allows time to plan a role seizure rather than rushing a fix.

</details>

<details>
<summary><b>Scenario 3: RID Master</b></summary>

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

</details>

<details>
<summary><b>Scenario 4: PDC Emulator</b></summary>

### Scenario Description
The PDC Emulator has three key jobs:

- **Time source**: reference clock for the whole domain.
- **Password changes**: receives them in priority, so a user can log on immediately on any DC.
- **Account lockout**: centralizes failed logons to apply the lockout policy consistently.

We tested it in two phases: first with DC-01 online (baseline), then offline (degraded mode), to compare the behaviour.

### Procedure Performed

**Phase 1 — Baseline (DC-01 online).** We confirmed the role holder:

```powershell
netdom query fsmo
```

Then we changed a user's password from DC-01-Slave and checked that the change reached the PDC almost instantly.

<img width="590" height="185" alt="image" src="https://github.com/user-attachments/assets/d4e948f7-1a2e-4498-b460-8cf3acb437c9" />
<img width="353" height="173" alt="image" src="https://github.com/user-attachments/assets/12737a4b-e2c4-4c04-a790-949b9c38563a" />
<img width="882" height="25" alt="image" src="https://github.com/user-attachments/assets/0a06a33d-a717-4622-b3ff-303ae1e7a606" />

**Phase 2 — Degraded mode (DC-01 offline).** We shut down DC-01, then on DC-01-Slave:
- reset the user's password again in ADUC;
- tried to log on from different machines using both the old and the new password;
- watched for delays or inconsistencies during authentication.

We also confirmed the PDC was unreachable:

```powershell
dcdiag /test:knowsofroleholders /v
```

<img width="982" height="355" alt="image" src="https://github.com/user-attachments/assets/20aeaca0-0058-4b73-8a07-2efc007199a2" />
<img width="885" height="57" alt="image" src="https://github.com/user-attachments/assets/d9f47ad7-7fa1-4fa0-bb4a-31ff75dfc686" />

**Time check.** We also monitored the clients' time. While DC-01 was up they synced with it; after the shutdown we watched whether DC-01-Slave took over or whether the clocks started to drift.

**Propagation check.** Finally, we turned DC-01 back on and checked that the change had replicated:

```powershell
repadmin /showobjmeta DC-01 "CN=Test Test2,OU=users,DC=stu08,DC=lab"
```

(look at the `unicodePwd` and `pwdLastSet` lines).

### Observations
The difference in behaviour was noticeable.

**With DC-01 (PDC Emulator) online**, password changes applied almost instantly: right after the change, the user could log on with the new password and the old one was rejected immediately. Account lockouts were correctly centralized.

**After shutting down DC-01:**
- **Logins** — users could still log on with their existing passwords, thanks to DC-01-Slave and cached credentials.
- **Password changes** — this became more sensitive. Without the PDC to receive the change through the urgent-replication channel, the system was less responsive, with possible delays or temporary inconsistency between the old and new password.
- **Time** — we didn't see a large drift in such a short session, but the clients had lost their authoritative time source; a longer outage would lead to clock drift.

### Analysis
The PDC Emulator is the "heartbeat" of the domain for users. Its failure doesn't crash the network immediately, but it clearly degrades the reliability of authentication and time synchronization.

The main risks of a prolonged PDC outage are:

1. **Authentication issues** — password changes and account lockouts are no longer centralized, which leads to confusion (a user could log on with an old password on a DC that hasn't replicated the change yet).
2. **Time drift** — if the PDC stays down too long, clocks drift. Since Kerberos relies on timestamps (5-minute tolerance), this eventually breaks all authentication.

Best practice is to host this role on a highly reliable DC (often paired with the RID Master), sync it with a trusted external NTP source, and keep a clear plan to transfer — or seize, if DC-01 dies for good — the role to a second DC (DC-01-Slave in our case).

</details>

<details>
<summary><b>Scenario 5: Infrastructure Master</b> ⏳</summary>

### Scenario Description
The Infrastructure Master is a domain-level role designed to keep track of references to objects located in other domains. For example, if a user from Domain A is added to a group in Domain B, the Infrastructure Master ensures the reference (GUID, SID, DN) stays updated so that the group lists show names, not just raw SIDs.


### Procedure Performed
We followed a standard testing procedure to verify this hypothesis:


1.Verification: We started by checking the FSMO role distribution on ```DC-01``` using ```netdom query fsmo```, confirming it was indeed the Infrastructure Master.

<img width="1542" height="802" alt="image" src="https://github.com/user-attachments/assets/7deb2db7-0467-4a72-81c8-2928d61487f2" />

2. Baseline Operations: We set up some basic operations: adding test users to security groups and verifying permissions on ```DC-01-SLAVE``` while the environment was healthy.


<img width="1027" height="842" alt="image" src="https://github.com/user-attachments/assets/cb9e5dcc-2086-498b-bc2a-3bb8df3a7928" />

<img width="1028" height="838" alt="image" src="https://github.com/user-attachments/assets/a1acbe4d-3b7c-4bf1-9e3a-b655f3e6aa75" />

3. Simulation: We then shut down ```DC-01``` via the Proxmox interface, effectively killing the Infrastructure Master role.

4. Testing in Isolation: With only dcss0202 online, we reproduced the same operations:
   * We added and removed users from various groups.
   * We checked the member lists and Access Control Lists (ACLs) to see if any "raw" SIDs or inconsistencies appeared.
### Observations

In our single-domain context, the failure of the Infrastructure Master had absolutely no visible impact. Adding users to groups continued to work normally, and all names resolved correctly in the administration consoles. This confirmed our theory: since there were no "phantom objects" (references to other domains) to update, the Infrastructure Master effectively had no work to do.

### Analysis


This scenario is an excellent illustration of how network topology dictates the importance of FSMO roles.

* In a multi-domain forest: This role is critical. If it fails, administrators might see raw SIDs instead of user names in group memberships, which causes confusion.
* In a single-domain forest (like ours): The role is virtually transparent.
All common operations (authentication, group management) functioned perfectly because dcss0202 could resolve all local objects natively. It demonstrates that not all FSMO failures are equally catastrophic; it depends entirely on the complexity of the AD Forest.



</details>

<details>
<summary><b>FSMO Role Failover</b> ⏳</summary>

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

</details>

<details>
<summary><b>Procedure – Switch FSMO roles between two DCs</b></summary>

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

</details>

<details>
<summary><b>Issues Encountered & Solutions</b></summary>

### Issue 1 – Cloning the second DC was a dead end
**The challenge.** Our first idea to get a second DC was to clone DC-01 in Proxmox. The clone would not boot properly, and even if it had, it would have been dangerous.

**The fix.** We deleted the clone and reused the Windows client instead (as the lab suggests). A cloned DC keeps the same machine SID, name, IP and AD database as the original; running both at once leads to identity conflicts and a **USN rollback** that can corrupt the directory. A new DC must always be a fresh install promoted into the domain.

### Issue 2 – Promoting the second DC: wrong credentials
**The challenge.** The promotion wizard kept refusing our credentials. We also saw a typo (`Administor`) and the noVNC console mangling some characters on our AZERTY keyboard.

**The fix.** The wizard defaults to the **local** administrator, which has no rights on `stu08.lab`. We provided a **domain** account explicitly (`STU08\Administrator`, or UPN form `Administrator@stu08.lab`). To avoid the keyboard issues entirely, we also created a dedicated `labadmin` account with a simple password. The promotion and replication then went through.

### Issue 3 – Accessing the schema (ADSI Edit)
**The challenge.** For Scenario 1 we had to write to the schema, but by default ADSI Edit was connected to the *Default naming context*, where the schema attributes are not visible.

**The fix.** We right-clicked ADSI Edit → **Connect to…** and explicitly selected the **Schema** naming context. (For the MMC console instead, the snap-in has to be registered first with `regsvr32 schmmgmt.dll`.) A first write attempt also failed with `0x57 – The parameter is incorrect`, which turned out to be a typo in the attribute values — we fixed it by copying the values from Notepad.

### Issue 4 – Replication error 1908 after promotion
**The challenge.** Just after the promotion, `repadmin /replsummary` reported `1908 – Could not find the domain controller for this domain`.

**The fix.** The two DCs could not find each other via DNS. We re-registered them (`ipconfig /registerdns`, `Restart-Service netlogon`), forced replication (`repadmin /syncall /AdeP`), and manually replicated the **Schema** partition, which had failed once during the reboot and was never retried. After that, both DCs showed `0 / 5` failures.

### Issue 5 – "No visible impact" is the expected result for some roles
**The challenge.** When testing the Domain Naming Master and the Infrastructure Master, shutting down the holder seemed to break nothing. We first thought our test was wrong.

**The explanation.** This was logical for our **single-domain** forest. The Infrastructure Master only has work when users from one domain belong to groups in another; the Domain Naming Master only matters when adding or removing domains. "No visible error" was the correct, expected result here.

### Issue 6 – Standard user cannot log on to a DC
**The challenge.** Trying to open a session on DC-01-Slave with the user `stefan` returned *"The sign-in method you're trying to use isn't allowed."*

**The explanation.** This is normal: the *Default Domain Controllers Policy* only lets administrators log on interactively to a Domain Controller. Since the former client is now a DC, a standard user is rejected.

### Issue 7 – The GUI only shows 3 of the 5 roles
**The challenge.** After transferring roles in ADUC, we almost assumed all five had moved. But the *Operations Masters* tab in ADUC only covers **3 roles** (RID, PDC, Infrastructure).

**The fix.** We adopted a strict rule: always confirm with the command line. `netdom query fsmo` is the single source of truth — it showed the 3 domain roles on the new DC while the 2 forest roles (Schema, Domain Naming) stayed on DC-01.

</details>

<details>
<summary><b>Lessons Learned</b></summary>

- **Credentials matter.** Always mind the account context (local vs domain). Using `Administrator@stu08.lab` removes any ambiguity during a promotion.
- **Context is key in ADSI Edit.** You are not always looking at the whole directory — selecting the right naming context (Schema, Configuration, Domain) is essential.
- **Topology dictates impact.** Not every FSMO failure is catastrophic. In a simple single-domain forest, some roles are essentially dormant.
- **Trust the command line.** GUIs are fragmented (roles split across three consoles) and can be misleading. `netdom query fsmo` gives the whole forest state in one command.
- **Never clone or snapshot-restore a DC** without proper tooling — the risk of USN rollback is real.

</details>

<details>
<summary><b>Questions & Final Analysis</b></summary>

### 1. What are the impacts of each FSMO role crashing?

Based on our simulations, the impact of an FSMO failure falls into three levels of criticality.

**A. The "silent" failures (forest roles)**

- **Schema Master** — Daily operations (logins, file access) are completely unaffected. The impact is purely administrative: we cannot modify the AD structure (add attributes for new software, raise the functional level) until it is restored. We confirmed this in Scenario 1: the schema write was refused, but existing users kept working.
- **Domain Naming Master** — A crash is invisible to users. The only restriction is that no domain can be added to or removed from the forest; the topology becomes effectively read-only.

**B. The "delayed" failure (RID Master)**

- **RID Master** — Acts like a time bomb. Because each DC keeps a local buffer of RIDs, the network runs normally for a while (we created 10 users with the master offline, Scenario 3). The failure only becomes blocking when a DC exhausts its local pool and cannot request a new block, which then prevents the creation of any new security principal (user, group, computer).

**C. The "high-visibility" failures (PDC & Infrastructure)**

- **PDC Emulator** — The most critical role. A crash degrades the experience immediately: password changes may not replicate in priority, account lockouts become inconsistent, and the domain loses its authoritative time source. A long outage can break Kerberos entirely once clocks drift past 5 minutes.
- **Infrastructure Master** — Invisible in our single-domain lab, but in a multi-domain forest a crash leads to stale group memberships, where users from other domains show up as raw SIDs instead of resolved names.

### 2. What strategies could you put in place to minimize these impacts?

A defense-in-depth approach:

**1. Redundancy is key.** Never run a domain on a single server. At least two DCs ensure that authentication and replication survive one failure, and give a surviving partner to seize roles to if needed.

**2. Smart role placement.** Don't put all the eggs in one basket. Place the **PDC Emulator and RID Master** on a high-performance DC (the most solicited roles), and keep the **Schema and Domain Naming** roles on a separate, well-protected DC.

**3. "Transfer" first, "Seize" last.** Seizing is destructive — the old DC must never come back online. Always attempt a graceful **transfer** first; seizing is the "nuclear option" reserved for a permanent hardware death.

**4. Proactive monitoring.** Don't wait for a user to complain. Track **time drift** (to protect the PDC), **RID pool levels** (to catch RID Master issues early) and **replication health** (`repadmin`, `dcdiag`).

**5. Documentation & drills.** Keep a written disaster-recovery plan and regularly practise transferring and seizing roles in a test environment, so the team doesn't panic in production. Keep regular **System State backups** of the DCs.

</details>
