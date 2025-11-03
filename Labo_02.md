<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Labo 02 - Clustering et SAN</h1>
<hr>
<p><strong>Auteurs :</strong> <em>Noah Rogier, Emmanuel Narscisi, KWIZERA Doriane et NZEYIMANA Akbar </em><br>
<strong>Groupe :</strong> 06<br>
<strong>Date de rédaction :</strong> <em>[Date de début] - [Date de fin]</em><br>
<strong>Dernière mise à jour :</strong> <em>[Date]</em><br>
<strong>Version :</strong> 1.0</p>
<hr>
<h2>Table des matières</h2>
<ul>
<li><a href="https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#introduction">Introduction</a></li>
<li><a href="https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#pr%C3%A9requis">Prérequis</a></li>
<li><a href="https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#1-installation-du-second-proxmox">1. Installation du second Proxmox</a></li>
<li><a href="https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#2-pr%C3%A9paration-r%C3%A9seau">2. Préparation réseau</a></li>
<li><a href="https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#3-cr%C3%A9ation-du-cluster">3. Création du Cluster</a></li>
<li><a href="https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#4-configuration-du-san-iscsi">4. Configuration du SAN (iSCSI)</a></li>
<li><a href="https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#5-validation">5. Validation</a></li>
<li><a href="https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#annexes">Annexes</a></li>
</ul>
<hr>
<h2>Introduction</h2>
<h3>Contexte</h3>
<p>Dans le cadre du cours d'Administration Réseaux, ce second laboratoire constitue une étape cruciale dans la mise en place d'une infrastructure virtualisée professionnelle. Après avoir déployé un premier hypervisor Proxmox et configuré le routeur pfSense lors du Labo 1, nous allons maintenant construire une architecture hautement disponible et scalable.</p>
<h3>Objectifs du laboratoire</h3>
<p>Ce laboratoire vise à mettre en place une infrastructure haute disponibilité avec :</p>
<ul>
<li> <strong>Un cluster de 2 hyperviseurs Proxmox</strong> : permettant la gestion centralisée et la répartition de charge</li>
<li> <strong>Un stockage partagé via iSCSI (SAN)</strong> : facilitant la migration des machines virtuelles</li>
<li><strong>La migration de VMs entre hyperviseurs</strong> : avec et sans déplacement de disques</li>
<li><strong>Des réseaux dédiés</strong> : séparation des flux (management, migration, SAN, VMs) pour optimiser les performances et la sécurité</li>
</ul>
<h3>Concepts clés</h3>
<h4>Cluster Proxmox</h4>
<p>Un <strong>cluster</strong> est un groupe d'hyperviseurs interconnectés fonctionnant comme une seule entité logique. Cette architecture apporte plusieurs avantages majeurs :</p>
<ul>
<li><strong>Load balancing</strong> : Les machines virtuelles peuvent être distribuées intelligemment sur plusieurs hyperviseurs pour optimiser l'utilisation des ressources (CPU, RAM, stockage).</li>
<li><strong>High availability (HA)</strong> : En cas de défaillance d'un hypervisor, les VMs critiques peuvent être automatiquement redémarrées sur un autre nœud du cluster, garantissant ainsi la continuité de service.</li>
<li><strong>Scalability</strong> : Il est facile d'ajouter ou de retirer des hyperviseurs du cluster en fonction de l'évolution des besoins, sans interruption de service.</li>
<li><strong>Gestion centralisée</strong> : Contrairement à VMware ESXi qui nécessite vCenter, Proxmox intègre nativement les fonctionnalités de clustering, permettant de gérer l'ensemble des nœuds depuis une interface unique.</li>
</ul>
<h4>SAN (Storage Area Network)</h4>
<p>Un <strong>SAN</strong> est un réseau spécialisé dédié au stockage qui permet aux serveurs d'accéder à des ressources de stockage partagées comme s'il s'agissait de disques locaux. Contrairement au NAS (Network Attached Storage) qui fonctionne au niveau fichier, le SAN opère au niveau bloc (secteurs de disque).</p>
<p><strong>Avantages du SAN dans un cluster :</strong></p>
<ul>
<li><strong>Migration rapide</strong> : Les VMs peuvent être déplacées d'un hypervisor à l'autre en quelques secondes car leurs disques sont déjà sur le stockage partagé.</li>
<li><strong>Centralisation</strong> : Un point unique pour gérer le stockage de toutes les VMs.</li>
<li><strong>Performance</strong> : Grâce à l'utilisation d'un réseau dédié (souvent avec MTU 9000 pour jumbo frames).</li>
<li><strong>Sauvegarde simplifiée</strong> : Les snapshots et backups peuvent être effectués directement au niveau du SAN.</li>
</ul>
<h4>iSCSI (Internet Small Computer System Interface)</h4>
<p><strong>iSCSI</strong> est un protocole de transport permettant d'encapsuler les commandes SCSI dans des paquets TCP/IP. Dans ce laboratoire, nous utilisons iSCSI plutôt que Fibre Channel pour plusieurs raisons :</p>
<ul>
<li><strong>Coût</strong> : Utilise l'infrastructure réseau existante (Ethernet) plutôt que du matériel spécialisé</li>
<li><strong>Simplicité</strong> : Configuration plus accessible pour des environnements de taille moyenne</li>
<li><strong>Performances</strong> : Avec un réseau 10 Gigabit et des jumbo frames (MTU 9000), les performances sont largement suffisantes pour la plupart des applications</li>
</ul>
<p><strong>Composants iSCSI :</strong></p>
<ul>
<li><strong>Target</strong> : Le serveur de stockage qui expose les LUNs (Logical Unit Numbers)</li>
<li><strong>Initiator</strong> : Le client (nos hypervisors Proxmox) qui se connecte au target</li>
<li><strong>LUN</strong> : Une unité logique de stockage (comparable à un disque virtuel)</li>
</ul>
<h4>Réseau de migration</h4>
<p>Le <strong>réseau de migration</strong> est un réseau dédié qui transporte les données des VMs lors de leur migration d'un hypervisor à l'autre. Cette séparation réseau apporte :</p>
<ul>
<li><strong>Performances</strong> : Pas de congestion avec le trafic de management ou des VMs</li>
<li><strong>Sécurité</strong> : Isolation des flux sensibles (mémoire des VMs en transit)</li>
<li><strong>Prévisibilité</strong> : Bande passante garantie pour les migrations</li>
</ul>
<hr>
<h2>Prérequis</h2>
<h3>Ce qui doit être déjà fait (Labo 1)</h3>
<ul>
<li>[x] pfSense installé et configuré (fwns<strong>XX</strong>01)</li>
<li>[x] Premier Proxmox installé (hyps<strong>XX</strong>01)</li>
<li>[x] Au moins 1 VM Debian fonctionnelle</li>
<li>[x] Accès au jump server</li>
</ul>
<h3>🔧 Informations nécessaires</h3>
<p><strong>Informations du groupe 06 :</strong></p>

Élément | Valeur
-- | --
GID (Numéro de groupe) | 06
Hypervisor physique | hyp-0__ (à déterminer)
IP hyps0601 (management) | 172.31.80.6
IP hyps0602 (management) | 172.31.80.106
Utilisateur jump | stu06


<p><strong>Validation complète</strong> : Le cluster fonctionne parfaitement !</p>
<hr>
<h2>Annexes</h2>
<h3>A. Commandes utiles</h3>
<h4>Gestion du cluster</h4>
<pre><code class="language-bash"># Statut du cluster
pvecm status

# Liste des nœuds
pvecm nodes

# Afficher le quorum
pvecm expected 2
</code></pre>
<h4>Gestion du stockage</h4>
<pre><code class="language-bash"># Lister les Physical Volumes
pvs

# Lister les Volume Groups
vgs

# Lister les Logical Volumes
lvs

# Sessions iSCSI actives
iscsiadm -m session
</code></pre>
<h4>Réseau</h4>
<pre><code class="language-bash"># Interfaces et IPs
ip addr show

# Bridges
brctl show

# Test MTU
ping -M do -s 8972 10.250.0.XXX  # Test MTU 9000
</code></pre>
<hr>
<h3>B. Troubleshooting</h3>
<h4>Problème 1 : Le cluster ne se forme pas</h4>
<p><strong>Symptômes :</strong></p>
<ul>
<li>Les nœuds ne se voient pas dans le Datacenter</li>
<li>Message d'erreur lors du join</li>
<li>Quorum : No</li>
<li>Interface web inaccessible après tentative de création</li>
</ul>
<p><strong>Causes possibles :</strong></p>
<ol>
<li>Problème de connectivité réseau</li>
<li>Firewall bloquant les ports</li>
<li>Configuration réseau incorrecte</li>
<li>Problème de résolution de noms</li>
</ol>
<p><strong>Solutions détaillées :</strong></p>
<pre><code class="language-bash"># 1. Vérifier la connectivité de base
ping -c 4 10.250.1.106  # Depuis hyps0601

