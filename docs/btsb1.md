# Procédure : Haute Disponibilité DHCP et Supervision Nagios (BMS)

## Architecture retenue (sur l'existant `BMS.local`)

* **Nœud DHCP 1 (Principal) :** `ServeurDomBMS` (`192.168.10.1/24`) — rôle DHCP déjà actif avec l'étendue `192.168.10.0` (`192.168.10.10` à `.100`) et la réservation `192.168.10.50` (`HPLaserJet5N`).
* **Nœud DHCP 2 (Partenaire) :** `ServeurFicBMS` (`192.168.10.4/24`) — serveur Windows Server 2025 déjà membre du domaine `BMS.local` (évite le déploiement d'une nouvelle VM).
* **Poste client de test :** `PC1` (Windows 11 en DHCP sur le VLAN 10).
* **Supervision :** `ServeurNagiosBMS` (`192.168.10.3/24`) via `/usr/local/nagios/etc/objects/monReseau.cfg`.

---

## 1. Préparation des environnements

1. **Sur `ServeurFicBMS` (Nœud 2) :**
   * Installer le rôle DHCP : `Install-WindowsFeature -Name DHCP -IncludeManagementTools`
   * Créer les groupes de sécurité locaux et autoriser le serveur dans Active Directory :
     ```powershell
     netsh dhcp add securitygroups
     Add-DhcpServerInDC -DnsName "ServeurFicBMS.BMS.local" -IPAddress "192.168.10.4"
     Restart-Service dhcpserver
     ```
2. **Pare-feu Windows (sur `ServeurDomBMS` et `ServeurFicBMS`) :**
   * Vérifier l'ouverture des ports **UDP 67/68** (DHCP), **TCP 647** (réplication Failover) et **ICMPv4** (ping Nagios).

---

## 2. Configuration et vérification de l'étendue principale

1. **Sur `ServeurDomBMS` :**
   * Contrôler que l'étendue `192.168.10.0` est active avec les options `003 Routeur` (`192.168.10.254`), `006 DNS` (`192.168.10.1`) et la réservation `192.168.10.50` (`Get-DhcpServerv4Scope`).
2. **Sur `ServeurFicBMS` :**
   * Ne créer aucune étendue manuellement (elle sera répliquée automatiquement).

---

## 3. Mise en œuvre de la Haute Disponibilité (Basculement)

1. **Créer la relation de basculement en équilibrage de charge 50/50 depuis `ServeurDomBMS` :**
   ```powershell
   Add-DhcpServerv4Failover `
       -ComputerName "ServeurDomBMS.BMS.local" `
       -Name "Failover-BMS" `
       -PartnerServer "ServeurFicBMS.BMS.local" `
       -ScopeId 192.168.10.0 `
       -LoadBalancePercent 50 `
       -AutoStateTransition $true `
       -StateSwitchInterval 00:05:00 `
       -SharedSecret "BtsSio2026!" `
       -Force
   ```
   *(Possibilité d'utiliser la console graphique `dhcpmgmt.msc` → clic droit sur l'étendue → **Configurer le basculement**).*

---

## 4. Vérification de la synchronisation

1. **Sur `ServeurFicBMS` (Partenaire) :**
   * Vérifier la réplication de l'étendue `192.168.10.0` et de la réservation `.50` (`Get-DhcpServerv4Scope` et `Get-DhcpServerv4Reservation -ScopeId 192.168.10.0`).
   * Contrôler l'état **`Normal`** de la relation sur les deux serveurs :
     ```powershell
     Get-DhcpServerv4Failover | Format-List Name, PartnerServer, Mode, LoadBalancePercent, State
     ```
   * Vérifier la répartition des adresses (`Get-DhcpServerv4ScopeStatistics -ScopeId 192.168.10.0 -Failover`).

---

## 5. Plan de tests de continuité de service

1. **Simulation de panne sur le nœud principal (`ServeurDomBMS`) :**
   * Arrêter le service DHCP : `Stop-Service dhcpserver`
   * Vérifier sur `ServeurFicBMS` que la relation passe en état **`CommunicationInterrupted`** (`Get-DhcpServerv4Failover`).
2. **Renouvellement du bail sur `PC1` :**
   * Exécuter `ipconfig /release` puis `ipconfig /renew`.
   * Vérifier avec `ipconfig /all` que `PC1` obtient une IP en `192.168.10.x` délivrée par le serveur secondaire (`Serveur DHCP : 192.168.10.4`).
3. **Remise en service et resynchronisation :**
   * Relancer le service sur `ServeurDomBMS` : `Start-Service dhcpserver`
   * Vérifier le passage par `RecoverWait` puis le retour à l'état **`Normal`** sur les deux serveurs.

---

## 6. Exploitation et supervision dans Nagios (`ServeurNagiosBMS`)

1. **Mettre à jour `/usr/local/nagios/etc/objects/monReseau.cfg` :**
   * Vérifier que `SERVEURDOMBMS` (`192.168.10.1`) et `SERVEURFICBMS` (`192.168.10.4`) utilisent un modèle d'hôte incluant le contrôle de présence ICMP (`check-host-alive` / `check_icmp`).
   * Étendre la supervision du service DHCP aux **deux serveurs** :
     ```text
     define service {
         use                     generic-service
         host_name               SERVEURDOMBMS,SERVEURFICBMS
         service_description     Service DHCP
         check_command           check_dhcp_bms
     }
     ```
2. **Valider la configuration et tester l'alerte :**
   * Contrôler et recharger Nagios : `/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg && systemctl restart nagios`
   * Arrêter temporairement `dhcpserver` sur l'un des deux nœuds et constater le passage du service en alerte **`CRITICAL`** sur l'interface Web (`http://192.168.10.3/nagios/`).

---

## 7. Proposition pour la phase d'extension (Bonus : Serveur de fichiers)

Pour éliminer le point de défaillance unique sur `ServeurFicBMS` sans modifier les lecteurs réseau (`U:`, `R:`, `S:`) ni les droits NTFS existants, la solution proposée repose sur **DFS (*Distributed File System*)** :

* **Espaces de noms DFS (`DFS-N`) :** Créer un espace de noms de domaine (`\\BMS.local\Partages`) pointant vers `ServeurFicBMS` et un second serveur de fichiers Windows Server (`ServeurFic2BMS`).
* **Réplication DFS (`DFS-R`) :** Configurer une réplication bidirectionnelle temps réel des répertoires (`REPBASES`, `DocCommerciaux`, `DocJuridique`) et de leurs permissions NTFS entre les deux serveurs pour assurer un basculement transparent en cas de panne.