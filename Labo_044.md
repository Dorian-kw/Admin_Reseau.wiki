# Lab 4 - Active Directory - FSMO

## 1. Introduction & Setup
In this lab, we explored the resilience of Active Directory by deploying a second Domain Controller and manipulating **FSMO (Flexible Single Master Operations)** roles.

### Infrastructure Update
To allow role transfer and failover, we promoted our client machine to a standard Domain Controller.
* **Primary DC:** `AD-Server` (10.6.0.10) - *Holder of all 5 roles initially.*
* **Secondary DC:** `AD-Backup` (10.6.0.11) - *New target for failover.*
* **Domain:** `groupe6.lab`

---

## 2. FSMO Role Failures (Simulations)

We simulated failures by shutting down the Primary DC (`AD-Server`) and attempting administrative tasks from the Secondary DC (`AD-Backup`).

### 2.1 Schema Master Failure
* **Action:** We shut down the Schema Master and tried to add a custom attribute to the AD Schema using `ADSI Edit`.
* **Observation:** The operation was immediately blocked. Windows returned an error stating the schema master was unavailable.
* **Conclusion:** The Schema is "Read-Only" when this role is down. No structural changes are possible.

### 2.2 Domain Naming Master Failure
* **Action:** With the master down, we opened "Active Directory Domains and Trusts" to try adding a new child domain.
* **Observation:** The wizard failed to initiate, as it could not contact the master to ensure the new name was unique across the forest.
* **Conclusion:** Adding or removing domains is impossible without this role.

### 2.3 RID Master Failure
* **Action:** We shut down the RID Master and attempted to create new users in bulk.
* **Observation:** Creation worked initially! This is because the secondary DC still had a "pool" of RIDs in its cache.
* **Conclusion:** This failure is not immediate. It only becomes critical once the secondary DC exhausts its local RID pool (usually ~500 IDs).

### 2.4 PDC Emulator Failure
* **Action:** We shut down the PDC and attempted to change a user password.
* **Observation:** The change took significantly longer to process. Time synchronization (NTP) was also lost on the network.
* **Conclusion:** This is the most critical role for end-users. It handles password updates, account lockouts, and time sync.

### 2.5 Infrastructure Master Failure
* **Action:** Moving an object between OUs.
* **Observation:** In our single-domain environment, no error was visible.
* **Conclusion:** This role is only critical in multi-domain forests to map users from one domain to groups in another. In a single domain, it effectively does nothing.

---

## 3. Failover (Role Transfer)

To secure the infrastructure, we performed a planned transfer of specific roles from `AD-Server` to `AD-Backup`.

**Strategy:**
We decided to split the roles to balance the load:
* **Forest Roles (Schema, Naming):** Kept on `AD-Server`.
* **Domain Roles (RID, PDC, Infrastructure):** Moved to `AD-Backup`.

**Procedure:**
1.  Opened **Active Directory Users and Computers** on `AD-Backup`.
2.  Right-clicked the domain > **Operations Masters**.
3.  For RID, PDC, and Infrastructure tabs: Clicked **Change** to transfer the role to `AD-Backup`.

**Validation:**
We verified the new topology using the command line:
`netdom query fsmo`

> **Result:**
> * Schema: `AD-Server.groupe6.lab`
> * Domain Naming: `AD-Server.groupe6.lab`
> * PDC: `AD-Backup.groupe6.lab`
> * RID: `AD-Backup.groupe6.lab`
> * Infrastructure: `AD-Backup.groupe6.lab`

![1](https://github.com/user-attachments/assets/518aa660-0f48-4fed-bc5a-88389e386fb0)
![2](https://github.com/user-attachments/assets/6ea0d3e5-7e48-48eb-8802-74b488d4d973)
![1](https://github.com/user-attachments/assets/518aa660-0f48-4fed-bc5a-88389e386fb0)
---

## 4. Theoretical Analysis

**1. What are the impacts of each FSMO role crashing?**
* **Schema & Naming:** Low impact. Users are unaffected; only admins are blocked from changing the forest structure.
* **RID:** Medium impact. Works for a while (cached pool), then blocks new object creation.
* **PDC:** High impact. Users face password issues and time desynchronization immediately.
* **Infrastructure:** Low impact (in single domain). Issues only arise in complex multi-domain forests (phantom objects).

**2. Strategies to minimize impact?**
* **Redundancy:** Always have at least 2 DCs.
* **Split Roles:** Don't put all eggs in one basket (though keeping all 5 on one robust server is also a valid strategy for small orgs).
* **Seizing:** Know how to "seize" (force-recover) roles using `ntdsutil` if the master is destroyed permanently.