# 2. Vérifier que les ports cluster sont ouverts
# Proxmox utilise les ports suivants :
# - 5404-5405/UDP : Corosync
# - 22/TCP : SSH
# - 8006/TCP : Interface web

# Test des ports depuis hyps0601 vers hyps0602
nc -zv 10.250.1.106 22
nc -zuv 10.250.1.106 5404
nc -zuv 10.250.1.106 5405

# 3. Vérifier le statut de Corosync
systemctl status corosync
systemctl status pve-cluster

# 4. Voir les logs en temps réel
journalctl -u corosync -f
journalctl -u pve-cluster -f

# 5. Vérifier la configuration Corosync
cat /etc/pve/corosync.conf

# 6. Forcer la synchronisation du cluster filesystem
systemctl restart pve-cluster
</code></pre>
<p><strong>Si le problème persiste :</strong></p>
<ul>
<li>Vérifier que les hostnames sont bien configurés : <code>hostnamectl</code></li>
<li>Vérifier <code>/etc/hosts</code> pour la résolution de noms</li>
<li>Redémarrer les deux nœuds et retenter</li>
</ul>
<p><strong>Dernier recours :</strong>
Si vraiment rien ne fonctionne, il faut réinstaller Proxmox sur les deux nœuds.</p>
<hr>
<h4>Problème 2 : Le stockage iSCSI n'est pas visible</h4>
<p><strong>Symptômes :</strong></p>
<ul>
<li>Erreur "target not found" lors de l'ajout du target iSCSI</li>
<li>Le disque iSCSI n'apparaît pas dans la liste</li>
<li>Impossible de créer le LVM</li>
</ul>
<p><strong>Causes possibles :</strong></p>
<ol>
<li>Mauvaise IP du portal</li>
<li>Mauvais numéro de groupe dans le target</li>
<li>Problème de connectivité sur le réseau SAN</li>
<li>Service iSCSI non démarré</li>
</ol>
<p><strong>Solutions détaillées :</strong></p>
<pre><code class="language-bash"># 1. Vérifier la connectivité vers le SAN
ping -c 4 10.250.0.201  # Ou 202, 203... selon votre hypervisor physique

# 2. Scanner les targets disponibles
iscsiadm -m discovery -t st -p 10.250.0.201

# Résultat attendu :
# 10.250.0.201:3260,1 iqn.2024.be.ephec:groupe06

# 3. Vérifier les sessions iSCSI actives
iscsiadm -m session

# 4. Se connecter manuellement au target (si nécessaire)
iscsiadm -m node -T iqn.2024.be.ephec:groupe06 -p 10.250.0.201 --login

# 5. Vérifier que le disque est bien apparu
lsblk
# Vous devriez voir un nouveau disque (sdb, sdc, etc.)

# 6. Rescanner les disques SCSI
rescan-scsi-bus.sh
# ou
echo "- - -" &gt; /sys/class/scsi_host/host0/scan

# 7. Vérifier les logs iSCSI
journalctl -u iscsid -f
</code></pre>
<p><strong>Erreur fréquente :</strong></p>
<pre><code>Error: target 'iqn.2024.be.ephec:groupe05' not found
</code></pre>
<p>→ Vous avez sélectionné le mauvais target ! Assurez-vous de choisir celui avec <strong>votre</strong> numéro de groupe (06).</p>
<hr>
<h4>Problème 3 : Les VMs ne communiquent plus après migration</h4>
<p><strong>Symptômes :</strong></p>
<ul>
<li>Ping timeout après migration d'une VM</li>
<li>VM injoignable depuis l'extérieur</li>
<li>La VM semble fonctionner mais pas de réseau</li>
</ul>
<p><strong>Causes possibles :</strong></p>
<ol>
<li>VLAN tag incorrect ou perdu</li>
<li>Bridge vmNet pas configuré en VLAN aware</li>
<li>Configuration réseau de la VM incorrecte</li>
<li>Règles firewall pfSense bloquant le trafic</li>
</ol>
<p><strong>Solutions détaillées :</strong></p>
<pre><code class="language-bash"># Sur Proxmox, vérifier la config réseau de la VM
qm config 100  # Remplacer 100 par l'ID de votre VM

# Chercher la ligne : net0: ...
# Exemple correct : net0: virtio=XX:XX:XX:XX:XX:XX,bridge=vmNet,tag=60

# Si le tag VLAN manque, le rajouter depuis l'interface web :
# VM &gt; Hardware &gt; Network Device &gt; Edit &gt; VLAN Tag: 60

# Vérifier que vmNet est bien VLAN aware
cat /etc/network/interfaces
# Devrait contenir : bridge-vlan-aware yes

# Dans la VM, vérifier la config réseau
ip addr show
ip route show

# Tester la connectivité vers la gateway
ping 10.6.0.254
</code></pre>
<p><strong>Depuis pfSense :</strong></p>
<ul>
<li>Vérifier dans <strong>Diagnostics</strong> &gt; <strong>ARP Table</strong> si l'IP de la VM apparaît</li>
<li>Vérifier dans <strong>Status</strong> &gt; <strong>DHCP Leases</strong> si la VM a bien reçu une IP</li>
<li>Vérifier les règles firewall sur l'interface OPT2</li>
</ul>
<p><strong>Solution de contournement :</strong></p>
<ul>
<li>Redémarrer la VM : <code>qm reboot 100</code></li>
<li>Ou détacher/rattacher l'interface réseau via l'interface web</li>
</ul>
<hr>
<h4>Problème 4 : Migration très lente</h4>
<p><strong>Symptômes :</strong></p>
<ul>
<li>La migration d'une VM prend plus de 10-15 minutes</li>
<li>Bande passante réseau faible pendant la migration</li>
<li>Logs indiquant "slow storage"</li>
</ul>
<p><strong>Causes possibles :</strong></p>
<ol>
<li>Migration utilisant le mauvais réseau</li>
<li>MTU 9000 pas configuré sur le SAN</li>
<li>Problème de performance du disque iSCSI</li>
</ol>
<p><strong>Solutions :</strong></p>
<pre><code class="language-bash"># 1. Vérifier que la migration utilise le bon réseau
cat /etc/pve/datacenter.cfg
# Devrait contenir : migration: network=10.250.1.0/24

# 2. Vérifier le MTU du bridge SAN
ip link show san
# Devrait afficher : mtu 9000

# Si MTU incorrect, le corriger :
ip link set san mtu 9000
# Puis rendre permanent dans /etc/network/interfaces

# 3. Tester la bande passante entre les nœuds
# Sur hyps0602, lancer un serveur iperf3
iperf3 -s

# Sur hyps0601, tester la connexion
iperf3 -c 10.250.1.106
# Devrait afficher au moins 1 Gbps

# 4. Vérifier les performances du SAN
dd if=/dev/zero of=/dev/vg-groupe06/test bs=1M count=1000 oflag=direct
# Devrait donner au moins 100 MB/s
</code></pre>
<hr>
<h4>Problème 5 : Quorum perdu après redémarrage</h4>
<p><strong>Symptômes :</strong></p>
<ul>
<li>Message "Cluster not ready - no quorum?"</li>
<li>Impossible d'accéder aux VMs</li>
<li>Interface web lente ou inaccessible</li>
</ul>
<p><strong>Cause :</strong>
Avec seulement 2 nœuds, si un nœud est éteint, le quorum est perdu.</p>
<p><strong>Solution temporaire (pour le lab) :</strong></p>
<pre><code class="language-bash"># Sur le nœud encore actif, forcer le quorum
pvecm expected 1

# Vérifier
pvecm status
# Quorate: Yes
</code></pre>
<p> <strong>ATTENTION</strong> : Cette solution est temporaire et ne doit être utilisée qu'en lab !</p>
<p><strong>Solution permanente (production) :</strong>
Ajouter un 3ème nœud ou un QDevice (Quorum Device).</p>
<hr>
<h4>Problème 6 : Erreur "Storage not available"</h4>
<p><strong>Symptômes :</strong></p>
<ul>
<li>Impossible de créer une VM sur le SAN</li>
<li>Message "storage 'san-groupe06' is not online"</li>
</ul>
<p><strong>Solutions :</strong></p>
<pre><code class="language-bash"># 1. Vérifier que le volume group est bien actif
vgs
vgchange -ay vg-groupe06

# 2. Vérifier que les sessions iSCSI sont actives
iscsiadm -m session

# Si aucune session :
iscsiadm -m node --loginall=automatic

