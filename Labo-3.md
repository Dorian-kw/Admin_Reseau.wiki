

<!--StartFragment--><html><head></head><body><h1>Lab 03 - Active Directory Domain Deployment</h1>


**Authors:** Rogier Noah, Kwizera Dorian, Emmanuel Narcisi, Nzeyimana Akbar  
**Group:** 06  
**Date:** November 10, 2025  


---



## Theoretical Introduction

### What is Active Directory?

**Active Directory (AD)** is a centralized database that stores information about users and resources (computers, shares, printers, etc.) in a Windows network. It is at the heart of Windows network infrastructure and allows managing access to resources (security) and locating them.

**Key concepts:**

| Concept | Description |
|---------|-------------|
| **Domain** | Central unit identified by DNS name (e.g., company.local) |
| **Domain Controller (DC)** | Server hosting the Active Directory database |
| **Organizational Unit (OU)** | Container for organizing objects (users, computers, groups) |
| **Security Principal** | Object that can be authenticated (user, computer, group) |
| **Group Policy (GPO)** | Set of rules applied to users and computers |

---

### Domain Architecture

**Single Domain (recommended for medium organizations):**

```
┌─────────────────────────────────────┐
│         company.local               │
│                                     │
│  ┌──────────┐      ┌──────────┐   │
│  │   DC1    │◄────►│   DC2    │   │
│  └──────────┘      └──────────┘   │
│        │                 │         │
│        └─── Replication ─┘         │
│                                     │
│  ┌─────────────────────────────┐  │
│  │  Organizational Structure   │  │
│  │                              │  │
│  │  - Users OU                 │  │
│  │  - Computers OU             │  │
│  │  - Groups OU                │  │
│  │  - Servers OU               │  │
│  └─────────────────────────────┘  │
└─────────────────────────────────────┘
```

**Multi-Domain Organization (Tree and Forest):**

- **Tree**: Hierarchical structure of domains with trust relationships
  - Root domain: `company.com`
  - Child domain: `students.company.com`
  
- **Forest**: Collection of trees sharing the same schema
  - Different trees can have different root domains
  - Trust relationships between domains/trees

---

### Domain Controller Roles

**Multi-Master Replication:**
- All DCs are equal by default
- Modifications can be made on any DC
- Automatic replication between DCs
- Conflict resolution via version numbers and timestamps

**Operations Master Roles (FSMO):**

**Forest-wide roles (1 per forest):**

| Role | Description | Impact if unavailable |
|------|-------------|----------------------|
| **Schema Master** | Manages AD schema modifications | Cannot modify schema |
| **Domain Naming Master** | Manages domain addition/removal | Cannot add/remove domains |

**Domain-wide roles (1 per domain):**

| Role | Description | Impact if unavailable |
|------|-------------|----------------------|
| **RID Master** | Distributes RID pools for creating security principals | Cannot create new objects when pool exhausted |
| **PDC Emulator** | Central point for password sync, time master, GPO management | Password changes may fail, time sync issues |
| **Infrastructure Master** | Updates cross-domain object references | Outdated cross-domain group memberships |

---

### Organizational Units (OUs)

**Purpose:**
- Organize objects hierarchically (like folders for files)
- Apply Group Policies at specific levels
- Delegate administrative permissions

**Best practices:**
```
company.local
├── Domain Controllers (default)
├── Users
│   ├── IT Department
│   ├── Sales Department
│   └── Management
├── Computers
│   ├── Workstations
│   ├── Laptops
│   └── Virtual Machines
├── Groups
│   ├── Security Groups
│   └── Distribution Groups
└── Servers
    ├── File Servers
    ├── Application Servers
    └── Database Servers
```

---

### User Authentication

