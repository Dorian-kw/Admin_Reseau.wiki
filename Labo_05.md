<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">Infrastructure &amp; Virtualisation - Guide Complet</h1>
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">1. Infrastructure &amp; Virtualisation (Proxmox &amp; pfSense)</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Hyperviseur Proxmox VE</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Type</strong> : Système bare-metal gérant les machines virtuelles</li>
<li class="whitespace-normal break-words pl-2"><strong>Fonctionnalité</strong> : Permet l'interconnexion réseau via des Linux Bridges</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Linux Bridge</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Description</strong> : Commutateur virtuel</li>
<li class="whitespace-normal break-words pl-2"><strong>Configuration requise</strong> : Doit être configuré en <strong>"VLAN Aware"</strong> pour supporter la segmentation (tags VLAN)</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Réseaux Dédiés</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Séparation physique/logique des trafics :</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>vmnets</strong> : Réseau pour les VMs</li>
<li class="whitespace-normal break-words pl-2"><strong>mig</strong> : Réseau pour la migration</li>
<li class="whitespace-normal break-words pl-2"><strong>san</strong> : Réseau pour le stockage</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">pfSense (Pare-feu)</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Rôle</strong> : Assure le routage et la sécurité</li>
<li class="whitespace-normal break-words pl-2"><strong>Configuration</strong> : L'assignation des interfaces se fait via les adresses MAC identifiées sur l'hyperviseur</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">⚠️ Règle DHCP pfSense</h4>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Important</strong> : Ne jamais activer le DHCP lors de la configuration CLI initiale. Le faire uniquement via l'interface Web sur le VLAN dédié.</p>
</blockquote>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Configuration VLAN</h4>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Création d'une interface virtuelle (Tag 220) sur pfSense</li>
<li class="whitespace-normal break-words pl-2">Ajout d'une règle pare-feu <strong>"Pass All"</strong> pour autoriser le trafic</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">2. Stockage &amp; Clustering</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Cluster Proxmox</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Fonction</strong> : Regroupement de nœuds gérés centralement</li>
<li class="whitespace-normal break-words pl-2"><strong>⚠️ Attention</strong> : Une fois créé, il est difficilement modifiable sans réinstallation</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">SAN (iSCSI)</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Type</strong> : Stockage réseau niveau bloc</li>
<li class="whitespace-normal break-words pl-2"><strong>Prérequis</strong> : Nécessite un <strong>MTU 9000</strong> (Jumbo Frames) sur le pont réseau pour optimiser les performances</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Stockage Partagé (LVM Shared)</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Configuration</strong> : Volume LVM créé sur l'iSCSI</li>
<li class="whitespace-normal break-words pl-2"><strong>Option impérative</strong> : L'option <strong>"Shared"</strong> est obligatoire pour permettre la migration sans copie de disque</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Migration à chaud (Live Migration)</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Fonctionnement</strong> : Déplace la VM active (RAM) d'un nœud à l'autre sans interruption de service</li>
<li class="whitespace-normal break-words pl-2"><strong>Stockage</strong> : Le disque reste sur le SAN</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">ZFS vs LVM</h3>
<div class="overflow-x-auto w-full px-2 mb-6">
ZFS | LVM
-- | --
RAID, Compression, Intégrité | Plus standard et léger
Utilisé pour le boot/local | Utilisé sur le SAN