# 3. Vérifier les deux nœuds voient le même VG
# Sur hyps0601 et hyps0602
pvs
vgs
</code></pre>
<hr>
<h3>C. Schéma réseau final</h3>
<pre><code>                                    Internet
                                        │
                                        │
                              ┌─────────┴─────────┐
                              │   pfSense (router)│
                              │   172.31.90.6     │
                              └─────────┬─────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    │                   │                   │
              ┌─────┴─────┐       ┌────┴─────┐      ┌─────┴─────┐
              │   stuMgm  │       │ stuVmNet │      │  stuWan   │
              │172.31.80.0│       │          │      │172.31.90.0│
              └─────┬─────┘       └────┬─────┘      └───────────┘
                    │                  │
       ┌────────────┼──────────────────┼────────────┐
       │            │                  │            │
   ┌───┴────┐   ┌───┴────┐        ┌───┴────┐   ┌───┴────┐
   │hyps0601│   │hyps0602│        │hyps0601│   │hyps0602│
   │ vmbr0  │   │ vmbr0  │        │ vmNet  │   │ vmNet  │
   │.80.6   │   │.80.106 │        │ (VLANs)│   │ (VLANs)│
   └────────┘   └────────┘        └───┬────┘   └───┬────┘
                                      │            │
                               ┌──────┴────────────┴──────┐
                               │    VMs (VLAN 60)         │
                               │    10.6.0.0/24           │
                               └──────────────────────────┘

              ┌─────────────────────────────────────┐
              │         Réseaux dédiés              │
              │                                     │
              │  stuSan (SAN - MTU 9000)           │
              │  ├─ hyps0601: 10.250.0.6           │
              │  └─ hyps0602: 10.250.0.106         │
              │                                     │
              │  stuMig (Migration)                │
              │  ├─ hyps0601: 10.250.1.6           │
              │  └─ hyps0602: 10.250.1.106         │
              └─────────────────────────────────────┘
</code></pre>
<hr>
<h3>D. Checklist de validation</h3>
<h4>Installation</h4>
<ul>
<li>[ ] pfSense fonctionnel</li>
<li>[ ] hyps0501 installé</li>
<li>[ ] hyps0502 installé</li>
<li>[ ] Accès aux interfaces web</li>
</ul>
<h4> Réseau</h4>
<ul>
<li>[ ] Bridge <code>san</code> créé sur les 2 nœuds (MTU 9000)</li>
<li>[ ] Bridge <code>migration</code> créé sur les 2 nœuds</li>
<li>[ ] Bridge <code>vmNet</code> créé sur les 2 nœuds (VLAN aware)</li>
<li>[ ] Ping entre nœuds sur tous les réseaux OK</li>
</ul>
<h4>Cluster</h4>
<ul>
<li>[ ] Cluster créé sur hyps0501</li>
<li>[ ] hyps0502 a rejoint le cluster</li>
<li>[ ] 2 nœuds visibles dans Datacenter</li>
<li>[ ] Quorum : Yes</li>
<li>[ ] Migration network configuré</li>
</ul>
<h4> SAN</h4>
<ul>
<li>[ ] iSCSI target ajouté</li>
<li>[ ] LVM créé avec option "Shared"</li>
<li>[ ] Les 2 nœuds voient le volume group</li>
<li>[ ] Storage visible dans Datacenter</li>
</ul>
<h4>VMs</h4>
<ul>
<li>[ ] 2 VMs créées</li>
<li>[ ] VMs peuvent communiquer entre elles</li>
<li>[ ] Migration avec déplacement de disque réussie</li>
<li>[ ] Migration rapide (disque sur SAN) réussie</li>
<li>[ ] Connectivité préservée après migration</li>
</ul>
<hr>
<h3>E. Pour aller plus loin</h3>
<h4>Haute disponibilité (HA)</h4>
<p>Configuration de la HA pour redémarrer automatiquement les VMs en cas de panne :</p>
<ol>
<li><strong>Datacenter</strong> &gt; <strong>HA</strong></li>
<li>Ajouter les VMs critiques</li>
<li>Définir la priorité</li>
</ol>
<h4>Backup automatique</h4>
<ol>
<li><strong>Datacenter</strong> &gt; <strong>Backup</strong></li>
<li>Créer un schedule de backup</li>
<li>Choisir le storage de destination</li>
</ol>
<h4>Monitoring</h4>
<p>Installation de outils de monitoring :</p>
<ul>
<li>Prometheus + Grafana</li>
<li>Check_MK</li>
<li>Zabbix</li>
</ul>
<hr>
<h3>F. Ressources</h3>
<ul>
<li><a href="https://pve.proxmox.com/wiki/Cluster_Manager">Documentation Proxmox Cluster</a></li>
<li><a href="https://pve.proxmox.com/wiki/Storage">Documentation Proxmox Storage</a></li>
<li><a href="https://wiki.debian.org/SAN/iSCSI/open-iscsi">iSCSI sur Linux</a></li>
<li><a href="https://forum.proxmox.com/">Forum Proxmox</a></li>
</ul>
<hr>
<p>Vous avez maintenant :</p>
<ul>
<li> Un cluster Proxmox fonctionnel à 2 nœuds</li>
<li> Un stockage partagé via iSCSI</li>
<li>La capacité de migrer des VMs entre hyperviseurs</li>
<li>Une infrastructure haute disponibilité</li>
</ul>
<p><strong>Prochaine étape</strong> : Labo 3 (à venir)</p>
<hr>
<h2>Bibliographie et Références</h2>
<h3>Documentation officielle</h3>
<ol>
<li>
<p><strong>Proxmox VE Documentation - Cluster Manager</strong><br>
Proxmox Server Solutions GmbH<br>
URL: https://pve.proxmox.com/wiki/Cluster_Manager<br>
<em>Consulté le : [Date]</em><br>
Documentation complète sur la gestion des clusters Proxmox VE</p>
</li>
<li>
<p><strong>Proxmox VE Documentation - Storage</strong><br>
Proxmox Server Solutions GmbH<br>
URL: https://pve.proxmox.com/wiki/Storage<br>
<em>Consulté le : [Date]</em><br>
Guide des différents types de stockage supportés par Proxmox</p>
</li>
<li>
<p><strong>Proxmox VE Documentation - Network Configuration</strong><br>
Proxmox Server Solutions GmbH<br>
URL: https://pve.proxmox.com/wiki/Network_Configuration<br>
<em>Consulté le : [Date]</em><br>
Configuration avancée des réseaux sous Proxmox</p>
</li>
</ol>
<h3>Protocoles et standards</h3>
<ol start="4">
<li>
<p><strong>RFC 3720 - Internet Small Computer Systems Interface (iSCSI)</strong><br>
IETF (Internet Engineering Task Force)<br>
URL: https://tools.ietf.org/html/rfc3720<br>
Spécification complète du protocole iSCSI</p>
</li>
<li>
<p><strong>IEEE 802.1Q - Virtual LANs</strong><br>
Institute of Electrical and Electronics Engineers<br>
Standard définissant le VLAN tagging</p>
</li>
</ol>
<h3>Technologies sous-jacentes</h3>
<ol start="6">
<li>
<p><strong>Corosync Cluster Engine Documentation</strong><br>
The Corosync Project<br>
URL: https://corosync.github.io/corosync/<br>
Documentation du moteur de clustering utilisé par Proxmox</p>
</li>
<li>
<p><strong>Linux Bridge Configuration</strong><br>
Debian Wiki<br>
URL: https://wiki.debian.org/BridgeNetworkConnections<br>
Guide de configuration des bridges réseau sous Debian/Linux</p>
</li>
<li>
<p><strong>LVM (Logical Volume Manager) HOWTO</strong><br>
The Linux Documentation Project<br>
URL: https://tldp.org/HOWTO/LVM-HOWTO/<br>
Guide complet sur la gestion des volumes logiques</p>
</li>
</ol>
<h3>Articles et tutoriels</h3>
<ol start="9">
<li>
<p><strong>Understanding MTU and Jumbo Frames</strong><br>
Cisco Systems<br>
Documentation sur l'optimisation réseau avec les jumbo frames</p>
</li>
<li>
<p><strong>Storage Area Networks (SAN) Best Practices</strong><br>
VMware Technical Documentation<br>
Bonnes pratiques applicables aux SAN en général</p>
</li>
</ol>
<h3>Forums et communauté</h3>
<ol start="11">
<li>
<p><strong>Proxmox VE Forum</strong><br>
URL: https://forum.proxmox.com/<br>
Forum officiel de la communauté Proxmox avec discussions techniques</p>
</li>
<li>
<p><strong>Reddit - r/Proxmox</strong><br>
URL: https://www.reddit.com/r/Proxmox/<br>
Communauté active d'utilisateurs Proxmox</p>
</li>
</ol>
<h3>Cours et labs</h3>
<ol start="13">
<li>
<p><strong>Énoncé du Laboratoire 1 - Installation et découverte de Proxmox</strong><br>
EPHEC - Cours d'Administration Réseaux<br>
Document de référence pour la configuration initiale</p>
</li>
<li>
<p><strong>Énoncé du Laboratoire 2 - Clustering et SAN</strong><br>
EPHEC - Cours d'Administration Réseaux<br>
Document source de ce laboratoire</p>
</li>
</ol>
<hr>
<h2>Glossaire</h2>
<p><strong>Bridge (Linux Bridge)</strong> : Switch virtuel permettant de connecter des interfaces réseau virtuelles et physiques.</p>
<p><strong>Cluster</strong> : Groupe de serveurs interconnectés fonctionnant comme une seule entité logique.</p>
<p><strong>Corosync</strong> : Moteur de clustering gérant la communication et la synchronisation entre nœuds.</p>
<p><strong>DAS (Direct-Attached Storage)</strong> : Stockage directement connecté à un serveur via SATA, SAS, etc.</p>
<p><strong>FQDN (Fully Qualified Domain Name)</strong> : Nom de domaine complet incluant le hostname et le domaine.</p>
<p><strong>High Availability (HA)</strong> : Capacité d'un système à rester opérationnel malgré des pannes.</p>
<p><strong>Hypervisor</strong> : Logiciel permettant la virtualisation (ici, Proxmox VE basé sur KVM).</p>
<p><strong>iSCSI Initiator</strong> : Client se connectant à un target iSCSI (ici, les hypervisors Proxmox).</p>
<p><strong>iSCSI Target</strong> : Serveur exposant du stockage via le protocole iSCSI.</p>
<p><strong>Jumbo Frames</strong> : Trames Ethernet de taille supérieure à 1500 octets (typiquement 9000 octets).</p>
<p><strong>LUN (Logical Unit Number)</strong> : Unité logique de stockage exposée par un target iSCSI.</p>
<p><strong>LVM (Logical Volume Manager)</strong> : Système de gestion de volumes logiques sous Linux.</p>
<p><strong>MTU (Maximum Transmission Unit)</strong> : Taille maximale d'un paquet réseau en octets.</p>
<p><strong>NAS (Network-Attached Storage)</strong> : Stockage réseau fonctionnant au niveau fichier (NFS, CIFS).</p>
<p><strong>Quorum</strong> : Mécanisme de vote garantissant qu'une majorité de nœuds est d'accord avant toute décision.</p>
<p><strong>SAN (Storage Area Network)</strong> : Réseau dédié au stockage fonctionnant au niveau bloc.</p>
<p><strong>Split-brain</strong> : Situation où un cluster se divise en plusieurs parties isolées.</p>
<p><strong>VLAN (Virtual LAN)</strong> : Réseau local virtuel permettant la segmentation logique.</p>
<p><strong>VLAN aware</strong> : Capacité d'un équipement à gérer plusieurs VLANs simultanément.</p>
<p><strong>ZFS</strong> : Système de fichiers avancé avec gestion de volumes intégrée.</p>
<hr>
<p><em>Documentation réalisée le : [DATE]</em><br>
<em>Par : [NOMS DU GROUPE]</em><br>
<em>Groupe ID : 06</em><br>
<em>Version : 1.0</em></p></body></html><!--EndFragment-->
</body>
</html># Labo 02 - Clustering et SAN