**User Principal Name (UPN):**
- Format: `username@domain.com`
- Resembles email address (but isn't one)
- Used for modern authentication

**Pre-Windows 2000 Name (SAM Account Name):**
- Format: `DOMAIN\username`
- NetBIOS domain name + username
- Still widely used in practice

**Security Identifier (SID):**
- Unique identifier for each security principal
- Format: `S-1-5-21-xxxx-xxxx-xxxx-RID`
- Domain SID + Relative ID (RID)

---

### Groups

**Group Types:**

| Type | Purpose |
|------|---------|
| **Security Group** | Assign permissions on resources |
| **Distribution Group** | Email distribution (requires Exchange Server) |

**Group Scopes:**

| Scope | Can contain | Can be assigned permissions on |
|-------|-------------|-------------------------------|
| **Domain Local (DL)** | Users and groups from any domain in forest | Resources in local domain only |
| **Global (G)** | Users and groups from same domain only | Resources in any domain of forest |
| **Universal (U)** | Users and groups from any domain | Resources in any domain |

**AGDLP Rule (Best Practice):**
- **A**ccounts (users) → **G**lobal groups → **D**omain **L**ocal groups → **P**ermissions
- Group users by role in Global groups
- Assign permissions to Domain Local groups
- Add Global groups as members of Domain Local groups

---

### DNS and Active Directory

**Critical Dependency:**
- AD relies heavily on DNS for operation
- DNS stores AD service (SRV) records
- DCs register automatically in DNS
- Clients locate DCs via DNS queries

**DNS Zones:**
- **Forward Lookup Zone**: Name → IP address
- **Reverse Lookup Zone**: IP address → Name
- **Dynamic Updates**: Automatic record registration

**Important DNS Records:**
- `_ldap._tcp.domain.com`: LDAP service location
- `_kerberos._tcp.domain.com`: Kerberos authentication
- `_gc._tcp.domain.com`: Global Catalog servers

---

## Prerequisites

### Hardware Requirements

- **Windows Server VM** (2016, 2019, or 2022)
  - 2 vCPUs minimum
  - 4GB RAM minimum (8GB recommended)
  - 60GB disk space
  - Static IP address configured
  
- **Windows 10/11 Client VM** for domain joining
  - 2 vCPUs
  - 4GB RAM
  - 40GB disk space

### Network Configuration

| Element | Value (Group 06) |
|---------|------------------|
| **Domain Controller** | 10.6.0.10/24 |
| **Domain Name** | `stu06.lab.ephec.local` |
| **NetBIOS Name** | `STU06` |
| **DNS Server** | 10.6.0.10 (DC itself) |
| **Gateway** | 10.6.0.254 (pfSense) |
| **VLAN** | 60 (stuVmNet) |

### Pre-installation Checklist

- [ ] Windows Server VM created and started
- [ ] Static IP configured (10.6.0.10)
- [ ] Server renamed before DC promotion
- [ ] Network connectivity tested (ping gateway)
- [ ] Time and date correctly configured
- [ ] Windows updates installed (recommended)

---

## 1. Domain Controller Installation

### Step 1: Server Preparation

**CRITICAL**: Complete these steps BEFORE promoting to DC:

**1. Configure Static IP Address:**

Go to: **Network Connections** > Right-click adapter > **Properties**

```
IP Address: 10.6.0.10
Subnet Mask: 255.255.255.0
Default Gateway: 10.6.0.254
Preferred DNS: 127.0.0.1  (will point to itself after DC installation)
Alternate DNS: 10.6.0.254 (optional fallback)
```

![Network configuration](image.png)  
*Figure 1 - Static IP configuration*

**2. Rename the Server:**

Go to: **System Properties** > **Computer Name** > **Change**

```
Computer name: DC01-STU06
```

**Restart required after rename.**

![Server rename](image.png)  
*Figure 2 - Renaming the server*

---

### Step 2: Install Active Directory Domain Services Role

**On Windows Server 2016/2019/2022:**

1. Open **Server Manager**
2. Click **Manage** > **Add Roles and Features**

![Server Manager](image.png)  
*Figure 3 - Server Manager dashboard*

3. In the wizard:
   - **Installation Type**: Role-based or feature-based installation
   - **Server Selection**: Select local server (DC01-STU06)
   
4. **Server Roles**: Check **Active Directory Domain Services**

![AD DS role selection](image.png)  
*Figure 4 - Selecting AD DS role*

5. Click **Add Features** when prompted for management tools

![Management tools](image.png)  
*Figure 5 - Including management tools*

6. **Features**: Add **Group Policy Management** (should be selected by default)

7. **DNS Server Role**: 
   - Check **DNS Server** role
   - CRITICAL: DNS is required for AD, install it now

![DNS Server role](image.png)  
*Figure 6 - Adding DNS Server role*

8. **Confirmation**: Review selections and click **Install**

9. Wait for installation to complete (2-5 minutes)

![Installation progress](image.png)  
*Figure 7 - Role installation in progress*

**Installation complete, but DC is NOT yet promoted!**

---

### Step 3: Promote Server to Domain Controller

**After role installation, promote to DC:**

1. In **Server Manager**, click the flag icon with warning symbol
2. Click **Promote this server to a domain controller**

![Post-deployment configuration](image.png)  
*Figure 8 - Post-deployment notification*

**Deployment Configuration Wizard starts:**

**3.1 - Deployment Configuration:**

Select: **Add a new forest**

| Parameter | Value |
|-----------|--------|
| **Root domain name** | `stu06.lab.ephec.local` |

![Deployment configuration](image.png)  
*Figure 9 - Creating new forest*

**Why .local?**
- `.local` indicates a private, non-routable domain
- Alternative: Use a subdomain of a real domain you own
- Avoid using `.lan`, `.corp` (not RFC-compliant)

---

**3.2 - Domain Controller Options:**

| Parameter | Value |
|-----------|--------|
| **Forest functional level** | Windows Server 2016 (or highest available) |
| **Domain functional level** | Windows Server 2016 (or highest available) |
| **Capabilities** | ✓ DNS server, ✓ Global Catalog (GC), Read-Only DC (unchecked) |
| **Directory Services Restore Mode (DSRM) password** | *(secure password)* |

![DC Options](image.png)  
*Figure 10 - Domain Controller options*

**Functional Levels:**
- Choose the highest level all current and future DCs will support
- Cannot be downgraded once set
- Higher levels enable more AD features

**DSRM Password:**
- Used ONLY for disaster recovery
- Allows local login if AD services fail
- Store securely, rarely needed

---

**3.3 - DNS Options:**

You will see a warning: **"A delegation for this DNS server cannot be created"**

This is **NORMAL and expected** - ignore it.

**Why?**
- We're creating a new forest root, not a child domain
- No parent zone exists to delegate to
- This warning can be safely ignored

![DNS delegation warning](image.png)  
*Figure 11 - DNS delegation warning (normal)*

---

**3.4 - Additional Options:**

| Parameter | Value |
|-----------|--------|
| **NetBIOS domain name** | `STU06` (auto-derived from DNS name) |

No need to change unless specific requirement.

![NetBIOS name](image.png)  
*Figure 12 - NetBIOS domain name*

---

**3.5 - Paths:**

**Default locations (recommended unless performance concerns):**

| Folder | Path |
|--------|------|
| **Database folder** | `C:\Windows\NTDS` |
| **Log files folder** | `C:\Windows\NTDS` |
| **SYSVOL folder** | `C:\Windows\SYSVOL` |

![Paths configuration](image.png)  
*Figure 13 - AD database and SYSVOL paths*

**SYSVOL:**
- Shared folder accessible to all domain users
- Stores Group Policy Objects (GPOs)
- Login scripts location
- Automatically replicated between DCs

---

**3.6 - Review Options:**

Review all settings before proceeding.

**Optional**: Click **View script** to see PowerShell equivalent

![Review options](image.png)  
*Figure 14 - Configuration review*

**Example PowerShell script generated:**
```powershell
Install-ADDSForest `
-DomainName "stu06.lab.ephec.local" `
-DomainNetbiosName "STU06" `
-ForestMode "WinThreshold" `
-DomainMode "WinThreshold" `
-InstallDns:$true `
-NoRebootOnCompletion:$false `
-Force:$true
```

---

**3.7 - Prerequisites Check:**

The wizard performs automatic checks:

**Common warnings (can be ignored):**
- "A delegation cannot be created" (already explained)
- "Windows Server 2016 functional level warning" (informational)

**Errors that must be fixed:**
- Network configuration issues
- DNS resolution problems
- Insufficient permissions

![Prerequisites check](image.png)  
*Figure 15 - Prerequisites validation*

If all is green or with ignorable warnings, click **Install**

---

**3.8 - Installation:**

**Duration**: 5-15 minutes depending on VM performance

The server will automatically **reboot** after installation.

![Installation progress](image.png)  
*Figure 16 - DC promotion in progress*

---

### Step 4: First Login to Domain Controller

**After reboot:**

**Login screen changes:**
- Default login is now: `STU06\Administrator`
- Full UPN format: `Administrator@stu06.lab.ephec.local`
- Password: same as local administrator before promotion

![Domain login](image.png)  
*Figure 17 - First domain login*

**Verify DC status in Server Manager:**

**Server Manager** should now show:
- AD DS role active
- DNS Server role active
- No post-deployment warnings

![Server Manager after promotion](image.png)  
*Figure 18 - Server Manager showing DC roles*

---

### Step 5: Verify Installation

**Open Active Directory Users and Computers (ADUC):**

**Tools** > **Active Directory Users and Computers**

![ADUC console](image.png)  
*Figure 19 - ADUC management console*

**Default containers created:**

```
stu06.lab.ephec.local
├── Builtin (default security groups)
├── Computers (domain-joined computers)
├── Domain Controllers (DC computer objects)
├── ForeignSecurityPrincipals
├── Managed Service Accounts
├── Users (default users and groups)
└── (Your OUs will go here)
```

![Default AD structure](image.png)  
*Figure 20 - Default Active Directory structure*

---

## 2. DNS Configuration

### Understanding AD-Integrated DNS

**Why DNS is critical for AD:**
- Clients locate DCs via DNS (SRV records)
- Kerberos authentication requires DNS
- Group Policy application requires DNS
- All AD services rely on correct DNS resolution

---

### Step 1: Verify DNS Service

**Open DNS Manager:**

**Tools** > **DNS**

![DNS Manager](image.png)  
*Figure 21 - DNS Manager console*

**Verify Forward Lookup Zones:**

Expand: **DC01-STU06** > **Forward Lookup Zones**

You should see: `stu06.lab.ephec.local`

![Forward lookup zone](image.png)  
*Figure 22 - AD-integrated forward lookup zone*

---

### Step 2: Verify AD Service Records

**Expand the domain zone:**

`stu06.lab.ephec.local` > `_msdcs` > `_tcp`

**Critical SRV records automatically created:**

| Record | Purpose |
|--------|---------|
| `_kerberos` | Kerberos authentication |
| `_ldap` | LDAP directory service |
| `_gc` | Global Catalog service |
| `_kpasswd` | Kerberos password change |

![SRV records](image.png)  
*Figure 23 - Automatic SRV record creation*

**If these records are missing:**
- AD will not function correctly
- Clients cannot locate DC
- Authentication will fail

---

### Step 3: Create Reverse Lookup Zone

**Why reverse zones?**
- Maps IP addresses to hostnames
- Required for some applications
- Best practice for AD environments

**Create reverse zone:**

1. Right-click **Reverse Lookup Zones** > **New Zone**

![Create reverse zone](image.png)  
*Figure 24 - Creating reverse lookup zone*

2. **Zone Type**: Primary zone, ✓ Store in Active Directory

3. **Replication Scope**: To all DNS servers in forest

4. **Network ID**: `10.6.0` (from your network 10.6.0.0/24)

![Network ID](image.png)  
*Figure 25 - Reverse zone network ID*

5. **Dynamic Update**: Allow only secure dynamic updates

6. **Finish** the wizard

---

### Step 4: Configure DNS Forwarders

**Forwarders** = External DNS servers for internet queries

**Configure forwarders:**

1. Right-click **DC01-STU06** in DNS Manager > **Properties**

2. Go to **Forwarders** tab

3. Click **Edit**

4. Add forwarders:
   - `8.8.8.8` (Google DNS)
   - `1.1.1.1` (Cloudflare DNS)
   - Or your ISP's DNS servers

![DNS Forwarders](image.png)  
*Figure 26 - Configuring DNS forwarders*

5. Click **OK** to save

---

### Step 5: Test DNS Resolution

**From DC01 PowerShell:**

```powershell
# Test domain DNS resolution
nslookup stu06.lab.ephec.local

# Test DC resolution
nslookup dc01-stu06.stu06.lab.ephec.local

# Test SRV records
nslookup -type=SRV _ldap._tcp.stu06.lab.ephec.local

# Test external resolution
nslookup google.com

# Test reverse lookup
nslookup 10.6.0.10
```

**Expected results:**

```
Server:  dc01-stu06.stu06.lab.ephec.local
Address:  10.6.0.10

Name:    stu06.lab.ephec.local
Address:  10.6.0.10
```

![DNS tests](image.png)  
*Figure 27 - DNS resolution tests*

All tests should succeed!

---

## 3. User and Group Management

### Step 1: Create Organizational Structure

**Best practice: Create OUs before adding objects**

**Open ADUC:**

**Tools** > **Active Directory Users and Computers**

**Create main OUs:**

1. Right-click domain > **New** > **Organizational Unit**

![Create OU](image.png)  
*Figure 28 - Creating new OU*

**Create this structure:**

```
stu06.lab.ephec.local
├── EPHEC-Users
│   ├── IT-Staff
│   ├── Teachers
│   └── Students
├── EPHEC-Computers
│   ├── Workstations
│   ├── Laptops
│   └── Labs
├── EPHEC-Groups
│   ├── Security-Groups
│   └── Distribution-Groups
└── EPHEC-Servers
```

**For each OU:**
- Name: descriptive name
- ✓ Protect container from accidental deletion (recommended)

![OU properties](image.png)  
*Figure 29 - OU creation wizard*

---

### Step 2: Create Global Security Groups

**Navigate to: EPHEC-Groups > Security-Groups**

**Create groups for roles:**

Right-click > **New** > **Group**

**Group 1: IT Administrators**

| Parameter | Value |
|-----------|--------|
| **Group name** | `GG-IT-Administrators` |
| **Group scope** | Global |
| **Group type** | Security |

![Create group](image.png)  
*Figure 30 - Creating global security group*

**Group 2: Teachers**

| Parameter | Value |
|-----------|--------|
| **Group name** | `GG-Teachers` |
| **Group scope** | Global |
| **Group type** | Security |

**Group 3: Students**

| Parameter | Value |
|-----------|--------|
| **Group name** | `GG-Students` |
| **Group scope** | Global |
| **Group type** | Security |

**Naming convention:**
- `GG-` prefix = Global Group
- `DL-` prefix = Domain Local group (create later for resource access)
- `U-` prefix = Universal group (rarely needed)

---

### Step 3: Create Domain Users

**Navigate to: EPHEC-Users > IT-Staff**

**Create first user:**

Right-click > **New** > **User**

![New user wizard](image.png)  
*Figure 31 - New user creation wizard*

**User 1: IT Administrator**

| Field | Value |
|-------|--------|
| **First name** | Noah |
| **Last name** | Rogier |
| **User logon name** | `nrogier` |
| **User logon name (pre-Windows 2000)** | `STU06\nrogier` |

Click **Next**

**Password settings:**

| Option | Value |
|--------|--------|
| **Password** | `Ephec2025!` (meets complexity) |
| **Confirm password** | `Ephec2025!` |
| ✓ User must change password at next logon | Checked (recommended) |
| User cannot change password | Unchecked |
| Password never expires | Unchecked (security risk) |
| Account is disabled | Unchecked |

![User password](image.png)  
*Figure 32 - User password configuration*

Click **Next** > **Finish**

---

**Create additional users in appropriate OUs:**

**User 2: Teacher (in Teachers OU)**

| Field | Value |
|-------|--------|
| **First name** | Marie |
| **Last name** | Dupont |
| **User logon name** | `mdupont` |

**User 3: Student (in Students OU)**

| Field | Value |
|-------|--------|
| **First name** | Pierre |
| **Last name** | Martin |
| **User logon name** | `pmartin` |

![User list](image.png)  
*Figure 33 - Created users in respective OUs*

---

### Step 4: Configure User Properties

**Edit user properties:**

Double-click on user > **Properties**

**General tab:**

Fill in contact information:
- Email address
- Telephone number
- Office location

![User general properties](image.png)  
*Figure 34 - User general information*

**Account tab:**

Useful options:
- ✓ User cannot change password (for service accounts)
- ✓ Password never expires (for service accounts only)
- ✓ Account is disabled (temporary suspension)
- Logon hours restrictions
- Account expiration date

![User account properties](image.png)  
*Figure 35 - Account restrictions*

**Profile tab:**

| Field | Purpose | Example |
|-------|---------|---------|
| **Profile path** | Roaming profile location | `\\dc01-stu06\profiles\%username%` |
| **Logon script** | Script executed at logon | `\\dc01-stu06\netlogon\login.bat` |
| **Home folder** | Personal network drive | `H:` → `\\dc01-stu06\home\%username%` |

![User profile](image.png)  
*Figure 36 - Profile and home folder configuration*

**WARNING about roaming profiles:**
- Increases network traffic
- Slows logon/logoff times
- Combine with folder redirection and disk quotas
- Not recommended for large files (videos, ISOs, etc.)

---

### Step 5: Add Users to Groups

**Method 1: From User Properties**

1. Double-click user
2. **Member Of** tab
3. Click **Add**
4. Type group name: `GG-IT-Administrators`
5. Click **Check Names** > **OK**

![Add to group from user](image.png)  
*Figure 37 - Adding user to group*

**Method 2: From Group Properties**

1. Double-click group
2. **Members** tab
3. Click **Add**
4. Type user name: `nrogier`
5. Click **Check Names** > **OK**

![Add to group from group](image.png)  
*Figure 38 - Adding members to group*

**Final group memberships:**

| User | Groups |
|------|--------|
| nrogier | Domain Users, GG-IT-Administrators |
| mdupont | Domain Users, GG-Teachers |
| pmartin | Domain Users, GG-Students |

---

### Step 6: Create Domain Local Groups (for resources)

**Purpose: Apply AGDLP principle**

**Navigate to: EPHEC-Groups > Security-Groups**

**Create Domain Local groups for file share access:**

**Group: Shared Documents Access**

| Parameter | Value |
|-----------|--------|
| **Group name** | `DL-SharedDocs-ReadWrite` |
| **Group scope** | Domain local |
| **Group type** | Security |

**Add Global groups as members:**
- `GG-IT-Administrators`
- `GG-Teachers`

![Domain local group](image.png)  
*Figure 39 - Domain local group for resource access*

**Later**: Assign this DL group permissions on shared folder

**AGDLP in action:**
```
Users → Global Groups → Domain Local Groups → Permissions

nrogier ──┐
mdupont ──┼──> GG-IT-Administrators ──┐
          │                           ├──> DL-SharedDocs-ReadWrite → [Permissions on \\server\share]
          └──> GG-Teachers ───────────┘
```

---

## 4. Joining Computers to Domain

### Prerequisites for Client Computer

**On Windows 10/11 client VM:**

1. **Network configuration:**
   - IP: 10.6.0.50 (static or DHCP in same subnet)
   - Subnet: 255.255.255.0
   - Gateway: 10.6.0.254
   - **DNS**: 10.6.0.10 (CRITICAL: must point to DC)

2. **Test DNS resolution from client:**

```cmd
ping stu06.lab.ephec.local
nslookup stu06.lab.ephec.local
```

Must resolve to `10.6.0.10`

![Client DNS test](image.png)  
*Figure 40 - DNS test from client*

---

### Step 1: Join Computer to Domain

**On Windows 10/11 client:**

1. **System Properties:**
   - Right-click **This PC** > **Properties**
   - Or: **Settings** > **System** > **About** > **Advanced system settings**

2. Click **Change settings** next to computer name

![System properties](image.png)  
*Figure 41 - Accessing system properties*

3. Click **Change** button

4. **Computer Name/Domain Changes:**

| Field | Value |
|-------|--------|
| **Computer name** | `WS01-STU06` (rename if needed) |
| ● **Member of Domain** | `stu06.lab.ephec.local` |

![Join domain](image.png)  
*Figure 42 - Joining computer to domain*

5. Click **OK**

---

**Authentication:**

Windows will prompt for credentials:

| Field | Value |
|-------|--------|
| **Username** | `STU06\Administrator` or `Administrator@stu06.lab.ephec.local` |
| **Password** | Administrator password |

![Domain credentials](image.png)  
*Figure 43 - Providing domain admin credentials*

**Success message:**

"Welcome to the stu06.lab.ephec.local domain"

![Welcome message](image.png)  
*Figure 44 - Successful domain join*

**Restart required** - Click **OK** and restart

---

### Step 2: Verify Computer Object in AD

**On DC01, open ADUC:**

**Computers** container should now have new object:

`WS01-STU06`

![Computer object](image.png)  
*Figure 45 - Computer object in AD*

**Move to appropriate OU:**

Drag `WS01-STU06` to: **EPHEC-Computers** > **Workstations**

Or: Right-click > **Move** > Select OU

![Move computer](image.png)  
*Figure 46 - Moving computer to correct OU*

---

### Step 3: Login with Domain Account

**After restart, on client computer:**

**Login screen shows domain:**

Options to login:
- Domain account: `nrogier` or `STU06\nrogier`
- Local account: `.\localuser` or `WS01-STU06\localuser`

![Domain login on client](image.png)  
*Figure 47 - Domain login screen*

**First domain login:**
- Profile is created: `C:\Users\nrogier`
- Domain policies applied
- Network drives mapped (if configured)

---

### Step 4: Verify Group Membership from Client

**On client, as domain user:**

Open **Command Prompt** or **PowerShell**:

```cmd
whoami
# Output: stu06\nrogier

whoami /groups
# Shows all group memberships including Domain Users, GG-IT-Administrators
```

![Whoami output](image.png)  
*Figure 48 - Verifying group memberships*

---

### Step 5: Test Administrative Access

**Verify IT admin has local admin rights:**

**From DC, add domain group to local Administrators:**

**Option 1: Via Group Policy (recommended for multiple computers)**
- Create GPO: Computer Configuration > Policies > Windows Settings > Security Settings > Restricted Groups

**Option 2: Manually on client (for testing)**

On client as local admin:
1. **Computer Management** > **Local Users and Groups** > **Groups**
2. Double-click **Administrators**
3. **Add** > `STU06\GG-IT-Administrators`

![Local admin group](image.png)  
*Figure 49 - Adding domain group to local Administrators*

**Test:** Logout and login as `nrogier` - should have admin rights

---

## 5. Validation

### Validation Checklist

| Test | Expected Result | Status |
|------|----------------|--------|
| DC services running | AD DS, DNS, Netlogon active | [ ] |
| DNS resolution | Domain name resolves to DC IP | [ ] |
| SRV records present | LDAP, Kerberos records exist | [ ] |
| Users created | Users in correct OUs | [ ] |
| Groups created | Global and Domain Local groups | [ ] |
| Group memberships | Users in appropriate groups | [ ] |
| Computer joined | Computer object in AD | [ ] |
| Domain login works | Can login with domain account | [ ] |
| Group policies applied | `gpresult /r` shows policies | [ ] |

---

### Test 1: Verify DC Services

**On DC01, PowerShell:**

```powershell
# Check AD Web Services
Get-Service ADWS

# Check DNS Server
Get-Service DNS

# Check Netlogon service
Get-Service Netlogon

# Check Kerberos Key Distribution Center
Get-Service KDC

# All should show Status: Running
```

![Service status](image.png)  
*Figure 50 - Domain services status*

---

### Test 2: Verify Replication (if multiple DCs)

**Check replication health:**

```powershell
# View replication status
repadmin /showrepl

# Check replication summary
repadmin /replsummary

# Force replication
repadmin /syncall /AdeP
```

With single DC, this is not applicable yet.

---

### Test 3: Verify User Authentication

**From client computer:**

```cmd
# Authenticate with Kerberos
klist
# Should show Kerberos tickets

# Get current user info
whoami /user
# Shows SID of current user

# Get group memberships
whoami /groups
# Shows all security groups
```

![Authentication test](image.png)  
*Figure 51 - Authentication verification*

---

### Test 4: Verify Group Policy Application

**On client as domain user:**

```cmd
gpresult /r
# Shows applied Group Policies

gpupdate /force
# Forces immediate policy refresh

# Detailed HTML report
gpresult /h C:\gpresult.html
```

![GPResult output](image.png)  
*Figure 52 - Group Policy results*

---

### Test 5: Verify LDAP Connectivity

**Test LDAP from client:**

```cmd
# Test LDAP connection
ldp.exe
```

In LDP tool:
1. **Connection** > **Connect**
   - Server: `dc01-stu06.stu06.lab.ephec.local`
   - Port: `389`

2. **Connection** > **Bind**
   - Use domain credentials

3. **View** > **Tree**
   - BaseDN: `DC=stu06,DC=lab,DC=ephec,DC=local`

![LDP tool](image.png)  
*Figure 53 - LDAP connectivity test*

---

## 6. Troubleshooting

### Problem 1: Cannot Promote to DC

**Symptoms:**
- "The specified domain either does not exist or could not be contacted"
- Installation fails with DNS errors

**Possible causes:**
1. Server has no static IP
2. DNS settings incorrect
3. Firewall blocking

**Solutions:**

```powershell
# 1. Verify IP configuration
Get-NetIPConfiguration

# 2. Set DNS to loopback (before promotion)
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("127.0.0.1")

# 3. Check Windows Firewall
Get-NetFirewallProfile

# 4. Temporarily disable firewall for testing (NOT for production)
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
```

---

### Problem 2: DNS SRV Records Missing

**Symptoms:**
- Clients cannot locate DC
- Authentication fails
- Missing `_ldap._tcp` records

**Solutions:**

```cmd
# 1. Re-register DNS records
ipconfig /registerdns

# 2. Restart Netlogon service
net stop netlogon
net start netlogon

# 3. Force DNS registration
nltest /dsregdns

# 4. Verify SRV records
nslookup -type=SRV _ldap._tcp.stu06.lab.ephec.local
```

---

### Problem 3: Cannot Join Computer to Domain

**Symptoms:**
- "The specified domain either does not exist or could not be contacted"
- "The network path was not found"

**Diagnostic steps:**

```cmd
# 1. Verify DNS points to DC
ipconfig /all
# DNS Servers should show: 10.6.0.10

# 2. Test DNS resolution
nslookup stu06.lab.ephec.local
ping stu06.lab.ephec.local

# 3. Test NetBIOS name
ping STU06

# 4. Test LDAP connectivity
nltest /dclist:stu06.lab.ephec.local

# 5. Test secure channel
nltest /sc_query:stu06.lab.ephec.local
```

**Solutions:**

1. **Fix DNS:** Point client to DC IP (10.6.0.10)
2. **Check firewall:** Allow AD/DNS ports
3. **Verify time sync:** Time difference > 5 minutes causes Kerberos failure
4. **Check network:** Ensure client and DC on same network/VLAN

---

### Problem 4: User Cannot Login to Domain

**Symptoms:**
- "The trust relationship between this workstation and the primary domain failed"
- "The specified domain either does not exist or could not be contacted"

**Solutions:**

```powershell
# 1. Reset computer account (on client as local admin)
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)

