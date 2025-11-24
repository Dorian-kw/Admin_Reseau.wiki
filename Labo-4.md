
**Authors:** Rogier Noah, Kwizera Dorian, Emmanuel Narcisi, Nzeyimana Akbar  
**Group:** 06  
**Date:** November 17, 2025  


---

## Theoretical Introduction

### What are FSMO Roles?

**Active Directory Multi-Master Model:**

Active Directory generally operates as a **multi-master** replication system, where:
- Changes can be made on any Domain Controller
- All DCs are equal peers
- Changes replicate automatically between DCs
- Version numbers and timestamps resolve conflicts

**Need for Single-Master Operations:**

However, certain operations are too sensitive for multi-master replication:
- **Schema modifications**: Must be controlled to prevent conflicts
- **Domain naming**: Must ensure unique names in forest
- **Security ID allocation**: Must guarantee uniqueness
- **Password synchronization**: Must have authoritative source
- **Cross-domain references**: Must maintain consistency

For these critical operations, Active Directory uses **FSMO roles** (formerly called "Operations Master roles").

---

### The 5 FSMO Roles

**Architecture:**

```
┌─────────────────────────────────────────────────────────┐
│                    AD Forest                            │
│                                                         │
│  ┌───────────────────────────────────────────────────┐ │
│  │         Forest-Wide Roles (1 per forest)          │ │
│  │                                                   │ │
│  │  1. Schema Master                                 │ │
│  │     - Modifies AD schema                          │ │
│  │     - Extends object classes/attributes           │ │
│  │                                                   │ │
│  │  2. Domain Naming Master                          │ │
│  │     - Adds/removes domains in forest              │ │
│  │     - Manages domain naming                       │ │
│  └───────────────────────────────────────────────────┘ │
│                                                         │
│  ┌───────────────────────────────────────────────────┐ │
│  │         Domain-Wide Roles (1 per domain)          │ │
│  │                                                   │ │
│  │  3. RID Master                                    │ │
│  │     - Allocates RID pools to DCs                  │ │
│  │     - Ensures unique SIDs                         │ │
│  │                                                   │ │
│  │  4. PDC Emulator                                  │ │
│  │     - Master time source                          │ │
│  │     - Urgent password changes                     │ │
│  │     - GPO editing priority                        │ │
│  │     - NT4 backward compatibility                  │ │
│  │                                                   │ │
│  │  5. Infrastructure Master                         │ │
│  │     - Updates cross-domain object references      │ │
│  │     - Maintains phantom objects                   │ │
│  └───────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

### Detailed Role Descriptions

#### 1. Schema Master (Forest-Wide)

**Function:**
- Only DC authorized to make changes to Active Directory schema
- Schema = definition of all object classes and attributes
- Required when installing applications that extend schema (Exchange, SCCM, etc.)

**Location:** First DC in forest root domain

**Impact if unavailable:**
- Cannot modify schema
- Cannot install applications requiring schema extensions
- Existing objects and users unaffected
- **Severity: LOW** (rarely needed)

**Real-world example:**
Installing Microsoft Exchange Server requires schema extensions. Without access to Schema Master, installation will fail at schema preparation step.

---

#### 2. Domain Naming Master (Forest-Wide)

**Function:**
- Controls addition and removal of domains in forest
- Ensures unique domain names
- Validates domain naming conventions
- Manages domain rename operations

**Location:** First DC in forest root domain

**Impact if unavailable:**
- Cannot add new domains to forest
- Cannot remove domains from forest
- Cannot rename domains
- Existing domains continue to operate normally
- **Severity: LOW** (rarely needed)

**Real-world example:**
Company acquires subsidiary and wants to add `subsidiary.company.local` child domain. Without Domain Naming Master, this operation will fail.

---

#### 3. RID Master (Domain-Wide)

**Function:**
- Allocates pools of Relative IDs (RIDs) to each DC
- Each security principal (user, group, computer) needs unique SID
- SID = Domain SID + RID
- DCs request RID pools (typically 500 RIDs at a time)

**Location:** First DC in each domain

**Impact if unavailable:**
- DCs can create objects until their RID pool exhausted
- Once pool exhausted, **cannot create new users/groups/computers**
- Existing objects continue to function
- **Severity: MEDIUM** (delayed impact)

**Technical detail:**

```
Security Identifier (SID) structure:
S-1-5-21-xxxxxxxxxxxx-xxxxxxxxxxxx-xxxxxxxxxxxx-yyyy
        └── Domain SID ──────────────────────────┘ └RID┘

Example:
Domain SID: S-1-5-21-1234567890-1234567890-1234567890
User RID:   1105
Full SID:   S-1-5-21-1234567890-1234567890-1234567890-1105
```

**Real-world example:**
DC has RID pool 1000-1499. Administrator creates 500 users over several months. Pool exhausted. Without RID Master online, cannot create user #501 - error: "The directory service was unable to allocate a relative identifier."

---

#### 4. PDC Emulator (Domain-Wide)

**Function:**
- **Password synchronization**: Receives urgent password changes first
- **Time source**: Authoritative time server for domain
- **GPO editing**: Preferred DC for Group Policy modifications
- **Account lockout**: Processes failed login attempts
- **NT4 compatibility**: Emulates Windows NT4 Primary Domain Controller

**Location:** First DC in each domain

**Impact if unavailable:**
- **Password changes may fail** or not replicate immediately
- Time synchronization issues across domain
- GPO editing may show inconsistencies
- Account lockout policies may not trigger correctly
- **Severity: HIGH** (immediate impact)

**Technical detail - Password flow:**

```
Normal password change:
User → Any DC → Replication to all DCs (up to 15 minutes)

