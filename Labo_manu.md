# Procédures Active Directory & Réseau
## Guide complet pour l'examen

---

# 📋 Table des matières

1. [Ajouter un VLAN](#1-ajouter-un-vlan)
2. [Modifier une règle GPO](#2-modifier-une-règle-gpo)
3. [Transférer un rôle FSMO](#3-transférer-un-rôle-fsmo)
4. [Ajouter un DC dans Active Directory](#4-ajouter-un-dc-dans-active-directory)
5. [Changer le RID Master](#5-changer-le-rid-master)
6. [Changer le PDC Master](#6-changer-le-pdc-master)
7. [Changer la politique des mots de passe](#7-changer-la-politique-des-mots-de-passe)

---

# 1. Ajouter un VLAN

## 📡 Qu'est-ce qu'un VLAN?

**VLAN** (Virtual Local Area Network) = Réseau local virtuel qui segmente un réseau physique en plusieurs réseaux logiques isolés.

## 🎯 Pourquoi créer des VLANs?

- ✅ **Sécurité**: Isoler différents départements
- ✅ **Performance**: Réduire le domaine de broadcast
- ✅ **Organisation**: Séparer par fonction (Administration, Invités, Serveurs)
- ✅ **Flexibilité**: Regrouper des utilisateurs géographiquement dispersés

## 🔧 Procédure sur Switch Cisco

### Étape 1: Se connecter au switch

```cisco
# Via console ou SSH
enable
configure terminal
```

### Étape 2: Créer le VLAN

```cisco
# Créer VLAN 10 pour la Comptabilité
vlan 10
name COMPTABILITE
exit

# Créer VLAN 20 pour les Serveurs
vlan 20
name SERVEURS
exit

# Créer VLAN 30 pour les Invités
vlan 30
name INVITES
exit
```

### Étape 3: Assigner des ports au VLAN (Access)

```cisco
# Port Fa0/1 en mode access VLAN 10
interface fastethernet 0/1
switchport mode access
switchport access vlan 10
exit

# Assigner plusieurs ports en même temps
interface range fastethernet 0/2-10
switchport mode access
switchport access vlan 10
exit
```

### Étape 4: Configurer un port Trunk (pour relier switches)

```cisco
# Port Gi0/1 en mode trunk (passe tous les VLANs)
interface gigabitethernet 0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30
switchport trunk native vlan 1
exit
```

### Étape 5: Sauvegarder la configuration

```cisco
end
write memory
# ou
copy running-config startup-config
```

## 🔍 Commandes de vérification

```cisco
# Voir tous les VLANs
show vlan brief

# Voir la config d'une interface
show interface fastethernet 0/1 switchport

# Voir les ports trunk
show interfaces trunk

# Voir la configuration complète
show running-config
```

## 📊 Exemple de plan VLAN

| VLAN ID | Nom | Subnet | Usage |
|---------|-----|--------|-------|
| 1 | NATIVE (défaut) | 192.168.1.0/24 | Management |
| 10 | COMPTABILITE | 192.168.10.0/24 | Département Comptabilité |
| 20 | SERVEURS | 192.168.20.0/24 | Infrastructure serveurs |
| 30 | INVITES | 192.168.30.0/24 | Wi-Fi invités |

## 🏗️ Architecture VLAN

```
┌─────────────────────────────────────────┐
│           Switch Core (Trunk)           │
│  Gi0/1 - Trunk (VLANs 10,20,30)        │
└──────────────┬──────────────────────────┘
               │
     ┌─────────┴─────────┐
     │                   │
┌────▼────┐         ┌────▼────┐
│ Switch1 │         │ Switch2 │
│ Access  │         │ Access  │
└─────────┘         └─────────┘
    │                   │
Fa0/1-10            Fa0/1-10
VLAN 10             VLAN 20
```

---

# 2. Modifier une règle GPO

## 🎯 Qu'est-ce qu'une GPO?

**GPO** (Group Policy Object) = Stratégie de groupe qui permet de configurer et contrôler de manière centralisée des centaines d'ordinateurs et d'utilisateurs dans Active Directory.

## 📋 Méthode 1: Interface graphique (GPMC)

### Étapes pour modifier une GPO existante:

1. Ouvrir **Server Manager** → **Tools** → **Group Policy Management**
2. Naviguer: `Forest → Domains → votre-domaine → Group Policy Objects`
3. **Clic droit** sur la GPO à modifier → **Edit**
4. L'éditeur de stratégie de groupe s'ouvre
5. Naviguer vers le paramètre à modifier:
   - **Computer Configuration** ou **User Configuration**
   - **Policies** ou **Preferences**
   - Chercher le paramètre voulu
6. **Double-clic** sur le paramètre
7. Sélectionner **"Enabled"**, **"Disabled"** ou **"Not Configured"**
8. Configurer les options si nécessaire
9. Cliquer sur **OK**
10. Fermer l'éditeur
11. Sur le client: `gpupdate /force`

## 📋 Méthode 2: PowerShell

```powershell
# Exemple: Modifier le paramètre de mot de passe
Set-ADDefaultDomainPasswordPolicy -Identity bombadil.local `
  -MinPasswordLength 12 `
  -ComplexityEnabled $true `
  -MaxPasswordAge "90.00:00:00"

# Forcer l'application sur un client
Invoke-GPUpdate -Computer "PC-CLIENT01" -Force
```

## 📝 Exemples de modifications courantes

### Exemple 1: Changer la durée de verrouillage

**Chemin:**
```
Computer Configuration
→ Policies
  → Windows Settings
    → Security Settings
      → Account Policies
        → Account Lockout Policy
```

**Paramètres:**
- **Account lockout duration**: 30 minutes
- **Account lockout threshold**: 5 invalid attempts
- **Reset account lockout counter after**: 30 minutes

### Exemple 2: Ajouter un lecteur réseau

**Chemin:**
```
User Configuration
→ Preferences
  → Windows Settings
    → Drive Maps
```

**Configuration:**
1. Clic droit → **New** → **Mapped Drive**
2. **Action**: Create (ou Update)
3. **Location**: `\\serveur\partage`
4. **Drive Letter**: Z:
5. **Label as**: Dossier Partagé
6. **Reconnect**: ✓ Checked
7. **OK**

### Exemple 3: Bloquer l'accès au Panneau de configuration

**Chemin:**
```
User Configuration
→ Policies
  → Administrative Templates
    → Control Panel
```

**Paramètre:**
- Double-clic sur **"Prohibit access to Control Panel and PC settings"**
- Sélectionner **"Enabled"**
- **OK**

### Exemple 4: Configurer la complexité des mots de passe

**Chemin:**
```
Computer Configuration
→ Policies
  → Windows Settings
    → Security Settings
      → Account Policies
        → Password Policy
```

**Paramètres recommandés:**
- **Minimum password length**: 12 characters
- **Password must meet complexity requirements**: Enabled
- **Maximum password age**: 90 days
- **Minimum password age**: 1 day
- **Enforce password history**: 24 passwords

## 🔍 Vérifier l'application de la GPO

```cmd
# Sur le client Windows
gpupdate /force
gpresult /r
gpresult /h C:\rapport-gpo.html

# Voir les logs d'erreur GPO
eventvwr.msc
→ Applications and Services Logs
  → Microsoft → Windows → GroupPolicy → Operational
```

## 💡 Bonnes pratiques

- ✅ Toujours tester les GPO sur une OU de test avant production
- ✅ Documenter chaque GPO (nom explicite + description)
- ✅ Éviter de multiplier les GPO inutilement
- ✅ Utiliser le filtrage de sécurité pour cibler précisément
- ✅ Sauvegarder les GPO régulièrement: `Backup-GPO -All -Path C:\Backup-GPO\`

---

# 3. Transférer un rôle FSMO

## 🎯 Les 5 rôles FSMO

| Rôle | Portée | Criticité | Fonction |
|------|--------|-----------|----------|
| **PDC Emulator** ⭐ | Domaine | 🔴 CRITIQUE | Temps, passwords, GPO |
| **RID Master** | Domaine | 🟡 Moyen | Attribution des RID |
| **Infrastructure Master** | Domaine | 🟢 Faible | Références inter-domaines |
| **Schema Master** | Forêt | 🟡 Moyen | Modifications du schéma |
| **Domain Naming Master** | Forêt | 🟡 Moyen | Ajout/suppression domaines |

## 📋 Méthode 1: Interface graphique

### Pour PDC, RID, Infrastructure Master:

1. Ouvrir **"Active Directory Users and Computers"**
2. **Clic droit** sur le domaine → **"Operations Masters..."**
3. Sélectionner l'onglet correspondant (**PDC**, **RID** ou **Infrastructure**)
4. Vérifier le DC actuel
5. Cliquer sur **"Change..."**
6. Confirmer le transfert
7. Cliquer sur **"Close"**

### Pour Schema Master:

1. Enregistrer le snap-in: `regsvr32 schmmgmt.dll`
2. Ouvrir **MMC** (Win+R → mmc)
3. **File** → **Add/Remove Snap-in** → **Active Directory Schema**
4. Clic droit sur **"Active Directory Schema"** → **"Change Active Directory Domain Controller..."**
5. Sélectionner le DC cible
6. Clic droit sur **"Active Directory Schema"** → **"Operations Master..."**
7. Cliquer sur **"Change"**

### Pour Domain Naming Master:

1. Ouvrir **"Active Directory Domains and Trusts"**
2. **Clic droit** sur racine → **"Operations Master..."**
3. Cliquer sur **"Change..."**
4. Confirmer

## 📋 Méthode 2: PowerShell (Recommandé)

### Transférer UN rôle spécifique:

```powershell
# Transférer le PDC Emulator vers DC02
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole PDCEmulator

# Transférer le RID Master
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole RIDMaster

# Transférer Infrastructure Master
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole InfrastructureMaster

# Transférer Schema Master
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole SchemaMaster

# Transférer Domain Naming Master
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole DomainNamingMaster
```

### Transférer TOUS les rôles en une fois:

```powershell
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole SchemaMaster, DomainNamingMaster, `
    PDCEmulator, RIDMaster, InfrastructureMaster
```

## 🔍 Vérifier les rôles FSMO

```powershell
# Méthode 1: netdom (la plus rapide)
netdom query fsmo

# Résultat attendu:
# Schema master               DC02.bombadil.local
# Domain naming master        DC02.bombadil.local
# PDC                         DC02.bombadil.local
# RID pool manager            DC02.bombadil.local
# Infrastructure master       DC02.bombadil.local

# Méthode 2: PowerShell
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster
Get-ADDomain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster

# Méthode 3: dsquery
dsquery server -hasfsmo pdc
dsquery server -hasfsmo rid
dsquery server -hasfsmo infrastructure
dsquery server -hasfsmo schema
dsquery server -hasfsmo name
```

## ⚠️ Saisie forcée (DC source en panne)

**ATTENTION:** À utiliser UNIQUEMENT si le DC source est définitivement hors service! Opération **IRRÉVERSIBLE!**

### PowerShell - FORCE le transfert:

```powershell
# Forcer le transfert du PDC Emulator
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole PDCEmulator `
  -Force

# Forcer tous les rôles
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole SchemaMaster, DomainNamingMaster, `
    PDCEmulator, RIDMaster, InfrastructureMaster `
  -Force
```

### Méthode ntdsutil (classique):

```cmd
ntdsutil
roles
connections
connect to server DC02
quit
seize pdc
seize rid
seize infrastructure
seize schema
seize naming
quit
quit
```

## ✅ Actions après saisie forcée

1. **Nettoyer les métadonnées** de l'ancien DC
2. **Vérifier la réplication**: `repadmin /replsummary`
3. **Tester les services**: `dcdiag /v`
4. **Supprimer les enregistrements DNS** de l'ancien DC
5. **Documenter** le changement

---

# 4. Ajouter un DC dans Active Directory

## 🎯 Prérequis

- ✅ Serveur Windows Server 2016/2019/2022
- ✅ Adresse IP statique configurée
- ✅ DNS pointant vers le DC existant
- ✅ Membre du domaine (ou sera joint pendant la promotion)
- ✅ Compte avec droits Domain Admins ou Enterprise Admins

## 📋 Méthode 1: Server Manager (Interface graphique)

### Phase 1: Installation du rôle AD DS

1. Se connecter au nouveau serveur
2. Ouvrir **Server Manager**
3. Cliquer sur **"Manage"** → **"Add Roles and Features"**
4. **Next** → **Role-based or feature-based installation** → **Next**
5. Sélectionner le serveur local → **Next**
6. Cocher **"Active Directory Domain Services"**
7. Cliquer sur **"Add Features"** quand demandé
8. **Next** → **Next** → **Next** → **Install**
9. Attendre la fin de l'installation

### Phase 2: Promotion en contrôleur de domaine

1. Cliquer sur le **drapeau jaune** dans Server Manager
2. Cliquer sur **"Promote this server to a domain controller"**
3. Sélectionner **"Add a domain controller to an existing domain"**
4. **Domain**: `bombadil.local` (votre domaine)
5. **Credentials**: Cliquer sur **"Change..."** et entrer un compte Domain Admin
6. **Next**

### Phase 3: Options du contrôleur de domaine

7. **Cocher** les options:
   - ✅ **Domain Name System (DNS) server**
   - ✅ **Global Catalog (GC)**
   - ❌ **Read-only domain controller (RODC)** (sauf si voulu)
8. **Site name**: `Default-First-Site-Name` (ou votre site)
9. Entrer le **mot de passe DSRM** (Directory Services Restore Mode)
10. **Next**

### Phase 4: Finalisation

11. **DNS Options**: Next (warning DNS normal, ignorer)
12. **Additional Options**: Le DC de réplication s'affiche → **Next**
13. **Paths**: Laisser par défaut → **Next**
14. **Review Options**: Vérifier → **Next**
15. **Prerequisites Check**: Attendre la vérification
    - Ignorer les warnings mineurs (DNS delegation, crypto)
    - Si tout est vert ou avec warnings acceptables → **Install**
16. Le serveur va **redémarrer automatiquement**
17. Après redémarrage: **Nouveau DC opérationnel!** ✅

## 📋 Méthode 2: PowerShell (Plus rapide)

### Étape 1: Installer le rôle AD DS

```powershell
# Sur le nouveau serveur
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

### Étape 2: Promouvoir en DC

```powershell
# Préparer les credentials
$credential = Get-Credential -Message "Entrer Domain Admin"

# Promouvoir le serveur
Install-ADDSDomainController `
  -DomainName "bombadil.local" `
  -Credential $credential `
  -InstallDns:$true `
  -SiteName "Default-First-Site-Name" `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force) `
  -Force

# Le serveur redémarre automatiquement
```

## 🔍 Vérifications après ajout du DC

```powershell
# Sur le nouveau DC

# 1. Vérifier que le service AD DS est actif
Get-Service NTDS

# 2. Vérifier la réplication AD
repadmin /replsummary

# 3. Voir tous les DCs du domaine
Get-ADDomainController -Filter * | Select-Object Name, IPv4Address, OperatingSystem

# 4. Tester la connectivité entre DCs
dcdiag /v

# 5. Vérifier les enregistrements DNS
nslookup -type=SRV _ldap._tcp.dc._msdcs.bombadil.local

# 6. Voir les sites AD
Get-ADReplicationSite -Filter *

# 7. Tester l'authentification
nltest /dsgetdc:bombadil.local
```

## ✅ Points de vérification

- ✅ Le nouveau DC apparaît dans **"Active Directory Sites and Services"**
- ✅ Le nouveau DC apparaît dans **"Active Directory Users and Computers"**
- ✅ Le service **DNS** contient les enregistrements du nouveau DC
- ✅ La **réplication** fonctionne: `repadmin /replsummary` (délais < 30 min)
- ✅ Les utilisateurs peuvent **s'authentifier** sur le nouveau DC

## 🏗️ Architecture après ajout

```
┌─────────────────────────────────────┐
│         DOMAINE: bombadil.local     │
├─────────────────────────────────────┤
│                                     │
│  DC01 (Existant)                    │
│  - PDC Emulator                     │
│  - RID Master                       │
│  - Infrastructure Master            │
│  - Schema Master                    │
│  - Domain Naming Master             │
│                                     │
│  DC02 (Nouveau) ✨                   │
│  - DNS Server                       │
│  - Global Catalog                   │
│  - Réplication active               │
│                                     │
└─────────────────────────────────────┘
```

---

# 5. Changer le RID Master

## 🎯 C'est quoi le RID Master?

**RID Master** = Rôle FSMO qui distribue des pools de RID (Relative Identifier) aux contrôleurs de domaine.

**Explication:**
- Chaque objet AD (user, group, computer) a un **SID unique**
- **SID** = Domain SID + RID
- Exemple: `S-1-5-21-1234567890-1234567890-1234567890-1001`
  - `S-1-5-21-1234567890-1234567890-1234567890` = Domain SID
  - `1001` = RID

**Fonctionnement:**
```
Le RID Master distribue des "packs" de RID à chaque DC:
- DC1 reçoit: RID 1000-1499
- DC2 reçoit: RID 1500-1999
- DC3 reçoit: RID 2000-2499

Quand un DC crée un objet, il utilise un RID de son pool.
Quand le pool est presque vide, le DC demande un nouveau pack au RID Master.
```

## 📋 Méthode 1: Interface graphique

### Étapes:

1. Ouvrir **"Active Directory Users and Computers"**
2. **Clic droit** sur le domaine (ex: `bombadil.local`)
3. Sélectionner **"Operations Masters..."**
4. Aller dans l'onglet **"RID"**
5. Le DC actuel est affiché: `The RID operations master is: DC01.bombadil.local`
6. Pour changer: Cliquer sur **"Change..."**
7. Une boîte de dialogue demande confirmation:
   ```
   Are you sure you want to transfer the operations master role?
   ```
8. Cliquer sur **"Yes"**
9. Message de succès: `The RID operations master was successfully transferred`
10. Cliquer sur **"OK"**
11. Fermer la fenêtre

## 📋 Méthode 2: PowerShell (Recommandé)

### Transfert normal (DC source opérationnel):

```powershell
# Transférer le RID Master vers DC02
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole RIDMaster

# Le système demande confirmation:
# Confirm
# Are you sure you want to perform this action?
# Performing operation "Move-ADDirectoryServerOperationMasterRole"
# on Target "DC02".
# [Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help
# (default is "Y"):

# Taper Y pour accepter
```

### Saisie forcée (DC source en panne):

```powershell
# ⚠️ ATTENTION: Seulement si DC source définitivement HS!
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole RIDMaster `
  -Force

# Pas de confirmation demandée avec -Force
# Opération IRRÉVERSIBLE!
```

## 🔍 Vérifier le changement

```powershell
# Méthode 1: netdom
netdom query fsmo

# Résultat attendu:
# RID pool manager            DC02.bombadil.local

# Méthode 2: PowerShell
Get-ADDomain | Select-Object RIDMaster

# Résultat:
# RIDMaster
# ---------
# DC02.bombadil.local

# Méthode 3: dsquery
dsquery server -hasfsmo rid

# Résultat:
# "CN=DC02,CN=Servers,CN=Default-First-Site-Name,CN=Sites,CN=Configuration,DC=bombadil,DC=local"
```

## 💡 Quand transférer le RID Master?

- 🔧 **Maintenance planifiée** du DC actuel
- 🔄 **Répartition de charge** des rôles FSMO
- ⚠️ **Panne** du DC actuel (saisie forcée)
- 🏗️ **Décommissionnement** d'un DC

## 🚨 Impact si le RID Master est HS

| Durée | Impact |
|-------|--------|
| **Court terme** (quelques heures) | ❌ Aucun - Les DCs ont des pools RID en réserve |
| **Moyen terme** (quelques jours) | ⚠️ Les DCs épuisent progressivement leurs pools |
| **Long terme** (semaines) | 🔴 CRITIQUE - Impossible de créer de nouveaux objets AD |

---

# 6. Changer le PDC Master

## 🎯 C'est quoi le PDC Master (PDC Emulator)?

**PDC Emulator** = Le rôle FSMO **LE PLUS IMPORTANT** et **LE PLUS ACTIF** dans Active Directory!

### 👑 Responsabilités du PDC Emulator:

1. **🕐 Synchronisation de l'heure du domaine**
   - Source de temps autoritaire pour tout le domaine
   - Tous les ordinateurs synchronisent leur heure avec le PDC
   
2. **🔑 Traitement prioritaire des changements de mots de passe**
   - Quand un utilisateur change son mot de passe, la demande va au PDC
   - Réplication immédiate vers tous les DCs
   
3. **🔒 Gestion des verrouillages de compte**
   - Détecte les tentatives de connexion échouées
   - Applique la politique de verrouillage
   
4. **📜 Traitement des modifications de GPO**
   - Les modifications de GPO sont répliquées depuis le PDC
   
5. **🔄 Compatibilité avec Windows NT**
   - Émule un PDC Windows NT pour les anciens clients

### 🚨 Impact si le PDC est HS:

| Problème | Effet |
|----------|-------|
| **Authentification** | ⚠️ Problèmes de connexion (passwords non synchronisés) |
| **Heure** | ⚠️ Désynchronisation de l'heure du domaine |
| **GPO** | ⚠️ Les GPO ne se mettent pas à jour correctement |
| **Verrouillages** | ⚠️ Comptes verrouillés non détectés rapidement |

**Criticité:** 🔴 **CRITIQUE** - À transférer en PRIORITÉ en cas de problème!

## 📋 Méthode 1: Interface graphique

### Étapes:

1. Ouvrir **"Active Directory Users and Computers"**
2. **Clic droit** sur le domaine (ex: `bombadil.local`)
3. Sélectionner **"Operations Masters..."**
4. Aller dans l'onglet **"PDC"**
5. Le DC actuel est affiché:
   ```
   The operations master is: DC01.bombadil.local
   ```
6. Pour changer: Cliquer sur **"Change..."**
7. Boîte de dialogue:
   ```
   Do you want to transfer the operations master role?
   ```
8. Cliquer sur **"Yes"**
9. Message de succès:
   ```
   The operations master was successfully transferred.
   ```
10. Cliquer sur **"OK"**
11. Fermer la fenêtre

## 📋 Méthode 2: PowerShell (Recommandé)

### Transfert normal (DC source opérationnel):

```powershell
# Transférer le PDC Emulator vers DC02
Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole PDCEmulator

# Confirmation demandée:
# Confirm
# Are you sure you want to perform this action?
# Performing operation "Move-ADDirectoryServerOperationMasterRole"
# on Target "DC02".
# [Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help
# (default is "Y"):

# Taper Y pour accepter
```

### Saisie forcée (DC source en panne):

```powershell
# ⚠️⚠️⚠️ ATTENTION: Opération IRRÉVERSIBLE! ⚠️⚠️⚠️
# Seulement si DC source définitivement hors service

Move-ADDirectoryServerOperationMasterRole `
  -Identity "DC02" `
  -OperationMasterRole PDCEmulator `
  -Force

# Pas de confirmation demandée avec -Force
# Le transfert se fait immédiatement
```

## 🔍 Vérifier le changement

```powershell
# Méthode 1: netdom (la plus rapide)
netdom query fsmo

# Résultat attendu:
# PDC                         DC02.bombadil.local

# Méthode 2: PowerShell
Get-ADDomain | Select-Object PDCEmulator

# Résultat:
# PDCEmulator
# -----------
# DC02.bombadil.local

# Méthode 3: Interface graphique
# Active Directory Users and Computers
# → Operations Masters → Onglet PDC
```

## ⚠️ Actions post-transfert du PDC

```powershell
# 1. Vérifier la synchronisation de l'heure
w32tm /query /status

# 2. Vérifier la réplication AD
repadmin /replsummary

# 3. Tester un changement de mot de passe utilisateur
# (via interface ou PowerShell)

# 4. Forcer l'application des GPO sur un client test
gpupdate /force

# 5. Surveiller les logs d'événements sur le nouveau PDC
Get-EventLog -LogName "Directory Service" -Newest 50

# 6. Vérifier que les clients se synchronisent avec le nouveau PDC
w32tm /query /source
# Devrait retourner: DC02.bombadil.local
```

## 💡 Bonnes pratiques

### Placement du PDC:

- ✅ Mettre sur le DC le **plus puissant** (CPU + RAM)
- ✅ Mettre sur le DC avec la **meilleure connectivité réseau**
- ✅ Mettre sur le DC du **site principal** (si plusieurs sites)
- ✅ **NE PAS** mettre sur un RODC (Read-Only DC)

### Quand transférer le PDC:

- 🔧 **Maintenance planifiée** du DC actuel
- 📈 **Upgrade matériel** - transférer vers un serveur plus puissant
- 🌐 **Réorganisation des sites** - transférer vers le site principal
- ⚠️ **Panne** du DC actuel (saisie forcée)

---

# 7. Changer la politique des mots de passe

## 🎯 Politique par défaut vs Fine-Grained Password Policy

| Type | Caractéristique | Usage |
|------|----------------|-------|
| **Default Domain Policy** | UNE politique pour tout le domaine | Configuration standard |
| **Fine-Grained Password Policy (FGPP)** | Plusieurs politiques selon utilisateurs/groupes | Configuration avancée |

## 📋 Méthode 1: Modifier la politique par défaut (GPO)

### Via Group Policy Management:

1. Ouvrir **"Group Policy Management"**
2. Naviguer: `Forest → Domains → votre-domaine`
3. **Clic droit** sur **"Default Domain Policy"** → **Edit**
4. Dans l'éditeur de GPO:
   ```
   Computer Configuration
   → Policies
     → Windows Settings
       → Security Settings
         → Account Policies
           → Password Policy
   ```
5. **Double-clic** sur chaque paramètre pour le modifier

### Paramètres de politique de mot de passe:

| Paramètre | Valeur recommandée | Description |
|-----------|-------------------|-------------|
| **Enforce password history** | 24 passwords | Empêche réutilisation des anciens MDP |
| **Maximum password age** | 90 days | Expiration du mot de passe |
| **Minimum password age** | 1 day | Temps minimum avant changement |
| **Minimum password length** | 12 characters | Longueur minimale (14+ recommandé) |
| **Password must meet complexity** | Enabled | Majuscule + minuscule + chiffre + symbole |
| **Store passwords using reversible encryption** | Disabled | ⚠️ TOUJOURS Disabled pour sécurité! |

### Politique de verrouillage de compte:

| Paramètre | Valeur recommandée | Description |
|-----------|-------------------|-------------|
| **Account lockout duration** | 30 minutes | Durée du verrouillage |
| **Account lockout threshold** | 5 invalid attempts | Nombre de tentatives échouées |
| **Reset account lockout counter after** | 30 minutes | Réinitialisation du compteur |

6. Après modification:
   - Cliquer sur **OK** pour chaque paramètre
   - Fermer l'éditeur de GPO
   - Sur les clients: `gpupdate /force`
   - Les **nouveaux** mots de passe respecteront la nouvelle politique

## 📋 Méthode 2: PowerShell (Plus rapide)

### Modifier la politique par défaut du domaine:

```powershell
# Configuration complète de la politique de mots de passe
Set-ADDefaultDomainPasswordPolicy -Identity bombadil.local `
  -MinPasswordLength 12 `
  -ComplexityEnabled $true `
  -MaxPasswordAge "90.00:00:00" `
  -MinPasswordAge "1.00:00:00" `
  -PasswordHistoryCount 24 `
  -LockoutDuration "00:30:00" `
  -LockoutThreshold 5 `
  -LockoutObservationWindow "00:30:00"

# Résultat: Changements appliqués immédiatement!
```

### Voir la politique actuelle:

```powershell
Get-ADDefaultDomainPasswordPolicy

# Résultat:
# ComplexityEnabled           : True
# LockoutDuration             : 00:30:00
# LockoutObservationWindow    : 00:30:00
# LockoutThreshold            : 5
# MaxPasswordAge              : 90.00:00:00
# MinPasswordAge              : 1.00:00:00
# MinPasswordLength           : 12
# PasswordHistoryCount        : 24
```

## 📋 Méthode 3: Fine-Grained Password Policy (FGPP)

**Cas d'usage:** Avoir des politiques différentes pour différents groupes d'utilisateurs.

**Exemple:**
- **Admins**: Politique très stricte (MDP 16 caractères, expiration 60 jours)
- **Utilisateurs standard**: Politique normale (MDP 12 caractères, expiration 90 jours)

### Créer une FGPP via PowerShell:

```powershell
# Créer une politique stricte pour les admins
New-ADFineGrainedPasswordPolicy `
  -Name "Politique-Admins-Stricte" `
  -Precedence 10 `
  -MinPasswordLength 16 `
  -ComplexityEnabled $true `
  -MaxPasswordAge "60.00:00:00" `
  -MinPasswordAge "2.00:00:00" `
  -PasswordHistoryCount 30 `
  -LockoutThreshold 3 `
  -LockoutDuration "01:00:00" `
  -LockoutObservationWindow "00:30:00"

# Appliquer au groupe Domain Admins
Add-ADFineGrainedPasswordPolicySubject `
  -Identity "Politique-Admins-Stricte" `
  -Subjects "Domain Admins"

# Créer une politique souple pour les invités
New-ADFineGrainedPasswordPolicy `
  -Name "Politique-Invites" `
  -Precedence 20 `
  -MinPasswordLength 8 `
  -ComplexityEnabled $false `
  -MaxPasswordAge "180.00:00:00" `
  -MinPasswordAge "0.00:00:00" `
  -PasswordHistoryCount 5 `
  -LockoutThreshold 10

# Appliquer au groupe Invités
Add-ADFineGrainedPasswordPolicySubject `
  -Identity "Politique-Invites" `
  -Subjects "Invites"
```

### Créer une FGPP via interface graphique:

1. Ouvrir **"Active Directory Administrative Center"**
2. Naviguer: `domaine → System → Password Settings Container`
3. **Clic droit** dans le volet de droite → **New** → **Password Settings**
4. Remplir les informations:
   - **Name**: `Politique-Admins-Stricte`
   - **Precedence**: `10` (plus petit = prioritaire)
   - **Minimum password length**: `16`
   - **Password must meet complexity requirements**: ✓ Checked
   - **Maximum password age**: `60 days`
   - etc.
5. Section **"Directly Applies To"**:
   - Cliquer sur **"Add..."**
   - Chercher **"Domain Admins"**
   - Cliquer sur **OK**
6. Cliquer sur **OK** pour créer la politique

## 🔍 Vérifier la politique appliquée

```powershell
# Voir la politique par défaut du domaine
Get-ADDefaultDomainPasswordPolicy

# Voir toutes les FGPP
Get-ADFineGrainedPasswordPolicy -Filter *

# Voir quelle politique s'applique à un utilisateur spécifique
Get-ADUserResultantPasswordPolicy -Identity "jdoe"

# Résultat:
# Name                    : Politique-Admins-Stricte
# MinPasswordLength       : 16
# ComplexityEnabled       : True
# MaxPasswordAge          : 60.00:00:00
# ...

# Voir tous les utilisateurs/groupes affectés par une FGPP
Get-ADFineGrainedPasswordPolicySubject -Identity "Politique-Admins-Stricte"
```

## 💡 Ordre de priorité des politiques

Si un utilisateur appartient à plusieurs groupes avec des FGPP différentes:

```
1. La FGPP avec le Precedence le plus PETIT a la priorité
2. Si même precedence: ordre alphabétique
3. Si aucune FGPP: Default Domain Policy s'applique
```

### Exemple:

| Politique | Precedence | Priorité |
|-----------|-----------|----------|
| **Politique-PDG** | 1 | 1ère (la plus stricte) |
| **Politique-Admins** | 10 | 2ème |
| **Politique-Users** | 20 | 3ème |
| **Default Domain Policy** | (N/A) | 4ème (par défaut) |

**Important:** Un utilisateur dans le groupe "Domain Admins" (Precedence 10) ET "Enterprise Admins" (Precedence 5) recevra la politique de "Enterprise Admins" car Precedence 5 < 10.

## 🔧 Modifier une FGPP existante

```powershell
# Modifier une FGPP existante
Set-ADFineGrainedPasswordPolicy `
  -Identity "Politique-Admins-Stricte" `
  -MinPasswordLength 18 `
  -MaxPasswordAge "45.00:00:00"

# Ajouter un groupe supplémentaire à une FGPP
Add-ADFineGrainedPasswordPolicySubject `
  -Identity "Politique-Admins-Stricte" `
  -Subjects "Enterprise Admins"

# Retirer un groupe d'une FGPP
Remove-ADFineGrainedPasswordPolicySubject `
  -Identity "Politique-Admins-Stricte" `
  -Subjects "Domain Users"
```

## 🗑️ Supprimer une FGPP

```powershell
# Supprimer une FGPP
Remove-ADFineGrainedPasswordPolicy -Identity "Politique-Invites"
```

## ✅ Tester la politique

### Forcer le changement de mot de passe pour un utilisateur:

```powershell
# Via PowerShell
Set-ADUser -Identity "jdoe" -ChangePasswordAtLogon $true

# L'utilisateur devra changer son mot de passe à la prochaine connexion
# Le nouveau mot de passe devra respecter la politique en vigueur
```

### Scénarios de test:

1. **Test MDP trop court**:
   - Essayer: `Pass123!` (8 caractères)
   - Erreur attendue: "Le mot de passe doit contenir au moins 12 caractères"

2. **Test MDP sans complexité**:
   - Essayer: `passwordpassword` (pas de majuscule, chiffre, symbole)
   - Erreur attendue: "Le mot de passe ne respecte pas les exigences de complexité"

3. **Test réutilisation MDP**:
   - Essayer un ancien mot de passe
   - Erreur attendue: "Vous ne pouvez pas réutiliser vos 24 derniers mots de passe"

4. **Test verrouillage**:
   - Faire 5 tentatives échouées
   - Le compte devrait être verrouillé pendant 30 minutes

---

# 📊 Résumé des commandes PowerShell

| Action | Commande PowerShell |
|--------|---------------------|
| **Voir les rôles FSMO** | `netdom query fsmo` |
| **Transférer PDC** | `Move-ADDirectoryServerOperationMasterRole -Identity "DC02" -OperationMasterRole PDCEmulator` |
| **Transférer RID** | `Move-ADDirectoryServerOperationMasterRole -Identity "DC02" -OperationMasterRole RIDMaster` |
| **Transférer TOUS les rôles** | `Move-ADDirectoryServerOperationMasterRole -Identity "DC02" -OperationMasterRole SchemaMaster,DomainNamingMaster,PDCEmulator,RIDMaster,InfrastructureMaster` |
| **Lister les DCs** | `Get-ADDomainController -Filter *` |
| **Forcer GPO** | `gpupdate /force` |
| **Voir résultat GPO** | `gpresult /r` |
| **Voir politique MDP** | `Get-ADDefaultDomainPasswordPolicy` |
| **Changer politique MDP** | `Set-ADDefaultDomainPasswordPolicy -Identity domaine.local -MinPasswordLength 12` |
| **Créer FGPP** | `New-ADFineGrainedPasswordPolicy -Name "Nom" -Precedence 10 ...` |
| **Voir FGPP utilisateur** | `Get-ADUserResultantPasswordPolicy -Identity "user"` |
| **Vérifier réplication** | `repadmin /replsummary` |
| **Test DC** | `dcdiag /v` |

---

# 🎓 Conseils pour l'examen

## ✅ Points clés à retenir

### VLANs:
- Port **Access** = un seul VLAN
- Port **Trunk** = plusieurs VLANs
- Toujours faire `write memory` après config

### GPO:
- **Computer Config** = s'applique à la machine
- **User Config** = s'applique à l'utilisateur
- Ordre: **LSDOU** (Local, Site, Domain, OU)

### FSMO:
- **5 rôles**: PDC, RID, Infrastructure, Schema, Domain Naming
- **PDC** = le plus important (temps, passwords, GPO)
- `netdom query fsmo` pour voir les rôles

### DC:
- Toujours vérifier DNS et réplication après ajout
- `dcdiag /v` pour diagnostiquer
- `repadmin /replsummary` pour la réplication

### Politique MDP:
- Minimum **12 caractères** recommandé
- Complexité = Majuscule + minuscule + chiffre + symbole
- FGPP pour différentes politiques par groupe

## 🎯 Procédures à maîtriser ABSOLUMENT

1. ✅ Créer un VLAN et assigner des ports
2. ✅ Modifier une GPO (complexité MDP)
3. ✅ Transférer le PDC Emulator
4. ✅ Voir les rôles FSMO (`netdom query fsmo`)
5. ✅ Vérifier la réplication AD (`repadmin /replsummary`)

## 💪 Derniers conseils

- **Pratique** > Théorie - Fais les manips en lab!
- Mémorise les **chemins** dans les GPO
- Connais par cœur: `netdom query fsmo`, `gpupdate /force`, `dcdiag`
- Les **commandes PowerShell** sont plus rapides que la GUI
- En cas de doute à l'examen: **vérifie** avec les commandes de vérification

---

# 📚 Ressources complémentaires

## Documentation officielle Microsoft:
- Active Directory: https://docs.microsoft.com/en-us/windows-server/identity/
- Group Policy: https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/manage/component-updates/group-policy
- FSMO Roles: https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/fsmo-roles

## Labs pratiques:
- Créer un lab avec 2-3 VMs Windows Server
- Pratiquer les transferts FSMO
- Créer des GPO de test
- Simuler des pannes de DC

---

**🎓 Bon courage pour ton examen! Tu as toutes les infos nécessaires! 💪**

---

*Document créé pour révision examen Active Directory & Réseau*
*Dernière mise à jour: Janvier 2026*