# 2. Check time sync
w32tm /query /status

# 3. Verify DNS
Get-DnsClientServerAddress

# 4. Test domain connectivity
Test-ComputerSecureChannel -Server dc01-stu06.stu06.lab.ephec.local

# If all fails: Unjoin and rejoin domain
```

---

### Problem 5: Password Policy Not Applied

**Symptoms:**
- Weak passwords accepted
- Policy settings not enforced

**Verify password policy:**

```powershell
# View effective password policy
Get-ADDefaultDomainPasswordPolicy

# Expected output:
# ComplexityEnabled: True
# MinPasswordLength: 7 (increase to 8+)
# PasswordHistoryCount: 24
```

**Modify policy:**

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity stu06.lab.ephec.local `
  -ComplexityEnabled $true `
  -MinPasswordLength 8 `
  -MaxPasswordAge 90.00:00:00 `
  -PasswordHistoryCount 24
```

---

### Problem 6: Group Policy Not Applying

**Symptoms:**
- Settings not applied to user/computer
- `gpresult` shows no policies

**Diagnostic:**

```cmd
# 1. Check GP application
gpresult /r

# 2. Force update
gpupdate /force

# 3. Check event logs
eventvwr
# Application and Services Logs > Microsoft > Windows > GroupPolicy

# 4. Verbose GP update
gpupdate /force /wait:0
```