Urgent password change (wrong password entered):
User → Any DC → Immediate forward to PDC Emulator → Fast replication
```

**Real-world example:**
User changes password on DC1. Immediately tries to login on computer using DC2 for authentication. Without PDC Emulator, DC2 may not have new password yet, login fails. User calls helpdesk: "I just changed my password but it doesn't work!"

---

#### 5. Infrastructure Master (Domain-Wide)

**Function:**
- Updates references to objects in other domains
- Maintains "phantom objects" (cross-domain references)
- Compares data with Global Catalog
- Replicates updates to non-GC DCs in domain

**Location:** First DC in each domain (should NOT be Global Catalog if multiple DCs)

**Impact if unavailable:**
- Cross-domain group memberships may show outdated info
- SID-to-name translations may be incorrect
- Only affects multi-domain forests
- **Severity: LOW to MEDIUM** (gradual degradation)

**Technical detail:**

```
Scenario: User in Domain A is member of Group in Domain B

Domain A DC:
- Stores full user object

Domain B DC (Infrastructure Master):
- Stores group with phantom reference to Domain A user
- Queries Global Catalog for user updates
- Updates phantom if user renamed/moved
- Replicates updated phantom to other Domain B DCs
```

**Important placement rule:**
- If all DCs are Global Catalogs → Infrastructure Master does nothing (not needed)
- If mixed GC/non-GC → Infrastructure Master MUST be on non-GC DC

**Real-world example:**
User "John Smith" (Domain A) is member of "Sales" group (Domain B). John's name changes to "John Doe" in Domain A. Infrastructure Master in Domain B updates group membership to show new name. Without Infrastructure Master, group still shows "John Smith" (incorrect).

---

### FSMO Role Distribution Strategy

**Small organization (1 domain, 2 DCs):**

| Role | DC01 | DC02 |
|------|------|------|
| Schema Master | ✓ | - |
| Domain Naming Master | ✓ | - |
| RID Master | ✓ | - |
| PDC Emulator | ✓ | - |
| Infrastructure Master | ✓ | - |

**Medium organization (1 domain, 3+ DCs):**

| Role | DC01 | DC02 | DC03 |
|------|------|------|------|
| Schema Master | ✓ | - | - |
| Domain Naming Master | ✓ | - | - |
| RID Master | - | ✓ | - |
| PDC Emulator | - | ✓ | - |
| Infrastructure Master | - | - | ✓ (not GC) |

**Best practices:**
- PDC Emulator on most powerful/reliable DC
- Forest roles together on stable DC
- Infrastructure Master NEVER on GC DC (unless all DCs are GC)
- Document current role holders
- Monitor RID pool consumption

---

## Prerequisites

### Hardware Requirements

**Existing infrastructure from Lab 03:**
- DC01-STU06: Primary Domain Controller (10.6.0.10)
- Domain: `stu06.lab.ephec.local`

**New requirement for Lab 04:**
- **Second Domain Controller** (DC02-STU06)
  - Can reuse Windows client VM from Lab 03
  - Or create new Windows Server VM
  - 2 vCPUs, 4GB RAM, 60GB disk
  - Static IP: 10.6.0.11/24

### Software Requirements

- Windows Server 2016/2019/2022
- Active Directory Domain Services role
- DNS Server role
- PowerShell 5.1 or higher

### Network Configuration

| Element | DC01-STU06 | DC02-STU06 |
|---------|------------|------------|
| **IP Address** | 10.6.0.10 | 10.6.0.11 |
| **Subnet Mask** | 255.255.255.0 | 255.255.255.0 |
| **Gateway** | 10.6.0.254 | 10.6.0.254 |
| **Preferred DNS** | 10.6.0.10 (itself) | 10.6.0.10 (DC01) |
| **Alternate DNS** | 10.6.0.11 (DC02) | 10.6.0.11 (itself) |

### Pre-Lab Checklist

- [ ] Lab 03 completed successfully
- [ ] DC01-STU06 operational and accessible
- [ ] Second VM prepared (client or new server)
- [ ] Network connectivity verified
- [ ] Sufficient disk space for AD database

---

## 1. Second Domain Controller Installation

### Step 1: Prepare Second Server

**Option A: Convert existing Windows 10/11 client**

If reusing client VM from Lab 03:

1. **Unjoin from domain** (if already joined)
   - System Properties > Change > Workgroup: `WORKGROUP`
   - Restart

2. **Install Windows Server** (if upgrading from client)
   - Or keep Windows 10/11 and promote anyway (works but not recommended)

**Option B: Create new Windows Server VM**

1. Deploy new Windows Server VM
2. Configure hostname: `DC02-STU06`
3. Set static IP: `10.6.0.11`

---

### Step 2: Configure Network Settings

**On DC02-STU06:**

```powershell
# Set static IP address
New-NetIPAddress -InterfaceAlias "Ethernet" `
  -IPAddress 10.6.0.11 `
  -PrefixLength 24 `
  -DefaultGateway 10.6.0.254

# Set DNS servers (DC01 primary, DC02 secondary)
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" `
  -ServerAddresses ("10.6.0.10","10.6.0.11")

# Verify configuration
Get-NetIPConfiguration
```

![Network configuration](image.png)  
*Figure 1 - Static IP configuration on DC02*

**Test connectivity:**

```powershell
# Ping DC01
ping 10.6.0.10

# Test DNS resolution
nslookup stu06.lab.ephec.local
nslookup dc01-stu06.stu06.lab.ephec.local

# Should resolve to 10.6.0.10
```

---

### Step 3: Install AD DS Role

**On DC02-STU06, in Server Manager:**

1. **Add Roles and Features**
2. Select roles:
   - ✓ Active Directory Domain Services
   - ✓ DNS Server (will be added automatically)

```powershell
# PowerShell alternative (faster)
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

![AD DS installation](image.png)  
*Figure 2 - Installing AD DS role*

