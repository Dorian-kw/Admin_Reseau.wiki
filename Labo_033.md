# Rapport de TP 3 : Active Directory

## 1. Architecture et Prérequis Réseau
Avant de commencer, nous avons configuré deux machines virtuelles sur le même réseau (VLAN 60) via le pont `vmbr0`.

* **Serveur (DC) :**
    * Nom : `AD-Server`
    * IP : `10.6.0.10`
    * Rôle : Contrôleur de Domaine, DNS, DHCP.
* **Client :**
    * Nom : `Client-01`
    * IP : `10.6.0.11`
    * OS : Windows 11
* **Domaine :** `groupe6.lab`

> **Validation :** Afin d'assurer la connectivité indispensable à l'intégration au domaine (et pallier l'absence de routage), nous avons configuré le Client et le Serveur sur le même segment réseau (VLAN 60, Bridge vmbr0). La communication a été validée par un test de ping..

---

## 2. Installation et Promotion du Domaine
Nous avons installé les rôles **AD DS** (Active Directory Domain Services) et **DNS**. Ensuite, le serveur a été promu en tant que contrôleur de domaine.

1.  Création d'une nouvelle forêt : `groupe6.lab`.
2.  Définition du mot de passe DSRM.
3.  Vérification post-installation via la commande : `dcdiag`.

![Capture d’écran 2026-01-12 181212](https://github.com/user-attachments/assets/c39ea45a-aa5d-4ce2-bfe4-ce0ac9da87e8)

---

## 3. Structure Organisationnelle (ADUC)
Dans la console **Active Directory Users and Computers**, nous avons structuré le domaine avec des **Unités d'Organisation (OU)** pour éviter de laisser les objets en vrac.

### 3.1 Création des OUs
Nous avons créé une structure hiérarchique propre :
* `Lab-Users`
* `Lab-Groups`
* `Lab-Computers`

![Capture d’écran 2026-01-12 181327](<img width="863" height="604" alt="image" src="https://github.com/user-attachments/assets/76de3fce-44ac-4aed-88be-de235b9596fe" />)

### 3.2 Création des objets
1.  Création de l'utilisateur **Dorian** dans `Lab-Users`.
2.  Création du groupe de sécurité **Students** dans `Lab-Groups`.
3.  Ajout de l'utilisateur Dorian au groupe Students.

**[INSÉRER SCREENSHOT ICI : Propriétés du groupe Students montrant Dorian comme membre]**

---

## 4. Jonction du Client au Domaine
Sur la machine cliente (`Client-01`), nous avons configuré le DNS primaire sur l'IP du serveur (`10.6.0.10`), puis rejoint le domaine.

* **Commande utilisée :** `sysdm.cpl`
* **Authentification :** Administrateur du domaine.
* **Résultat :** Message de succès *"Welcome to the groupe6.lab domain"*.

**[INSÉRER SCREENSHOT ICI : Message de bienvenue ou fenêtre Système montrant le domaine]**

---

## 5. Gestion du Parc Informatique
Une fois le PC joint au domaine, il apparaît par défaut dans le dossier *Computers*. Nous l'avons déplacé vers notre OU dédiée pour que les GPO s'appliquent correctement.

* **Action :** Move `Client-01` vers l'OU `Lab-Computers`.

**[INSÉRER SCREENSHOT ICI : Le PC Client-01 visible DANS l'OU Lab-Computers]**

---

## 6. Stratégies de Groupe (GPO)
Configuration réalisée via la console **Group Policy Management**.

### 6.1 Politique de Mots de Passe (Complexité)
*Objectif : Imposer des mots de passe forts pour tout le domaine.*
* **GPO modifiée :** `Default Domain Policy`
* **Chemin :** `Computer Config > Policies > Windows Settings > Security Settings > Account Policies > Password Policy`.
* **Paramètre :** *Password must meet complexity requirements* → **Enabled**.

**[INSÉRER SCREENSHOT ICI : La fenêtre de la GPO montrant "Enabled"]**

### 6.2 Configuration NTP (Synchronisation de l'heure)
*Objectif : Que les machines se synchronisent sur un serveur de temps fiable.*
* **GPO créée :** `GPO_NTP` (Liée au domaine `groupe6.lab`).
* **Chemin :** `Computer Config > Policies > Admin Templates > System > Windows Time Service > Time Providers`.
* **Paramètres activés :**
    1.  *Enable Windows NTP Client*
    2.  *Configure Windows NTP Client* (Server: `pool.ntp.org`, Type: `NTP`).

**[INSÉRER SCREENSHOT ICI : La fenêtre de configuration NTP]**

### 6.3 Accès RDP pour les Étudiants
*Objectif : Autoriser le groupe "Students" à se connecter à distance sur les PC du labo.*
* **GPO créée :** `GPO_RDP` (Liée à l'OU `Lab-Computers`).
* **Chemin :** `Computer Config > Policies > Windows Settings > Security Settings > Restricted Groups`.
* **Configuration :** Ajout du groupe `Remote Desktop Users` avec comme membre `groupe6\Students`.

**[INSÉRER SCREENSHOT ICI : Fenêtre "Restricted Groups" montrant Students dans Remote Desktop Users]**

---

## 7. Validation Finale
Nous avons redémarré le client et testé l'ouverture de session avec l'utilisateur créé (`dorian@groupe6.lab`).
Commande de mise à jour des GPO sur le client : `gpupdate /force`.

**[INSÉRER SCREENSHOT ICI : L'écran de bureau de la session ouverte avec Dorian]**

---

## Réponses aux questions théoriques

**1. Que signifie l'acronyme FSMO ?**
FSMO signifie *Flexible Single Master Operations*. Ce sont 5 rôles uniques attribués aux contrôleurs de domaine pour gérer des tâches critiques qui ne peuvent pas être dupliquées (comme la gestion du schéma ou l'unicité des identifiants SID).

**2. Qu'est-ce qu'une GPO ? À quoi sert-elle ?**
Une GPO (*Group Policy Object*) est un ensemble de règles de configuration. Elle permet d'administrer de manière centralisée les paramètres des utilisateurs et des ordinateurs du domaine (sécurité, installation de logiciels, restrictions) sans avoir à intervenir sur chaque machine physiquement.

**3. Quelle est la différence entre un Groupe de Sécurité et un Groupe de Distribution ?**
* **Groupe de Sécurité :** Utilisé pour gérer les permissions et les droits d'accès (fichiers, GPO, ressources réseau).
* **Groupe de Distribution :** Utilisé uniquement pour créer des listes de diffusion d'e-mails (ex: Exchange). Il ne peut pas servir à gérer la sécurité.