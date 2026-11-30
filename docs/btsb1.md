# Procédure de réalisation : Haute Disponibilité DHCP, Supervision Nagios et Bonus Fichiers (Infrastructure BMS)

## Contexte et architecture cible (Adaptation à l'existant BMS)

L'objectif est d'éliminer les points de défaillance uniques (**SPOF**) de l'infrastructure **BMS** (`192.168.10.0/24`, domaine `BMS.local`) en rendant le service **DHCP** hautement disponible, en supervisant les deux nœuds sous **Nagios 4**, puis en proposant une architecture de haute disponibilité pour le rôle **Serveur de fichiers** :

* **Nœud DHCP principal (`ServeurDomBMS` — `192.168.10.1/24`) :** Déjà en production dans le domaine `BMS.local` avec l'étendue `LAN-BMS` (`192.168.10.10` à `192.168.10.100`) et la réservation de l'imprimante `HPLaserJet5N` (`192.168.10.50`).
* **Nœud DHCP partenaire (Nœud 2 dans `BMS.local`) :** Déploiement du rôle DHCP sur un second serveur membre du domaine — soit en réutilisant **`ServeurFicBMS` (`192.168.10.4/24`)**, soit en clonant un serveur dédié **`ServeurDHCP2` (`192.168.10.5/24`)** depuis le modèle Windows Server 2025.
* **Spécificité Active Directory (`BMS.local`) :** Contrairement à une infrastructure en *Workgroup*, la présence d'Active Directory assure nativement la résolution DNS interne entre les partenaires et impose d'**autoriser** le second serveur DHCP dans l'annuaire (`Add-DhcpServerInDC`) pour qu'il puisse délivrer des baux.
* **Poste client de validation (`PC1` — Windows 11) :** Déjà configuré en client DHCP dynamique sur le VLAN 10 (`vmbrSISR10`).
* **Plateforme de supervision (`ServeurNagiosBMS` — `192.168.10.3/24`) :** Serveur Debian 13 hébergeant Nagios 4 (`/usr/local/nagios/etc/objects/monReseau.cfg`)[cite: 105, 106, 107, 109].

---

## Étape 1 : Préparation des environnements (Nœuds 1 et 2)

1. **Vérifier le nœud principal (`ServeurDomBMS`) :**
   * Contrôler l'état du service `dhcpserver` et des règles de pare-feu entrantes/sortantes (ports **UDP 67/68** pour le trafic DHCP client, **TCP 647** pour le protocole de basculement *DHCP Failover*, et **ICMPv4** pour Nagios).
2. **Préparer le nœud secondaire (ex. `ServeurDHCP2` en `192.168.10.5/24` ou `ServeurFicBMS` en `192.168.10.4/24`) :**
   * S'assurer que le serveur dispose d'une adresse IP fixe sur le VLAN 10, du DNS `192.168.10.1` et qu'il est joint au domaine `BMS.local`.
   * Installer le rôle **Serveur DHCP** avec ses outils d'administration (`Install-WindowsFeature DHCP -IncludeManagementTools`).
   * Créer les groupes de sécurité locaux DHCP (`netsh dhcp add securitygroups`) et **autoriser le serveur dans Active Directory** (`Add-DhcpServerInDC`).
   * Ouvrir les flux pare-feu Windows : **UDP 67/68**, **TCP 647** (écoute entrante pour la réplication des baux) et **ICMPv4**[cite: 106, 109, 111, 114].

---

## Étape 2 : Vérification de l'étendue DHCP sur le serveur principal

1. **Contrôler l'étendue existante sur `ServeurDomBMS` :**
   * Vérifier que l'étendue `192.168.10.0` (`192.168.10.10` – `192.168.10.100`) est active.
   * Valider les options d'étendue diffusées aux clients : Option `003 Routeur` (`192.168.10.254`), Option `006 Serveurs DNS` (`192.168.10.1`) et Option `015 Nom de domaine DNS` (`BMS.local`).
   * Vérifier la présence de la réservation `192.168.10.50` (`HPLaserJet5N`).
2. **Vérifier l'état vierge du serveur secondaire :**
   * S'assurer qu'aucune étendue n'est créée manuellement sur le nœud partenaire avant la mise en place de la relation de basculement (elle sera poussée automatiquement par réplication)[cite: 106, 108, 114].

---

## Étape 3 : Mise en œuvre de la Haute Disponibilité (Basculement DHCP)