</div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">3. Active Directory : Théorie &amp; Contrôleur de Domaine</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Contrôleur de Domaine (DC)</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Définition</strong> : Serveur exécutant le rôle AD DS</li>
<li class="whitespace-normal break-words pl-2"><strong>Responsabilité</strong> : Gestion du cycle de vie de la sécurité (Authentification &amp; Autorisation)</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Authentification vs Autorisation</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Authentification</strong> : Vérifie l'identité (via Kerberos)</li>
<li class="whitespace-normal break-words pl-2"><strong>Autorisation</strong> : Vérifie les accès (via les ACLs)</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Global Catalog (GC)</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Type</strong> : Réplique partielle (lecture seule) de tous les objets de la forêt</li>
<li class="whitespace-normal break-words pl-2"><strong>Importance</strong> : Vital pour les recherches et les logons multi-domaines</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Modèle Multi-Maître</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Tout contrôleur de domaine peut initier un changement qui sera répliqué aux autres (sauf pour les rôles FSMO).</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Pilotes VirtIO (Windows)</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Indispensables sur Proxmox :</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>vioscsi</strong> : Pour détecter le disque lors de l'installation</li>
<li class="whitespace-normal break-words pl-2"><strong>NetKVM</strong> : Pour le réseau après l'installation</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">GPO (Stratégie de groupe)</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Fonction</strong> : Configuration centralisée appliquée aux OUs (Unités d'Organisation)</li>
<li class="whitespace-normal break-words pl-2"><strong>Exemples</strong> : Politiques de mots de passe, RDP, NTP</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">4. Les 5 Rôles FSMO (Maîtres d'Opérations)</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Rôles au niveau de la Forêt</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Schema Master</h4>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Fonction</strong> : Unique maître en écriture de la structure AD (classes/attributs)</li>
<li class="whitespace-normal break-words pl-2"><strong>Impact en cas de panne</strong> : Impossible de modifier le schéma</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Domain Naming Master</h4>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Fonction</strong> : Unique maître pour ajouter/supprimer des domaines</li>
<li class="whitespace-normal break-words pl-2"><strong>Impact en cas de panne</strong> : Création de domaine impossible</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Rôles au niveau du Domaine</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">RID Master</h4>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Fonction</strong> : Alloue des pools d'identifiants (RIDs) aux DC</li>
<li class="whitespace-normal break-words pl-2"><strong>Impact en cas de panne</strong> : Création d'objets échoue une fois le pool local vide</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">PDC Emulator</h4>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Fonctions</strong> :
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Source de temps (NTP)</li>
<li class="whitespace-normal break-words pl-2">Cible prioritaire des GPO</li>
<li class="whitespace-normal break-words pl-2">Gère les mots de passe urgents</li>
</ul>
</li>
<li class="whitespace-normal break-words pl-2"><strong>Impact en cas de panne</strong> : Dérive horaire, délai de mise à jour des mots de passe</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Infrastructure Master</h4>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Fonction</strong> : Gère les références inter-domaines (fantômes)</li>
<li class="whitespace-normal break-words pl-2"><strong>Impact en cas de panne</strong> : Groupes avec membres d'autres domaines incorrects</li>
</ul>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">⚠️ Contrainte Infrastructure Master</h4>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Ne <strong>jamais</strong> placer l'Infrastructure Master sur un serveur Global Catalog (sauf si tous les DC sont GC) pour éviter les conflits de références.</p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">5. Procédures Critiques &amp; SNMP</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Transfert FSMO</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Commande PowerShell</strong> :</p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="Copier dans le presse-papiers" data-state="closed"><div class="relative"><div class="flex items-center justify-center transition-all opacity-100 scale-100" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 transition-all opacity-100 scale-100" aria-hidden="true"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="flex items-center justify-center absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">powershell</div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-powershell" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token" style="color: rgb(97, 175, 239);">Move-ADDirectoryServerOperationMasterRole</span><span> </span><span class="token" style="color: rgb(97, 175, 239);">-</span><span>Identity &lt;Cible&gt; </span><span class="token" style="color: rgb(97, 175, 239);">-</span><span>OperationMasterRole &lt;Role&gt;</span></span></code></pre></div></div>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Option -Force</h4>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Utilisée <strong>uniquement</strong> pour saisir (seize) un rôle si le détenteur original est définitivement hors service.</p>
</blockquote>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">SNMP (Simple Network Management Protocol)</h3>
<h4 class="text-text-100 mt-2 -mb-1 text-base font-bold">Description</h4>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Protocole de surveillance nécessitant :</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Installation de l'agent <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">snmpd</code> sur les hôtes</li>
<li class="whitespace-normal break-words pl-2">Configuration (écoute IP + communauté)</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">LibreNMS</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Type</strong> : Solution de monitoring</li>
<li class="whitespace-normal break-words pl-2"><strong>Stack technique</strong> : Nginx/PHP/MariaDB</li>
<li class="whitespace-normal break-words pl-2"><strong>Fonctionnement</strong> : Découvre l'infrastructure via SNMP</li></ul><!--EndFragment-->
</body>
</html>