**Common causes:**
- Computer not in correct OU
- GP permissions incorrect
- WMI corruption
- DNS issues

---

## Bibliography

### Official Documentation

1. **Active Directory Domain Services Overview**  
   Microsoft Corporation  
   https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview  
   *Comprehensive overview of AD DS architecture and components*

2. **Install Active Directory Domain Services**  
   Microsoft Corporation  
   https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-  
   *Step-by-step installation guide*

3. **Active Directory Replication Concepts**  
   Microsoft Corporation  
   https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts  
   *Understanding AD replication mechanisms*

4. **Operations Master Roles (FSMO)**  
   Microsoft Corporation  
   https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/fsmo-roles  
   *Detailed explanation of FSMO roles*

### DNS and Active Directory

5. **DNS and Active Directory**  
   Microsoft Corporation  
   https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-and-ad-ds  
   *Understanding DNS requirements for AD*

6. **RFC 2782 - DNS SRV Records**  
   IETF  
   https://tools.ietf.org/html/rfc2782  
   *Technical specification for SRV records*

### Group Policy

7. **Group Policy Overview**  
   Microsoft Corporation  
   https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831791(v=ws.11)  
   *Introduction to Group Policy Objects*

### Security

8. **Kerberos Authentication Protocol**  
   Microsoft Corporation  
   https://docs.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview  
   *Overview of Kerberos in Windows environments*