**Wait for installation to complete** (2-3 minutes)

---

### Step 4: Promote to Additional Domain Controller

**Launch promotion wizard:**

Server Manager > Notifications flag > **Promote this server to a domain controller**

![Promotion notification](image.png)  
*Figure 3 - Post-installation notification*

**Deployment Configuration:**

Select: **Add a domain controller to an existing domain**

| Parameter | Value |
|-----------|--------|
| **Domain** | `stu06.lab.ephec.local` |
| **Credentials** | `STU06\Administrator` (from DC01) |

![Deployment configuration](image.png)  
*Figure 4 - Adding DC to existing domain*

---

**Domain Controller Options:**

| Parameter | Value |
|-----------|--------|
| **Capabilities** | ✓ DNS server, ✓ Global Catalog (GC), Read-Only DC (unchecked) |
| **Site** | Default-First-Site-Name |
| **DSRM password** | *(secure password, same as DC01 recommended)* |

![DC options](image.png)  
*Figure 5 - Domain Controller options*

**Why enable Global Catalog on DC02?**
- Faster authentication (all user attributes local)
- Better redundancy
- Infrastructure Master role becomes unnecessary
- Standard best practice for all DCs

---

**DNS Options:**

Will show warning about DNS delegation - **ignore it** (same as Lab 03)

**Additional Options:**

| Parameter | Value |
|-----------|--------|
| **Replicate from** | DC01-STU06.stu06.lab.ephec.local |

![Replication source](image.png)  
*Figure 6 - Replication source selection*

---

**Paths:**

Use defaults unless specific requirements:
- Database: `C:\Windows\NTDS`
- Log files: `C:\Windows\NTDS`
- SYSVOL: `C:\Windows\SYSVOL`

**Review Options:**

Verify all settings, then click **Install**

**Installation progress:**
- Initial AD DS configuration
- Replication from DC01
- DNS zone replication
- SYSVOL replication
- **Automatic restart**

**Duration:** 10-20 minutes (depending on AD database size)

![Installation progress](image.png)  
*Figure 7 - DC promotion in progress*

---

### Step 5: Verify Second DC Installation

**After DC02 restarts:**

**Login as domain administrator:**
- Username: `STU06\Administrator`
- Password: Domain admin password

**Verify replication:**

```powershell
# Check replication status
repadmin /showrepl

# Expected output shows replication from DC01

# Check replication summary
repadmin /replsummary

# Should show 0 errors

# List all DCs in domain
Get-ADDomainController -Filter *

# Should show both DC01-STU06 and DC02-STU06
```

![Replication verification](image.png)  
*Figure 8 - Replication status check*

**Verify DNS registration:**

```powershell
# On DC01 or DC02
nslookup dc02-stu06.stu06.lab.ephec.local

# Should resolve to 10.6.0.11
```

**Check Active Directory Sites and Services:**

On DC01 or DC02:
1. **Tools** > **Active Directory Sites and Services**
2. Expand **Sites** > **Default-First-Site-Name** > **Servers**
3. Should see both DC01-STU06 and DC02-STU06

![AD Sites and Services](image.png)  
*Figure 9 - Both DCs in ADSS console*

---

## 2. Identifying FSMO Role Holders

### Method 1: GUI Tools

**Schema Master and Domain Naming Master:**

1. **Tools** > **Active Directory Domains and Trusts**
2. Right-click **Active Directory Domains and Trusts [root]** > **Operations Master**

![Domain Naming Master](image.png)  
*Figure 10 - Viewing Domain Naming Master*

For **Schema Master:**
1. Register schema snap-in: `regsvr32 schmmgmt.dll`
2. Create custom MMC with Schema snap-in
3. Right-click **Active Directory Schema [root]** > **Operations Master**

**RID Master, PDC Emulator, Infrastructure Master:**

1. **Tools** > **Active Directory Users and Computers**
2. Right-click domain name > **Operations Masters**
3. Tabs show all 3 domain-wide roles

![Domain-wide FSMO roles](image.png)  
*Figure 11 - Viewing domain-wide roles in ADUC*

---

### Method 2: Command Line (netdom)

**Simple and fast method:**

```cmd
netdom query fsmo
```

**Expected output:**

```
Schema master               DC01-STU06.stu06.lab.ephec.local
Domain naming master        DC01-STU06.stu06.lab.ephec.local
PDC                         DC01-STU06.stu06.lab.ephec.local
RID pool manager            DC01-STU06.stu06.lab.ephec.local
Infrastructure master       DC01-STU06.stu06.lab.ephec.local

The command completed successfully.
```

![netdom query fsmo output](image.png)  
*Figure 12 - FSMO role holders via netdom*

---

### Method 3: PowerShell (most detailed)

**Get all role holders at once:**

```powershell
# Get forest and domain info
$forest = Get-ADForest
$domain = Get-ADDomain

# Display forest-wide roles
Write-Host "Forest-Wide FSMO Roles:" -ForegroundColor Cyan
Write-Host "Schema Master: $($forest.SchemaMaster)"
Write-Host "Domain Naming Master: $($forest.DomainNamingMaster)"

# Display domain-wide roles
Write-Host "`nDomain-Wide FSMO Roles:" -ForegroundColor Cyan
Write-Host "RID Master: $($domain.RIDMaster)"
Write-Host "PDC Emulator: $($domain.PDCEmulator)"
Write-Host "Infrastructure Master: $($domain.InfrastructureMaster)"
```

**Alternative - detailed object properties:**

```powershell
# Get Domain Controller with specific role
Get-ADDomainController -Filter {OperationMasterRoles -like "*"} | 
  Select-Object Name, OperationMasterRoles | 
  Format-List
