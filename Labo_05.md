# TP05 : Rapport de diagnostic et d'installation LibreNMS

Ce rapport documente les interventions techniques réalisées sur le serveur de supervision. Bien que l'infrastructure système ait été mise à niveau, l'application reste non fonctionnelle à ce jour.

---

## 1. Mise à jour critique de l'environnement PHP
Le projet a débuté par une correction majeure de la pile logicielle, les versions par défaut ne permettant pas l'exécution de LibreNMS.
* **Migration :** Passage forcé de PHP 8.1 vers **PHP 8.3**.
* **Configuration Apache :** Activation du module `mpm_prefork` et bascule des modules PHP.
* **Résultat :** Le moteur PHP est désormais fonctionnel et interprété par le serveur, mais l'application rejette encore les requêtes.

## 2. Tentatives de résolution des erreurs de permissions
Le serveur a été bloqué de manière persistante par des erreurs `Permission Denied` et le message d'erreur général `Whoops, something went wrong`.

### Actions effectuées :
* **Modification des propriétaires :** Tentatives de transfert de propriété entre `librenms` et `www-data` pour satisfaire les exigences du serveur Web.
* **Ouverture des droits :** Application de droits récursifs (chmod 777) sur les répertoires `storage`, `logs` et `bootstrap/cache`.
* **Constat :** Malgré ces actions, le verrou "Whoops" persiste au niveau applicatif, indiquant un conflit profond entre la configuration du framework et les droits d'écriture réels sur le disque.

## 3. Initialisation forcée via Artisan (CLI)
L'utilisation de l'outil `artisan` a permis de valider certains composants malgré l'échec de l'interface Web :
* **APP_KEY :** La clé de sécurité a été générée avec succès dans le fichier `.env`.
* **Maintenance :** Les commandes `config:clear` et `route:clear` s'exécutent désormais sans erreur dans le terminal.
* **Échec :** Bien que les commandes CLI soient "OK", elles ne se répercutent pas sur l'affichage navigateur qui reste bloqué en erreur 403/404.

## 4. État technique actuel (Bloqué)
À l'heure actuelle, le TP est dans l'état suivant :
* **Infrastructure :** Apache, MariaDB et PHP 8.3 sont **opérationnels**.
* **Application :** **Échec de l'affichage.** L'erreur 403 persiste.
* **Diagnostic final :** Le problème est localisé dans le répertoire `/opt/librenms/html`. L'absence ou la corruption des fichiers d'index d'origine, combinée à un défaut de routage interne du framework, empêche le lancement de l'assistant d'installation.

---

## Conclusion pour l'examen
Le déploiement n'est pas finalisé. Le travail réalisé a permis de stabiliser la couche **Système** (OS/PHP/Permissions), mais la couche **Applicative** (LibreNMS) nécessite une réinstallation complète des fichiers sources du répertoire `/html` pour lever le défaut de routage.