9. **Best Practices for Securing Active Directory**  
   Microsoft Corporation  
   https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory  
   *Security hardening recommendations*

### Books

10. **Active Directory: Designing, Deploying, and Running Active Directory**  
    Brian Desmond, Joe Richards, Robbie Allen, Alistair G. Lowe-Norris  
    O'Reilly Media, 5th Edition  
    *Comprehensive reference book on AD*

---

## Glossary

**Active Directory (AD)**: Centralized database storing information about users, computers, and resources in a Windows network.

**Active Directory Domain Services (AD DS)**: Windows Server role providing directory services functionality.

**Domain**: Logical grouping of network objects sharing a common directory database, identified by DNS name.

**Domain Controller (DC)**: Server hosting Active Directory database and providing authentication services.

**Domain Name System (DNS)**: Hierarchical naming system translating domain names to IP addresses.

**DSRM (Directory Services Restore Mode)**: Special boot mode for AD recovery operations.

**Forest**: Collection of one or more AD domains sharing common schema and configuration.

**Functional Level**: Determines available AD DS features based on minimum DC operating system version.

**Global Catalog (GC)**: Distributed data repository containing searchable partial replica of every object in forest.

**Group**: Collection of user and computer accounts for easier permission management.

**Group Policy Object (GPO)**: Collection of settings controlling user and computer environment.