```

![PowerShell FSMO query](image.png)  
*Figure 13 - FSMO roles via PowerShell*

---

### Documenting Current State

**Create documentation table:**

| FSMO Role | Current Holder | IP Address | Notes |
|-----------|---------------|------------|-------|
| Schema Master | DC01-STU06 | 10.6.0.10 | Forest-wide |
| Domain Naming Master | DC01-STU06 | 10.6.0.10 | Forest-wide |
| RID Master | DC01-STU06 | 10.6.0.10 | Domain-wide |
| PDC Emulator | DC01-STU06 | 10.6.0.10 | Domain-wide |
| Infrastructure Master | DC01-STU06 | 10.6.0.10 | Domain-wide |

**Note:** After fresh DC02 installation, all roles remain on DC01 (the original DC).

---

## 3. FSMO Failure Scenarios

In this section, we will **simulate failures** by shutting down the DC holding each FSMO role and attempting operations that require that role.

**CRITICAL SAFETY NOTE:**
- Perform these tests in lab environment only
- Document all observations
- Never shut down production DCs without planning
- Always have backups

---

### Scenario 1: Schema Master Failure

**Objective:** Observe impact when Schema Master is unavailable

#### Actions

**1. Identify Schema Master holder:**

```cmd
netdom query fsmo
```

Assuming DC01-STU06 holds Schema Master.

**2. Shut down DC01-STU06:**

```powershell
# On DC01
Stop-Computer -Force
```

Or: Shut down VM from hypervisor

**3. Attempt to modify schema:**

**On DC02-STU06:**

1. Register schema snap-in (if not done):
   ```cmd
   regsvr32 schmmgmt.dll
   ```

2. Open MMC:
   ```cmd
   mmc
   ```

3. Add snap-in: **File** > **Add/Remove Snap-in** > **Active Directory Schema**

4. Try to create new attribute:
   - Right-click **Attributes** > **Create Attribute**
   - Enter test attribute details

![Schema modification attempt](image.png)  
*Figure 14 - Attempting schema modification*

#### Observations

**What we saw:**

Error message: 
```
"The operation cannot be performed because the directory service 
is not the owner of this master operation role."
```

Or:

```
"The Schema Master FSMO holder is not reachable. 
Schema changes cannot be completed at this time."
```

![Schema modification error](image.png)  
*Figure 15 - Schema modification failure*

**Why it failed:**

- Schema partition is replicated to all DCs (read-only)
- Only Schema Master can write to schema
- Changes to schema structure must be controlled
- Without Schema Master online, schema is locked for modifications
- This prevents accidental or conflicting schema changes

**Real-world impact:**

- Cannot install Exchange Server (requires schema extensions)
- Cannot install SCCM (requires schema extensions)
- Cannot add custom attributes for applications
- Existing AD operations unaffected
- **Low severity** - schema changes are rare

**Resolution:** Power on DC01-STU06 or transfer Schema Master role to DC02.

---

### Scenario 2: Domain Naming Master Failure

**Objective:** Observe impact when Domain Naming Master is unavailable

#### Actions

**1. Verify DC01 still off** (from previous test)

If DC01 is back on, shut it down again.

**2. Attempt to add new domain to forest:**

**On DC02-STU06:**

1. **Tools** > **Active Directory Domains and Trusts**
2. Right-click **Active Directory Domains and Trusts [root]**
3. Select **New Domain**

![Create new domain](image.png)  
*Figure 16 - Attempting to create new domain*

#### Observations

**What we saw:**

Error message:
```
"The domain could not be created because the specified 
domain naming operation master is not available."
```

Or dialog fails to proceed past domain name entry.

![Domain creation error](image.png)  
*Figure 17 - Domain creation failure*

**Why it failed:**

- Domain Naming Master maintains list of all domains in forest
- Ensures domain names are unique
- Without it online, forest structure is locked
- New domains cannot be added (risk of naming conflicts)
- Domain removal also blocked

**Real-world impact:**

- Cannot create child domains (`sales.stu06.lab.ephec.local`)
- Cannot create tree domains in forest
- Cannot remove decommissioned domains
- Existing domains continue to function normally
- **Low severity** - domain structure changes are rare

**Resolution:** Power on DC01-STU06 or transfer Domain Naming Master to DC02.

---

### Scenario 3: RID Master Failure

**Objective:** Observe impact when RID Master is unavailable

#### Actions

**1. Verify DC01 still off** (from previous tests)

**2. Check current RID pool on DC02:**

```powershell
# On DC02
dcdiag /test:ridmanager /v
```

This shows available RIDs in DC02's current pool.

**3. Attempt to create 10 new users:**

**On DC02-STU06:**

Using **Active Directory Users and Computers**:

1. Navigate to **EPHEC-Users** > **Students** OU
2. Create 10 test users:
   - test-user01
   - test-user02
   - ...
   - test-user10

![Creating test users](image.png)  
*Figure 18 - Creating multiple users*

#### Observations

**What we saw:**

**Initial behavior:**
- First few users created successfully
- DC02 uses RIDs from its existing pool (500 RIDs allocated previously)

**After pool exhaustion:**

Error message:
```
"Windows cannot create the object <username> because:
The directory service was unable to allocate a relative identifier."
```

![RID pool exhausted error](image.png)  
*Figure 19 - RID pool exhaustion error*

**Check RID pool status:**

```powershell
# View RID allocation
Get-ADDomainController DC02-STU06 | Select-Object Name, OperationMasterRoles

# Check RID availability (requires RID Master online)
dcdiag /test:ridmanager
```

**Why it failed:**

- Every security principal needs unique SID = Domain SID + RID
- DCs request RID pools from RID Master (typically 500 at a time)
- DC02 exhausted its pre-allocated pool
- Cannot contact RID Master to request new pool
- Object creation fails (no more unique IDs available)

**Technical detail:**

```
DC02 RID pool before test: 1500-1999 (500 available)
User creation consumes RIDs:
  test-user01 → RID 1500
  test-user02 → RID 1501
  ...
  test-user500 → RID 1999
  test-user501 → ERROR (pool exhausted, RID Master offline)