---

**Auteurs :** *[Nom Prénom - Nom Prénom]*  
**Groupe :** 06  
**Date de rédaction :** *[Date de début] - [Date de fin]*  
**Dernière mise à jour :** *[Date]*  
**Version :** 1.0

---

## 📋 Table des matières

- [[Introduction](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#introduction)](#introduction)
- [[Prérequis](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#pr%C3%A9requis)](#prérequis)
- [[1. Installation du second Proxmox](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#1-installation-du-second-proxmox)](#1-installation-du-second-proxmox)
- [[2. Préparation réseau](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#2-pr%C3%A9paration-r%C3%A9seau)](#2-préparation-réseau)
- [[3. Création du Cluster](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#3-cr%C3%A9ation-du-cluster)](#3-création-du-cluster)
- [[4. Configuration du SAN (iSCSI)](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#4-configuration-du-san-iscsi)](#4-configuration-du-san-iscsi)
- [[5. Validation](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#5-validation)](#5-validation)
- [[Annexes](https://claude.ai/chat/3e83e0bd-6b75-4fac-b947-476325e325f5#annexes)](#annexes)

---

## Introduction

### Contexte

Dans le cadre du cours d'Administration Réseaux, ce second laboratoire constitue une étape cruciale dans la mise en place d'une infrastructure virtualisée professionnelle. Après avoir déployé un premier hypervisor Proxmox et configuré le routeur pfSense lors du Labo 1, nous allons maintenant construire une architecture hautement disponible et scalable.

### Objectifs du laboratoire

Ce laboratoire vise à mettre en place une infrastructure haute disponibilité avec :
- **Un cluster de 2 hyperviseurs Proxmox** : permettant la gestion centralisée et la répartition de charge
- **Un stockage partagé via iSCSI (SAN)** : facilitant la migration des machines virtuelles
- **La migration de VMs entre hyperviseurs** : avec et sans déplacement de disques
- **Des réseaux dédiés** : séparation des flux (management, migration, SAN, VMs) pour optimiser les performances et la sécurité

### Concepts clés

#### Cluster Proxmox

Un **cluster** est un groupe d'hyperviseurs interconnectés fonctionnant comme une seule entité logique. Cette architecture apporte plusieurs avantages majeurs :

- **Load balancing** : Les machines virtuelles peuvent être distribuées intelligemment sur plusieurs hyperviseurs pour optimiser l'utilisation des ressources (CPU, RAM, stockage).
- **High availability (HA)** : En cas de défaillance d'un hypervisor, les VMs critiques peuvent être automatiquement redémarrées sur un autre nœud du cluster, garantissant ainsi la continuité de service.
- **Scalability** : Il est facile d'ajouter ou de retirer des hyperviseurs du cluster en fonction de l'évolution des besoins, sans interruption de service.
- **Gestion centralisée** : Contrairement à VMware ESXi qui nécessite vCenter, Proxmox intègre nativement les fonctionnalités de clustering, permettant de gérer l'ensemble des nœuds depuis une interface unique.

#### SAN (Storage Area Network)

Un **SAN** est un réseau spécialisé dédié au stockage qui permet aux serveurs d'accéder à des ressources de stockage partagées comme s'il s'agissait de disques locaux. Contrairement au NAS (Network Attached Storage) qui fonctionne au niveau fichier, le SAN opère au niveau bloc (secteurs de disque).

**Avantages du SAN dans un cluster :**
- **Migration rapide** : Les VMs peuvent être déplacées d'un hypervisor à l'autre en quelques secondes car leurs disques sont déjà sur le stockage partagé.
- **Centralisation** : Un point unique pour gérer le stockage de toutes les VMs.
- **Performance** : Grâce à l'utilisation d'un réseau dédié (souvent avec MTU 9000 pour jumbo frames).
- **Sauvegarde simplifiée** : Les snapshots et backups peuvent être effectués directement au niveau du SAN.

#### iSCSI (Internet Small Computer System Interface)

**iSCSI** est un protocole de transport permettant d'encapsuler les commandes SCSI dans des paquets TCP/IP. Dans ce laboratoire, nous utilisons iSCSI plutôt que Fibre Channel pour plusieurs raisons :

- **Coût** : Utilise l'infrastructure réseau existante (Ethernet) plutôt que du matériel spécialisé
- **Simplicité** : Configuration plus accessible pour des environnements de taille moyenne
- **Performances** : Avec un réseau 10 Gigabit et des jumbo frames (MTU 9000), les performances sont largement suffisantes pour la plupart des applications

**Composants iSCSI :**
- **Target** : Le serveur de stockage qui expose les LUNs (Logical Unit Numbers)
- **Initiator** : Le client (nos hypervisors Proxmox) qui se connecte au target
- **LUN** : Une unité logique de stockage (comparable à un disque virtuel)

#### Réseau de migration

Le **réseau de migration** est un réseau dédié qui transporte les données des VMs lors de leur migration d'un hypervisor à l'autre. Cette séparation réseau apporte :

- **Performances** : Pas de congestion avec le trafic de management ou des VMs
- **Sécurité** : Isolation des flux sensibles (mémoire des VMs en transit)
- **Prévisibilité** : Bande passante garantie pour les migrations

---

## Prérequis

### Ce qui doit être déjà fait (Labo 1)

- [x] pfSense installé et configuré (fwns**XX**01)
- [x] Premier Proxmox installé (hyps**XX**01)
- [x] Au moins 1 VM Debian fonctionnelle
- [x] Accès au jump server

### 🔧 Informations nécessaires

**Informations du groupe 06 :**

| Élément | Valeur |
|---------|--------|
| **GID (Numéro de groupe)** | `06` |
| **Hypervisor physique** | `hyp-0__` *(à déterminer)* |
| **IP hyps0601 (management)** | `172.31.80.6` |
| **IP hyps0602 (management)** | `172.31.80.106` |
| **Utilisateur jump** | `stu06` |

---

## 1. Installation du second Proxmox

### 1.1 Accès à la seconde VM

1. Se connecter au jump server via RDP
2. Accéder à https://hyp-01.lab.ephec-ti.be:8006
3. Repérer la VM `hyp0602`

**Screenshot :** *(Capture de l'interface avec la VM hyp0602)*

### 1.2 Schéma d'adressage

Pour le second Proxmox, ajoutez **100** au dernier octet du premier :

```
Groupe 06 :
- hyps0601 : 172.31.80.6
- hyps0602 : 172.31.80.106
```

### 1.3 Installation Proxmox

#### Paramètres d'installation

| Paramètre | Valeur |
|-----------|--------|
| **Disque** | Disque de 8GB |
| **Pays** | Belgium |
| **Timezone** | Europe/Brussels |
| **Keyboard** | Belgian |

#### Configuration réseau

**Attention** : Sélectionner l'interface connectée au bridge **stuMgm** (vérifier MAC address)

| Paramètre | Valeur | Exemple (Groupe 06) |
|-----------|--------|---------------------|
| **Management Interface** | Interface sur stuMgm | `ens18` |
| **Hostname (FQDN)** | `hypsGID02.lab.ephec-ti.be` | `hyps0602.lab.ephec-ti.be` |
| **IP Address** | `172.31.80.1GID/24` | `172.31.80.106/24` |
| **Gateway** | `172.31.80.254` | `172.31.80.254` |
| **DNS** | `172.31.80.254` | `172.31.80.254` |

#### Mot de passe root

```
Définir un mot de passe sécurisé
Email (optionnel)
```

**Screenshot :** *(Installation en cours)*

### 1.4 Premier accès

1. Une fois installé, accéder à l'interface web : `https://172.31.80.106:8006`
2. Login : `root` / votre mot de passe
3. Ignorer le message concernant la licence

**Screenshot :** *(Interface Proxmox hyps0602)*

---

## 2. Préparation réseau

### 2.1 Tableau récapitulatif des interfaces

Avant de commencer, documenter les interfaces réseau de **chaque** Proxmox :

#### hyps0601

| Interface Linux | MAC Address | Bridge Proxmox | Réseau physique |
|-----------------|-------------|----------------|-----------------|
| `ens__` | `__:__:__:__:__:__` | `vmbr0` (mgmt) | stuMgm |
| `ens__` | `__:__:__:__:__:__` | `san` | stuSan |
| `ens__` | `__:__:__:__:__:__` | `migration` | stuMig |
| `ens__` | `__:__:__:__:__:__` | `vmNet` | stuVmNet |

**Screenshot :** *(Hardware tab de hyps0601)*

#### hyps0602

| Interface Linux | MAC Address | Bridge Proxmox | Réseau physique |
|-----------------|-------------|----------------|-----------------|
| `ens__` | `__:__:__:__:__:__` | `vmbr0` (mgmt) | stuMgm |
| `ens__` | `__:__:__:__:__:__` | `san` | stuSan |
| `ens__` | `__:__:__:__:__:__` | `migration` | stuMig |
| `ens__` | `__:__:__:__:__:__` | `vmNet` | stuVmNet |

**Screenshot :** *(Hardware tab de hyps0602)*

---

### 2.2 Configuration des bridges

 **À faire sur LES DEUX hyperviseurs (hyps0501 ET hyps0502)**

####  Bridge 1 : SAN

**Rôle** : Communication avec le stockage iSCSI

| Paramètre | Valeur hyps0601 | Valeur hyps0602 |
|-----------|-----------------|-----------------|
| **Name** | `san` | `san` |
| **IPv4/CIDR** | `10.250.0.6/24` | `10.250.0.106/24` |
| **Gateway** | *(vide)* | *(vide)* |
| **Bridge ports** | `ens__` (interface stuSan) | `ens__` (interface stuSan) |
| **VLAN aware** | Non |  Non |
| **MTU** |  **9000** | **9000** |
| **Autostart** | Oui |  Oui |

**Screenshot :** *(Configuration bridge SAN)*

**Pourquoi MTU 9000 ?**

Le MTU (Maximum Transmission Unit) définit la taille maximale d'un paquet réseau. La valeur standard est 1500 octets, mais sur un réseau SAN, nous utilisons 9000 octets (jumbo frames) pour :
- **Réduire le overhead** : Moins de paquets = moins d'en-têtes = plus de données utiles
- **Améliorer les performances** : Jusqu'à 30% de gain sur les transferts de gros volumes
- **Diminuer la charge CPU** : Moins de paquets à traiter

**Attention** : Tous les équipements du réseau SAN doivent supporter les jumbo frames, sinon des problèmes de fragmentation apparaîtront.

**Erreurs courantes :**

| Erreur | Symptôme | Solution |
|--------|----------|----------|
| MTU oublié | Lenteur extrême sur le SAN | Vérifier avec `ip link show san` et corriger |
| Mauvaise interface | Aucune connectivité SAN | Vérifier les MAC addresses dans Hardware tab |
| IP en conflit | Cluster instable | Utiliser `ip addr` pour identifier les conflits |

---

#### Bridge 2 : Migration

**Rôle** : Réseau dédié à la migration de VMs entre hyperviseurs

| Paramètre | Valeur hyps0601 | Valeur hyps0602 |
|-----------|-----------------|-----------------|
| **Name** | `migration` | `migration` |
| **IPv4/CIDR** | `10.250.1.6/24` | `10.250.1.106/24` |
| **Gateway** | *(vide)* | *(vide)* |
| **Bridge ports** | `ens__` (interface stuMig) | `ens__` (interface stuMig) |
| **VLAN aware** | Non | Non |
| **MTU** | 1500 (défaut) | 1500 (défaut) |
| **Autostart** |  Oui | Oui |

**Screenshot :** *(Configuration bridge Migration)*

---

#### Bridge 3 : vmNet

**Rôle** : Réseau pour les VMs avec support VLAN

| Paramètre | Valeur (identique pour les 2) |
|-----------|-------------------------------|
| **Name** | `vmNet` |
| **IPv4/CIDR** | *(vide - pas d'IP)* |
| **Gateway** | *(vide)* |
| **Bridge ports** | `ens__` (interface stuVmNet) |
| **VLAN aware** | **Oui** |
| **MTU** | 1500 (défaut) |
| **Autostart** | Oui |

**Screenshot :** *(Configuration bridge vmNet)*

**Pourquoi VLAN aware ?**

L'option **VLAN aware** transforme le bridge Linux en un switch virtuel capable de gérer plusieurs VLANs simultanément. Cela permet :

1. **Segmentation réseau** : Séparer logiquement plusieurs réseaux sur une seule interface physique
2. **Sécurité** : Isolation des flux entre différents groupes de VMs
3. **Flexibilité** : Ajouter facilement de nouveaux réseaux sans ajouter de cartes physiques
4. **Économie** : Un seul câble réseau pour transporter plusieurs VLANs

**Exemple concret :**
- VLAN 60 : Réseau des VMs utilisateurs (10.6.0.0/24)
- VLAN 70 : Réseau des serveurs (10.7.0.0/24)  
- VLAN 80 : Réseau DMZ (10.8.0.0/24)

Tous ces réseaux peuvent coexister sur le même bridge `vmNet` grâce au VLAN tagging (802.1Q).

**Comment ça fonctionne ?**

```
VM (VLAN 60) ──┐
               ├──> Bridge vmNet (VLAN aware) ──> Interface physique ──> Switch physique
VM (VLAN 70) ──┘
```

Chaque paquet est "taggué" avec son numéro de VLAN, permettant au switch de savoir à quel réseau il appartient.

---

### 2.3 Application de la configuration

**Important** : Après avoir créé les 3 bridges sur chaque hypervisor :

1. Cliquer sur **"Apply Configuration"**
2. Confirmer
3. Attendre quelques secondes
4. Vérifier la connectivité

**Screenshot :** *(Bouton Apply Configuration)*

### 2.4 Vérification réseau

#### Sur hyps0601

Depuis le Shell Proxmox :

```bash
# Vérifier les interfaces
ip addr show

# Tester connectivité vers hyps0602
ping -c 4 10.250.0.106  # Bridge SAN
ping -c 4 10.250.1.106  # Bridge Migration
ping -c 4 172.31.80.106 # Management
```

**Screenshot :** *(Résultats des ping)*

#### Sur hyps0602

```bash
# Tester connectivité vers hyps0601
ping -c 4 10.250.0.6    # Bridge SAN
ping -c 4 10.250.1.6    # Bridge Migration
ping -c 4 172.31.80.6   # Management
```

**Résultat attendu** : Tous les ping doivent répondre

---

## 3. Création du Cluster

### 3.1 ⚠️ Avertissement important

> **ATTENTION CRITIQUE** : Une fois le cluster créé, il est **IMPOSSIBLE** de le modifier ou supprimer sans réinstaller complètement Proxmox ! 
>
> Cette limitation est due à l'architecture de Corosync (le système de quorum utilisé par Proxmox) qui stocke sa configuration de manière permanente.
>
> **Conséquences d'une erreur :**
> - Réinstallation complète des deux hypervisors
> - Perte de toutes les VMs si non sauvegardées
> - Recommencer tous les labs depuis le début
>
> **Prenez votre temps** et vérifiez plusieurs fois avant de cliquer sur "Create" !

** Comprendre le fonctionnement d'un cluster Proxmox**

Un cluster Proxmox repose sur plusieurs composants :

1. **Corosync** : Gestionnaire de communication entre nœuds
   - Assure la synchronisation de l'état du cluster
   - Gère les heartbeats (signaux de vie) entre nœuds
   - Détecte les défaillances

2. **Quorum** : Mécanisme de vote pour les décisions
   - Nécessite qu'au moins 50% + 1 des nœuds soient actifs
   - Avec 2 nœuds : les 2 doivent être actifs pour avoir le quorum
   - Protège contre le "split-brain" (cluster divisé en 2 parties isolées)

3. **pmxcfs** : Système de fichiers cluster de Proxmox
   - Synchronise automatiquement les configurations entre nœuds
   - Stocke dans `/etc/pve/`
   - Garantit la cohérence des données

**💡 Bonnes pratiques :**
- Toujours avoir un nombre **impair** de nœuds (3, 5, 7...) pour éviter les problèmes de quorum
- Dans notre cas avec 2 nœuds : acceptable pour un lab, mais en production, ajouter un QDevice
- Utiliser des noms de cluster explicites et uniques
- Documenter la topologie du cluster

### 3.2 Points de vérification avant création

**Checklist pré-création :**

- [ ] Les deux Proxmox sont accessibles via leurs IPs de management
- [ ] Tous les bridges (san, migration, vmNet) sont créés et configurés
- [ ] Les ping fonctionnent entre hypervisors sur **tous** les réseaux :
  - [ ] Management : `172.31.80.6` ↔ `172.31.80.106`
  - [ ] SAN : `10.250.0.6` ↔ `10.250.0.106`
  - [ ] Migration : `10.250.1.6` ↔ `10.250.1.106`
- [ ] Les VMs existantes sont sauvegardées (si données importantes)
- [ ] Vous avez choisi le **bon** hypervisor pour créer le cluster (celui avec les VMs)
- [ ] Le nom du cluster est correct : `cluster-06`

**Test de connectivité complet**

Avant de créer le cluster, exécutez ces commandes depuis hyps0601 :

```bash
# Vérifier la résolution DNS (optionnel mais utile)
ping -c 2 hyps0602.lab.ephec-ti.be

# Vérifier chaque réseau
ping -c 2 -I san 10.250.0.106
ping -c 2 -I migration 10.250.1.106

# Vérifier que SSH fonctionne (utilisé par le cluster)
ssh root@10.250.1.106 "hostname"
# Devrait afficher : hyps0602
```

Si toutes ces commandes fonctionnent, vous pouvez procéder à la création du cluster.

---

### 3.3 Création du cluster (sur hyps0601)

**À faire uniquement sur le PREMIER hypervisor** (celui qui contient déjà des VMs)

#### Étapes

1. Se connecter à l'interface web de **hyps0601**
2. Aller dans : **Datacenter** > **Cluster** > **Create Cluster**

**Screenshot :** *(Menu Cluster)*

3. Remplir les paramètres :

| Paramètre | Valeur | Groupe 06 |
|-----------|--------|-----------|
| **Cluster Name** | `cluster-GID` | `cluster-06` |
| **Link 0** |  |  |
| - Address | *(auto)* | `172.31.80.6` |
| - Priority | `1` | `1` |
| **Cluster Network** | `migration` | `10.250.1.0/24` |

**Screenshot :** *(Fenêtre Create Cluster remplie)*

4. Cliquer sur **Create**
5. Attendre la création (quelques secondes)

**Résultat** : Le cluster est créé

**Screenshot :** *(Cluster créé avec succès)*

---

### 3.4 Récupération des informations de join

1. Sur **hyps0601**, aller dans : **Datacenter** > **Cluster** > **Join Information**
2. Cliquer sur **Copy Information**

**Screenshot :** *(Bouton Join Information)*

Une fenêtre s'ouvre avec :
- L'IP du nœud
- Un token d'authentification
- L'empreinte du certificat

**Screenshot :** *(Informations de join affichées)*

**Ne pas fermer cette fenêtre** ou copier le contenu dans un fichier temporaire

---

### 3.5 Joindre le second nœud au cluster (sur hyps0602)

1. Se connecter à l'interface web de **hyps0602**
2. Aller dans : **Datacenter** > **Cluster** > **Join Cluster**

**Screenshot :** *(Menu Join Cluster)*

3. Coller les **informations complètes** copiées depuis hyps0601
4. Entrer le **mot de passe root** de **hyps0601**

| Paramètre | Valeur |
|-----------|--------|
| **Information** | *(coller le JSON complet)* |
| **Password** | Mot de passe root de hyps0601 |
| **Fingerprint** | *(auto-rempli)* |

**Screenshot :** *(Fenêtre Join Cluster remplie)*

5. Cliquer sur **Join 'cluster-06'**
6. Attendre la jonction (peut prendre 30 secondes)

**Résultat** : hyps0602 rejoint le cluster

**Screenshot :** *(Nœud ajouté avec succès)*

---

### 3.6 Vérification du cluster

#### Depuis n'importe quel nœud

1. Aller dans **Datacenter** > **Summary**
2. Vous devriez voir les **2 nœuds** :
   - hyps0601 (online)
   - hyps0602 (online)

**Screenshot :** *(Vue du Datacenter avec 2 nœuds)*

#### Vérification en ligne de commande

Sur hyps0601 ou hyps0602 :

```bash
# Statut du cluster
pvecm status

# Liste des nœuds
pvecm nodes
```

**Screenshot :** *(Résultats des commandes)*

**Résultat attendu** :
```
Cluster information
-------------------
Name:             cluster-06
Config Version:   2
Transport:        knet
Secure auth:      on

Quorum information
------------------
Date:             Mon Nov 03 10:30:00 2025
Quorum provider:  corosync_votequorum
Nodes:            2
Node ID:          0x00000001
Ring ID:          1.6
Quorate:          Yes
```

---

### 3.7 Configuration des paramètres de migration

1. Depuis n'importe quel nœud, aller dans : **Datacenter** > **Options**
2. Double-cliquer sur **Migration Settings**

| Paramètre | Valeur |
|-----------|--------|
| **Type** | `secure` |
| **Network** | `10.250.1.0/24` |

**Screenshot :** *(Migration Settings configuré)*

3. Cliquer sur **OK**

Les migrations utiliseront maintenant le réseau dédié `migration`

---

## 4. Configuration du SAN (iSCSI)

### 4.1 Comprendre le SAN

Le SAN (Storage Area Network) va permettre aux deux hyperviseurs de partager le même espace de stockage. Cela permet :
- De migrer des VMs entre hyperviseurs sans copier les disques
- D'avoir un stockage centralisé
- De faciliter les sauvegardes

### 4.2 Schéma du SAN

```
┌─────────────┐         ┌─────────────┐
│  hyps0601   │         │  hyps0602   │
│ 10.250.0.6  │         │ 10.250.0.106│
└──────┬──────┘         └──────┬──────┘
       │                       │
       │   Réseau SAN (stuSan) │
       │     MTU 9000          │
       └───────┬───────────────┘
               │
        ┌──────┴──────┐
        │ iSCSI Target│
        │ 10.250.0.2XX│
        │  (Storage)  │
        └─────────────┘
```

---

### 4.3 Ajout du stockage iSCSI

**À faire depuis l'interface du cluster** (n'importe quel nœud)

#### Étape 1 : Ajouter le target iSCSI

1. Aller dans : **Datacenter** > **Storage** > **Add** > **iSCSI**

**Screenshot :** *(Menu Add > iSCSI)*

2. Remplir les paramètres :

| Paramètre | Valeur | Notes |
|-----------|--------|-------|
| **ID** | `iscsi-groupe06` | Identifiant du stockage |
| **Portal** | `10.250.0.2HYPID` | HYPID = numéro de votre hypervisor physique |
| **Target** | `iqn.XXXX.be.ephec:groupe06` |**Choisir celui de VOTRE groupe !** |
| **Nodes** | `All` | *(ne pas restreindre)* |
| **Enable** | Coché | |
| **Content** | `None` | *(ne rien cocher)* |

**Exemple pour groupe 06 sur hyp-01 :**
- Portal : `10.250.0.201`
- Target : `iqn.2024.be.ephec:groupe06`

**Screenshot :** *(Formulaire iSCSI rempli)*

3. Cliquer sur **Add**

Le stockage iSCSI apparaît dans la liste

**Screenshot :** *(iSCSI ajouté dans Storage)*

---

#### Étape 2 : Créer le LVM sur iSCSI

1. Aller dans : **Datacenter** > **Storage** > **Add** > **LVM**

**Screenshot :** *(Menu Add > LVM)*

2. Remplir les paramètres :

| Paramètre | Valeur | Notes |
|-----------|--------|-------|
| **ID** | `san-groupe06` | Identifiant du stockage LVM |
| **Base storage** | `iscsi-groupe06` | Le stockage iSCSI créé précédemment |
| **Base volume** | `10.250.0.2HYPID:XXX:lun-groupe-06` | Sélectionner celui avec votre numéro |
| **Volume group** | `vg-groupe06` | Nom du volume group |
| **Content** | `Disk image`, `Container` | |
| **Nodes** | `All` | |
| **Enable** | Coché | |
| **Shared** | **COCHÉ** | **Très important !** |

**Screenshot :** *(Formulaire LVM rempli avec Shared coché)*

3. Cliquer sur **Add**

Le stockage LVM partagé est créé

**Screenshot :** *(LVM partagé visible dans Storage)*

---

### 4.4 Vérification du stockage

#### Dans l'interface Proxmox

1. Aller dans **Datacenter** > **Storage**
2. Vous devriez voir :
   - `iscsi-groupe06` (type : iSCSI Target)
   - `san-groupe06` (type : LVM, Shared : Yes)

**Screenshot :** *(Liste des storages)*

#### Depuis chaque nœud

Sur hyps0601 :
```bash
# Lister les volumes physiques
pvs

# Lister les volumes groups
vgs

# Vérifier la connectivité iSCSI
iscsiadm -m session
```

**Screenshot :** *(Résultats des commandes sur hyps0601)*

Sur hyps0602 :
```bash
# Mêmes commandes
pvs
vgs
iscsiadm -m session
```

**Screenshot :** *(Résultats des commandes sur hyps0602)*

**Résultat attendu** : Les deux nœuds voient le même volume group

---

## 5. Validation

### 5.1 Préparation : Créer une seconde VM

Si vous n'avez qu'une seule VM, créez-en une seconde pour les tests :

1. Sur **hyps0601**, créer une nouvelle VM Debian
2. Paramètres suggérés :
   - CPU : 1 core
   - RAM : 1024 MB
   - Disk : 8 GB sur **local-lvm** (pour l'instant)
   - Network : Bridge `vmNet`, VLAN Tag `60`

**Screenshot :** *(Création de la 2e VM)*

3. Installer Debian minimal
4. Configurer l'IP en DHCP (pfSense devrait donner une IP)

---

### 5.2 Test de connectivité entre VMs

#### VM1 (debian1)
```bash
# Vérifier l'IP
ip addr show

# Noter l'IP : 10.6.0.___
```

**Screenshot :** *(IP de VM1)*

#### VM2 (debian2)
```bash
# Vérifier l'IP
ip addr show

# Noter l'IP : 10.6.0.___
```

**Screenshot :** *(IP de VM2)*

#### Test de ping

Depuis VM1 :
```bash
ping -c 4 10.6.0.XXX  # IP de VM2
```

Depuis VM2 :
```bash
ping -c 4 10.6.0.XXX  # IP de VM1
```

**Résultat attendu** : Les deux VMs peuvent communiquer

**Screenshot :** *(Ping réussi entre VMs)*

---

### 5.3 Migration d'une VM vers le second hypervisor

**Important** : On va migrer une VM vers hyps0602 en déplaçant son disque vers le SAN

#### Étape 1 : Choisir la VM à migrer

Exemple : on choisit `debian1` (VM 100) sur hyps0601

**Screenshot :** *(VM sélectionnée)*

#### Étape 2 : Lancer la migration

1. **Right-click** sur la VM > **Migrate**

**Screenshot :** *(Menu contextuel Migrate)*

2. Remplir les paramètres de migration :

| Paramètre | Valeur | Notes |
|-----------|--------|-------|
| **Target node** | `hyps0602` | Le second nœud |
| **Mode** | `Online` | Permet de migrer sans arrêter la VM |
| **Target storage** | **`san-groupe06`** | **Crucial : stockage partagé !** |
| **Delete source** |  Coché | Supprimer l'ancien disque |

**Screenshot :** *(Fenêtre de migration avec target storage = san)*

3. Cliquer sur **Migrate**
4. Observer la progression dans la fenêtre **Task Viewer**

**Screenshot :** *(Migration en cours)*

**Résultat attendu** : Migration réussie en quelques minutes

**Screenshot :** *(Task UPID:XXX:XXX: OK)*

---

#### Étape 3 : Vérifications après migration

##### Dans l'interface Proxmox

1. La VM `debian1` est maintenant sur **hyps0602**
2. Son disque est sur **san-groupe06**

**Screenshot :** *(VM sur hyps0602 avec disque sur SAN)*

##### Test de connectivité

Depuis debian2 (toujours sur hyps0601) :
```bash
ping -c 4 10.6.0.XXX  # IP de debian1
```

**Résultat attendu** : Le ping fonctionne toujours !

**Screenshot :** *(Ping réussi après migration)*

---

### 5.4 Migration de la seconde VM

Répéter l'opération pour la 2e VM :

1. Migrer `debian2` de hyps0601 vers hyps0602
2. Choisir **`san-groupe06`** comme target storage
3. Vérifier la connectivité après migration

**Screenshot :** *(Les deux VMs sur hyps0602)*

---

### 5.5 Test de migration sans déplacement de disque

Maintenant que les deux VMs ont leur disque sur le SAN partagé, on peut les migrer très rapidement :

1. Sélectionner `debian1` (sur hyps0602)
2. **Right-click** > **Migrate**
3. Paramètres :

| Paramètre | Valeur |
|-----------|--------|
| **Target node** | `hyps0601` |
| **Mode** | `Online` |
| **Target storage** | `Current layout` ou `san-groupe06` |

4. Cliquer sur **Migrate**

**Observation** : La migration est **beaucoup plus rapide** (quelques secondes) car le disque n'est pas copié !

**Screenshot :** *(Migration rapide terminée)*

---

### 5.6 Tableau récapitulatif final

| VM | Nœud actuel | Storage | IP | État |
|----|-------------|---------|-----|------|
| debian1 (100) | hyps0601 | san-groupe06 | 10.6.0.X |  Running |
| debian2 (101) | hyps0602 | san-groupe06 | 10.6.0.Y |  Running |

**Validation complète** : Le cluster fonctionne parfaitement !

---

## Annexes

### A. Commandes utiles

#### Gestion du cluster
```bash
# Statut du cluster
pvecm status

# Liste des nœuds
pvecm nodes

# Afficher le quorum
pvecm expected 2
```

#### Gestion du stockage
```bash
# Lister les Physical Volumes
pvs

# Lister les Volume Groups
vgs

# Lister les Logical Volumes
lvs

# Sessions iSCSI actives
iscsiadm -m session
```

#### Réseau
```bash
# Interfaces et IPs
ip addr show

# Bridges
brctl show

# Test MTU
ping -M do -s 8972 10.250.0.XXX  # Test MTU 9000
```

---

### B. Troubleshooting

#### Problème 1 : Le cluster ne se forme pas

**Symptômes :**
- Les nœuds ne se voient pas dans le Datacenter
- Message d'erreur lors du join
- Quorum : No
- Interface web inaccessible après tentative de création

**Causes possibles :**
1. Problème de connectivité réseau
2. Firewall bloquant les ports
3. Configuration réseau incorrecte
4. Problème de résolution de noms

**Solutions détaillées :**

```bash
# 1. Vérifier la connectivité de base
ping -c 4 10.250.1.106  # Depuis hyps0601

# 2. Vérifier que les ports cluster sont ouverts
# Proxmox utilise les ports suivants :
# - 5404-5405/UDP : Corosync
# - 22/TCP : SSH
# - 8006/TCP : Interface web

# Test des ports depuis hyps0601 vers hyps0602
nc -zv 10.250.1.106 22
nc -zuv 10.250.1.106 5404
nc -zuv 10.250.1.106 5405

# 3. Vérifier le statut de Corosync
systemctl status corosync
systemctl status pve-cluster

# 4. Voir les logs en temps réel
journalctl -u corosync -f
journalctl -u pve-cluster -f

# 5. Vérifier la configuration Corosync
cat /etc/pve/corosync.conf

# 6. Forcer la synchronisation du cluster filesystem
systemctl restart pve-cluster
```

**Si le problème persiste :**
- Vérifier que les hostnames sont bien configurés : `hostnamectl`
- Vérifier `/etc/hosts` pour la résolution de noms
- Redémarrer les deux nœuds et retenter

**Dernier recours :**
Si vraiment rien ne fonctionne, il faut réinstaller Proxmox sur les deux nœuds.

---

#### Problème 2 : Le stockage iSCSI n'est pas visible

**Symptômes :**
- Erreur "target not found" lors de l'ajout du target iSCSI
- Le disque iSCSI n'apparaît pas dans la liste
- Impossible de créer le LVM

**Causes possibles :**
1. Mauvaise IP du portal
2. Mauvais numéro de groupe dans le target
3. Problème de connectivité sur le réseau SAN
4. Service iSCSI non démarré

**Solutions détaillées :**

```bash
# 1. Vérifier la connectivité vers le SAN
ping -c 4 10.250.0.201  # Ou 202, 203... selon votre hypervisor physique

# 2. Scanner les targets disponibles
iscsiadm -m discovery -t st -p 10.250.0.201

# Résultat attendu :
# 10.250.0.201:3260,1 iqn.2024.be.ephec:groupe06

# 3. Vérifier les sessions iSCSI actives
iscsiadm -m session

# 4. Se connecter manuellement au target (si nécessaire)
iscsiadm -m node -T iqn.2024.be.ephec:groupe06 -p 10.250.0.201 --login

# 5. Vérifier que le disque est bien apparu
lsblk
# Vous devriez voir un nouveau disque (sdb, sdc, etc.)

# 6. Rescanner les disques SCSI
rescan-scsi-bus.sh
# ou
echo "- - -" > /sys/class/scsi_host/host0/scan

# 7. Vérifier les logs iSCSI
journalctl -u iscsid -f
```

**Erreur fréquente :**
```
Error: target 'iqn.2024.be.ephec:groupe05' not found
```
→ Vous avez sélectionné le mauvais target ! Assurez-vous de choisir celui avec **votre** numéro de groupe (06).

---

#### Problème 3 : Les VMs ne communiquent plus après migration

**Symptômes :**
- Ping timeout après migration d'une VM
- VM injoignable depuis l'extérieur
- La VM semble fonctionner mais pas de réseau

**Causes possibles :**
1. VLAN tag incorrect ou perdu
2. Bridge vmNet pas configuré en VLAN aware
3. Configuration réseau de la VM incorrecte
4. Règles firewall pfSense bloquant le trafic

**Solutions détaillées :**

```bash
# Sur Proxmox, vérifier la config réseau de la VM
qm config 100  # Remplacer 100 par l'ID de votre VM

# Chercher la ligne : net0: ...
# Exemple correct : net0: virtio=XX:XX:XX:XX:XX:XX,bridge=vmNet,tag=60

# Si le tag VLAN manque, le rajouter depuis l'interface web :
# VM > Hardware > Network Device > Edit > VLAN Tag: 60

# Vérifier que vmNet est bien VLAN aware
cat /etc/network/interfaces
# Devrait contenir : bridge-vlan-aware yes

# Dans la VM, vérifier la config réseau
ip addr show
ip route show

# Tester la connectivité vers la gateway
ping 10.6.0.254
```

**Depuis pfSense :**
- Vérifier dans **Diagnostics** > **ARP Table** si l'IP de la VM apparaît
- Vérifier dans **Status** > **DHCP Leases** si la VM a bien reçu une IP
- Vérifier les règles firewall sur l'interface OPT2

**Solution de contournement :**
- Redémarrer la VM : `qm reboot 100`
- Ou détacher/rattacher l'interface réseau via l'interface web

---

#### Problème 4 : Migration très lente

**Symptômes :**
- La migration d'une VM prend plus de 10-15 minutes
- Bande passante réseau faible pendant la migration
- Logs indiquant "slow storage"

**Causes possibles :**
1. Migration utilisant le mauvais réseau
2. MTU 9000 pas configuré sur le SAN
3. Problème de performance du disque iSCSI

**Solutions :**

```bash
# 1. Vérifier que la migration utilise le bon réseau
cat /etc/pve/datacenter.cfg
# Devrait contenir : migration: network=10.250.1.0/24

# 2. Vérifier le MTU du bridge SAN
ip link show san
# Devrait afficher : mtu 9000

# Si MTU incorrect, le corriger :
ip link set san mtu 9000
# Puis rendre permanent dans /etc/network/interfaces

# 3. Tester la bande passante entre les nœuds
# Sur hyps0602, lancer un serveur iperf3
iperf3 -s

# Sur hyps0601, tester la connexion
iperf3 -c 10.250.1.106
# Devrait afficher au moins 1 Gbps

# 4. Vérifier les performances du SAN
dd if=/dev/zero of=/dev/vg-groupe06/test bs=1M count=1000 oflag=direct
# Devrait donner au moins 100 MB/s
```

---

#### Problème 5 : Quorum perdu après redémarrage

**Symptômes :**
- Message "Cluster not ready - no quorum?"
- Impossible d'accéder aux VMs
- Interface web lente ou inaccessible

**Cause :**
Avec seulement 2 nœuds, si un nœud est éteint, le quorum est perdu.

**Solution temporaire (pour le lab) :**

```bash
# Sur le nœud encore actif, forcer le quorum
pvecm expected 1

# Vérifier
pvecm status
# Quorate: Yes
```

**ATTENTION** : Cette solution est temporaire et ne doit être utilisée qu'en lab !

**Solution permanente (production) :**
Ajouter un 3ème nœud ou un QDevice (Quorum Device).

---

#### Problème 6 : Erreur "Storage not available"

**Symptômes :**
- Impossible de créer une VM sur le SAN
- Message "storage 'san-groupe06' is not online"

**Solutions :**

```bash
# 1. Vérifier que le volume group est bien actif
vgs
vgchange -ay vg-groupe06

# 2. Vérifier que les sessions iSCSI sont actives
iscsiadm -m session

# Si aucune session :
iscsiadm -m node --loginall=automatic

# 3. Vérifier les deux nœuds voient le même VG
# Sur hyps0601 et hyps0602
pvs
vgs
```

---

### C. Schéma réseau final

```
                                    Internet
                                        │
                                        │
                              ┌─────────┴─────────┐
                              │   pfSense (router)│
                              │   172.31.90.6     │
                              └─────────┬─────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    │                   │                   │
              ┌─────┴─────┐       ┌────┴─────┐      ┌─────┴─────┐
              │   stuMgm  │       │ stuVmNet │      │  stuWan   │
              │172.31.80.0│       │          │      │172.31.90.0│
              └─────┬─────┘       └────┬─────┘      └───────────┘
                    │                  │
       ┌────────────┼──────────────────┼────────────┐
       │            │                  │            │
   ┌───┴────┐   ┌───┴────┐        ┌───┴────┐   ┌───┴────┐
   │hyps0601│   │hyps0602│        │hyps0601│   │hyps0602│
   │ vmbr0  │   │ vmbr0  │        │ vmNet  │   │ vmNet  │
   │.80.6   │   │.80.106 │        │ (VLANs)│   │ (VLANs)│
   └────────┘   └────────┘        └───┬────┘   └───┬────┘
                                      │            │
                               ┌──────┴────────────┴──────┐
                               │    VMs (VLAN 60)         │
                               │    10.6.0.0/24           │
                               └──────────────────────────┘

              ┌─────────────────────────────────────┐
              │         Réseaux dédiés              │
              │                                     │
              │  stuSan (SAN - MTU 9000)           │
              │  ├─ hyps0601: 10.250.0.6           │
              │  └─ hyps0602: 10.250.0.106         │
              │                                     │
              │  stuMig (Migration)                │
              │  ├─ hyps0601: 10.250.1.6           │
              │  └─ hyps0602: 10.250.1.106         │
              └─────────────────────────────────────┘
```

---

### D. Checklist de validation

####  Installation
- [ ] pfSense fonctionnel
- [ ] hyps0501 installé
- [ ] hyps0502 installé
- [ ] Accès aux interfaces web

####  Réseau
- [ ] Bridge `san` créé sur les 2 nœuds (MTU 9000)
- [ ] Bridge `migration` créé sur les 2 nœuds
- [ ] Bridge `vmNet` créé sur les 2 nœuds (VLAN aware)
- [ ] Ping entre nœuds sur tous les réseaux OK

####  Cluster
- [ ] Cluster créé sur hyps0501
- [ ] hyps0502 a rejoint le cluster
- [ ] 2 nœuds visibles dans Datacenter
- [ ] Quorum : Yes
- [ ] Migration network configuré

####  SAN
- [ ] iSCSI target ajouté
- [ ] LVM créé avec option "Shared"
- [ ] Les 2 nœuds voient le volume group
- [ ] Storage visible dans Datacenter

####  VMs
- [ ] 2 VMs créées
- [ ] VMs peuvent communiquer entre elles
- [ ] Migration avec déplacement de disque réussie
- [ ] Migration rapide (disque sur SAN) réussie
- [ ] Connectivité préservée après migration

---







