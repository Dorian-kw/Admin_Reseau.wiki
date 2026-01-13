<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guide Proxmox et Active Directory</h1>
<h2>Table des matières</h2>
<ul>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#ajouter-un-h%C3%B4te-%C3%A0-un-cluster-proxmox">Ajouter un hôte à un cluster Proxmox</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#le-pdc-primary-domain-controller">Le PDC (Primary Domain Controller)</a></li>
</ul>
<hr>
<h2>Ajouter un hôte à un cluster Proxmox</h2>
<h3>Étapes pour ajouter un nœud au cluster</h3>
<h4>Sur le cluster existant (hyp-01 par exemple)</h4>
<ol>
<li>Aller dans <strong>Datacenter → Cluster → Join Information</strong></li>
<li>Copier le token/commande qui s'affiche</li>
</ol>
<h4>Sur le nouveau nœud à ajouter</h4>
<ol>
<li>Aller dans <strong>Datacenter → Cluster</strong></li>
<li>Cliquer sur <strong>"Join Cluster"</strong></li>
<li>Coller les informations (token + adresse IP du cluster)</li>
<li>Entrer le mot de passe root du nœud existant</li>
<li>Cliquer sur <strong>"Join"</strong></li>
</ol>
<h3>Conditions préalables</h3>
<ul>
<li>✅ Tous les nœuds doivent avoir des <strong>hostnames uniques</strong></li>
<li>✅ Résolution <strong>DNS fonctionnelle</strong> entre les nœuds</li>
<li>✅ Connexion <strong>réseau stable</strong> entre tous les nœuds</li>
<li>✅ <strong>Même version</strong> de Proxmox VE</li>
</ul>
<h3>Schéma du processus</h3>
<pre><code>┌─────────────────┐         ┌─────────────────┐
│   Cluster       │         │  Nouveau Nœud   │
│   existant      │         │   (hyp-XX)      │
│   (hyp-01)      │         │                 │
└────────┬────────┘         └────────┬────────┘
         │                           │
         │ 1. Générer Join Token     │
         │◄──────────────────────────┤
         │                           │
         │ 2. Envoyer Token          │
         ├──────────────────────────►│
         │                           │
         │ 3. Authentification       │
         │◄──────────────────────────┤
         │    (root password)        │
         │                           │
         │ 4. Synchronisation        │
         │◄─────────────────────────►│
         │    cluster config         │
         │                           │
         ▼                           ▼
    [Cluster étendu avec nouveau nœud]
</code></pre>
<hr>
<h2>Le PDC (Primary Domain Controller)</h2>
<h3>C'est quoi le PDC?</h3>
<p>Le <strong>PDC (Primary Domain Controller)</strong> est l'un des 5 rôles <strong>FSMO (Flexible Single Master Operations)</strong> dans Active Directory.</p>
<h4>Responsabilités du PDC Emulator</h4>
<ul>
<li>🕐 Synchronisation de l'<strong>heure du domaine</strong></li>
<li>🔑 Gestion des <strong>changements de mots de passe</strong></li>
<li>🚫 Gestion des <strong>verrouillages de compte</strong></li>
<li>📋 Gestion des <strong>GPO (Group Policy Objects)</strong></li>
</ul>
<h3>Les 5 rôles FSMO</h3>

Rôle | Portée | Description
-- | -- | --
Schema Master | Forêt | Gère les modifications du schéma AD
Domain Naming Master | Forêt | Gère l'ajout/suppression de domaines
PDC Emulator ⭐ | Domaine | Synchronisation temps, mots de passe, GPO
RID Master | Domaine | Alloue les pools de RID aux DCs
Infrastructure Master | Domaine | Gère les références entre domaines


<hr>
<h2>Transférer le rôle PDC vers un autre DC</h2>
<h3>Méthode 1 - Transfert normal (DC source fonctionnel)</h3>
<h4>Via l'interface graphique</h4>
<ol>
<li>Ouvrir <strong>Active Directory Users and Computers</strong></li>
<li>Clic droit sur le <strong>domaine</strong> → <strong>Operations Masters...</strong></li>
<li>Aller dans l'onglet <strong>"PDC"</strong></li>
<li>Cliquer sur <strong>"Change..."</strong></li>
<li>Sélectionner le nouveau DC cible</li>
<li>Confirmer le transfert</li>
</ol>
<h3>Méthode 2 - PowerShell</h3>
<pre><code class="language-powershell">Move-ADDirectoryServerOperationMasterRole -Identity "NouveauDC" -OperationMasterRole PDCEmulator
</code></pre>
<hr>
<h2>Si le PDC est KO (en panne) - Saisie du rôle (Seize)</h2>
<blockquote>
<p>⚠️ <strong>ATTENTION</strong>: Cette opération est <strong>IRRÉVERSIBLE</strong>!<br>
À faire seulement si le PDC d'origine est <strong>définitivement HS</strong>!</p>
</blockquote>
<h3>Étapes pour "saisir" le rôle</h3>
<h4>Option 1 - PowerShell (Recommandé)</h4>
<ol>
<li>Ouvrir <strong>PowerShell en Admin</strong> sur un autre DC sain</li>
<li>Entrer la commande:</li>
</ol>
<pre><code class="language-powershell">Move-ADDirectoryServerOperationMasterRole -Identity "NouveauDC" -OperationMasterRole PDCEmulator -Force
</code></pre>
<h4>Option 2 - ntdsutil (méthode classique)</h4>
<pre><code class="language-cmd">ntdsutil
roles
connections
connect to server NouveauDC
quit
seize pdc
quit
quit
</code></pre>
<h3>Vérifier les rôles FSMO</h3>
<pre><code class="language-powershell">netdom query fsmo
</code></pre>
<p><strong>Ou:</strong></p>
<pre><code class="language-powershell">Get-ADDomain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster
</code></pre>
<hr>
<h2>Procédure complète si le PDC est KO</h2>
<h3>Checklist de récupération</h3>
<ol>
<li>
<p>✅ <strong>Vérifier l'état du serveur</strong><br>
Est-il vraiment mort ou juste temporairement indisponible?</p>
</li>
<li>
<p>✅ <strong>Identifier un DC de remplacement</strong><br>
Choisir un DC sain et à jour</p>
</li>
<li>
<p>✅ <strong>Forcer la synchronisation AD</strong><br>
Sur le DC de remplacement:</p>
<pre><code class="language-powershell">repadmin /syncall /AdeP
</code></pre>
</li>
<li>
<p>✅ <strong>Saisir le rôle PDC</strong><br>
Sur le nouveau DC (voir commandes ci-dessus)</p>
</li>
<li>
<p>✅ <strong>Nettoyer les métadonnées</strong><br>
Supprimer l'ancien DC dans AD:</p>
<pre><code class="language-powershell"># Lister les DCs
Get-ADDomainController -Filter *

# Supprimer les métadonnées de l'ancien DC
Remove-ADObject -Identity "CN=AncienDC,OU=Domain Controllers,DC=domain,DC=local" -Recursive
</code></pre>
</li>
<li>
<p>✅ <strong>Vérifier la santé du domaine</strong></p>
<pre><code class="language-cmd">dcdiag /v
repadmin /showrepl
</code></pre>
</li>
<li>
<p>✅ <strong>Mettre à jour les enregistrements DNS</strong><br>
Si nécessaire, forcer l'enregistrement:</p>
<pre><code class="language-cmd">ipconfig /registerdns
</code></pre>
</li>
</ol>
<hr>
<h2>Commandes utiles de diagnostic</h2>
<h3>Diagnostic Active Directory</h3>
<pre><code class="language-cmd"># Diagnostic complet du DC
dcdiag /v

# Vérifier la réplication
repadmin /replsummary

# Afficher les liens de réplication
repadmin /showrepl

# Synchroniser tous les DCs
repadmin /syncall /AdeP

# Vérifier les rôles FSMO
netdom query fsmo
</code></pre>
<h3>Vérification des services AD</h3>
<pre><code class="language-powershell"># Services critiques AD
Get-Service -Name NTDS, DNS, KDC, Netlogon | Select-Object Name, Status, StartType

# Redémarrer un service si nécessaire
Restart-Service -Name NTDS -Force
</code></pre>
<hr>
<h2>Notes importantes</h2>
<blockquote>
<p>💡 <strong>Bonnes pratiques</strong></p>
<ul>
<li>Toujours faire un <strong>snapshot/backup</strong> avant des modifications FSMO</li>
<li>Documenter tous les transferts de rôles</li>
<li>Vérifier la santé AD après chaque opération</li>
<li>Maintenir au moins <strong>2 DCs</strong> par domaine pour la redondance</li>
</ul>
</blockquote>
<blockquote>
<p>⚠️ <strong>Attention</strong></p>
<ul>
<li>Ne jamais forcer (seize) un rôle si le DC original est toujours accessible</li>
<li>Vérifier que la réplication AD fonctionne avant de saisir un rôle</li>
<li>Le PDC Emulator est critique pour l'authentification - minimiser le downtime</li>
</ul>
</blockquote>
<hr>
<h2>Ressources supplémentaires</h2>
<ul>
<li><a href="https://pve.proxmox.com/wiki/Main_Page">Documentation officielle Proxmox VE</a></li>
<li><a href="https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/fsmo-roles">Microsoft Docs - FSMO Roles</a></li>
<li><a href="https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory">Active Directory Best Practices</a></li>
</ul>
<hr>
<p><em>Dernière mise à jour: Janvier 2026</em></p></body></html><!--EndFragment-->
</body>
</html># Guide Proxmox et Active Directory