```

**Real-world impact:**

- **Cannot create new users** after pool exhaustion
- **Cannot create new groups**
- **Cannot create new computers** (domain join fails)
- **Cannot create new service accounts**
- Existing objects continue to function
- Time until impact depends on pool size and creation rate
- **Medium severity** - delayed but certain impact

**Resolution:** 
- Short-term: Power on DC01 (RID Master) so DC02 can request new pool
- Long-term: Transfer RID Master to DC02 or distribute role

---

### Scenario 4: PDC Emulator Failure

**Objective:** Observe impact when PDC Emulator is unavailable

#### Actions

**1. Verify DC01 still off** (from previous tests)

**2. Attempt password change:**

**On DC02-STU06 or client computer:**

1. Open **Active Directory Users and Computers**
2. Select a test user (e.g., `test-user01`)
3. Right-click > **Reset Password**
4. Enter new password
5. Check "User must change password at next logon"

![Reset password](image.png)  
*Figure 20 - Resetting user password*

**3. Test immediate authentication:**

From a Windows client:

1. Logout current user
2. Login as `test-user01` with NEW password
3. Try on different client computer (authenticating against DC02)

**4. Check time synchronization:**

```cmd
# On DC02
w32tm /query /status

# Check time source
w32tm /query /source

# Verify sync with external source
w32tm /stripchart /computer:time.windows.com
```

**5. Try editing Group Policy:**

1. **Tools** > **Group Policy Management**
2. Expand **Forest** > **Domains** > **stu06.lab.ephec.local** > **Group Policy Objects**
3. Right-click **Default Domain Policy** > **Edit**

#### Observations

**What we saw:**

**Password change issues:**
- Password reset succeeds on DC02
- User tries to login immediately → **Authentication fails**
- Error: "The username or password is incorrect"
- Wait 5-15 minutes → Login succeeds

**Why:** Password change made on DC02 must replicate to other DCs. Normally PDC Emulator receives urgent password changes first and fast-replicates them. Without PDC Emulator:
- Standard replication interval applies (default 5-15 minutes)
- User experiences "password doesn't work yet"

![Password replication delay](image.png)  
*Figure 21 - Password change replication delay*

**Time synchronization issues:**

- DC02 shows warning: "The time provider NtpClient is configured to acquire time from one or more time sources, however none of the sources are currently accessible."
- Client computers lose time sync with domain
- After several hours, Kerberos authentication starts failing (time skew >5 minutes)

**Group Policy editing:**

- GPO editing works but shows warning about multiple editors
- Changes may conflict if multiple admins edit simultaneously
- Normally PDC Emulator is preferred DC for GPO edits

**Account lockout issues:**

- Failed login attempts not centrally tracked
- Account lockout policy may not trigger consistently
- Multiple failed logins on different DCs don't aggregate

**Why it failed:**

- PDC Emulator is master for time hierarchy in domain
- PDC Emulator receives urgent password updates
- PDC Emulator tracks account lockouts
- PDC Emulator is preferred for GPO modifications
- Multiple critical functions concentrated in one role

**Real-world impact:**

- **Time sync failures** → Kerberos breaks (within hours)
- **Password change delays** → User confusion, helpdesk calls
- **Account lockout failures** → Security risk (brute force attacks not detected)
- **GPO conflicts** → Potential policy corruption
- **NT4 client failures** → Legacy systems cannot authenticate
- **High severity** - immediate user-facing impact

**Resolution:** PDC Emulator should be first role to restore/transfer in emergency.

---

### Scenario 5: Infrastructure Master Failure

**Objective:** Observe impact when Infrastructure Master is unavailable

**Note:** This scenario **requires multi-domain forest** to observe real impact.

#### Actions

**1. Verify DC01 still off** (from previous tests)

**2. (If single domain) Simulate scenario:**

Since we have single domain (stu06.lab.ephec.local), Infrastructure Master impact is minimal:

```powershell
# Check if all DCs are Global Catalogs
Get-ADDomainController -Filter * | Select-Object Name, IsGlobalCatalog

# If all are True, Infrastructure Master does nothing
```

**In our lab:** Both DC01 and DC02 are Global Catalogs → Infrastructure Master not needed.

**3. (For documentation) Multi-domain scenario:**

**If we had second domain:**

Example: `sales.stu06.lab.ephec.local` child domain

1. Create user in Domain A: `john.doe@stu06.lab.ephec.local`
2. Add john.doe to group in Domain B: `SalesTeam@sales.stu06.lab.ephec.local`
3. Shut down Infrastructure Master in Domain B
4. Rename john.doe to jane.doe in Domain A
5. Check group membership display in Domain B:
   - Shows outdated name "john.doe" (should be "jane.doe")

#### Observations

**What we saw (in multi-domain scenario):**

- Group membership shows SID instead of friendly name
- Cross-domain user names not updated
- Display: `S-1-5-21-....-1234` instead of "Jane Doe"

![Phantom object issue](image.png)  
*Figure 22 - Phantom object not updated*

**Why it failed:**

- Infrastructure Master queries Global Catalog for cross-domain references
- Updates "phantom objects" (references to objects in other domains)
- Without Infrastructure Master, phantoms become stale
- Name/attribute changes in other domains not reflected
- Security works (SIDs still valid) but display confusing

**Real-world impact:**

- **Cross-domain group memberships** show outdated info
- **Display names incorrect** in multi-domain forests
- **Security still works** (SIDs unchanged)
- **Only affects multi-domain environments**
- **Low to Medium severity** - gradual degradation

**Important:** If all DCs are Global Catalogs, Infrastructure Master does nothing (not needed).

**Resolution:** Power on DC01 or transfer Infrastructure Master role.

---

### Power On DC01 for Next Section

**Before continuing to role transfer section:**

```powershell
# Start DC01-STU06 from hypervisor or
# If locally accessible:
Start-Computer -ComputerName DC01-STU06
```

**Wait for DC01 to fully boot and verify replication:**

```powershell
# On DC02
repadmin /syncall /AdeP

