## Labo 3
Rogier Noah, KWIZERA Dorian, Emmanuel Narsici, NZEYIMANA Akbar)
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

![1](https://github.com/user-attachments/assets/3b5a50b4-2660-43df-b807-24c1a8f49405)

---


## 3. Structure Organisationnelle (ADUC)
Dans la console **Active Directory Users and Computers**, nous avons structuré le domaine avec des **Unités d'Organisation (OU)** pour éviter de laisser les objets en vrac.

### 3.1 Création des OUs
Nous avons créé une structure hiérarchique propre :
* `Lab-Users`
* `Lab-Groups`
* `Lab-Computers`

![2](https://github.com/user-attachments/assets/e81b718d-3e75-4f2b-b4fa-e32643dd6fea)

### 3.2 Création des objets
1.  Création de l'utilisateur **Dorian** dans `Lab-Users`.
2.  Création du groupe de sécurité **Students** dans `Lab-Groups`.
3.  Ajout de l'utilisateur Dorian au groupe Students.

![3](https://github.com/user-attachments/assets/f5c5c8be-cb83-4222-be05-91cb20e27189)


---

## 4. Jonction du Client au Domaine
Sur la machine cliente (`Client-01`), nous avons configuré le DNS primaire sur l'IP du serveur (`10.6.0.10`), puis rejoint le domaine.

* **Commande utilisée :** `sysdm.cpl`
* **Authentification :** Administrateur du domaine.
* **Résultat :** Message de succès *"Welcome to the groupe6.lab domain"*.

![4](https://github.com/user-attachments/assets/fbf9c84e-61d8-45b7-9c45-f52372bf566c)


---

## 5. Gestion du Parc Informatique
Une fois le PC joint au domaine, il apparaît par défaut dans le dossier *Computers*. Nous l'avons déplacé vers notre OU dédiée pour que les GPO s'appliquent correctement.

* **Action :** Move `Client-01` vers l'OU `Lab-Computers`.

![5](https://github.com/user-attachments/assets/9c122595-136e-4f86-bcd1-72e66c10281f)

---

## 6. Stratégies de Groupe (GPO)
Configuration réalisée via la console **Group Policy Management**.

### 6.1 Politique de Mots de Passe (Complexité)
*Objectif : Imposer des mots de passe forts pour tout le domaine.*
* **GPO modifiée :** `Default Domain Policy`
* **Chemin :** `Computer Config > Policies > Windows Settings > Security Settings > Account Policies > Password Policy`.
* **Paramètre :** *Password must meet complexity requirements* → **Enabled**.

![6](https://github.com/user-attachments/assets/497faeb7-88d1-4740-9234-5385190a7926)


### 6.2 Configuration NTP (Synchronisation de l'heure)
*Objectif : Que les machines se synchronisent sur un serveur de temps fiable.*
* **GPO créée :** `GPO_NTP` (Liée au domaine `groupe6.lab`).
* **Chemin :** `Computer Config > Policies > Admin Templates > System > Windows Time Service > Time Providers`.
* **Paramètres activés :**
    1.  *Enable Windows NTP Client*
    2.  *Configure Windows NTP Client* (Server: `pool.ntp.org`, Type: `NTP`).

![7](https://github.com/user-attachments/assets/1ed33589-e872-4524-b16a-1110435860e8)

### 6.3 Accès RDP pour les Étudiants
*Objectif : Autoriser le groupe "Students" à se connecter à distance sur les PC du labo.*
* **GPO créée :** `GPO_RDP` (Liée à l'OU `Lab-Computers`).
* **Chemin :** `Computer Config > Policies > Windows Settings > Security Settings > Restricted Groups`.
* **Configuration :** Ajout du groupe `Remote Desktop Users` avec comme membre `groupe6\Students`.


![8](https://github.com/user-attachments/assets/fc2b9cd8-5403-4960-b8d4-80bc377eb445)

---

## 7. Validation Finale
Nous avons redémarré le client et testé l'ouverture de session avec l'utilisateur créé (`dorian@groupe6.lab`).
Commande de mise à jour des GPO sur le client : `gpupdate /force`.

![9](https://github.com/user-attachments/assets/e4837900-1b4c-4971-b5a4-f227f9765648)

![9 1](https://github.com/user-attachments/assets/91779d17-e280-41e1-ac35-dfc378364514)

---

## Questions théoriques

**1. Que signifie l'acronyme FSMO ?**
FSMO signifie *Flexible Single Master Operations*. Ce sont 5 rôles uniques attribués aux contrôleurs de domaine pour gérer des tâches critiques qui ne peuvent pas être dupliquées (comme la gestion du schéma ou l'unicité des identifiants SID).

**2. Qu'est-ce qu'une GPO ? À quoi sert-elle ?**
Une GPO (*Group Policy Object*) est un ensemble de règles de configuration. Elle permet d'administrer de manière centralisée les paramètres des utilisateurs et des ordinateurs du domaine (sécurité, installation de logiciels, restrictions) sans avoir à intervenir sur chaque machine physiquement.

**3. Quelle est la différence entre un Groupe de Sécurité et un Groupe de Distribution ?**
* **Groupe de Sécurité :** Utilisé pour gérer les permissions et les droits d'accès (fichiers, GPO, ressources réseau).
* **Groupe de Distribution :** Utilisé uniquement pour créer des listes de diffusion d'e-mails (ex: Exchange). Il ne peut pas servir à gérer la sécurité.