1. **Configurer la relation de basculement depuis `ServeurDomBMS` :**
   * Initier la relation *DHCP Failover* (`Add-DhcpServerv4Failover`) sur l'étendue `192.168.10.0` en désignant le nœud secondaire comme partenaire.
   * **Mode recommandé :** **Équilibrage de charge (*Load Balance*) 50 % / 50 %** (mode Actif/Actif permettant aux deux serveurs de distribuer simultanément les baux tout en assurant une reprise totale en cas de panne ; le mode *Hot Standby* Actif/Passif est également possible selon le choix d'architecture).
   * **Paramètres de tolérance aux pannes :**
     * **MCLT (*Max Client Lead Time*) :** `01:00:00` (1 heure d'autonomie maximale pour renouveler un bail sans confirmation du partenaire).
     * **Transition d'état automatique (`AutoStateTransition`) :** activée avec un délai (`StateSwitchInterval`) de `00:05:00` (5 minutes avant bascule complète en mode *PartnerDown*).
     * **Secret partagé (`SharedSecret`) :** définition d'une clé pour authentifier les échanges sur le port **TCP 647**[cite: 106, 109, 115].

---

## Étape 4 : Vérification de la synchronisation et des compteurs

1. **Contrôler la réplication sur le serveur partenaire :**
   * Vérifier dans la console `dhcpmgmt.msc` ou via PowerShell (`Get-DhcpServerv4Scope`, `Get-DhcpServerv4Reservation`) que l'étendue `192.168.10.0`, ses options, les baux actifs et la réservation `192.168.10.50` sont bien répliqués.
2. **Valider l'état de santé de la relation :**
   * Exécuter `Get-DhcpServerv4Failover` sur les deux serveurs pour confirmer l'état **`Normal`** et la répartition `50/50`.
   * Vérifier la répartition des adresses libres/utilisées (`Get-DhcpServerv4ScopeStatistics -Failover`) et tester l'ouverture du port **TCP 647** vers le partenaire (`Test-NetConnection -Port 647`)[cite: 106, 117, 118].

---

## Étape 5 : Cahier de tests de continuité de service

1. **Test 1 — Fonctionnement nominal :**
   * Vérifier la répartition équilibrée du pool d'adresses (`~50 % / 50 %`) entre `ServeurDomBMS` et le serveur partenaire.
2. **Test 2 — Simulation de panne du serveur principal (`ServeurDomBMS`) :**
   * Arrêter le service DHCP sur `ServeurDomBMS` (`Stop-Service dhcpserver`).
   * Constater le passage de la relation en état **`CommunicationInterrupted`** sur le serveur secondaire (`Get-DhcpServerv4Failover`).
   * Sur le poste client **`PC1`**, libérer puis renouveler le bail IP (`ipconfig /release` puis `ipconfig /renew`).
   * Vérifier via `ipconfig /all` que `PC1` obtient bien une adresse IPv4 valide (`192.168.10.x`), la passerelle `.254`, le DNS `.1`, et que le champ **`Serveur DHCP`** indique désormais l'adresse IP du **serveur secondaire**.
3. **Test 3 — Remise en service et resynchronisation :**
   * Redémarrer le service DHCP sur `ServeurDomBMS` (`Start-Service dhcpserver`).
   * Observer le passage transitoire par l'état **`RecoverWait`** le temps de la synchronisation des baux, puis le retour automatique à l'état **`Normal`** sur les deux nœuds[cite: 106, 120, 122, 123, 124].

---

## Étape 6 : Intégration et alertes dans Nagios (`ServeurNagiosBMS`)

1. **Déclarer les deux nœuds dans `/usr/local/nagios/etc/objects/monReseau.cfg` :**
   * Vérifier la présence de la définition d'hôte (`define host`) pour `SERVEURDOMBMS` (`192.168.10.1`) et ajouter (ou vérifier) celle du second serveur DHCP (`192.168.10.4` ou `192.168.10.5`) avec le contrôle de présence ICMP (`check-host-alive` / `check_icmp`).
2. **Superviser le service DHCP sur chaque nœud :**
   * Associer le service **`Service DHCP`** (`check_dhcp_bms` utilisant le plugin `check_dhcp -s $HOSTADDRESS$`) aux **deux hôtes** afin de valider individuellement la capacité de chaque serveur à répondre aux requêtes DISCOVER/OFFER.
   * Ajouter le second serveur au groupe `ServeursWindows` (si c'est une nouvelle VM) pour hériter des contrôles SNMP (`Description Systeme` et `Occupation Disque C`).
3. **Valider la configuration et les alertes :**
   * Tester la syntaxe (`/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg`), redémarrer `nagios` et simuler l'arrêt du service DHCP sur un nœud pour vérifier la remontée d'alerte **`CRITICAL`** dans l'interface Web (`http://192.168.10.3/nagios/`)[cite: 105, 106].

---

## Étape 7 (Bonus) : Stratégie de Haute Disponibilité pour le Serveur de fichiers

Pour éliminer le point de défaillance unique sur **`ServeurFicBMS`** tout en conservant l'arborescence actuelle (`REPBASES`, `DocCommerciaux`, `DocJuridique`), les permissions **NTFS** existantes et les GPO de mappage (`U:`, `R:`, `S:`), la solution native recommandée sous Windows Server 2025 repose sur **DFS (*Distributed File System*)** :

1. **Espaces de noms DFS (`DFS-N`) :**
   * Créer un espace de noms basé sur le domaine (`\\BMS.local\Partages`) masquant le nom physique des serveurs aux utilisateurs.
   * Pointer les dossiers virtuels (`REPBASES`, `DocCommerciaux`, `DocJuridique`) vers deux cibles de dossiers : `\\ServeurFicBMS\...` et un serveur de fichiers secondaire (ex. `\\ServeurFic2BMS\...`).
2. **Réplication DFS (`DFS-R`) :**
   * Mettre en place un groupe de réplication bidirectionnelle (*Full Mesh*) entre `ServeurFicBMS` et le serveur de fichiers secondaire afin de synchroniser en continu les fichiers modifiés ainsi que leurs listes de contrôle d'accès (**ACL NTFS**).
3. **Adaptation des GPO et basculement transparent :**
   * Mettre à jour le script d'ouverture de session (`MapLecteursBMS.ps1`) et l'attribut `HomeDirectory` des utilisateurs AD vers le chemin DFS `\\BMS.local\Partages\...` : en cas de panne de `ServeurFicBMS`, les clients basculent automatiquement vers la seconde cible sans perte d'accès aux lecteurs réseau[cite: 105].