## Table des matières
- [[Ajouter un hôte à un cluster Proxmox](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#ajouter-un-h%C3%B4te-%C3%A0-un-cluster-proxmox)](#ajouter-un-hôte-à-un-cluster-proxmox)
- [[Le PDC (Primary Domain Controller)](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#le-pdc-primary-domain-controller)](#le-pdc-primary-domain-controller)

---

## Ajouter un hôte à un cluster Proxmox

### Étapes pour ajouter un nœud au cluster

#### Sur le cluster existant (hyp-01 par exemple)
1. Aller dans **Datacenter → Cluster → Join Information**
2. Copier le token/commande qui s'affiche

#### Sur le nouveau nœud à ajouter
1. Aller dans **Datacenter → Cluster**
2. Cliquer sur **"Join Cluster"**
3. Coller les informations (token + adresse IP du cluster)
4. Entrer le mot de passe root du nœud existant
5. Cliquer sur **"Join"**

### Conditions préalables
- ✅ Tous les nœuds doivent avoir des **hostnames uniques**
- ✅ Résolution **DNS fonctionnelle** entre les nœuds
- ✅ Connexion **réseau stable** entre tous les nœuds
- ✅ **Même version** de Proxmox VE

### Schéma du processus

```
┌─────────────────┐         ┌─────────────────┐
│   Cluster       │         │  Nouveau Nœud   │
│   existant      │         │   (hyp-XX)      │
│   (hyp-01)      │         │                 │
└────────┬────────┘         └────────┬────────┘
         │                           │
         │ 1. Générer Join Token     │
         │◄──────────────────────────┤
         │                           │
         │ 2. Envoyer Token          │
         ├──────────────────────────►│
         │                           │
         │ 3. Authentification       │
         │◄──────────────────────────┤
         │    (root password)        │
         │                           │
         │ 4. Synchronisation        │
         │◄─────────────────────────►│
         │    cluster config         │
         │                           │
         ▼                           ▼
    [Cluster étendu avec nouveau nœud]
```

---

## Le PDC (Primary Domain Controller)

### C'est quoi le PDC?

Le **PDC (Primary Domain Controller)** est l'un des 5 rôles **FSMO (Flexible Single Master Operations)** dans Active Directory.

#### Responsabilités du PDC Emulator
- 🕐 Synchronisation de l'**heure du domaine**
- 🔑 Gestion des **changements de mots de passe**
- 🚫 Gestion des **verrouillages de compte**
- 📋 Gestion des **GPO (Group Policy Objects)**

### Les 5 rôles FSMO

| Rôle | Portée | Description |
|------|--------|-------------|
| **Schema Master** | Forêt | Gère les modifications du schéma AD |
| **Domain Naming Master** | Forêt | Gère l'ajout/suppression de domaines |
| **PDC Emulator** ⭐ | Domaine | Synchronisation temps, mots de passe, GPO |
| **RID Master** | Domaine | Alloue les pools de RID aux DCs |
| **Infrastructure Master** | Domaine | Gère les références entre domaines |

---

## Transférer le rôle PDC vers un autre DC

### Méthode 1 - Transfert normal (DC source fonctionnel)

#### Via l'interface graphique
1. Ouvrir **Active Directory Users and Computers**
2. Clic droit sur le **domaine** → **Operations Masters...**
3. Aller dans l'onglet **"PDC"**
4. Cliquer sur **"Change..."**
5. Sélectionner le nouveau DC cible
6. Confirmer le transfert

### Méthode 2 - PowerShell

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "NouveauDC" -OperationMasterRole PDCEmulator
```

---

## Si le PDC est KO (en panne) - Saisie du rôle (Seize)

> ⚠️ **ATTENTION**: Cette opération est **IRRÉVERSIBLE**!  
> À faire seulement si le PDC d'origine est **définitivement HS**!

### Étapes pour "saisir" le rôle

#### Option 1 - PowerShell (Recommandé)

1. Ouvrir **PowerShell en Admin** sur un autre DC sain
2. Entrer la commande:

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "NouveauDC" -OperationMasterRole PDCEmulator -Force
```

#### Option 2 - ntdsutil (méthode classique)

```cmd
ntdsutil
roles
connections
connect to server NouveauDC
quit
seize pdc
quit
quit
```

### Vérifier les rôles FSMO

```powershell
netdom query fsmo
```

**Ou:**

```powershell
Get-ADDomain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster
```

---

## Procédure complète si le PDC est KO

### Checklist de récupération

1. ✅ **Vérifier l'état du serveur**  
   Est-il vraiment mort ou juste temporairement indisponible?

2. ✅ **Identifier un DC de remplacement**  
   Choisir un DC sain et à jour

3. ✅ **Forcer la synchronisation AD**  
   Sur le DC de remplacement:
   ```powershell
   repadmin /syncall /AdeP
   ```

4. ✅ **Saisir le rôle PDC**  
   Sur le nouveau DC (voir commandes ci-dessus)

5. ✅ **Nettoyer les métadonnées**  
   Supprimer l'ancien DC dans AD:
   ```powershell
   # Lister les DCs
   Get-ADDomainController -Filter *
   
   # Supprimer les métadonnées de l'ancien DC
   Remove-ADObject -Identity "CN=AncienDC,OU=Domain Controllers,DC=domain,DC=local" -Recursive
   ```

6. ✅ **Vérifier la santé du domaine**
   ```cmd
   dcdiag /v
   repadmin /showrepl
   ```

7. ✅ **Mettre à jour les enregistrements DNS**  
   Si nécessaire, forcer l'enregistrement:
   ```cmd
   ipconfig /registerdns
   ```

---

## Commandes utiles de diagnostic

### Diagnostic Active Directory

```cmd
# Diagnostic complet du DC
dcdiag /v

# Vérifier la réplication
repadmin /replsummary

# Afficher les liens de réplication
repadmin /showrepl

# Synchroniser tous les DCs
repadmin /syncall /AdeP

# Vérifier les rôles FSMO
netdom query fsmo
```

### Vérification des services AD

```powershell
# Services critiques AD
Get-Service -Name NTDS, DNS, KDC, Netlogon | Select-Object Name, Status, StartType

# Redémarrer un service si nécessaire
Restart-Service -Name NTDS -Force
```

---

## Notes importantes

> 💡 **Bonnes pratiques**
> - Toujours faire un **snapshot/backup** avant des modifications FSMO
> - Documenter tous les transferts de rôles
> - Vérifier la santé AD après chaque opération
> - Maintenir au moins **2 DCs** par domaine pour la redondance

> ⚠️ **Attention**
> - Ne jamais forcer (seize) un rôle si le DC original est toujours accessible
> - Vérifier que la réplication AD fonctionne avant de saisir un rôle
> - Le PDC Emulator est critique pour l'authentification - minimiser le downtime

---

## Ressources supplémentaires

- [[Documentation officielle Proxmox VE](https://pve.proxmox.com/wiki/Main_Page)](https://pve.proxmox.com/wiki/Main_Page)
- [[Microsoft Docs - FSMO Roles](https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/fsmo-roles)](https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/fsmo-roles)
- [[Active Directory Best Practices](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory)](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory)

---

*Dernière mise à jour: Janvier 2026*


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guide Complet: SAN iSCSI avec TrueNAS et Proxmox</h1>
<h2>Table des matières</h2>
<ul>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#introduction-%C3%A0-iscsi">Introduction à iSCSI</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#partie-1-cr%C3%A9er-le-san-avec-truenas">Partie 1: Créer le SAN avec TrueNAS</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#partie-2-configurer-iscsi-sur-le-san-target">Partie 2: Configurer iSCSI sur le SAN (Target)</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#partie-3-connexion-c%C3%B4t%C3%A9-client-initiator">Partie 3: Connexion côté Client (Initiator)</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#v%C3%A9rifications-et-tests">Vérifications et Tests</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#sch%C3%A9ma-architecture">Schéma Architecture</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#s%C3%A9quence-pour-lexamen">Séquence pour l'examen</a></li>
</ul>
<hr>
<h2>Introduction à iSCSI</h2>
<h3>Qu'est-ce qu'iSCSI?</h3>
<p><strong>iSCSI (Internet Small Computer System Interface)</strong> est un protocole qui permet de transporter des commandes SCSI sur un réseau IP. Il permet de créer des <strong>SAN (Storage Area Network)</strong> avec du matériel réseau standard.</p>
<h3>Terminologie</h3>

Terme | Description
-- | --
Target | Le serveur de stockage (SAN) qui partage les volumes
Initiator | Le client qui se connecte au Target pour utiliser le stockage
IQN | iSCSI Qualified Name - Identifiant unique du Target/Initiator
LUN | Logical Unit Number - Numéro du volume partagé
Portal | Point d'accès réseau (IP:Port) du Target
Extent | Volume de stockage à partager


<h3>Format IQN</h3>
<pre><code>iqn.YYYY-MM.reverse.domain.name:identifier
Exemple: iqn.2025-01.com.monentreprise:storage.lun1
</code></pre>
<hr>
<h2>Partie 1: Créer le SAN avec TrueNAS</h2>
<h3>Option A: TrueNAS Core (Recommandé pour lab)</h3>
<h4>1. Installer TrueNAS</h4>
<ol>
<li>
<p><strong>Télécharger TrueNAS</strong></p>
<ul>
<li>Site: <a href="https://www.truenas.com/">truenas.com</a></li>
<li>Version: TrueNAS Core (gratuit, open-source)</li>
</ul>
</li>
<li>
<p><strong>Configuration minimale</strong></p>
<ul>
<li>RAM: Minimum <strong>8 GB</strong> (16 GB recommandé)</li>
<li>CPU: 2 cœurs minimum</li>
<li>Disques: Au moins 2 disques pour le stockage (+ 1 pour l'OS)</li>
<li>Réseau: 1 Gbps minimum</li>
</ul>
</li>
<li>
<p><strong>Installation</strong></p>
<ul>
<li>Installer sur VM ou serveur physique</li>
<li>Configurer l'IP réseau statique</li>
<li>Accéder à l'interface web: <code>https://IP-DU-SAN</code></li>
</ul>
</li>
</ol>
<h4>2. Créer le Pool de Stockage</h4>
<ol>
<li>
<p>Aller dans <strong>Storage → Pools → Add</strong></p>
</li>
<li>
<p><strong>Configuration du Pool</strong></p>
<ul>
<li>Sélectionner les disques disponibles</li>
<li>Choisir le type de RAID:
<ul>
<li><strong>Mirror</strong>: RAID 1 (2 disques, tolérance 1 panne)</li>
<li><strong>RAIDZ</strong>: RAID 5 (3+ disques, tolérance 1 panne)</li>
<li><strong>RAIDZ2</strong>: RAID 6 (4+ disques, tolérance 2 pannes)</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Paramètres</strong></p>
<ul>
<li>Nom du pool: <code>tank</code> (nom par défaut)</li>
<li>Cliquer sur <strong>Create</strong></li>
</ul>
</li>
</ol>
<h4>3. Créer un Volume iSCSI (Zvol)</h4>
<ol>
<li>
<p>Aller dans <strong>Storage → Pools</strong></p>
</li>
<li>
<p>Cliquer sur <strong>[⋮]</strong> (3 points) à côté du pool → <strong>Add Zvol</strong></p>
</li>
<li>
<p><strong>Configuration Zvol</strong></p>
<ul>
<li><strong>Name</strong>: <code>iscsi-lun1</code></li>
<li><strong>Size</strong>: <code>100 GiB</code> (selon besoin)</li>
<li><strong>Block size</strong>: <code>16K</code> (optimal pour VM)</li>
<li><strong>Compression</strong>: <code>lz4</code> (optionnel mais recommandé)</li>
</ul>
</li>
<li>
<p>Cliquer sur <strong>Save</strong></p>
</li>
</ol>
<hr>
<h2>Partie 2: Configurer iSCSI sur le SAN (Target)</h2>
<h3>Étape 1: Activer le Service iSCSI</h3>
<ol>
<li>Aller dans <strong>Services → iSCSI</strong></li>
<li>Basculer le toggle sur <strong>ON</strong></li>
<li>Cliquer sur l'icône <strong>✏️ (crayon)</strong> → Cocher <strong>"Start Automatically"</strong></li>
<li>Sauvegarder</li>
</ol>
<h3>Étape 2: Créer un Portal</h3>
<blockquote>
<p>💡 Le Portal définit l'adresse IP et le port d'écoute du service iSCSI</p>
</blockquote>
<ol>
<li>
<p><strong>Sharing → Block Shares (iSCSI) → Portals → Add</strong></p>
</li>
<li>
<p><strong>Configuration Portal</strong></p>
<ul>
<li><strong>Description</strong>: <code>Main Portal</code></li>
<li><strong>IP Address</strong>:
<ul>
<li><code>0.0.0.0:3260</code> (écoute sur toutes les interfaces)</li>
<li><strong>OU</strong> <code>192.168.1.100:3260</code> (IP spécifique du SAN)</li>
</ul>
</li>
<li><strong>Port</strong>: <code>3260</code> (port iSCSI standard)</li>
</ul>
</li>
<li>
<p>Cliquer sur <strong>Submit</strong></p>
</li>
</ol>
<h3>Étape 3: Créer un Initiator Group</h3>
<blockquote>
<p>💡 L'Initiator Group définit quels clients peuvent se connecter</p>
</blockquote>
<ol>
<li>
<p><strong>Onglet "Initiators Groups" → Add</strong></p>
</li>
<li>
<p><strong>Configuration</strong></p>
<ul>
<li><strong>Laisser vide</strong> = tous les initiators autorisés ⚠️ (moins sécurisé)</li>
<li><strong>OU</strong> ajouter les IQN spécifiques des clients:
<pre><code>iqn.2025-01.com.monentreprise:proxmox01iqn.2025-01.com.monentreprise:proxmox02
</code></pre></li>
</ul>
</li>
<li>
<p>Cliquer sur <strong>Submit</strong></p>
</li>
</ol>
<h3>Étape 4: Créer un Extent</h3>
<blockquote>
<p>💡 L'Extent représente le volume de stockage à partager</p>
</blockquote>
<ol>
<li>
<p><strong>Onglet "Extents" → Add</strong></p>
</li>
<li>
<p><strong>Configuration Extent</strong></p>
<ul>
<li><strong>Name</strong>: <code>extent-lun1</code></li>
<li><strong>Extent Type</strong>: <code>Device</code></li>
<li><strong>Device</strong>: <code>tank/iscsi-lun1</code> (sélectionner le Zvol créé)</li>
<li><strong>Logical Block Size</strong>: <code>512</code> (par défaut)</li>
</ul>
</li>
<li>
<p>Cliquer sur <strong>Submit</strong></p>
</li>
</ol>
<h3>Étape 5: Créer un Target</h3>
<blockquote>
<p>💡 Le Target est l'identifiant iSCSI visible par les clients</p>
</blockquote>
<ol>
<li>
<p><strong>Onglet "Targets" → Add</strong></p>
</li>
<li>
<p><strong>Configuration Target</strong></p>
<ul>
<li><strong>Target Name</strong>: <code>iqn.2025-01.com.monentreprise:storage.lun1</code>
<ul>
<li>Format: <code>iqn.YYYY-MM.reverse-domain:identifier</code></li>
</ul>
</li>
<li><strong>Target Alias</strong>: <code>Storage LUN 1</code> (optionnel)</li>
<li><strong>Portal Group</strong>: Sélectionner celui créé (Main Portal)</li>
<li><strong>Initiator Group</strong>: Sélectionner celui créé</li>
</ul>
</li>
<li>
<p>Cliquer sur <strong>Submit</strong></p>
</li>
</ol>
<h3>Étape 6: Associer Extent au Target</h3>
<blockquote>
<p>💡 Cette étape lie le volume de stockage au Target</p>
</blockquote>
<ol>
<li>
<p><strong>Onglet "Associated Targets" → Add</strong></p>
</li>
<li>
<p><strong>Configuration Association</strong></p>
<ul>
<li><strong>Target</strong>: Sélectionner le target créé</li>
<li><strong>LUN ID</strong>: <code>0</code> (premier LUN)</li>
<li><strong>Extent</strong>: <code>extent-lun1</code></li>
</ul>
</li>
<li>
<p>Cliquer sur <strong>Submit</strong></p>
</li>
</ol>
<h3>✅ Configuration SAN Terminée!</h3>
<p>Le SAN est maintenant prêt à accepter des connexions iSCSI.</p>
<hr>
<h2>Partie 3: Connexion côté Client (Initiator)</h2>
<h3>Option A: Proxmox - Méthode GUI (Recommandé)</h3>
<h4>Configuration via Interface Web</h4>
<ol>
<li>
<p><strong>Proxmox Web UI → Datacenter → Storage</strong></p>
</li>
<li>
<p><strong>Add → iSCSI</strong></p>
</li>
<li>
<p><strong>Remplir les informations</strong></p>
<ul>
<li><strong>ID</strong>: <code>san-iscsi</code> (nom du storage dans Proxmox)</li>
<li><strong>Portal</strong>: <code>192.168.1.100</code> (IP du SAN TrueNAS)</li>
<li><strong>Target</strong>: Sélectionner dans la liste déroulante
<ul>
<li>Format: <code>iqn.2025-01.com.monentreprise:storage.lun1</code></li>
</ul>
</li>
<li><strong>Nodes</strong>: Cocher les nœuds qui utiliseront ce storage</li>
<li><strong>Enable</strong>: ✓ (coché)</li>
<li><strong>Content</strong>: <code>Disk image</code></li>
</ul>
</li>
<li>
<p>Cliquer sur <strong>Add</strong></p>
</li>
<li>
<p><strong>✅ C'est tout! Le stockage est prêt!</strong> 🎉</p>
</li>
</ol>
<hr>
<h3>Option B: Proxmox - Méthode CLI (Alternative)</h3>
<h4>1. Installer les outils iSCSI</h4>
<pre><code class="language-bash">apt update
apt install open-iscsi -y
</code></pre>
<h4>2. Configurer l'Initiator</h4>
<pre><code class="language-bash">nano /etc/iscsi/initiatorname.iscsi
</code></pre>
<p><strong>Contenu du fichier:</strong></p>
<pre><code class="language-ini">InitiatorName=iqn.2025-01.com.monentreprise:proxmox01
</code></pre>
<blockquote>
<p>💡 Cet IQN doit être unique pour chaque initiator</p>
</blockquote>
<h4>3. Découvrir les Targets disponibles</h4>
<pre><code class="language-bash">iscsiadm -m discovery -t sendtargets -p 192.168.1.100
</code></pre>
<p><strong>Résultat attendu:</strong></p>
<pre><code>192.168.1.100:3260,1 iqn.2025-01.com.monentreprise:storage.lun1
</code></pre>
<h4>4. Se connecter au Target</h4>
<pre><code class="language-bash">iscsiadm -m node \
  --targetname iqn.2025-01.com.monentreprise:storage.lun1 \
  --portal 192.168.1.100 \
  --login
</code></pre>
<p><strong>Résultat:</strong></p>
<pre><code>Logging in to [iface: default, target: iqn.2025-01.com.monentreprise:storage.lun1, portal: 192.168.1.100,3260]
Login to [iface: default, target: iqn.2025-01.com.monentreprise:storage.lun1, portal: 192.168.1.100,3260] successful.
</code></pre>
<h4>5. Activer la Connexion Automatique au Boot</h4>
<pre><code class="language-bash">iscsiadm -m node \
  --targetname iqn.2025-01.com.monentreprise:storage.lun1 \
  --portal 192.168.1.100 \
  -o update -n node.startup -v automatic
</code></pre>
<h4>6. Redémarrer le service (optionnel)</h4>
<pre><code class="language-bash">systemctl restart iscsid open-iscsi
</code></pre>
<hr>
<h3>Option C: Windows - Initiator iSCSI</h3>
<h4>1. Ouvrir l'Initiator iSCSI</h4>
<ol>
<li>Ouvrir <strong>Server Manager</strong> ou <strong>iSCSI Initiator</strong> depuis le Panneau de configuration</li>
<li>Si demandé, activer le service iSCSI</li>
</ol>
<h4>2. Configurer le Target</h4>
<ol>
<li>
<p><strong>Onglet "Discovery" → Discover Portal</strong></p>
<ul>
<li>Entrer l'IP du SAN: <code>192.168.1.100</code></li>
<li>Port: <code>3260</code></li>
<li>Cliquer sur <strong>OK</strong></li>
</ul>
</li>
<li>
<p><strong>Onglet "Targets"</strong></p>
<ul>
<li>Le target devrait apparaître avec statut <strong>Inactive</strong></li>
<li>Sélectionner le target</li>
<li>Cliquer sur <strong>Connect</strong></li>
<li>Cocher <strong>"Enable multi-path"</strong> (si plusieurs chemins)</li>
<li>Cocher <strong>"Add this connection to the list of Favorite Targets"</strong></li>
<li>Cliquer sur <strong>OK</strong></li>
</ul>
</li>
</ol>
<h4>3. Initialiser le Disque</h4>
<ol>
<li>Ouvrir <strong>Disk Management</strong> (<code>diskmgmt.msc</code>)</li>
<li>Le nouveau disque iSCSI apparaît comme <strong>Offline</strong></li>
<li>Clic droit → <strong>Online</strong></li>
<li>Clic droit → <strong>Initialize Disk</strong> → Choisir <strong>GPT</strong></li>
<li>Créer un nouveau volume et formater (NTFS/ReFS)</li>
</ol>
<hr>
<h2>Vérifications et Tests</h2>
<h3>Sur le Client Proxmox</h3>
<h4>Vérifier les Sessions Actives</h4>
<pre><code class="language-bash"># Voir les sessions iSCSI actives
iscsiadm -m session

# Résultat attendu:
# tcp: [1] 192.168.1.100:3260,1 iqn.2025-01.com.monentreprise:storage.lun1 (non-flash)
</code></pre>
<h4>Lister les Disques</h4>
<pre><code class="language-bash">lsblk
</code></pre>
<p><strong>Résultat attendu:</strong></p>
<pre><code>NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   32G  0 disk 
├─sda1   8:1    0  512M  0 part /boot/efi
└─sda2   8:2    0 31.5G  0 part /
sdb      8:16   0  100G  0 disk  ← Nouveau disque iSCSI
</code></pre>
<h4>Vérifier les Informations du Disque iSCSI</h4>
<pre><code class="language-bash">lsscsi
</code></pre>
<pre><code class="language-bash"># Détails sur le disque
fdisk -l /dev/sdb
</code></pre>
<h3>Dans Proxmox Web UI</h3>
<ol>
<li><strong>Datacenter → Storage</strong></li>
<li>Le storage <code>san-iscsi</code> devrait être <strong>actif</strong> (icône verte ✓)</li>
<li>Vérifier l'espace disponible</li>
</ol>
<h3>Test Final - Créer une VM</h3>
<ol>
<li><strong>Créer une nouvelle VM</strong></li>
<li><strong>Étape "Hard Disk"</strong>
<ul>
<li><strong>Storage</strong>: Sélectionner <code>san-iscsi</code></li>
<li><strong>Disk size</strong>: 10 GB (test)</li>
</ul>
</li>
<li>Si la VM se crée avec succès → <strong>✅ SUCCÈS!</strong></li>
</ol>
<hr>
<h2>Schéma Architecture</h2>
<h3>Vue d'ensemble du Réseau iSCSI</h3>
<pre><code>┌─────────────────────────────────────────────────────┐
│           RÉSEAU IP (VLAN ou Segment dédié)         │
│                    192.168.1.0/24                   │
└─────────────────────────────────────────────────────┘
              │                           │
              │                           │
┌─────────────▼───────────────┐  ┌───────▼─────────────────────┐
│   PROXMOX 1 (Initiator)     │  │   PROXMOX 2 (Initiator)     │
│   192.168.1.10              │  │   192.168.1.11              │
│   IQN: ...proxmox01         │  │   IQN: ...proxmox02         │
│                             │  │                             │
│   [sdb] 100GB iSCSI disk    │  │   [sdb] 100GB iSCSI disk    │
└─────────────────────────────┘  └─────────────────────────────┘
              │                           │
              │         Port 3260         │
              └──────────┬────────────────┘
                         │
            ┌────────────▼────────────┐
            │   SAN TrueNAS (Target)  │
            │   192.168.1.100         │
            │   Port: 3260            │
            │                         │
            │   Target IQN:           │
            │   ...storage.lun1       │
            │                         │
            │   Pool: tank            │
            │   ├── Zvol: iscsi-lun1 │
            │   │   Size: 100GB       │
            │   │   Block: 16K        │
            │   └── [Extent]          │
            └─────────────────────────┘
                      │
            ┌─────────▼─────────┐
            │   Disques physiques│
            │   [RAID Mirror]    │
            │   Disk 1: 500GB    │
            │   Disk 2: 500GB    │
            └────────────────────┘
</code></pre>
<h3>Flux de Communication iSCSI</h3>
<pre><code>┌──────────────┐                              ┌──────────────┐
│  Initiator   │                              │    Target    │
│  (Proxmox)   │                              │  (TrueNAS)   │
└──────┬───────┘                              └──────┬───────┘
       │                                             │
       │  1. Discovery (Find Targets)               │
       ├────────────────────────────────────────────►
       │                                             │
       │  2. List of Available Targets              │
       │◄────────────────────────────────────────────┤
       │                                             │
       │  3. Login (Connect to Target)              │
       ├────────────────────────────────────────────►
       │                                             │
       │  4. Authentication &amp; Session Setup         │
       │◄───────────────────────────────────────────►│
       │                                             │
       │  5. SCSI Commands (Read/Write)             │
       │◄───────────────────────────────────────────►│
       │                                             │
       │  6. Data Transfer                          │
       │◄───────────────────────────────────────────►│
       │                                             │
</code></pre>
<hr>
<h2>Séquence pour l'Examen</h2>
<h3>🔑 Ordre de Configuration - Côté SAN (Target)</h3>
<pre><code>1. Portal
   └─→ Point d'accès réseau (IP:3260)
   
2. Initiator Group
   └─→ Qui peut se connecter (liste d'IQN ou "tous")
   
3. Extent
   └─→ Le volume à partager (Zvol)
   
4. Target
   └─→ L'identifiant iSCSI (IQN du Target)
   
5. Association
   └─→ Lier Target + Extent (avec LUN ID)
</code></pre>
<h3>🔑 Ordre de Configuration - Côté Client (Initiator)</h3>
<pre><code>1. Installation
   └─→ apt install open-iscsi
   
2. Configuration IQN
   └─→ /etc/iscsi/initiatorname.iscsi
   
3. Discovery
   └─→ iscsiadm -m discovery ... (Trouver les targets)
   
4. Login
   └─→ iscsiadm -m node --login (Se connecter)
   
5. Auto-start
   └─→ node.startup = automatic
   
6. Utilisation
   └─→ lsblk, mkfs, mount
</code></pre>
<hr>
<h2>Commandes Essentielles</h2>
<h3>Diagnostic iSCSI sur Linux</h3>
<pre><code class="language-bash"># Voir toutes les sessions actives
iscsiadm -m session

# Détails d'une session
iscsiadm -m session -P 3

# Lister tous les targets découverts
iscsiadm -m node

# Redécouvrir les targets
iscsiadm -m discovery -t sendtargets -p 192.168.1.100

# Se déconnecter d'un target
iscsiadm -m node \
  --targetname iqn.2025-01.com.monentreprise:storage.lun1 \
  --logout

# Supprimer un target de la config
iscsiadm -m node \
  --targetname iqn.2025-01.com.monentreprise:storage.lun1 \
  -o delete

# Vérifier les logs
journalctl -u iscsid -f
journalctl -u open-iscsi -f
</code></pre>
<h3>Tests de Performance</h3>
<pre><code class="language-bash"># Test de débit avec dd
dd if=/dev/zero of=/dev/sdb bs=1M count=1000 oflag=direct

# Test avec fio (plus précis)
apt install fio -y

fio --name=randwrite --ioengine=libaio --iodepth=16 \
    --rw=randwrite --bs=4k --direct=1 --size=1G \
    --numjobs=4 --runtime=60 --group_reporting \
    --filename=/dev/sdb
</code></pre>
<h3>Monitoring du SAN (TrueNAS)</h3>
<pre><code class="language-bash"># Via SSH sur TrueNAS
# Voir les connexions actives
ctladm devlist
ctladm portlist

# Statistiques I/O
iostat -x 1

# Voir les sessions iSCSI
ctladm islist
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Problème: Target non découvert</h3>
<p><strong>Symptômes:</strong></p>
<pre><code class="language-bash">iscsiadm -m discovery -t sendtargets -p 192.168.1.100
# Aucun résultat
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li>✅ Vérifier que le service iSCSI est actif sur TrueNAS</li>
<li>✅ Vérifier le firewall (port 3260 ouvert)</li>
<li>✅ Ping vers le SAN: <code>ping 192.168.1.100</code></li>
<li>✅ Tester avec telnet: <code>telnet 192.168.1.100 3260</code></li>
</ol>
<h3>Problème: Login échoue</h3>
<p><strong>Symptômes:</strong></p>
<pre><code>iscsiadm: Login failed to authenticate with target
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li>✅ Vérifier l'Initiator Group sur TrueNAS</li>
<li>✅ Vérifier l'IQN de l'initiator: <code>cat /etc/iscsi/initiatorname.iscsi</code></li>
<li>✅ Vérifier les logs: <code>journalctl -u iscsid -n 50</code></li>
</ol>
<h3>Problème: Disque non visible</h3>
<p><strong>Symptômes:</strong></p>
<pre><code class="language-bash">lsblk  # Le disque iSCSI n'apparaît pas
</code></pre>
<p><strong>Solutions:</strong></p>
<ol>
<li>✅ Vérifier la session: <code>iscsiadm -m session</code></li>
<li>✅ Rescanner les disques: <code>echo "- - -" &gt; /sys/class/scsi_host/host*/scan</code></li>
<li>✅ Vérifier les logs kernel: <code>dmesg | grep scsi</code></li>
</ol>
<h3>Problème: Performance lente</h3>
<p><strong>Causes possibles:</strong></p>
<ul>
<li>Réseau saturé ou mal configuré</li>
<li>MTU non optimisé (recommandé: Jumbo Frames 9000)</li>
<li>Disques lents sur le SAN</li>
<li>I/O queue trop petite</li>
</ul>
<p><strong>Solutions:</strong></p>
<pre><code class="language-bash"># Activer Jumbo Frames (si supporté)
ip link set eth1 mtu 9000

# Optimiser I/O scheduler
echo deadline &gt; /sys/block/sdb/queue/scheduler

# Augmenter queue depth
echo 128 &gt; /sys/block/sdb/device/queue_depth
</code></pre>
<hr>
<h2>Bonnes Pratiques</h2>
<h3>Réseau</h3>
<blockquote>
<p>✅ <strong>Utiliser un réseau dédié</strong> pour le trafic iSCSI (VLAN séparé)</p>
</blockquote>
<blockquote>
<p>✅ <strong>Activer les Jumbo Frames</strong> (MTU 9000) pour de meilleures performances</p>
</blockquote>
<blockquote>
<p>✅ <strong>Utiliser plusieurs chemins</strong> (Multipath) pour la redondance</p>
</blockquote>
<h3>Sécurité</h3>
<blockquote>
<p>⚠️ <strong>Toujours</strong> limiter les Initiator Groups avec des IQN spécifiques</p>
</blockquote>
<blockquote>
<p>⚠️ <strong>Activer CHAP</strong> (Challenge-Handshake Authentication Protocol) pour l'authentification</p>
</blockquote>
<blockquote>
<p>⚠️ <strong>Segmenter le réseau</strong> iSCSI (pas d'accès Internet direct)</p>
</blockquote>
<h3>Performance</h3>
<blockquote>
<p>💡 <strong>Utiliser SSD</strong> pour les volumes iSCSI critiques</p>
</blockquote>
<blockquote>
<p>💡 <strong>Configurer ZFS ARC</strong> correctement (cache read)</p>
</blockquote>
<blockquote>
<p>💡 <strong>Sync writes</strong> : Ajuster selon le use case (sync=standard pour VM)</p>
</blockquote>
<h3>Monitoring</h3>
<blockquote>
<p>📊 <strong>Surveiller</strong> les latences I/O régulièrement</p>
</blockquote>
<blockquote>
<p>📊 <strong>Configurer des alertes</strong> sur le remplissage du pool</p>
</blockquote>
<blockquote>
<p>📊 <strong>Logs</strong> : Activer les logs détaillés pendant le debug</p>
</blockquote>
<hr>
<h2>Configuration CHAP (Authentification)</h2>
<h3>Sur TrueNAS (Target)</h3>
<ol>
<li><strong>Sharing → Block Shares (iSCSI) → Portals</strong></li>
<li>Éditer le Portal → <strong>Discovery Authentication Method</strong>: <code>CHAP</code></li>
<li><strong>Authorized Access</strong> → Add
<ul>
<li><strong>Group ID</strong>: 1</li>
<li><strong>User</strong>: <code>iscsi-user</code></li>
<li><strong>Secret</strong>: <code>Mot_de_passe_complexe_12345</code> (12-16 caractères)</li>
<li><strong>Peer User</strong>: (optionnel pour Mutual CHAP)</li>
<li><strong>Peer Secret</strong>: (optionnel)</li>
</ul>
</li>
</ol>
<h3>Sur Proxmox (Initiator)</h3>
<pre><code class="language-bash"># Éditer le fichier de config
nano /etc/iscsi/iscsid.conf
</code></pre>
<p><strong>Décommenter et configurer:</strong></p>
<pre><code class="language-conf">node.session.auth.authmethod = CHAP
node.session.auth.username = iscsi-user
node.session.auth.password = Mot_de_passe_complexe_12345
</code></pre>
<p><strong>Redémarrer le service:</strong></p>
<pre><code class="language-bash">systemctl restart iscsid open-iscsi
</code></pre>
<p><strong>Reconnecter:</strong></p>
<pre><code class="language-bash">iscsiadm -m node --login
</code></pre>
<hr>
<h2>Multipath (Chemins Multiples)</h2>
<h3>Pourquoi Multipath?</h3>
<ul>
<li>✅ <strong>Redondance</strong>: Si un chemin tombe, l'autre prend le relais</li>
<li>✅ <strong>Performance</strong>: Load balancing entre les chemins</li>
<li>✅ <strong>Haute disponibilité</strong>: Pas de downtime</li>
</ul>
<h3>Configuration sur Proxmox</h3>
<h4>1. Installer multipath-tools</h4>
<pre><code class="language-bash">apt install multipath-tools -y
</code></pre>
<h4>2. Configurer multipath</h4>
<pre><code class="language-bash">nano /etc/multipath.conf
</code></pre>
<p><strong>Configuration de base:</strong></p>
<pre><code class="language-conf">defaults {
    user_friendly_names yes
    path_grouping_policy multibus
    failback immediate
    no_path_retry queue
}

blacklist {
    devnode "^sda"  # Exclure le disque système
}
</code></pre>
<h4>3. Activer et démarrer</h4>
<pre><code class="language-bash">systemctl enable multipathd
systemctl start multipathd
</code></pre>
<h4>4. Vérifier</h4>
<pre><code class="language-bash">multipath -ll
</code></pre>
<p><strong>Résultat attendu:</strong></p>
<pre><code>mpath0 (3600...) dm-0 TrueNAS,iSCSI Disk
size=100G features='1 queue_if_no_path' hwhandler='0' wp=rw
├─ 3:0:0:0 sdb 8:16 active ready running
└─ 4:0:0:0 sdc 8:32 active ready running
</code></pre>
<hr>
<h2>Ressources Supplémentaires</h2>
<h3>Documentation Officielle</h3>
<ul>
<li><a href="https://www.truenas.com/docs/">TrueNAS Documentation</a></li>
<li><a href="https://pve.proxmox.com/wiki/Storage">Proxmox Storage Documentation</a></li>
<li><a href="https://linux-iscsi.org/">Linux iSCSI Initiator Guide</a></li>
</ul>
<h3>RFC et Standards</h3>
<ul>
<li><strong>RFC 3720</strong>: iSCSI Protocol Specification</li>
<li><strong>RFC 3721</strong>: iSCSI Naming and Discovery</li>
</ul>
<h3>Outils Utiles</h3>
<ul>
<li><strong>WireShark</strong>: Pour analyser le trafic iSCSI</li>
<li><strong>iperf3</strong>: Pour tester la bande passante réseau</li>
<li><strong>fio</strong>: Pour les benchmarks de performance I/O</li>
</ul>
<hr>
<h2>Checklist Rapide pour l'Examen</h2>
<h3>✅ Côté SAN (5 étapes)</h3>
<ul>
<li>[ ] Portal créé (IP:3260)</li>
<li>[ ] Initiator Group configuré</li>
<li>[ ] Extent créé (Zvol)</li>
<li>[ ] Target créé (IQN)</li>
<li>[ ] Association Target ↔ Extent</li>
</ul>
<h3>✅ Côté Client (5 étapes)</h3>
<ul>
<li>[ ] open-iscsi installé</li>
<li>[ ] IQN configuré dans initiatorname.iscsi</li>
<li>[ ] Discovery exécutée</li>
<li>[ ] Login effectué</li>
<li>[ ] Auto-start activé</li>
</ul>
<h3>✅ Vérifications</h3>
<ul>
<li>[ ] <code>iscsiadm -m session</code> affiche la session</li>
<li>[ ] <code>lsblk</code> affiche le nouveau disque</li>
<li>[ ] Création de VM avec storage iSCSI fonctionne</li>
</ul>
<hr>
<p><em>Dernière mise à jour: Janvier 2026</em>
<em>Guide créé pour les examens EPHEC 3TI - Administration Réseau</em></p></body></html><!--EndFragment-->
</body>
</html># Guide Complet: SAN iSCSI avec TrueNAS et Proxmox

## Table des matières
- [[Introduction à iSCSI](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#introduction-%C3%A0-iscsi)](#introduction-à-iscsi)
- [[Partie 1: Créer le SAN avec TrueNAS](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#partie-1-cr%C3%A9er-le-san-avec-truenas)](#partie-1-créer-le-san-avec-truenas)
- [[Partie 2: Configurer iSCSI sur le SAN (Target)](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#partie-2-configurer-iscsi-sur-le-san-target)](#partie-2-configurer-iscsi-sur-le-san-target)
- [[Partie 3: Connexion côté Client (Initiator)](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#partie-3-connexion-c%C3%B4t%C3%A9-client-initiator)](#partie-3-connexion-côté-client-initiator)
- [[Vérifications et Tests](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#v%C3%A9rifications-et-tests)](#vérifications-et-tests)
- [[Schéma Architecture](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#sch%C3%A9ma-architecture)](#schéma-architecture)
- [[Séquence pour l'examen](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#s%C3%A9quence-pour-lexamen)](#séquence-pour-lexamen)

---

## Introduction à iSCSI

### Qu'est-ce qu'iSCSI?

**iSCSI (Internet Small Computer System Interface)** est un protocole qui permet de transporter des commandes SCSI sur un réseau IP. Il permet de créer des **SAN (Storage Area Network)** avec du matériel réseau standard.

### Terminologie

| Terme | Description |
|-------|-------------|
| **Target** | Le serveur de stockage (SAN) qui partage les volumes |
| **Initiator** | Le client qui se connecte au Target pour utiliser le stockage |
| **IQN** | iSCSI Qualified Name - Identifiant unique du Target/Initiator |
| **LUN** | Logical Unit Number - Numéro du volume partagé |
| **Portal** | Point d'accès réseau (IP:Port) du Target |
| **Extent** | Volume de stockage à partager |

### Format IQN
```
iqn.YYYY-MM.reverse.domain.name:identifier
Exemple: iqn.2025-01.com.monentreprise:storage.lun1
```

---

## Partie 1: Créer le SAN avec TrueNAS

### Option A: TrueNAS Core (Recommandé pour lab)

#### 1. Installer TrueNAS

1. **Télécharger TrueNAS**
   - Site: [[truenas.com](https://www.truenas.com/)](https://www.truenas.com)
   - Version: TrueNAS Core (gratuit, open-source)

2. **Configuration minimale**
   - RAM: Minimum **8 GB** (16 GB recommandé)
   - CPU: 2 cœurs minimum
   - Disques: Au moins 2 disques pour le stockage (+ 1 pour l'OS)
   - Réseau: 1 Gbps minimum

3. **Installation**
   - Installer sur VM ou serveur physique
   - Configurer l'IP réseau statique
   - Accéder à l'interface web: `https://IP-DU-SAN`

#### 2. Créer le Pool de Stockage

1. Aller dans **Storage → Pools → Add**

2. **Configuration du Pool**
   - Sélectionner les disques disponibles
   - Choisir le type de RAID:
     - **Mirror**: RAID 1 (2 disques, tolérance 1 panne)
     - **RAIDZ**: RAID 5 (3+ disques, tolérance 1 panne)
     - **RAIDZ2**: RAID 6 (4+ disques, tolérance 2 pannes)

3. **Paramètres**
   - Nom du pool: `tank` (nom par défaut)
   - Cliquer sur **Create**

#### 3. Créer un Volume iSCSI (Zvol)

1. Aller dans **Storage → Pools**

2. Cliquer sur **[⋮]** (3 points) à côté du pool → **Add Zvol**

3. **Configuration Zvol**
   - **Name**: `iscsi-lun1`
   - **Size**: `100 GiB` (selon besoin)
   - **Block size**: `16K` (optimal pour VM)
   - **Compression**: `lz4` (optionnel mais recommandé)

4. Cliquer sur **Save**

---

## Partie 2: Configurer iSCSI sur le SAN (Target)

### Étape 1: Activer le Service iSCSI

1. Aller dans **Services → iSCSI**
2. Basculer le toggle sur **ON**
3. Cliquer sur l'icône **✏️ (crayon)** → Cocher **"Start Automatically"**
4. Sauvegarder

### Étape 2: Créer un Portal

> 💡 Le Portal définit l'adresse IP et le port d'écoute du service iSCSI

1. **Sharing → Block Shares (iSCSI) → Portals → Add**

2. **Configuration Portal**
   - **Description**: `Main Portal`
   - **IP Address**: 
     - `0.0.0.0:3260` (écoute sur toutes les interfaces)
     - **OU** `192.168.1.100:3260` (IP spécifique du SAN)
   - **Port**: `3260` (port iSCSI standard)

3. Cliquer sur **Submit**

### Étape 3: Créer un Initiator Group

> 💡 L'Initiator Group définit quels clients peuvent se connecter

1. **Onglet "Initiators Groups" → Add**

2. **Configuration**
   - **Laisser vide** = tous les initiators autorisés ⚠️ (moins sécurisé)
   - **OU** ajouter les IQN spécifiques des clients:
     ```
     iqn.2025-01.com.monentreprise:proxmox01
     iqn.2025-01.com.monentreprise:proxmox02
     ```

3. Cliquer sur **Submit**

### Étape 4: Créer un Extent

> 💡 L'Extent représente le volume de stockage à partager

1. **Onglet "Extents" → Add**

2. **Configuration Extent**
   - **Name**: `extent-lun1`
   - **Extent Type**: `Device`
   - **Device**: `tank/iscsi-lun1` (sélectionner le Zvol créé)
   - **Logical Block Size**: `512` (par défaut)

3. Cliquer sur **Submit**

### Étape 5: Créer un Target

> 💡 Le Target est l'identifiant iSCSI visible par les clients

1. **Onglet "Targets" → Add**

2. **Configuration Target**
   - **Target Name**: `iqn.2025-01.com.monentreprise:storage.lun1`
     - Format: `iqn.YYYY-MM.reverse-domain:identifier`
   - **Target Alias**: `Storage LUN 1` (optionnel)
   - **Portal Group**: Sélectionner celui créé (Main Portal)
   - **Initiator Group**: Sélectionner celui créé

3. Cliquer sur **Submit**

### Étape 6: Associer Extent au Target

> 💡 Cette étape lie le volume de stockage au Target

1. **Onglet "Associated Targets" → Add**

2. **Configuration Association**
   - **Target**: Sélectionner le target créé
   - **LUN ID**: `0` (premier LUN)
   - **Extent**: `extent-lun1`

3. Cliquer sur **Submit**

### ✅ Configuration SAN Terminée!

Le SAN est maintenant prêt à accepter des connexions iSCSI.

---

## Partie 3: Connexion côté Client (Initiator)

### Option A: Proxmox - Méthode GUI (Recommandé)

#### Configuration via Interface Web

1. **Proxmox Web UI → Datacenter → Storage**

2. **Add → iSCSI**

3. **Remplir les informations**
   - **ID**: `san-iscsi` (nom du storage dans Proxmox)
   - **Portal**: `192.168.1.100` (IP du SAN TrueNAS)
   - **Target**: Sélectionner dans la liste déroulante
     - Format: `iqn.2025-01.com.monentreprise:storage.lun1`
   - **Nodes**: Cocher les nœuds qui utiliseront ce storage
   - **Enable**: ✓ (coché)
   - **Content**: `Disk image`

4. Cliquer sur **Add**

5. **✅ C'est tout! Le stockage est prêt!** 🎉

---

### Option B: Proxmox - Méthode CLI (Alternative)

#### 1. Installer les outils iSCSI

```bash
apt update
apt install open-iscsi -y
```

#### 2. Configurer l'Initiator

```bash
nano /etc/iscsi/initiatorname.iscsi
```

**Contenu du fichier:**
```ini
InitiatorName=iqn.2025-01.com.monentreprise:proxmox01
```

> 💡 Cet IQN doit être unique pour chaque initiator

#### 3. Découvrir les Targets disponibles

```bash
iscsiadm -m discovery -t sendtargets -p 192.168.1.100
```

**Résultat attendu:**
```
192.168.1.100:3260,1 iqn.2025-01.com.monentreprise:storage.lun1
```

#### 4. Se connecter au Target

```bash
iscsiadm -m node \
  --targetname iqn.2025-01.com.monentreprise:storage.lun1 \
  --portal 192.168.1.100 \
  --login
```

**Résultat:**
```
Logging in to [iface: default, target: iqn.2025-01.com.monentreprise:storage.lun1, portal: 192.168.1.100,3260]
Login to [iface: default, target: iqn.2025-01.com.monentreprise:storage.lun1, portal: 192.168.1.100,3260] successful.
```

#### 5. Activer la Connexion Automatique au Boot

```bash
iscsiadm -m node \
  --targetname iqn.2025-01.com.monentreprise:storage.lun1 \
  --portal 192.168.1.100 \
  -o update -n node.startup -v automatic
```

#### 6. Redémarrer le service (optionnel)

```bash
systemctl restart iscsid open-iscsi
```

---

### Option C: Windows - Initiator iSCSI

#### 1. Ouvrir l'Initiator iSCSI

1. Ouvrir **Server Manager** ou **iSCSI Initiator** depuis le Panneau de configuration
2. Si demandé, activer le service iSCSI

#### 2. Configurer le Target

1. **Onglet "Discovery" → Discover Portal**
   - Entrer l'IP du SAN: `192.168.1.100`
   - Port: `3260`
   - Cliquer sur **OK**

2. **Onglet "Targets"**
   - Le target devrait apparaître avec statut **Inactive**
   - Sélectionner le target
   - Cliquer sur **Connect**
   - Cocher **"Enable multi-path"** (si plusieurs chemins)
   - Cocher **"Add this connection to the list of Favorite Targets"**
   - Cliquer sur **OK**

#### 3. Initialiser le Disque

1. Ouvrir **Disk Management** (`diskmgmt.msc`)
2. Le nouveau disque iSCSI apparaît comme **Offline**
3. Clic droit → **Online**
4. Clic droit → **Initialize Disk** → Choisir **GPT**
5. Créer un nouveau volume et formater (NTFS/ReFS)

---

## Vérifications et Tests

### Sur le Client Proxmox

#### Vérifier les Sessions Actives

```bash
# Voir les sessions iSCSI actives
iscsiadm -m session

# Résultat attendu:
# tcp: [1] 192.168.1.100:3260,1 iqn.2025-01.com.monentreprise:storage.lun1 (non-flash)
```

#### Lister les Disques

```bash
lsblk
```

**Résultat attendu:**
```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   32G  0 disk 
├─sda1   8:1    0  512M  0 part /boot/efi
└─sda2   8:2    0 31.5G  0 part /
sdb      8:16   0  100G  0 disk  ← Nouveau disque iSCSI
```

#### Vérifier les Informations du Disque iSCSI

```bash
lsscsi
```

```bash
# Détails sur le disque
fdisk -l /dev/sdb
```

### Dans Proxmox Web UI

1. **Datacenter → Storage**
2. Le storage `san-iscsi` devrait être **actif** (icône verte ✓)
3. Vérifier l'espace disponible

### Test Final - Créer une VM

1. **Créer une nouvelle VM**
2. **Étape "Hard Disk"**
   - **Storage**: Sélectionner `san-iscsi`
   - **Disk size**: 10 GB (test)
3. Si la VM se crée avec succès → **✅ SUCCÈS!**

---

## Schéma Architecture

### Vue d'ensemble du Réseau iSCSI

```
┌─────────────────────────────────────────────────────┐
│           RÉSEAU IP (VLAN ou Segment dédié)         │
│                    192.168.1.0/24                   │
└─────────────────────────────────────────────────────┘
              │                           │
              │                           │
┌─────────────▼───────────────┐  ┌───────▼─────────────────────┐
│   PROXMOX 1 (Initiator)     │  │   PROXMOX 2 (Initiator)     │
│   192.168.1.10              │  │   192.168.1.11              │
│   IQN: ...proxmox01         │  │   IQN: ...proxmox02         │
│                             │  │                             │
│   [sdb] 100GB iSCSI disk    │  │   [sdb] 100GB iSCSI disk    │
└─────────────────────────────┘  └─────────────────────────────┘
              │                           │
              │         Port 3260         │
              └──────────┬────────────────┘
                         │
            ┌────────────▼────────────┐
            │   SAN TrueNAS (Target)  │
            │   192.168.1.100         │
            │   Port: 3260            │
            │                         │
            │   Target IQN:           │
            │   ...storage.lun1       │
            │                         │
            │   Pool: tank            │
            │   ├── Zvol: iscsi-lun1 │
            │   │   Size: 100GB       │
            │   │   Block: 16K        │
            │   └── [Extent]          │
            └─────────────────────────┘
                      │
            ┌─────────▼─────────┐
            │   Disques physiques│
            │   [RAID Mirror]    │
            │   Disk 1: 500GB    │
            │   Disk 2: 500GB    │
            └────────────────────┘
```

### Flux de Communication iSCSI

```
┌──────────────┐                              ┌──────────────┐
│  Initiator   │                              │    Target    │
│  (Proxmox)   │                              │  (TrueNAS)   │
└──────┬───────┘                              └──────┬───────┘
       │                                             │
       │  1. Discovery (Find Targets)               │
       ├────────────────────────────────────────────►
       │                                             │
       │  2. List of Available Targets              │
       │◄────────────────────────────────────────────┤
       │                                             │
       │  3. Login (Connect to Target)              │
       ├────────────────────────────────────────────►
       │                                             │
       │  4. Authentication & Session Setup         │
       │◄───────────────────────────────────────────►│
       │                                             │
       │  5. SCSI Commands (Read/Write)             │
       │◄───────────────────────────────────────────►│
       │                                             │
       │  6. Data Transfer                          │
       │◄───────────────────────────────────────────►│
       │                                             │
```

---

## Séquence pour l'Examen

### 🔑 Ordre de Configuration - Côté SAN (Target)

```
1. Portal
   └─→ Point d'accès réseau (IP:3260)
   
2. Initiator Group
   └─→ Qui peut se connecter (liste d'IQN ou "tous")
   
3. Extent
   └─→ Le volume à partager (Zvol)
   
4. Target
   └─→ L'identifiant iSCSI (IQN du Target)
   
5. Association
   └─→ Lier Target + Extent (avec LUN ID)
```

### 🔑 Ordre de Configuration - Côté Client (Initiator)

```
1. Installation
   └─→ apt install open-iscsi
   
2. Configuration IQN
   └─→ /etc/iscsi/initiatorname.iscsi
   
3. Discovery
   └─→ iscsiadm -m discovery ... (Trouver les targets)
   
4. Login
   └─→ iscsiadm -m node --login (Se connecter)
   
5. Auto-start
   └─→ node.startup = automatic
   
6. Utilisation
   └─→ lsblk, mkfs, mount
```

---

## Commandes Essentielles

### Diagnostic iSCSI sur Linux

```bash
# Voir toutes les sessions actives
iscsiadm -m session

# Détails d'une session
iscsiadm -m session -P 3

# Lister tous les targets découverts
iscsiadm -m node

# Redécouvrir les targets
iscsiadm -m discovery -t sendtargets -p 192.168.1.100

# Se déconnecter d'un target
iscsiadm -m node \
  --targetname iqn.2025-01.com.monentreprise:storage.lun1 \
  --logout

# Supprimer un target de la config
iscsiadm -m node \
  --targetname iqn.2025-01.com.monentreprise:storage.lun1 \
  -o delete

# Vérifier les logs
journalctl -u iscsid -f
journalctl -u open-iscsi -f
```

### Tests de Performance

```bash
# Test de débit avec dd
dd if=/dev/zero of=/dev/sdb bs=1M count=1000 oflag=direct

# Test avec fio (plus précis)
apt install fio -y

fio --name=randwrite --ioengine=libaio --iodepth=16 \
    --rw=randwrite --bs=4k --direct=1 --size=1G \
    --numjobs=4 --runtime=60 --group_reporting \
    --filename=/dev/sdb
```

### Monitoring du SAN (TrueNAS)

```bash
# Via SSH sur TrueNAS
# Voir les connexions actives
ctladm devlist
ctladm portlist

# Statistiques I/O
iostat -x 1

# Voir les sessions iSCSI
ctladm islist
```

---

## Troubleshooting

### Problème: Target non découvert

**Symptômes:**
```bash
iscsiadm -m discovery -t sendtargets -p 192.168.1.100
# Aucun résultat
```

**Solutions:**
1. ✅ Vérifier que le service iSCSI est actif sur TrueNAS
2. ✅ Vérifier le firewall (port 3260 ouvert)
3. ✅ Ping vers le SAN: `ping 192.168.1.100`
4. ✅ Tester avec telnet: `telnet 192.168.1.100 3260`

### Problème: Login échoue

**Symptômes:**
```
iscsiadm: Login failed to authenticate with target
```

**Solutions:**
1. ✅ Vérifier l'Initiator Group sur TrueNAS
2. ✅ Vérifier l'IQN de l'initiator: `cat /etc/iscsi/initiatorname.iscsi`
3. ✅ Vérifier les logs: `journalctl -u iscsid -n 50`

### Problème: Disque non visible

**Symptômes:**
```bash
lsblk  # Le disque iSCSI n'apparaît pas
```

**Solutions:**
1. ✅ Vérifier la session: `iscsiadm -m session`
2. ✅ Rescanner les disques: `echo "- - -" > /sys/class/scsi_host/host*/scan`
3. ✅ Vérifier les logs kernel: `dmesg | grep scsi`

### Problème: Performance lente

**Causes possibles:**
- Réseau saturé ou mal configuré
- MTU non optimisé (recommandé: Jumbo Frames 9000)
- Disques lents sur le SAN
- I/O queue trop petite

**Solutions:**
```bash
# Activer Jumbo Frames (si supporté)
ip link set eth1 mtu 9000

# Optimiser I/O scheduler
echo deadline > /sys/block/sdb/queue/scheduler

# Augmenter queue depth
echo 128 > /sys/block/sdb/device/queue_depth
```

---

## Bonnes Pratiques

### Réseau

> ✅ **Utiliser un réseau dédié** pour le trafic iSCSI (VLAN séparé)

> ✅ **Activer les Jumbo Frames** (MTU 9000) pour de meilleures performances

> ✅ **Utiliser plusieurs chemins** (Multipath) pour la redondance

### Sécurité

> ⚠️ **Toujours** limiter les Initiator Groups avec des IQN spécifiques

> ⚠️ **Activer CHAP** (Challenge-Handshake Authentication Protocol) pour l'authentification

> ⚠️ **Segmenter le réseau** iSCSI (pas d'accès Internet direct)

### Performance

> 💡 **Utiliser SSD** pour les volumes iSCSI critiques

> 💡 **Configurer ZFS ARC** correctement (cache read)

> 💡 **Sync writes** : Ajuster selon le use case (sync=standard pour VM)

### Monitoring

> 📊 **Surveiller** les latences I/O régulièrement

> 📊 **Configurer des alertes** sur le remplissage du pool

> 📊 **Logs** : Activer les logs détaillés pendant le debug

---

## Configuration CHAP (Authentification)

### Sur TrueNAS (Target)

1. **Sharing → Block Shares (iSCSI) → Portals**
2. Éditer le Portal → **Discovery Authentication Method**: `CHAP`
3. **Authorized Access** → Add
   - **Group ID**: 1
   - **User**: `iscsi-user`
   - **Secret**: `Mot_de_passe_complexe_12345` (12-16 caractères)
   - **Peer User**: (optionnel pour Mutual CHAP)
   - **Peer Secret**: (optionnel)

### Sur Proxmox (Initiator)

```bash
# Éditer le fichier de config
nano /etc/iscsi/iscsid.conf
```

**Décommenter et configurer:**
```conf
node.session.auth.authmethod = CHAP
node.session.auth.username = iscsi-user
node.session.auth.password = Mot_de_passe_complexe_12345
```

**Redémarrer le service:**
```bash
systemctl restart iscsid open-iscsi
```

**Reconnecter:**
```bash
iscsiadm -m node --login
```

---

## Multipath (Chemins Multiples)

### Pourquoi Multipath?

- ✅ **Redondance**: Si un chemin tombe, l'autre prend le relais
- ✅ **Performance**: Load balancing entre les chemins
- ✅ **Haute disponibilité**: Pas de downtime

### Configuration sur Proxmox

#### 1. Installer multipath-tools

```bash
apt install multipath-tools -y
```

#### 2. Configurer multipath

```bash
nano /etc/multipath.conf
```

**Configuration de base:**
```conf
defaults {
    user_friendly_names yes
    path_grouping_policy multibus
    failback immediate
    no_path_retry queue
}

blacklist {
    devnode "^sda"  # Exclure le disque système
}
```

#### 3. Activer et démarrer

```bash
systemctl enable multipathd
systemctl start multipathd
```

#### 4. Vérifier

```bash
multipath -ll
```

**Résultat attendu:**
```
mpath0 (3600...) dm-0 TrueNAS,iSCSI Disk
size=100G features='1 queue_if_no_path' hwhandler='0' wp=rw
├─ 3:0:0:0 sdb 8:16 active ready running
└─ 4:0:0:0 sdc 8:32 active ready running
```

---

## Ressources Supplémentaires

### Documentation Officielle
- [[TrueNAS Documentation](https://www.truenas.com/docs/)](https://www.truenas.com/docs/)
- [[Proxmox Storage Documentation](https://pve.proxmox.com/wiki/Storage)](https://pve.proxmox.com/wiki/Storage)
- [[Linux iSCSI Initiator Guide](https://linux-iscsi.org/)](https://linux-iscsi.org/)

### RFC et Standards
- **RFC 3720**: iSCSI Protocol Specification
- **RFC 3721**: iSCSI Naming and Discovery

### Outils Utiles
- **WireShark**: Pour analyser le trafic iSCSI
- **iperf3**: Pour tester la bande passante réseau
- **fio**: Pour les benchmarks de performance I/O

---

## Checklist Rapide pour l'Examen

### ✅ Côté SAN (5 étapes)
- [ ] Portal créé (IP:3260)
- [ ] Initiator Group configuré
- [ ] Extent créé (Zvol)
- [ ] Target créé (IQN)
- [ ] Association Target ↔ Extent

### ✅ Côté Client (5 étapes)
- [ ] open-iscsi installé
- [ ] IQN configuré dans initiatorname.iscsi
- [ ] Discovery exécutée
- [ ] Login effectué
- [ ] Auto-start activé

### ✅ Vérifications
- [ ] `iscsiadm -m session` affiche la session
- [ ] `lsblk` affiche le nouveau disque
- [ ] Création de VM avec storage iSCSI fonctionne

---

*Dernière mise à jour: Janvier 2026*
*Guide créé pour les examens EPHEC 3TI - Administration Réseau*

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guide Complet: FSMO et GPO dans Active Directory</h1>
<h2>Table des matières</h2>
<ul>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#les-r%C3%B4les-fsmo">Les Rôles FSMO</a>
<ul>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#cest-quoi-les-r%C3%B4les-fsmo">C'est quoi les rôles FSMO?</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#les-5-r%C3%B4les-fsmo-en-d%C3%A9tail">Les 5 rôles FSMO en détail</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#comment-voir-qui-d%C3%A9tient-les-r%C3%B4les">Comment voir qui détient les rôles</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#transf%C3%A9rer-un-r%C3%B4le-fsmo">Transférer un rôle FSMO</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#bonnes-pratiques-fsmo">Bonnes pratiques FSMO</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#les-gpo-group-policy-objects">Les GPO (Group Policy Objects)</a>
<ul>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#cest-quoi-les-gpo">C'est quoi les GPO?</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#structure-dune-gpo">Structure d'une GPO</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#ordre-dapplication-lsdou">Ordre d'application (LSDOU)</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#cr%C3%A9er-et-configurer-une-gpo">Créer et configurer une GPO</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#exemples-de-gpo-courantes">Exemples de GPO courantes</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#options-avanc%C3%A9es">Options avancées</a></li>
<li><a href="https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#d%C3%A9pannage-gpo">Dépannage GPO</a></li>
</ul>
</li>
</ul>
<hr>
<h1>Les Rôles FSMO</h1>
<h2>C'est quoi les rôles FSMO?</h2>
<h3>Définition</h3>
<p><strong>FSMO</strong> = <strong>Flexible Single Master Operations</strong></p>
<p>Dans Active Directory, certaines opérations ne peuvent être effectuées que par <strong>UN SEUL</strong> contrôleur de domaine à la fois pour éviter les conflits. Ces responsabilités spéciales sont les <strong>rôles FSMO</strong>.</p>
<h3>Analogie</h3>
<blockquote>
<p>💡 C'est comme avoir plusieurs employés dans un bureau, mais:</p>
<ul>
<li><strong>UN SEUL</strong> a la clé du coffre-fort</li>
<li><strong>UN SEUL</strong> peut signer les chèques</li>
<li><strong>UN SEUL</strong> peut modifier le règlement intérieur</li>
</ul>
</blockquote>
<p>Cela garantit la cohérence et évite les conflits dans la base de données Active Directory.</p>
<hr>
<h2>Les 5 rôles FSMO en détail</h2>
<h3>🌲 Niveau FORÊT (2 rôles - 1 seul par forêt)</h3>
<hr>
<h3>1. Schema Master</h3>
<h4>📋 Rôle</h4>
<p>Gère les <strong>modifications du schéma</strong> Active Directory</p>
<h4>Responsabilités</h4>
<ul>
<li>✅ Modifier la structure de la base de données AD</li>
<li>✅ Ajouter de nouveaux attributs ou classes d'objets</li>
<li>✅ Mises à jour du schéma (ex: lors d'upgrade Exchange, SCCM)</li>
</ul>
<h4>Quand il intervient</h4>
<ul>
<li>Installation d'Exchange Server</li>
<li>Extension du schéma pour de nouvelles applications</li>
<li>Upgrade de version d'AD</li>
</ul>
<h4>Impact si KO</h4>
<p>🟡 <strong>Moyen</strong></p>
<ul>
<li>❌ Tu ne peux pas modifier le schéma</li>
<li>✅ Les opérations quotidiennes continuent normalement</li>
</ul>
<hr>
<h3>2. Domain Naming Master</h3>
<h4>📋 Rôle</h4>
<p>Gère l'<strong>ajout et la suppression de domaines</strong> dans la forêt</p>
<h4>Responsabilités</h4>
<ul>
<li>✅ Ajouter de nouveaux domaines à la forêt</li>
<li>✅ Supprimer des domaines existants</li>
<li>✅ S'assurer que les noms de domaines sont uniques</li>
</ul>
<h4>Quand il intervient</h4>
<ul>
<li>Création d'un nouveau domaine enfant</li>
<li>Ajout d'un nouveau domaine à la forêt</li>
</ul>
<h4>Impact si KO</h4>
<p>🟡 <strong>Moyen</strong></p>
<ul>
<li>❌ Tu ne peux pas ajouter/supprimer de domaines</li>
<li>✅ Les opérations quotidiennes continuent</li>
</ul>
<hr>
<h3>🏢 Niveau DOMAINE (3 rôles - 1 par domaine)</h3>
<hr>
<h3>3. PDC Emulator ⭐ (LE PLUS IMPORTANT!)</h3>
<h4>📋 Rôle</h4>
<p>Émule un ancien contrôleur de domaine principal (legacy)</p>
<h4>Responsabilités</h4>
<ul>
<li>🕐 <strong>Synchronisation de l'heure</strong> → Source de temps pour tout le domaine</li>
<li>🔑 <strong>Changements de mots de passe</strong> → Traité en priorité</li>
<li>🔒 <strong>Verrouillages de compte</strong> → Gère les lockouts</li>
<li>📜 <strong>Modifications de GPO</strong> → Traite les changements de stratégies de groupe</li>
<li>🔄 <strong>Réplication prioritaire</strong> → Reçoit les changements en premier</li>
</ul>
<h4>Quand il intervient</h4>
<ul>
<li><strong>TOUT LE TEMPS!</strong> C'est le rôle le plus actif</li>
<li>À chaque changement de mot de passe</li>
<li>À chaque application de GPO</li>
</ul>
<h4>Impact si KO</h4>
<p>🔴 <strong>CRITIQUE</strong></p>
<ul>
<li>❌ Problèmes d'authentification</li>
<li>❌ Désynchronisation de l'heure</li>
<li>❌ Les GPO ne se mettent pas à jour correctement</li>
<li>❌ Verrouillages de comptes non détectés</li>
</ul>
<hr>
<h3>4. RID Master</h3>
<h4>📋 Rôle</h4>
<p>Gère l'<strong>allocation des pools de RID</strong> (Relative Identifier)</p>
<h4>Responsabilités</h4>
<ul>
<li>✅ Distribuer des blocs de RID aux DC</li>
<li>✅ Chaque objet AD a un SID = Domain SID + RID</li>
<li>✅ Empêcher les doublons de SID</li>
</ul>
<h4>Explication RID</h4>
<pre><code>SID complet = S-1-5-21-1234567890-1234567890-1234567890-1001
                               [Domain SID]              [RID]
</code></pre>
<p><strong>Le RID Master distribue des "packs" de RID à chaque DC:</strong></p>
<pre><code>DC1 reçoit: 1000-1499
DC2 reçoit: 1500-1999
DC3 reçoit: 2000-2499
etc.
</code></pre>
<h4>Quand il intervient</h4>
<ul>
<li>Création de nouveaux objets (users, groupes, ordinateurs)</li>
<li>Quand un DC épuise son pool de RID</li>
</ul>
<h4>Impact si KO</h4>
<p>🟡 <strong>Moyen à court terme</strong></p>
<ul>
<li>✅ Les DC peuvent créer des objets avec leur pool existant</li>
<li>❌ Quand un DC épuise son pool → il ne peut plus créer d'objets</li>
<li>❌ À long terme = problème critique</li>
</ul>
<hr>
<h3>5. Infrastructure Master</h3>
<h4>📋 Rôle</h4>
<p>Gère les <strong>références entre domaines</strong></p>
<h4>Responsabilités</h4>
<ul>
<li>✅ Met à jour les références d'objets entre domaines</li>
<li>✅ Maintient les SID et noms d'objets dans les groupes multi-domaines</li>
</ul>
<h4>Exemple d'utilisation</h4>
<pre><code>Domaine A: Groupe "Admins Global"
           └── Contient: User1 du Domaine B

Si User1 change de nom dans Domaine B,
l'Infrastructure Master met à jour cette info dans Domaine A
</code></pre>
<h4>Quand il intervient</h4>
<ul>
<li>Environnements <strong>multi-domaines</strong></li>
<li>Groupes universels avec membres de différents domaines</li>
</ul>
<h4>Impact si KO</h4>
<p>🟢 <strong>Faible</strong> (si un seul domaine)</p>
<ul>
<li>✅ Pas d'impact dans un environnement mono-domaine</li>
<li>❌ Impact seulement si plusieurs domaines dans la forêt</li>
</ul>
<hr>
<h2>Tableau Récapitulatif FSMO</h2>

Rôle | Portée | Criticité | Fonction principale
-- | -- | -- | --
Schema Master | Forêt | 🟡 Moyen | Modifications schéma AD
Domain Naming Master | Forêt | 🟡 Moyen | Ajout/suppression domaines
PDC Emulator ⭐ | Domaine | 🔴 CRITIQUE | Temps, passwords, GPO
RID Master | Domaine | 🟡 Moyen | Attribution RID
Infrastructure Master | Domaine | 🟢 Faible | Références inter-domaines


<hr>
<h2>Bonnes Pratiques GPO</h2>
<h3>✅ Nommer clairement les GPO</h3>
<pre><code>✅ Bon: "GPO-Securite-MotDePasse-Fort"
✅ Bon: "GPO-Marketing-Restrictions-USB"
❌ Mauvais: "GPO1"
❌ Mauvais: "Nouvelle GPO"
</code></pre>
<p><strong>Convention de nommage recommandée:</strong></p>
<pre><code>GPO-[Fonction]-[Cible]-[Description]

Exemples:
- GPO-Security-Domain-PasswordPolicy
- GPO-Deploy-IT-Chrome
- GPO-Restriction-Marketing-USB
</code></pre>
<hr>
<h3>✅ Documenter les GPO</h3>
<ul>
<li>Ajouter une <strong>description</strong> claire dans les propriétés de la GPO</li>
<li>Maintenir un <strong>tableau Excel</strong> des GPO avec:
<ul>
<li>Nom de la GPO</li>
<li>Fonction</li>
<li>OU liée</li>
<li>Date de création</li>
<li>Créé par</li>
<li>Notes</li>
</ul>
</li>
</ul>
<hr>
<h3>✅ Tester avant déploiement</h3>
<ol>
<li>Créer une <strong>OU de test</strong></li>
<li>Déplacer quelques ordinateurs/users tests</li>
<li>Appliquer la GPO à l'OU de test</li>
<li>Valider le comportement</li>
<li>Déployer en production</li>
</ol>
<hr>
<h3>✅ Sauvegarder les GPO régulièrement</h3>
<pre><code class="language-powershell"># Sauvegarder toutes les GPO
Backup-GPO -All -Path C:\Backup-GPO\$(Get-Date -Format "yyyy-MM-dd")

# Script automatisé
$BackupPath = "\\server\GPO-Backups\$(Get-Date -Format 'yyyy-MM-dd')"
New-Item -Path $BackupPath -ItemType Directory -Force
Backup-GPO -All -Path $BackupPath
</code></pre>
<hr>
<h3>✅ Éviter de multiplier les GPO</h3>
<ul>
<li>Une GPO peut contenir <strong>plusieurs paramètres</strong></li>
<li>Regrouper les paramètres similaires</li>
<li>Exemple: "GPO-Security-Global" peut contenir:
<ul>
<li>Politique de mot de passe</li>
<li>Verrouillage écran</li>
<li>Pare-feu</li>
<li>Désactivation USB</li>
</ul>
</li>
</ul>
<blockquote>
<p>💡 Mieux vaut <strong>10 GPO bien organisées</strong> que 100 GPO avec 1 paramètre chacune</p>
</blockquote>
<hr>
<h3>✅ Utiliser le Filtrage de Sécurité</h3>
<p>Plus précis que créer des OU pour chaque cas</p>
<p><strong>Exemple:</strong>
Au lieu de créer "OU-Admins-IT" juste pour une GPO, utilise le groupe "IT-Admins" avec le filtrage de sécurité</p>
<hr>
<h3>✅ Désactiver les sections inutilisées</h3>
<p>Si une GPO n'utilise que <strong>Computer Configuration</strong>, désactiver <strong>User Configuration</strong>:</p>
<pre><code>Clic droit sur la GPO → GPO Status → User Configuration Settings Disabled
</code></pre>
<p><strong>Avantages:</strong></p>
<ul>
<li>✅ Performance améliorée</li>
<li>✅ Temps de démarrage/connexion réduit</li>
</ul>
<hr>
<h2>Schéma d'Application des GPO</h2>
<pre><code>┌─────────────────────────────────────────────────────┐
│              UTILISATEUR SE CONNECTE                 │
└────────────────────┬────────────────────────────────┘
                     │
        ┌────────────▼────────────┐
        │   1. Local GPO          │
        │   (gpedit.msc)          │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   2. Site GPO           │
        │   (rare)                │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   3. Domain GPO         │
        │   (politique globale)   │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   4. OU GPO             │
        │   (plus spécifique)     │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   5. Sous-OU GPO        │
        │   (encore + spécifique) │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   CONFIGURATION FINALE  │
        │   (dernière GPO gagne)  │
        └─────────────────────────┘
</code></pre>
<hr>
<h2>Outils Avancés de Diagnostic</h2>
<h3>Group Policy Modeling</h3>
<p>Simuler l'application de GPO <strong>AVANT</strong> de les déployer</p>
<pre><code>Group Policy Management
→ Clic droit sur "Group Policy Modeling"
→ Next
→ Sélectionner User et Computer
→ Simuler le résultat
</code></pre>
<h3>Group Policy Results</h3>
<p>Voir les GPO <strong>réellement appliquées</strong> sur un ordinateur/utilisateur</p>
<pre><code>Group Policy Management
→ Clic droit sur "Group Policy Results"
→ Next
→ Sélectionner le computer et user
→ Voir le rapport détaillé
</code></pre>
<hr>
<h2>Ressources Supplémentaires</h2>
<h3>Documentation Officielle</h3>
<ul>
<li><a href="https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/">Microsoft Docs - Group Policy</a></li>
<li><a href="https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/fsmo-roles">Microsoft Docs - FSMO Roles</a></li>
<li><a href="https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/">Active Directory Best Practices</a></li>
</ul>
<h3>Outils Tiers</h3>
<ul>
<li><strong>ADMX Templates</strong>: Microsoft Security Compliance Toolkit</li>
<li><strong>PolicyPak</strong>: Gestion avancée de GPO</li>
<li><strong>SDM Software</strong>: Group Policy Management Tools</li>
</ul>
<hr>
<p><em>Dernière mise à jour: Janvier 2026</em>
<em>Guide créé pour les examens EPHEC 3TI - Administration Réseau et Systèmes</em></p></body></html><!--EndFragment-->
</body>
</html># Guide Complet: FSMO et GPO dans Active Directory

## Table des matières
- [[Les Rôles FSMO](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#les-r%C3%B4les-fsmo)](#les-rôles-fsmo)
  - [[C'est quoi les rôles FSMO?](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#cest-quoi-les-r%C3%B4les-fsmo)](#cest-quoi-les-rôles-fsmo)
  - [[Les 5 rôles FSMO en détail](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#les-5-r%C3%B4les-fsmo-en-d%C3%A9tail)](#les-5-rôles-fsmo-en-détail)
  - [[Comment voir qui détient les rôles](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#comment-voir-qui-d%C3%A9tient-les-r%C3%B4les)](#comment-voir-qui-détient-les-rôles)
  - [[Transférer un rôle FSMO](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#transf%C3%A9rer-un-r%C3%B4le-fsmo)](#transférer-un-rôle-fsmo)
  - [[Bonnes pratiques FSMO](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#bonnes-pratiques-fsmo)](#bonnes-pratiques-fsmo)
- [[Les GPO (Group Policy Objects)](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#les-gpo-group-policy-objects)](#les-gpo-group-policy-objects)
  - [[C'est quoi les GPO?](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#cest-quoi-les-gpo)](#cest-quoi-les-gpo)
  - [[Structure d'une GPO](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#structure-dune-gpo)](#structure-dune-gpo)
  - [[Ordre d'application (LSDOU)](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#ordre-dapplication-lsdou)](#ordre-dapplication-lsdou)
  - [[Créer et configurer une GPO](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#cr%C3%A9er-et-configurer-une-gpo)](#créer-et-configurer-une-gpo)
  - [[Exemples de GPO courantes](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#exemples-de-gpo-courantes)](#exemples-de-gpo-courantes)
  - [[Options avancées](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#options-avanc%C3%A9es)](#options-avancées)
  - [[Dépannage GPO](https://claude.ai/chat/5b58972e-45a0-4732-8023-b0d8da463b30#d%C3%A9pannage-gpo)](#dépannage-gpo)

---

# Les Rôles FSMO

## C'est quoi les rôles FSMO?

### Définition

**FSMO** = **Flexible Single Master Operations**

Dans Active Directory, certaines opérations ne peuvent être effectuées que par **UN SEUL** contrôleur de domaine à la fois pour éviter les conflits. Ces responsabilités spéciales sont les **rôles FSMO**.

### Analogie

> 💡 C'est comme avoir plusieurs employés dans un bureau, mais:
> - **UN SEUL** a la clé du coffre-fort
> - **UN SEUL** peut signer les chèques
> - **UN SEUL** peut modifier le règlement intérieur

Cela garantit la cohérence et évite les conflits dans la base de données Active Directory.

---

## Les 5 rôles FSMO en détail

### 🌲 Niveau FORÊT (2 rôles - 1 seul par forêt)

---

### 1. Schema Master

#### 📋 Rôle
Gère les **modifications du schéma** Active Directory

#### Responsabilités
- ✅ Modifier la structure de la base de données AD
- ✅ Ajouter de nouveaux attributs ou classes d'objets
- ✅ Mises à jour du schéma (ex: lors d'upgrade Exchange, SCCM)

#### Quand il intervient
- Installation d'Exchange Server
- Extension du schéma pour de nouvelles applications
- Upgrade de version d'AD

#### Impact si KO
🟡 **Moyen**
- ❌ Tu ne peux pas modifier le schéma
- ✅ Les opérations quotidiennes continuent normalement

---

### 2. Domain Naming Master

#### 📋 Rôle
Gère l'**ajout et la suppression de domaines** dans la forêt

#### Responsabilités
- ✅ Ajouter de nouveaux domaines à la forêt
- ✅ Supprimer des domaines existants
- ✅ S'assurer que les noms de domaines sont uniques

#### Quand il intervient
- Création d'un nouveau domaine enfant
- Ajout d'un nouveau domaine à la forêt

#### Impact si KO
🟡 **Moyen**
- ❌ Tu ne peux pas ajouter/supprimer de domaines
- ✅ Les opérations quotidiennes continuent

---

### 🏢 Niveau DOMAINE (3 rôles - 1 par domaine)

---

### 3. PDC Emulator ⭐ (LE PLUS IMPORTANT!)

#### 📋 Rôle
Émule un ancien contrôleur de domaine principal (legacy)

#### Responsabilités
- 🕐 **Synchronisation de l'heure** → Source de temps pour tout le domaine
- 🔑 **Changements de mots de passe** → Traité en priorité
- 🔒 **Verrouillages de compte** → Gère les lockouts
- 📜 **Modifications de GPO** → Traite les changements de stratégies de groupe
- 🔄 **Réplication prioritaire** → Reçoit les changements en premier

#### Quand il intervient
- **TOUT LE TEMPS!** C'est le rôle le plus actif
- À chaque changement de mot de passe
- À chaque application de GPO

#### Impact si KO
🔴 **CRITIQUE**
- ❌ Problèmes d'authentification
- ❌ Désynchronisation de l'heure
- ❌ Les GPO ne se mettent pas à jour correctement
- ❌ Verrouillages de comptes non détectés

---

### 4. RID Master

#### 📋 Rôle
Gère l'**allocation des pools de RID** (Relative Identifier)

#### Responsabilités
- ✅ Distribuer des blocs de RID aux DC
- ✅ Chaque objet AD a un SID = Domain SID + RID
- ✅ Empêcher les doublons de SID

#### Explication RID

```
SID complet = S-1-5-21-1234567890-1234567890-1234567890-1001
                               [Domain SID]              [RID]
```

**Le RID Master distribue des "packs" de RID à chaque DC:**
```
DC1 reçoit: 1000-1499
DC2 reçoit: 1500-1999
DC3 reçoit: 2000-2499
etc.
```

#### Quand il intervient
- Création de nouveaux objets (users, groupes, ordinateurs)
- Quand un DC épuise son pool de RID

#### Impact si KO
🟡 **Moyen à court terme**
- ✅ Les DC peuvent créer des objets avec leur pool existant
- ❌ Quand un DC épuise son pool → il ne peut plus créer d'objets
- ❌ À long terme = problème critique

---

### 5. Infrastructure Master

#### 📋 Rôle
Gère les **références entre domaines**

#### Responsabilités
- ✅ Met à jour les références d'objets entre domaines
- ✅ Maintient les SID et noms d'objets dans les groupes multi-domaines

#### Exemple d'utilisation

```
Domaine A: Groupe "Admins Global"
           └── Contient: User1 du Domaine B

Si User1 change de nom dans Domaine B,
l'Infrastructure Master met à jour cette info dans Domaine A
```

#### Quand il intervient
- Environnements **multi-domaines**
- Groupes universels avec membres de différents domaines

#### Impact si KO
🟢 **Faible** (si un seul domaine)
- ✅ Pas d'impact dans un environnement mono-domaine
- ❌ Impact seulement si plusieurs domaines dans la forêt

---

## Tableau Récapitulatif FSMO

| Rôle | Portée | Criticité | Fonction principale |
|------|--------|-----------|---------------------|
| **Schema Master** | Forêt | 🟡 Moyen | Modifications schéma AD |
| **Domain Naming Master** | Forêt | 🟡 Moyen | Ajout/suppression domaines |
| **PDC Emulator** ⭐ | Domaine | 🔴 **CRITIQUE** | Temps, passwords, GPO |
| **RID Master** | Domaine | 🟡 Moyen | Attribution RID |
| **Infrastructure Master** | Domaine | 🟢 Faible | Références inter-domaines |

---

## Comment voir qui détient les rôles?

### Méthode 1: PowerShell (la plus rapide) ⚡

```powershell
netdom query fsmo
```

**Résultat attendu:**
```
Schema master               exmu0001.bombadil.local
Domain naming master        exmu0001.bombadil.local
PDC                         exmu0001.bombadil.local
RID pool manager            exmu0001.bombadil.local
Infrastructure master       exmu0001.bombadil.local
```

**Alternative avec Get-ADDomain:**
```powershell
# Rôles au niveau domaine
Get-ADDomain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster

# Rôles au niveau forêt
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster
```

---

### Méthode 2: Interface graphique

#### Pour PDC, RID, Infrastructure

1. Ouvrir **Active Directory Users and Computers**
2. Clic droit sur le **domaine** (ex: `bombadil.local`)
3. Sélectionner **"Operations Masters..."**
4. 3 onglets disponibles:
   - **PDC** (PDC Emulator)
   - **RID** (RID Master)
   - **Infrastructure** (Infrastructure Master)

#### Pour Schema Master

1. **Enregistrer le snap-in Schema:**
   ```cmd
   regsvr32 schmmgmt.dll
   ```

2. **Ouvrir MMC:**
   - `mmc.exe`
   - File → Add/Remove Snap-in
   - Ajouter **"Active Directory Schema"**

3. **Voir le rôle:**
   - Clic droit sur **"Active Directory Schema"**
   - Sélectionner **"Operations Master"**

#### Pour Domain Naming Master

1. Ouvrir **Active Directory Domains and Trusts**
2. Clic droit sur la **racine** (tout en haut de l'arbre)
3. Sélectionner **"Operations Master..."**

---

## Transférer un rôle FSMO

### Transfert Normal (DC source fonctionnel)

#### PowerShell - Transférer TOUS les rôles

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "exmu0002" `
  -OperationMasterRole SchemaMaster, DomainNamingMaster, `
  PDCEmulator, RIDMaster, InfrastructureMaster
```

#### PowerShell - Transférer juste le PDC

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "exmu0002" `
  -OperationMasterRole PDCEmulator
```

#### Via Interface Graphique

1. Ouvrir l'outil correspondant au rôle (voir section précédente)
2. Dans l'onglet du rôle, cliquer sur **"Change..."**
3. Sélectionner le nouveau DC cible
4. Confirmer le transfert

---

### Saisie Forcée (DC source en panne) ⚠️

> ⚠️ **ATTENTION**: Cette opération est **IRRÉVERSIBLE**!  
> À faire seulement si le DC d'origine est **définitivement HS**!

#### PowerShell - FORCER le transfert

```powershell
# Forcer la saisie du rôle PDC Emulator
Move-ADDirectoryServerOperationMasterRole -Identity "exmu0002" `
  -OperationMasterRole PDCEmulator -Force
```

#### ntdsutil (méthode classique)

```cmd
ntdsutil
roles
connections
connect to server exmu0002
quit
seize pdc
quit
quit
```

**Pour saisir tous les rôles:**
```cmd
ntdsutil
roles
connections
connect to server exmu0002
quit
seize schema master
seize domain naming master
seize pdc
seize rid master
seize infrastructure master
quit
quit
```

---

## Bonnes Pratiques FSMO

### Placement des rôles

#### Option 1: Petit environnement (1-2 DC)

```
DC1: Tous les 5 rôles FSMO
DC2: Aucun rôle (backup/standby)
```

**Avantages:**
- ✅ Simple à gérer
- ✅ Pas de transferts de rôles nécessaires

#### Option 2: Environnement moyen (3+ DC)

```
DC1: Schema Master, Domain Naming Master, PDC Emulator
DC2: RID Master, Infrastructure Master
DC3+: Aucun rôle (réplication seulement)
```

**Avantages:**
- ✅ Meilleure répartition de charge
- ✅ Si DC1 tombe, le PDC est le seul rôle critique perdu
- ✅ Séparation des rôles critiques

---

### ⚠️ RÈGLE IMPORTANTE pour Infrastructure Master

> **Infrastructure Master ne doit PAS être sur un serveur de catalogue global (GC)** dans un environnement multi-domaines
>
> **OU** tous les DC doivent être GC

**Pourquoi?**

Si l'Infrastructure Master est sur un GC, il voit déjà toutes les informations de tous les domaines et ne détectera jamais les mises à jour à propager.

**Vérifier si un DC est GC:**
```powershell
Get-ADDomainController -Filter * | Select-Object Name, IsGlobalCatalog
```

---

## Questions d'Examen Fréquentes - FSMO

| Question | Réponse |
|----------|---------|
| Quel rôle gère les changements de mot de passe? | ✅ **PDC Emulator** |
| Quel rôle est nécessaire pour créer un nouveau domaine dans la forêt? | ✅ **Domain Naming Master** |
| Si un DC ne peut plus créer d'utilisateurs, quel rôle est probablement HS? | ✅ **RID Master** (pool épuisé) |
| Quel rôle synchronise l'heure du domaine? | ✅ **PDC Emulator** |
| Combien de Schema Master dans une forêt de 3 domaines? | ✅ **1 seul** (niveau forêt) |
| Combien de PDC Emulator dans une forêt de 3 domaines? | ✅ **3** (un par domaine) |
| Quel rôle gère les modifications du schéma AD? | ✅ **Schema Master** |
| Quel rôle distribue les pools de RID? | ✅ **RID Master** |

---

## Mnémonique pour retenir les FSMO

### "Sophie Découvre Parfaitement Rapidement Internet"

```
S → Schema Master
D → Domain Naming Master
P → PDC Emulator
R → RID Master
I → Infrastructure Master
```

### Ou par niveau:

```
FORÊT (2 rôles):
├── Schema Master        } Gèrent la structure globale
└── Domain Naming Master }

DOMAINE (3 rôles):
├── PDC Emulator         }
├── RID Master           } Gèrent les opérations quotidiennes
└── Infrastructure Master}
```

---

# Les GPO (Group Policy Objects)

## C'est quoi les GPO?

### Définition

**GPO** = **Group Policy Object** = Stratégie de groupe

Les GPO permettent de **configurer et contrôler** de manière centralisée des centaines d'ordinateurs et d'utilisateurs dans Active Directory.

### Analogie

> 💡 C'est comme un **règlement intérieur** d'une entreprise qui s'applique automatiquement à tous les employés.
>
> Au lieu de configurer chaque PC manuellement, tu crées **UNE règle** qui s'applique à tous!

---

## À quoi ça sert?

### ✅ Sécurité

- Complexité des mots de passe
- Verrouillage automatique de l'écran
- Désactiver USB
- Configuration du pare-feu Windows

### ✅ Déploiement

- Installer des logiciels automatiquement
- Mapper des lecteurs réseau
- Configurer des imprimantes
- Déployer des scripts

### ✅ Restrictions

- Bloquer l'accès au Panneau de configuration
- Désactiver l'invite de commande
- Empêcher la modification du fond d'écran
- Désactiver le Gestionnaire des tâches

### ✅ Configuration

- Scripts de démarrage/arrêt
- Fond d'écran d'entreprise
- Page d'accueil du navigateur
- Configuration de l'alimentation

---

## Structure d'une GPO

Une GPO contient **2 sections principales**:

### 1. Computer Configuration (Configuration ordinateur)

**S'applique à:** La machine, peu importe qui se connecte

**Exemples:**
- Installer un antivirus sur tous les PC
- Configurer le pare-feu
- Scripts de démarrage
- Paramètres de sécurité Windows

### 2. User Configuration (Configuration utilisateur)

**S'applique à:** L'utilisateur, peu importe où il se connecte

**Exemples:**
- Mapper un lecteur réseau personnel
- Fond d'écran
- Restrictions du Panneau de configuration
- Raccourcis sur le bureau

---

## Ordre d'Application (LSDOU)

Les GPO s'appliquent dans cet ordre:

```
L → Local (GPO locale sur le PC)
S → Site (GPO du site Active Directory)
D → Domain (GPO du domaine)
O → OU (GPO de l'Organizational Unit)
U → (pas de U, juste pour le mnémonique)
```

### Règle de priorité

**La dernière GPO appliquée gagne** (la plus proche de l'objet)

```
┌─────────────────────────────────────────────┐
│  Local GPO (ordinateur local)               │
│  Priorité: 1 (la plus faible)               │
└─────────────────┬───────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────┐
│  Site GPO (site AD)                         │
│  Priorité: 2                                │
└─────────────────┬───────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────┐
│  Domain GPO (domaine)                       │
│  Priorité: 3                                │
└─────────────────┬───────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────┐
│  OU GPO (unité organisationnelle)           │
│  Priorité: 4 (la plus forte) ⭐             │
└─────────────────────────────────────────────┘
```

### Exemple pratique

```
Domaine: GPO "Fond-Bleu" → Fond d'écran = BLEU
OU Compta: GPO "Fond-Rouge" → Fond d'écran = ROUGE

Résultat pour un user dans OU Compta:
→ Fond d'écran = ROUGE (l'OU gagne)
```

---

## Créer et Configurer une GPO

### Étape 1: Ouvrir Group Policy Management

```
Outils d'administration → Group Policy Management
OU
Exécuter: gpmc.msc
```

### Étape 2: Créer une nouvelle GPO

```
Group Policy Management
└── Forest: bombadil.local
    └── Domains
        └── bombadil.local
            └── Group Policy Objects
                → Clic droit → New
                → Nom: "GPO-Sécurité-Passwords"
                → OK
```

### Étape 3: Éditer la GPO

```
Clic droit sur "GPO-Sécurité-Passwords" → Edit
```

#### Exemple: Configurer la complexité des mots de passe

```
Computer Configuration
→ Policies
  → Windows Settings
    → Security Settings
      → Account Policies
        → Password Policy
          → "Password must meet complexity requirements"
            → Enabled
```

### Étape 4: Lier la GPO

```
Clic droit sur le Domaine (ou une OU)
→ "Link an Existing GPO..."
→ Sélectionner "GPO-Sécurité-Passwords"
→ OK
```

### Étape 5: Appliquer (sur le client)

Sur un PC du domaine:
```cmd
gpupdate /force
```

---

## Exemples de GPO Courantes

### 1. Politique de Mot de Passe Fort

**Chemin:**
```
Computer Configuration
→ Policies → Windows Settings → Security Settings
  → Account Policies → Password Policy
```

**Paramètres:**
- ✅ **Minimum password length**: 12 caractères
- ✅ **Password must meet complexity requirements**: Enabled
- ✅ **Maximum password age**: 90 days
- ✅ **Minimum password age**: 1 day
- ✅ **Enforce password history**: 24 passwords

---

### 2. Mapper un Lecteur Réseau

**Chemin:**
```
User Configuration
→ Preferences → Windows Settings → Drive Maps
→ New → Mapped Drive
```

**Paramètres:**
- **Action**: Create
- **Location**: `\\serveur\partage`
- **Drive Letter**: Z:
- **Label as**: Dossier Partagé
- **Reconnect**: ✓ Checked

---

### 3. Désactiver l'Invite de Commande

**Chemin:**
```
User Configuration
→ Policies → Administrative Templates
  → System
    → "Prevent access to the command prompt"
      → Enabled
```

---

### 4. Installer un Logiciel Automatiquement

**Chemin:**
```
Computer Configuration
→ Policies → Software Settings → Software installation
→ New → Package
```

**Paramètres:**
- Pointer vers le fichier `.msi` sur un partage réseau
- **Deployment method**: Assigned (installation automatique)

---

### 5. Fond d'Écran d'Entreprise

**Chemin:**
```
User Configuration
→ Policies → Administrative Templates
  → Desktop → Desktop
    → "Desktop Wallpaper"
      → Enabled
      → Wallpaper Name: \\serveur\images\logo-entreprise.jpg
      → Wallpaper Style: Fill
```

---

### 6. Verrouillage Automatique

**Chemin:**
```
Computer Configuration
→ Policies → Windows Settings → Security Settings
  → Local Policies → Security Options
    → "Interactive logon: Machine inactivity limit"
      → Enabled
      → 900 seconds (15 minutes)
```

---

### 7. Désactiver les Ports USB

**Chemin:**
```
Computer Configuration
→ Policies → Administrative Templates
  → System → Removable Storage Access
    → "All Removable Storage classes: Deny all access"
      → Enabled
```

---

## Commandes Utiles GPO

### Sur le Client (Windows)

```powershell
# Forcer l'application des GPO
gpupdate /force

# Voir les GPO appliquées à la machine
gpresult /r

# Rapport détaillé en HTML
gpresult /h C:\rapport-gpo.html

# Voir les GPO en temps réel (logs)
rsop.msc
```

### Sur le DC (Serveur)

```powershell
# Lister toutes les GPO du domaine
Get-GPO -All

# Voir les détails d'une GPO
Get-GPOReport -Name "GPO-Sécurité-Passwords" -ReportType HTML -Path C:\rapport.html

# Créer une GPO
New-GPO -Name "GPO-Test"

# Lier une GPO à une OU
New-GPLink -Name "GPO-Test" -Target "OU=Comptabilité,DC=bombadil,DC=local"

# Sauvegarder une GPO
Backup-GPO -Name "GPO-Sécurité-Passwords" -Path C:\Backup-GPO\

# Restaurer une GPO
Restore-GPO -Name "GPO-Sécurité-Passwords" -Path C:\Backup-GPO\

# Sauvegarder TOUTES les GPO
Backup-GPO -All -Path C:\Backup-GPO\
```

---

## Options Avancées

### 1. Filtrage de Sécurité

Permet d'appliquer une GPO seulement à certains utilisateurs/groupes

**Configuration:**
```
GPO → Delegation → Advanced
→ Add le groupe "Comptables"
→ Permissions: 
  - Read: Allow
  - Apply Group Policy: Allow
```

**Par défaut, une GPO s'applique à "Authenticated Users"**

Pour limiter à un groupe spécifique:
1. Supprimer "Authenticated Users"
2. Ajouter le groupe cible
3. Donner les permissions Read + Apply Group Policy

---

### 2. WMI Filtering

Appliquer une GPO selon des **critères système** (OS, RAM, etc.)

#### Exemple: GPO seulement pour Windows 11

```
Group Policy Management → WMI Filters → New

Name: Windows 11 Only
Description: Apply only to Windows 11 machines

Query:
SELECT * FROM Win32_OperatingSystem 
WHERE Caption LIKE "%Windows 11%"

Puis lier ce filtre WMI à la GPO
```

#### Exemples de requêtes WMI

**Seulement Windows 10/11:**
```sql
SELECT * FROM Win32_OperatingSystem 
WHERE Version LIKE "10.%"
```

**Machines avec plus de 8GB RAM:**
```sql
SELECT * FROM Win32_ComputerSystem 
WHERE TotalPhysicalMemory > 8589934592
```

**Ordinateurs portables uniquement:**
```sql
SELECT * FROM Win32_SystemEnclosure 
WHERE ChassisTypes = "9" OR ChassisTypes = "10"
```

---

### 3. Loopback Processing

Forcer l'application des paramètres **USER** même si l'utilisateur vient d'ailleurs

**Cas d'usage:** PC en salle publique (bibliothèque, kiosque)

**Configuration:**
```
Computer Configuration
→ Policies → Administrative Templates
  → System → Group Policy
    → "Configure user Group Policy loopback processing mode"
      → Enabled
      → Mode: Replace (ou Merge)
```

**Modes:**
- **Replace**: Ignore les GPO user normales, applique uniquement celles du PC
- **Merge**: Combine les GPO user + GPO du PC (priorité aux GPO du PC)

---

### 4. Enforced (No Override)

Empêche une GPO d'être bloquée par une GPO de niveau inférieur

**Configuration:**
```
Clic droit sur le lien GPO → Enforced
```

**Symbole:** 🔒 Cadenas

**Effet:** Cette GPO a **priorité absolue**, même sur les GPO des OU enfants

---

### 5. Block Inheritance

Empêche les GPO parentes de s'appliquer à cette OU

**Configuration:**
```
Clic droit sur l'OU → Block Inheritance
```

**Symbole:** 🚫 Interdiction

**Effet:** Les GPO du domaine et des OU parentes ne s'appliquent plus

> ⚠️ **Exception:** Les GPO marquées "Enforced" passent quand même!

---

## Priorité et Conflits

### Exemple de Conflit

```
GPO1 (Domaine): "Fond d'écran = BLEU" (Link Order: 2)
GPO2 (Domaine): "Fond d'écran = ROUGE" (Link Order: 1)
```

**Règle:** Plus le **Link Order est petit**, plus la GPO a de priorité

**Résultat:** Fond d'écran = **ROUGE** (Link Order 1 gagne)

---

### Exceptions aux Règles

| Option | Effet | Symbole |
|--------|-------|---------|
| **Enforced** | Cette GPO gagne TOUJOURS | 🔒 Cadenas |
| **Block Inheritance** | Les GPO parentes ne passent pas | 🚫 Interdiction |
| **Disabled** | GPO désactivée temporairement | ❌ |

### Ordre de Puissance

```
Enforced > Block Inheritance > Link Order
```

**Exemple complexe:**
```
Domaine: GPO "Sécurité" (Enforced)
OU Marketing: Block Inheritance activé
OU Marketing: GPO "Marketing"

Résultat:
- GPO "Sécurité" s'applique (Enforced passe le Block)
- GPO "Marketing" s'applique
```

---

## Délégation de Contrôle

Tu peux donner le droit à quelqu'un de créer/modifier des GPO sans être admin complet:

```
Group Policy Management
→ Clic droit sur une OU
→ Delegate Control...
→ Ajouter l'utilisateur
→ Cocher les permissions voulues:
  - Create, delete, and manage links to Group Policy Objects
  - Generate Resultant Set of Policy (Planning)
  - Generate Resultant Set of Policy (Logging)
```

---

## Dépannage GPO

### Problème: GPO ne s'applique pas

#### 1. Vérifier si la GPO est liée

```powershell
Get-GPInheritance -Target "OU=Comptabilité,DC=bombadil,DC=local"
```

#### 2. Y a-t-il un Block Inheritance?

Regarder dans GPMC si 🚫 est présent sur l'OU

#### 3. L'utilisateur/ordinateur est-il dans le bon OU?

```
Active Directory Users and Computers → Vérifier l'emplacement
```

#### 4. Filtrage de sécurité?

```
GPO → Delegation → Vérifier que l'user/computer a:
- Read: Allow
- Apply Group Policy: Allow
```

#### 5. Forcer l'application

```cmd
gpupdate /force
```

#### 6. Voir les erreurs

```
Observateur d'événements
→ Applications and Services Logs
  → Microsoft → Windows → GroupPolicy → Operational
```

#### 7. Tester avec rsop.msc

```cmd
rsop.msc
```

Cet outil montre graphiquement toutes les GPO appliquées et pourquoi certaines ne le sont pas.

---

## Tableau Récapitulatif GPO

| Aspect | Computer Config | User Config |
|--------|-----------------|-------------|
| **S'applique à** | Machine | Utilisateur |
| **Quand** | Au démarrage | À la connexion |
| **Exemples** | Antivirus, Pare-feu, Scripts démarrage | Lecteurs réseau, Fond écran, Restrictions |
| **Priorité** | Appliqué en premier | Appliqué en second |

---

## Questions d'Examen Fréquentes - GPO

| Question | Réponse |
|----------|---------|
| Dans quel ordre s'appliquent les GPO? | ✅ **LSDOU** (Local, Site, Domain, OU) |
| Quel paramètre empêche une GPO parente de s'appliquer? | ✅ **Block Inheritance** |
| Comment forcer une GPO à avoir la priorité absolue? | ✅ **Enforced** (No Override) |
| Commande pour forcer l'application des GPO? | ✅ `gpupdate /force` |
| Où configure-t-on la politique de mot de passe? | ✅ Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Password Policy |
| Comment voir les GPO appliquées à un utilisateur? | ✅ `gpresult /r` ou `gpresult /h rapport.html` |
| Quelle section de GPO s'applique à la machine? | ✅ **Computer Configuration** |
| Quelle section s'applique à l'utilisateur? | ✅ **User Configuration** |
| Commande pour voir toutes les GPO du domaine? | ✅ `Get-GPO -All` |
| Outil graphique pour voir les GPO appliquées? | ✅ `rsop.msc` |

---

## Bonnes Pratiques GPO

### ✅ Nommer clairement les GPO

```
✅ Bon: "GPO-Securite-MotDePasse-Fort"
✅ Bon: "GPO-Marketing-Restrictions-USB"
❌ Mauvais: "GPO1"
❌ Mauvais: "Nouvelle GPO"
```

**Convention de nommage recommandée:**
```
GPO-[Fonction]-[Cible]-[Description]

Exemples:
- GPO-Security-Domain-PasswordPolicy
- GPO-Deploy-IT-Chrome
- GPO-Restriction-Marketing-USB
```

---

### ✅ Documenter les GPO

- Ajouter une **description** claire dans les propriétés de la GPO
- Maintenir un **tableau Excel** des GPO avec:
  - Nom de la GPO
  - Fonction
  - OU liée
  - Date de création
  - Créé par
  - Notes

---

### ✅ Tester avant déploiement

1. Créer une **OU de test**
2. Déplacer quelques ordinateurs/users tests
3. Appliquer la GPO à l'OU de test
4. Valider le comportement
5. Déployer en production

---

### ✅ Sauvegarder les GPO régulièrement

```powershell
# Sauvegarder toutes les GPO
Backup-GPO -All -Path C:\Backup-GPO\$(Get-Date -Format "yyyy-MM-dd")

# Script automatisé
$BackupPath = "\\server\GPO-Backups\$(Get-Date -Format 'yyyy-MM-dd')"
New-Item -Path $BackupPath -ItemType Directory -Force
Backup-GPO -All -Path $BackupPath
```

---

### ✅ Éviter de multiplier les GPO

- Une GPO peut contenir **plusieurs paramètres**
- Regrouper les paramètres similaires
- Exemple: "GPO-Security-Global" peut contenir:
  - Politique de mot de passe
  - Verrouillage écran
  - Pare-feu
  - Désactivation USB

> 💡 Mieux vaut **10 GPO bien organisées** que 100 GPO avec 1 paramètre chacune

---

### ✅ Utiliser le Filtrage de Sécurité

Plus précis que créer des OU pour chaque cas

**Exemple:**
Au lieu de créer "OU-Admins-IT" juste pour une GPO, utilise le groupe "IT-Admins" avec le filtrage de sécurité

---

### ✅ Désactiver les sections inutilisées

Si une GPO n'utilise que **Computer Configuration**, désactiver **User Configuration**:

```
Clic droit sur la GPO → GPO Status → User Configuration Settings Disabled
```

**Avantages:**
- ✅ Performance améliorée
- ✅ Temps de démarrage/connexion réduit

---

## Schéma d'Application des GPO

```
┌─────────────────────────────────────────────────────┐
│              UTILISATEUR SE CONNECTE                 │
└────────────────────┬────────────────────────────────┘
                     │
        ┌────────────▼────────────┐
        │   1. Local GPO          │
        │   (gpedit.msc)          │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   2. Site GPO           │
        │   (rare)                │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   3. Domain GPO         │
        │   (politique globale)   │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   4. OU GPO             │
        │   (plus spécifique)     │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   5. Sous-OU GPO        │
        │   (encore + spécifique) │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   CONFIGURATION FINALE  │
        │   (dernière GPO gagne)  │
        └─────────────────────────┘
```

---

## Outils Avancés de Diagnostic

### Group Policy Modeling

Simuler l'application de GPO **AVANT** de les déployer

```
Group Policy Management
→ Clic droit sur "Group Policy Modeling"
→ Next
→ Sélectionner User et Computer
→ Simuler le résultat
```

### Group Policy Results

Voir les GPO **réellement appliquées** sur un ordinateur/utilisateur

```
Group Policy Management
→ Clic droit sur "Group Policy Results"
→ Next
→ Sélectionner le computer et user
→ Voir le rapport détaillé
```

---

## Ressources Supplémentaires

### Documentation Officielle
- [[Microsoft Docs - Group Policy](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/)](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/)
- [[Microsoft Docs - FSMO Roles](https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/fsmo-roles)](https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/fsmo-roles)
- [[Active Directory Best Practices](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/)](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/)

### Outils Tiers
- **ADMX Templates**: Microsoft Security Compliance Toolkit
- **PolicyPak**: Gestion avancée de GPO
- **SDM Software**: Group Policy Management Tools

---

*Dernière mise à jour: Janvier 2026*
*Guide créé pour les examens EPHEC 3TI - Administration Réseau et Systèmes*