# Verify both DCs online
Get-ADDomainController -Filter * | Select-Object Name, IPv4Address, OperationMasterRoles
```

---

## 4. FSMO Role Transfer Procedure

**Role Transfer vs Role Seizure:**

| Operation | Use When | Method | Risk |
|-----------|----------|--------|------|
| **Transfer** | Source DC online and healthy | Graceful, coordinated | None |
| **Seizure** | Source DC permanently offline | Forced, unilateral | Medium (if source returns) |

**This section covers TRANSFER (controlled, planned operation).**

---

### Method 1: PowerShell (Recommended)

**Advantages:**
- Fast and scriptable
- Can transfer multiple roles simultaneously
- Clear output and error messages
- Audit trail in PowerShell logs

#### Transfer Single Role

**Example: Transfer RID Master from DC01 to DC02**

```powershell
# Run on DC02 (target DC)
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02-STU06" `
  -OperationMasterRole RIDMaster
```

**Confirmation prompt:**

```
Do you want to move role 'RIDMaster' to server 'DC02-STU06.stu06.lab.ephec.local'?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "Y"):
```

Type `Y` and press Enter.

**Success message:**

```
Performing the operation "Move-ADDirectoryServerOperationMasterRole" 
on target "DC02-STU06.stu06.lab.ephec.local".
```

![PowerShell role transfer](image.png)  
*Figure 23 - Transferring RID Master via PowerShell*

---

#### Transfer Multiple Roles Simultaneously

**Example: Transfer RID Master and PDC Emulator to DC02**

```powershell
# Transfer two domain-wide roles at once
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02-STU06" `
  -OperationMasterRole RIDMaster, PDCEmulator
```

**For all 5 roles at once:**

```powershell
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02-STU06" `
  -OperationMasterRole SchemaMaster, DomainNamingMaster, RIDMaster, PDCEmulator, InfrastructureMaster
```

---

#### Verify Role Transfer

```powershell
# Check new role holders
$forest = Get-ADForest
$domain = Get-ADDomain

Write-Host "Current FSMO Role Holders:" -ForegroundColor Green
Write-Host "Schema Master: $($forest.SchemaMaster)"
Write-Host "Domain Naming Master: $($forest.DomainNamingMaster)"
Write-Host "RID Master: $($domain.RIDMaster)"
Write-Host "PDC Emulator: $($domain.PDCEmulator)"
Write-Host "Infrastructure Master: $($domain.InfrastructureMaster)"
```

**Alternative verification:**

```cmd
netdom query fsmo
```

![Verify transferred roles](image.png)  
*Figure 24 - Verifying role transfer success*

---

### Method 2: GUI (Active Directory Users and Computers)

**For domain-wide roles: RID Master, PDC Emulator, Infrastructure Master**

#### Step-by-Step GUI Transfer

**1. Open ADUC on target DC (DC02):**

```
Tools > Active Directory Users and Computers
```

**2. Connect to target DC:**

- Right-click domain name > **Change Domain Controller**
- Select **DC02-STU06**
- Click **OK**

![Connect to target DC](image.png)  
*Figure 25 - Connecting ADUC to target DC*

**3. Open Operations Masters dialog:**

- Right-click domain name > **Operations Masters**

**4. Transfer role:**

- Select tab: **RID**, **PDC**, or **Infrastructure**
- Click **Change** button
- Confirm operation

![GUI role transfer](image.png)  
*Figure 26 - Transferring role via GUI*

**Success message:**

```
"The FSMO role was transferred successfully."
```

**5. Verify in each tab:**

Current operations master should now show: `DC02-STU06.stu06.lab.ephec.local`

---

### Method 3: Command Line (ntdsutil)

**Legacy method (still works but PowerShell preferred):**

```cmd
ntdsutil
roles
connections
connect to server DC02-STU06
quit
transfer rid master
quit
quit
```

**For each role:**
- `transfer schema master`
- `transfer naming master`
- `transfer rid master`
- `transfer pdc`
- `transfer infrastructure master`

![ntdsutil role transfer](image.png)  
*Figure 27 - Transferring roles via ntdsutil*

---

### Lab Exercise: Transfer Two Roles

**As per lab requirements, transfer 2 roles from DC01 to DC02:**

**Recommended choices:**
1. **RID Master** (medium criticality, good learning experience)
2. **Infrastructure Master** (low criticality, safe to move)

**Keep on DC01:**
- Schema Master (forest-wide, rarely needed)
- Domain Naming Master (forest-wide, rarely needed)
- PDC Emulator (high criticality, keep on most reliable DC)

#### Execution

**On DC02-STU06:**

```powershell
# Transfer RID Master and Infrastructure Master
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02-STU06" `
  -OperationMasterRole RIDMaster, InfrastructureMaster

# Type A (Yes to All) when prompted

# Verify transfer
netdom query fsmo
```

**Expected output after transfer:**

```
Schema master               DC01-STU06.stu06.lab.ephec.local
Domain naming master        DC01-STU06.stu06.lab.ephec.local
PDC                         DC01-STU06.stu06.lab.ephec.local
RID pool manager            DC02-STU06.stu06.lab.ephec.local  ← Transferred
Infrastructure master       DC02-STU06.stu06.lab.ephec.local  ← Transferred
```

![Final role distribution](image.png)  
*Figure 28 - Role distribution after transfer*

---

### Post-Transfer Validation

**Verify operations work correctly:**

**1. Test RID Master (on DC02):**

```powershell
# Create test user (should receive RID from DC02's pool)
New-ADUser -Name "test-ridmaster" -SamAccountName "test-ridmaster" -Enabled $false