**Kerberos**: Network authentication protocol used by Active Directory for secure authentication.

**LDAP (Lightweight Directory Access Protocol)**: Protocol for accessing and maintaining distributed directory information.

**NetBIOS**: Legacy naming convention for identifying computers on local networks.

**Organizational Unit (OU)**: Container within domain for organizing objects hierarchically.

**Operations Master (FSMO)**: Domain controller with special responsibilities for specific domain/forest operations.

**Primary Domain Controller (PDC) Emulator**: FSMO role managing password synchronization and time services.

**Relative ID (RID)**: Unique component of Security Identifier assigned to security principals.

**Replication**: Process of synchronizing AD changes between domain controllers.

**Schema**: Defines object classes and attributes that can exist in Active Directory.

**Security Identifier (SID)**: Unique identifier assigned to each security principal in domain.

**Security Principal**: Object that can be authenticated (user, computer, or group).

**SRV Record**: DNS record specifying location of services (used extensively by AD).

**SYSVOL**: Shared folder on DCs storing Group Policy Objects and login scripts.

**Tree**: Hierarchical arrangement of one or more domains sharing contiguous namespace.

**Trust Relationship**: Authentication agreement allowing users in one domain to access resources in another.

**User Principal Name (UPN)**: User login name in email format (user@domain.com).

