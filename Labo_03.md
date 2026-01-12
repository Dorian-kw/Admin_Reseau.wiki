# Lab Report 3: Active Directory
Rogier Noah, KWIZERA Dorian, Emmanuel Narsici, NZEYIMANA Akbar)


## 1. Architecture and Network Prerequisites
Before starting the Active Directory configuration, we set up two virtual machines. To ensure connectivity without an intermediate router, we placed both machines on the same network segment (**VLAN 60**) using the bridge `vmbr0` (or `vmNet`).

* **Server (DC):**
    * **Name:** `AD-Server`
    * **IP:** `10.6.0.10`
    * **Roles:** Domain Controller, DNS, DHCP.
* **Client:**
    * **Name:** `Client-01`
    * **IP:** `10.6.0.11`
    * **OS:** Windows 11
* **Domain:** `groupe6.lab`

> **Network Note:** Although the instructions suggested separate subnets, we configured both VMs on the same subnet/VLAN to establish direct connectivity and validate the Domain joining process, as no router was deployed for this lab.

---

## 2. Installation and Domain Promotion
We installed the **AD DS** (Active Directory Domain Services) and **DNS** roles on the server. Subsequently, we promoted the server to a Domain Controller.

1.  Created a new forest root domain: `groupe6.lab`.
2.  Defined the DSRM (Directory Services Restore Mode) password.
3.  Verified the installation integrity using the command: `dcdiag`.

![1](https://github.com/user-attachments/assets/3b5a50b4-2660-43df-b807-24c1a8f49405)

---

## 3. Organizational Structure (ADUC)
Using the **Active Directory Users and Computers** (ADUC) console, we organized the domain objects into **Organizational Units (OUs)** to maintain a clean hierarchy instead of using default containers.

### 3.1 OU Creation
We created the following structure:
* `Lab-Users`
* `Lab-Groups`
* `Lab-Computers`

![2](https://github.com/user-attachments/assets/e81b718d-3e75-4f2b-b4fa-e32643dd6fea)

### 3.2 Object Management
1.  Created a user named **Dorian** inside the `Lab-Users` OU.
2.  Created a Security Group named **Students** inside the `Lab-Groups` OU.
3.  Added the user *Dorian* as a member of the *Students* group.

![3](https://github.com/user-attachments/assets/f5c5c8be-cb83-4222-be05-91cb20e27189)

---

## 4. Joining the Client to the Domain
On the client machine (`Client-01`), we manually set the Primary DNS address to the Server's IP (`10.6.0.10`) to ensure domain resolution. We then joined the domain via System Properties.

* **Command:** `sysdm.cpl`
* **Credential used:** Domain Administrator.
* **Result:** Successful connection message *"Welcome to the groupe6.lab domain"*.

![4](https://github.com/user-attachments/assets/fbf9c84e-61d8-45b7-9c45-f52372bf566c)

---

## 5. Computer Management
By default, new computers land in the generic *Computers* container. To apply our specific policies, we moved the client machine object to our dedicated OU.

* **Action:** Moved object `Client-01` to the `Lab-Computers` OU.

![5](https://github.com/user-attachments/assets/9c122595-136e-4f86-bcd1-72e66c10281f)

---

## 6. Group Policy Objects (GPO)
We configured three specific policies using the **Group Policy Management** console.

### 6.1 Password Policy (Complexity)
*Goal: Enforce strong password requirements for all domain users.*
* **Target GPO:** `Default Domain Policy`
* **Path:** `Computer Config > Policies > Windows Settings > Security Settings > Account Policies > Password Policy`.
* **Setting:** *Password must meet complexity requirements* set to **Enabled**.

![6](https://github.com/user-attachments/assets/497faeb7-88d1-4740-9234-5385190a7926)

### 6.2 NTP Configuration (Time Sync)
*Goal: Ensure domain members synchronize their clocks with a reliable source.*
* **New GPO:** `GPO_NTP` (Linked to the domain root).
* **Path:** `Computer Config > Policies > Admin Templates > System > Windows Time Service > Time Providers`.
* **Settings Enabled:**
    1.  *Enable Windows NTP Client*
    2.  *Configure Windows NTP Client* (Server: `pool.ntp.org`, Type: `NTP`).

![7](https://github.com/user-attachments/assets/1ed33589-e872-4524-b16a-1110435860e8)

### 6.3 RDP Access for Students
*Goal: Grant Remote Desktop access specifically to the Students group on lab computers.*
* **New GPO:** `GPO_RDP` (Linked specifically to the `Lab-Computers` OU).
* **Path:** `Computer Config > Policies > Windows Settings > Security Settings > Restricted Groups`.
* **Configuration:** We added the group `Remote Desktop Users` and defined `groupe6\Students` as a member of this group.

![8](https://github.com/user-attachments/assets/fc2b9cd8-5403-4960-b8d4-80bc377eb445)

---

## 7. Final Validation
We restarted the client machine to apply GPOs and tested the login process.

1.  Logged in successfully as `dorian@groupe6.lab`.
2.  Verified identity using the command prompt.
3.  Forced GPO update check with `gpupdate /force`.

![9](https://github.com/user-attachments/assets/e4837900-1b4c-4971-b5a4-f227f9765648)

![9 1](https://github.com/user-attachments/assets/91779d17-e280-41e1-ac35-dfc378364514)

---

## Theoretical Questions (FAQ)

**1. What does FSMO stand for?**
FSMO stands for **Flexible Single Master Operations**. These are five specific roles assigned to Domain Controllers (DC) to handle critical tasks that must not be processed by multiple DCs simultaneously to avoid conflicts (e.g., Schema management, RID allocation, PDC Emulator).

**2. What is a GPO and what is it for?**
A **Group Policy Object (GPO)** is a virtual collection of policy settings. It allows administrators to centrally manage and enforce configurations (security settings, software installation, scripts) for users and computers across the Active Directory environment.

**3. What is the difference between a Security Group and a Distribution Group?**
* **Security Group:** Used to assign permissions to shared resources (files, printers) and apply GPO settings.
* **Distribution Group:** Used exclusively for email distribution lists (e.g., Microsoft Exchange). They cannot be used to assign security permissions.