# Verify user SID
Get-ADUser test-ridmaster | Select-Object Name, SID
```

**2. Test replication:**

```powershell
# Force replication
repadmin /syncall /AdeP

# Check replication health
repadmin /showrepl
```

**3. Monitor Event Logs:**

```powershell
# Check for FSMO-related events
Get-EventLog -LogName "Directory Service" -Newest 20 | 
  Where-Object {$_.EventID -eq 1966 -or $_.EventID -eq 1965}

# EventID 1966 = Role transfer initiated
# EventID 1965 = Role transfer completed
```

---

## 5. FSMO Role Seizure (Disaster Recovery)

**CRITICAL WARNING:**

Role seizure is a **forced, destructive operation** used only when:
- Source DC permanently failed (hardware failure, corruption)
- Source DC will NEVER come back online
- Immediate recovery required

**Consequences:**
- Source DC becomes "tombstoned" (must NEVER be brought back online)
- If source DC returns, it causes USN rollback → database corruption
- If you seize a role, source DC must be:
  - Completely reinstalled (clean OS)
  - Or permanently decommissioned (destroyed)

---

### When to Seize vs Transfer

| Scenario | Action | Command |
|----------|--------|---------|
| Source DC healthy and online | **Transfer** | `Move-ADDirectoryServerOperationMasterRole` |
| Source DC temporarily offline (will return) | **Wait** | Wait for DC to come back online, then transfer |
| Source DC permanently dead | **Seize** | `Move-ADDirectoryServerOperationMasterRole -Force` |

---

### Seizure Procedure

**Prerequisites:**
- Confirm source DC will NEVER return
- Have backup of AD database
- Document current state

**PowerShell seizure command:**

```powershell
# WARNING: Only use if DC01 is permanently offline!

# Seize RID Master to DC02 (example)
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02-STU06" `
  -OperationMasterRole RIDMaster `
  -Force

# -Force flag = SEIZURE (not graceful transfer)
```

**Seize all 5 roles at once:**

```powershell
# In catastrophic scenario (DC01 permanently lost)
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02-STU06" `
  -OperationMasterRole SchemaMaster, DomainNamingMaster, RIDMaster, PDCEmulator, InfrastructureMaster `
  -Force
```

---

### Post-Seizure Cleanup

**CRITICAL: Remove dead DC from Active Directory:**

```powershell
# On surviving DC (DC02)

# 1. Remove DC object metadata
$deadDC = "DC01-STU06"

# 2. Remove from Sites and Services
Remove-ADObject -Identity "CN=$deadDC,CN=Servers,CN=Default-First-Site-Name,CN=Sites,CN=Configuration,DC=stu06,DC=lab,DC=ephec,DC=local" -Recursive

# 3. Remove DNS records
Remove-DnsServerResourceRecord -ZoneName "stu06.lab.ephec.local" -Name "DC01-STU06" -RRType A

# 4. Force replication of metadata cleanup
repadmin /syncall /AdeP
```

**Manual cleanup via ntdsutil:**

```cmd
ntdsutil
metadata cleanup
connections
connect to server DC02-STU06
quit
select operation target
list sites
select site 0
list servers in site
select server 0  (DC01-STU06)
quit
remove selected server
```

---

### DO NOT DO IN LAB

**For lab purposes:** We will NOT perform actual role seizure (destructive).

**Instead:** Document the procedure theoretically.

**Lab exercise:** Transfer roles back to DC01 if needed:

```powershell
# Transfer back to DC01
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC01-STU06" `
  -OperationMasterRole RIDMaster, InfrastructureMaster
```

---

## 6. Validation

### Validation Checklist

| Test | Expected Result | Status |
|------|----------------|--------|
| Two DCs operational | DC01 and DC02 online and replicating | [ ] |
| FSMO roles identified | All 5 roles documented | [ ] |
| Schema Master failure | Cannot modify schema | [ ] |
| Domain Naming Master failure | Cannot add domains | [ ] |
| RID Master failure | Cannot create objects after pool exhaustion | [ ] |
| PDC Emulator failure | Password delays, time sync issues | [ ] |
| Infrastructure Master failure | Cross-domain references stale | [ ] |
| Role transfer performed | 2 roles moved to DC02 | [ ] |
| Transfer verified | netdom/PowerShell confirms new holders | [ ] |
| Seizure procedure documented | Understand -Force flag usage | [ ] |

---

### Final Role Distribution

**Document your final FSMO layout:**

```powershell
# Run on any DC
netdom query fsmo
```

**Expected result after lab:**

| FSMO Role | Current Holder | Note |
|-----------|---------------|------|
| Schema Master | DC01-STU06 | Forest-wide |
| Domain Naming Master | DC01-STU06 | Forest-wide |
| RID Master | DC02-STU06 | Transferred |
| PDC Emulator | DC01-STU06 | Keep on primary DC |
| Infrastructure Master | DC02-STU06 | Transferred |

---

### Test Transferred Roles

**Verify RID Master on DC02:**

```powershell
# Create 5 test users on DC02
1..5 | ForEach-Object {
    New-ADUser -Name "test-rid-$_" -SamAccountName "test-rid-$_" -Enabled $false
}

# Verify users created successfully
Get-ADUser -Filter "Name -like 'test-rid-*'" | Select-Object Name, SID
```

All users should have unique SIDs (RID Master working correctly).

**Verify Infrastructure Master on DC02:**

```powershell
# Check Infrastructure Master role
Get-ADDomain | Select-Object InfrastructureMaster