---

## Conclusion

You have successfully accomplished:

**Installation and configuration** of a fully functional Active Directory domain  
**DNS service deployment** with proper forward/reverse zones and SRV records  
**Organizational structure creation** with OUs for logical object management  
**User and group management** following AGDLP best practices  
**Domain integration** of client computers with centralized authentication  
**Validation** of all critical AD services and functionality

### Acquired Skills

**AD DS deployment** from server installation to DC promotion  
**DNS configuration** for AD support and internet resolution  
**User account management** with properties, policies, and groups  
**Security group design** using proper scope (Global, Domain Local, Universal)  
**Domain joining** process for Windows clients  
**Basic troubleshooting** of common AD and DNS issues

### Practical Applications

This Active Directory domain enables:
- **Centralized authentication**: Single sign-on across all domain resources
- **Centralized management**: Users, computers, and policies from one location
- **Security enforcement**: Group-based access control and password policies
- **Scalability**: Easy addition of users, computers, and organizational units
- **Automation**: Group Policies for standardized configurations

### Next Steps

**Lab 4 (if applicable):**
- Group Policy Objects (GPOs) for desktop standardization
- File server deployment with domain-based permissions
- Certificate Services for PKI infrastructure
- Additional domain controller for redundancy

**Advanced topics:**
- Multi-site AD replication
- Fine-grained password policies
- Active Directory Federation Services (ADFS)
- Azure AD synchronization (hybrid identity)

---

*Documentation created on: November 10, 2025*  
*By: Rogier Noah, Kwizera Dorian, Emmanuel Narcisi, Nzeyimana Akbar*  
*Group: 06*  