# Should show: DC02-STU06.stu06.lab.ephec.local
```

---

## 7. Troubleshooting

### Problem 1: Role Transfer Fails

**Symptoms:**
- Error: "The requested FSMO operation failed. The current FSMO holder could not be contacted."

**Causes:**
- Source DC offline or unreachable
- Replication issues
- DNS problems
- Firewall blocking

**Solutions:**

```powershell
# 1. Verify source DC online
Test-Connection -ComputerName DC01-STU06

# 2. Check replication status
repadmin /showrepl DC01-STU06

# 3. Force replication
repadmin /syncall /AdeP

# 4. Verify DNS resolution
nslookup DC01-STU06.stu06.lab.ephec.local

# 5. Check LDAP connectivity
nltest /dsgetdc:stu06.lab.ephec.local /server:DC01-STU06

# 6. If source permanently offline, use -Force (seizure)
Move-ADDirectoryServerOperationMasterRole -Identity "DC02-STU06" -OperationMasterRole RIDMaster -Force
```

---

### Problem 2: Cannot Create Users After RID Master Transfer

**Symptoms:**
- Error: "The directory service was unable to allocate a relative identifier."
- New users cannot be created on any DC

**Causes:**
- RID pool exhausted but new master not distributing RIDs
- Replication incomplete after transfer

**Solutions:**

```powershell
# 1. Verify RID Master current holder
Get-ADDomain | Select-Object RIDMaster

# 2. Check RID pool status
dcdiag /test:ridmanager /v

# 3. Force RID pool refresh
# On DC that cannot create users:
repadmin /showattr fsmoRoleOwner:"cn=rid manager$,cn=system,DC=stu06,DC=lab,DC=ephec,DC=local"

# 4. Request new RID pool
# This happens automatically on next user creation attempt
# Or force it:
Get-ADDomainController | ForEach-Object {
    Invoke-Command -ComputerName $_.HostName -ScriptBlock {
        & nltest /dsgetdc:$env:USERDNSDOMAIN /force
    }
}

# 5. Restart Active Directory Domain Services
Restart-Service NTDS
```

---

### Problem 3: Time Sync Issues After PDC Emulator Transfer

**Symptoms:**
- Clients showing wrong time
- Kerberos authentication failures
- Event ID 36 (time skew warnings)

**Causes:**
- New PDC Emulator not configured as time source
- External time source not configured

**Solutions:**

```powershell
# On new PDC Emulator (e.g., DC02-STU06)

# 1. Configure as reliable time server
w32tm /config /manualpeerlist:"time.windows.com,0x9" /syncfromflags:manual /reliable:yes /update

# 2. Restart Windows Time service
Restart-Service W32Time

# 3. Force time sync
w32tm /resync /rediscover

# 4. Verify configuration
w32tm /query /configuration
w32tm /query /status

# 5. On clients, force re-sync with domain
w32tm /resync /force
```

---

### Problem 4: Schema Modifications Fail After Transfer

**Symptoms:**
- Schema extensions fail even after Schema Master transferred
- ADSI Edit cannot modify schema

**Causes:**
- Schema console still pointed at old Schema Master
- Schema cache not refreshed

**Solutions:**

```powershell
# 1. Verify Schema Master current holder
Get-ADForest | Select-Object SchemaMaster

# 2. Re-register schema snap-in
regsvr32 schmmgmt.dll

# 3. Refresh schema console
# Close and reopen MMC with schema snap-in
# Ensure "Change Schema Master" points to correct DC

# 4. Force schema cache refresh
# On Schema Master DC:
Restart-Service NTDS

# 5. Verify schema version
Get-ADObject (Get-ADRootDSE).schemaNamingContext -Property objectVersion

# 6. Test schema modification
# Create test attribute to verify
```

---

### Problem 5: Seized Role Still Shows Old DC

**Symptoms:**
- After seizure, role still shows old (dead) DC
- Operations using that role fail

**Causes:**
- Metadata cleanup incomplete
- DNS records not updated
- Replication issues

**Solutions:**

```powershell
# 1. Verify role holder
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster
Get-ADDomain | Select-Object RIDMaster, PDCEmulator, InfrastructureMaster

# 2. Re-seize role if still showing old DC
Move-ADDirectoryServerOperationMasterRole -Identity "DC02-STU06" -OperationMasterRole RIDMaster -Force

# 3. Clean metadata of dead DC
# Use ntdsutil metadata cleanup (shown in Section 5)

# 4. Remove DNS records of dead DC
Remove-DnsServerResourceRecord -ZoneName "stu06.lab.ephec.local" -Name "DC01-STU06" -RRType A -Force

# 5. Force AD replication
repadmin /syncall /AdeP

# 6. Restart all DCs
# This forces cache refresh
```

---

### Problem 6: "The directory service is busy" Error

**Symptoms:**
- Role transfer fails with busy error
- Operations on DC slow or unresponsive

**Causes:**
- Heavy replication traffic
- Garbage collection running
- Defragmentation in progress
- Insufficient resources

**Solutions:**

```powershell
# 1. Check DC performance
Get-Counter '\Processor(_Total)\% Processor Time'
Get-Counter '\Memory\Available MBytes'
Get-Counter '\PhysicalDisk(_Total)\% Disk Time'

# 2. Wait for background operations to complete
# Check Active Directory event logs
Get-EventLog -LogName "Directory Service" -Newest 50

# 3. Verify replication queue
repadmin /queue

# 4. If queue large, wait or force sync
repadmin /syncall /AdeP

# 5. Retry role transfer after wait period

# 6. As last resort, restart DC
Restart-Service NTDS
```
