# Documentation : Haute Disponibilité DHCP, Supervision Nagios et Réplication DFS (Infrastructure BMS)

**Auteur :** Loris.R  
**Module :** BTS SIO 2 - SISR  
**Sujet :** Mise en œuvre d'une architecture DHCP hautement disponible (équilibrage de charge 50/50) en environnement Active Directory (`BMS.local`), supervision des deux nœuds sous Nagios Core 4 et extension de haute disponibilité des partages de fichiers via DFS

---

!!! abstract "Notes"
    Ce guide présente le déploiement, la configuration automatisée et la validation d'une infrastructure de **Haute Disponibilité (HA)** intégrée à l'environnement existant **BMS (`192.168.10.0/24`, domaine `BMS.local`)**. L'objectif est d'éliminer les points de défaillance uniques (**SPOF**) du réseau en mettant en place :
    1. Un **basculement DHCP (*DHCP Failover*) en mode Équilibrage de charge 50/50** entre le contrôleur de domaine **`ServeurDomBMS`** et le serveur membre **`ServeurFicBMS`** ;
    2. La **supervision active et les alertes d'incident** des deux nœuds DHCP sous **Nagios Core 4 (`ServeurNagiosBMS`)** ;
    3. Une **extension de haute disponibilité pour le serveur de fichiers** reposant sur les espaces de noms (**`DFS-N`**) et la réplication bidirectionnelle temps réel (**`DFS-R`**) de Windows Server 2025.

---

## Topologie réseau et architecture

Pour l'ensemble des manipulations présentées dans cette documentation, l'infrastructure s'articule autour du réseau interne `192.168.10.0/24` (VLAN 10) de l'entreprise **BMS** :

- **Sous-réseau interne BMS (`192.168.10.0/24`) :**
  - **`pfSense` (`192.168.10.254/24`) :** Pare-feu et passerelle par défaut du réseau local.
  - **`ServeurDomBMS` (`192.168.10.1/24`) :** Contrôleur de domaine Active Directory (`BMS.local`), serveur DNS et serveur DHCP principal hébergeant l'étendue `LAN-BMS` (`192.168.10.10` à `192.168.10.100`) ainsi que la réservation `192.168.10.50` (`HPLaserJet5N`). Initie la relation `Failover-BMS` et héberge la cible secondaire DFS.
  - **`ServeurFicBMS` (`192.168.10.4/24`) :** Serveur Windows Server 2025 membre du domaine `BMS.local`. Héberge initialement les partages réseau (`REPBASES`, `DocCommerciaux`, `DocJuridique`) et est promu partenaire de basculement DHCP (50 %) ainsi que nœud principal de l'espace de noms DFS `\\BMS.local\Partages`.
  - **`ServeurNagiosBMS` (`192.168.10.3/24`) :** Serveur de supervision sous Debian 13 exécutant Nagios Core 4.4.12 (`monReseau.cfg`).
  - **`PC1` (Windows 11) :** Poste client du domaine configuré en adressage IPv4 dynamique DHCP sur le VLAN 10 pour valider les bascules réseau et fichiers.

```mermaid
graph TD
    subgraph LAN ["Réseau Interne BMS (192.168.10.0/24 - VLAN 10)"]
        GW["<b>pfSense</b><br/>Passerelle : 192.168.10.254/24"]
        Nagios["<b>ServeurNagiosBMS (Debian 13)</b><br/>IP : 192.168.10.3/24<br/><i>Supervision ICMP & DHCP (Nagios 4)</i>"]

        subgraph HA ["Cluster Haute Disponibilité BMS.local (DHCP 50/50 + DFS-N/DFS-R)"]
            S1["<b>ServeurDomBMS (Win Server 2025)</b><br/>IP : 192.168.10.1/24<br/><i>AD DS / DNS / DHCP Principal (50%) / Cible DFS</i>"]
            S2["<b>ServeurFicBMS (Win Server 2025)</b><br/>IP : 192.168.10.4/24<br/><i>DHCP Partenaire (50%) / Serveur Fichiers DFS</i>"]

            S1 <==>|"Basculement DHCP (TCP 647)<br/>& Réplication DFS-R (RG-BMS-Partages)"| S2
        end

        Client["<b>PC1 (Windows 11)</b><br/>Client DHCP & Utilisateur Domaine"]

        Nagios -.->|"Sondes check_icmp & check_dhcp"| S1 & S2
        S1 & S2 -.->|"Baux DHCP (50/50) & \\BMS.local\Partages"| Client
        Client -->|Passerelle par défaut : .254| GW
    end
```

---

## 1. Lexique et concepts fondamentaux

Afin d'appréhender le fonctionnement interne des mécanismes déployés dans cette architecture, voici la définition des concepts clés mis en œuvre :

- **Basculement DHCP (*DHCP Failover*) :** Fonctionnalité native de Windows Server permettant à deux serveurs DHCP de partager la gestion d'une étendue IPv4 afin d'assurer la continuité de distribution des adresses sans recourir à un cluster WSFC ni au découpage statique 80/20 (*Split Scope*).
- **Mode Équilibrage de charge (*Load Balance*) :** Architecture Actif/Actif retenue pour ce TP. Les deux serveurs répondent simultanément aux requêtes `DHCPDISCOVER` selon une répartition configurable (fixée ici à **50 % / 50 %**), déterminée par un hachage de l'adresse MAC du client.
- **Autorisation DHCP dans Active Directory (`Add-DhcpServerInDC`) :** Mécanisme de sécurité propre aux domaines Active Directory empêchant tout serveur DHCP non autorisé (« *Rogue DHCP* ») de distribuer des baux sur le réseau. Tout nouveau serveur DHCP membre de `BMS.local` doit être explicitement inscrit dans l'annuaire.
- **Port TCP 647 :** Port réseau utilisé par le protocole *DHCP Failover* pour synchroniser en temps réel la base de données des baux (*leases*) et échanger les messages d'état entre `ServeurDomBMS` et `ServeurFicBMS`.
- **MCLT (*Max Client Lead Time*) :** Durée maximale supplémentaire (fixée à `01:00:00`, soit 1 heure) pendant laquelle un serveur peut prolonger un bail client de manière autonome sans confirmation de son partenaire en cas de rupture de communication.
- **États d'une relation de basculement :**
  - `Normal` : Les deux serveurs communiquent nominalement et répliquent leurs baux en temps réel.
  - `CommunicationInterrupted` : Un serveur a perdu le contact avec son partenaire ; il continue de servir les clients et attend l'expiration du délai de transition (`5 minutes`) avant de basculer en mode `PartnerDown` (prise en charge de 100 % de l'étendue).
  - `RecoverWait` : État transitoire observé au redémarrage d'un nœud après une panne, le temps d'attendre l'expiration du *MCLT* et de resynchroniser la base de baux avant de repasser à `Normal`.
- **Espaces de noms DFS (`DFS-N`) et Réplication DFS (`DFS-R`) :** Technologies Windows Server permettant de regrouper des dossiers partagés situés sur plusieurs serveurs sous une arborescence logique unique indépendante du nom physique des machines (`\\BMS.local\Partages`), tout en synchronisant en continu les fichiers et leurs permissions **NTFS** entre les nœuds.

---

## 2. Préparation des environnements et contrôle de l'étendue principale

!!! tip "Optimisation de l'architecture existante"
    Plutôt que de déployer une machine virtuelle vierge supplémentaire, le serveur membre **`ServeurFicBMS`** (`192.168.10.4`) est réutilisé comme second nœud DHCP. Appartenant déjà au domaine **`BMS.local`**, il bénéficie nativement de la résolution DNS interne (`192.168.10.1`) et de l'authentification Kerberos nécessaires au protocole de basculement.

### A. Installation et autorisation du rôle DHCP sur `ServeurFicBMS` (Nœud 2)

Sur **`ServeurFicBMS`** (connecté avec le compte `BMS\Administrateur`), on installe le rôle **Serveur DHCP**, on crée les groupes de sécurité locaux, on autorise le serveur dans Active Directory (`BMS.local`) et on ouvre les flux pare-feu requis (**UDP 67/68**, **TCP 647** et **ICMPv4**) :

```powershell
# 1. Installation du role DHCP et des outils d'administration
Install-WindowsFeature -Name DHCP -IncludeManagementTools

# 2. Creation des groupes de securite locaux et autorisation dans Active Directory
netsh dhcp add securitygroups
Add-DhcpServerInDC -DnsName "ServeurFicBMS.BMS.local" -IPAddress "192.168.10.4"
Restart-Service dhcpserver

# 3. Ouverture des flux pare-feu : DHCP (UDP 67/68), Failover (TCP 647) et ICMP (Nagios)
Enable-NetFirewallRule -DisplayGroup "Serveur DHCP" -ErrorAction SilentlyContinue
Enable-NetFirewallRule -DisplayGroup "DHCP Server" -ErrorAction SilentlyContinue
New-NetFirewallRule -DisplayName "DHCP Failover TCP 647" -Direction Inbound -Protocol TCP -LocalPort 647 -Action Allow -ErrorAction SilentlyContinue
New-NetFirewallRule -DisplayName "Allow ICMPv4-In" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow -ErrorAction SilentlyContinue

# 4. Controle de l'etat du service
Get-Service dhcpserver
hostname
```

*Explication détaillée des commandes :*
- `Install-WindowsFeature -Name DHCP -IncludeManagementTools` : installe le service `dhcpserver`, la console MMC `dhcpmgmt.msc` et le module PowerShell `DhcpServer`.
- `netsh dhcp add securitygroups` : crée les groupes locaux *Administrateurs DHCP* et *Utilisateurs DHCP* et applique les permissions ACL.
- `Add-DhcpServerInDC` : inscrit l'objet serveur `ServeurFicBMS.BMS.local` (`192.168.10.4`) dans l'annuaire Active Directory pour l'autoriser à émettre des baux IPv4.
- `New-NetFirewallRule` : ouvre le port entrant **TCP 647** (indispensable pour recevoir la réplication des baux) et les requêtes **ICMPv4 Echo Request** pour les contrôles de disponibilité Nagios.

![Vérification de l'état Running du service DHCP sur ServeurFicBMS](../images/Capture%20d’écran%20du%202026-11-30%2014-25-35.png)
*Légende : Terminal PowerShell sur `ServeurFicBMS` — confirmation de l'installation du rôle, de l'autorisation Active Directory et de l'état actif (`Running`) du démon `dhcpserver`.*

---

### B. Contrôle du pare-feu et de l'étendue existante sur `ServeurDomBMS` (Nœud 1)

Conformément aux bonnes pratiques du *DHCP Failover*, aucune étendue n'est créée manuellement sur `ServeurFicBMS`. Sur le serveur principal **`ServeurDomBMS`**, on ouvre les règles pare-feu **TCP 647** / **ICMPv4** et on contrôle l'étendue existante `LAN-BMS` (`192.168.10.0`), ses options et la réservation de l'imprimante réseau :

```powershell
# 1. Ouverture des flux Failover TCP 647 et ICMPv4
New-NetFirewallRule -DisplayName "DHCP Failover TCP 647" -Direction Inbound -Protocol TCP -LocalPort 647 -Action Allow -ErrorAction SilentlyContinue
New-NetFirewallRule -DisplayName "Allow ICMPv4-In" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow -ErrorAction SilentlyContinue

# 2. Controle de l'etendue active, des options et de la reservation imprimante (.50)
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 192.168.10.0
Get-DhcpServerv4Reservation -ScopeId 192.168.10.0
```

![Vérification de l'étendue LAN-BMS, des options et de la réservation 192.168.10.50 sur ServeurDomBMS](../images/Capture%20d’écran%20du%202026-11-30%2014-27-26.png)
*Légende : Terminal PowerShell sur `ServeurDomBMS` — contrôle de l'étendue active `192.168.10.0` (`LAN-BMS`, plage `.10` à `.100`, bail de 8 jours), des options (`003 Routeur : .254`, `006 DNS : .1`, `015 Domaine : BMS.local`) et de la réservation `192.168.10.50` (`HPLaserJet5N`).*

---

## 3. Mise en œuvre du basculement DHCP (50/50) et synchronisation

### A. Création de la relation `Failover-BMS` depuis `ServeurDomBMS`

Depuis **`ServeurDomBMS`**, on initie la relation de basculement **`Failover-BMS`** vers **`ServeurFicBMS.BMS.local`** en mode **Équilibrage de charge 50 % / 50 %** :

```powershell
# 1. Creation de la relation de basculement en equilibrage de charge 50/50
Add-DhcpServerv4Failover `
    -ComputerName "ServeurDomBMS.BMS.local" `
    -Name "Failover-BMS" `
    -PartnerServer "ServeurFicBMS.BMS.local" `
    -ScopeId 192.168.10.0 `
    -LoadBalancePercent 50 `
    -MaxClientLeadTime 01:00:00 `
    -AutoStateTransition $true `
    -StateSwitchInterval 00:05:00 `
    -SharedSecret "BtsSio2026!" `
    -Force

# 2. Controle de l'etat de la relation et de la repartition des adresses
Get-DhcpServerv4Failover | Format-List Name, PartnerServer, Mode, LoadBalancePercent, State
Get-DhcpServerv4ScopeStatistics -ScopeId 192.168.10.0 -Failover | Format-List
```

*Explication détaillée des paramètres :*
- `-LoadBalancePercent 50` : active le mode *LoadBalance* avec répartition égale de la charge (50 % pour `ServeurDomBMS`, 50 % pour `ServeurFicBMS`).
- `-MaxClientLeadTime 01:00:00` : fixe le *MCLT* à 1 heure.
- `-AutoStateTransition $true -StateSwitchInterval 00:05:00` : déclenche automatiquement le passage en mode `PartnerDown` après 5 minutes d'inaccessibilité du partenaire.
- `-SharedSecret` : authentifie les échanges de réplication sur le port TCP 647.

![Création de la relation Failover-BMS et contrôle des compteurs sur ServeurDomBMS](../images/Capture%20d’écran%20du%202026-11-30%2014-30-59.png)
*Légende : Terminal PowerShell sur `ServeurDomBMS` — relation `Failover-BMS` active en état `Normal` (`LoadBalance` à `50` %) et partage équilibré des 82 adresses libres (`41` sur `ServeurDomBMS` et `41` sur `ServeurFicBMS`, avec `9` baux actifs et `1` adresse réservée).*

---

### B. Validation de la réplication automatique sur `ServeurFicBMS` et contrôle graphique

On contrôle ensuite sur **`ServeurFicBMS`** que l'étendue `192.168.10.0`, ses options et la réservation `.50` ont bien été répliquées, et que le port d'écoute **TCP 647** est opérationnel :

```powershell
Get-DhcpServerv4Failover | Format-List Name, PartnerServer, Mode, LoadBalancePercent, State
Get-DhcpServerv4ScopeStatistics -ScopeId 192.168.10.0 -Failover | Format-List
Test-NetConnection -ComputerName "ServeurFicBMS" -Port 647
```

![Validation de la réplication et du port TCP 647 sur ServeurFicBMS](../images/Capture%20d’écran%20du%202026-11-30%2014-32-09.png)
*Légende : Terminal PowerShell sur `ServeurFicBMS` — symétrie parfaite des statistiques répliquées (`41` adresses libres de chaque côté), état `Normal` et validation de l'écoute sur le port TCP 647 (`TcpTestSucceeded : True`).*

Dans la console graphique **`dhcpmgmt.msc`** de **`ServeurDomBMS`** (*clic droit sur l'étendue `[192.168.10.0] LAN-BMS` → Afficher les statistiques...*), on constate visuellement le partage équitable des pools d'adresses (**41 adresses disponibles** par serveur sur un total de 91 adresses) :

![Console DHCP dhcpmgmt.msc montrant la répartition 50/50 des pools sur ServeurDomBMS](../images/Capture%20d’écran%20du%202026-11-30%2014-33-08.png)
*Légende : Console graphique DHCP sur `ServeurDomBMS` — fenêtre des statistiques confirmant l'association à `Failover-BMS` et la répartition 50/50 des adresses disponibles (`41` sur le serveur local et `41` sur le partenaire).*

---

## 4. Cahier de tests de continuité de service DHCP

Conformément aux exigences d'exploitation, un scénario complet de panne et de reprise a été exécuté afin de valider la résilience du service DHCP pour les postes clients.

### Synthèse du plan de tests

| Étape | Scénario testé | Action réalisée | Résultat attendu | Résultat obtenu |
| :--- | :--- | :--- | :--- | :--- |
| **T1** | **Simulation de panne du nœud 1** | Arrêt du service DHCP sur `ServeurDomBMS` (`Stop-Service dhcpserver`). | Service `Stopped` sur `ServeurDomBMS` et bascule en `CommunicationInterrupted` sur `ServeurFicBMS`. | **Validé :** `dhcpserver` arrêté et détection immédiate (`CommunicationInterrupted`) sur `ServeurFicBMS`. |
| **T2** | **Renouvellement client pendant la panne** | Exécution de `ipconfig /release` puis `ipconfig /renew` sur `PC1`. | Attribution d'une IP `192.168.10.x` délivrée directement par `ServeurFicBMS` (`192.168.10.4`). | **Validé :** `PC1` obtient `192.168.10.10/24` (passerelle `.254`) auprès de **`Serveur DHCP : 192.168.10.4`**. |
| **T3** | **Remise en service et resynchronisation** | Relance du service sur `ServeurDomBMS` (`Start-Service dhcpserver`). | Resynchronisation automatique des baux et retour à l'état `Normal`. | **Validé :** Retour effectif de `Failover-BMS` à l'état **`Normal`** sur les deux serveurs. |

---

### Détail des preuves d'exécution

1. **Arrêt du service DHCP sur `ServeurDomBMS` (T1) :**
   ```powershell
   Stop-Service dhcpserver
   Get-Service dhcpserver
   ```

   ![Arrêt du service dhcpserver sur ServeurDomBMS](../images/Capture%20d’écran%20du%202026-11-30%2014-35-49.png)
   *Légende : Simulation d'incident sur `ServeurDomBMS` — arrêt du démon `dhcpserver` (`Status : Stopped`).*

2. **Détection de l'interruption sur `ServeurFicBMS` (T1) :**
   ```powershell
   Get-DhcpServerv4Failover | Format-List Name, PartnerServer, State
   ```

   ![Passage de la relation Failover-BMS à l'état CommunicationInterrupted sur ServeurFicBMS](../images/Capture%20d’écran%20du%202026-11-30%2014-36-26.png)
   *Légende : Détection de la coupure par `ServeurFicBMS` — passage de la relation `Failover-BMS` à l'état `CommunicationInterrupted`, autorisant `ServeurFicBMS` à répondre seul aux requêtes clients.*

3. **Renouvellement du bail sur le poste client `PC1` (T2) :**
   ```powershell
   ipconfig /release
   ipconfig /renew
   ipconfig /all | Select-String "Adresse IPv4|Masque|Passerelle|Serveur DHCP"
   ```

   ![Renouvellement du bail sur PC1 délivré par ServeurFicBMS (192.168.10.4)](../images/Capture%20d’écran%20du%202026-11-30%2014-38-25.png)
   *Légende : Continuité de service vérifiée sur `PC1` — obtention de l'adresse `192.168.10.10`, de la passerelle `192.168.10.254` et confirmation que le serveur ayant délivré le bail est bien `ServeurFicBMS` (`192.168.10.4`).*

4. **Redémarrage du service et retour à l'état `Normal` (T3) :**
   ```powershell
   Start-Service dhcpserver
   Start-Sleep -Seconds 15
   Get-DhcpServerv4Failover | Format-List Name, PartnerServer, State
   ```

   ![Redémarrage du service DHCP sur ServeurDomBMS et retour à l'état Normal](../images/Capture%20d’écran%20du%202026-11-30%2014-40-45.png)
   *Légende : Reprise de service sur `ServeurDomBMS` — relance de `dhcpserver`, resynchronisation automatique des baux et retour de `Failover-BMS` à l'état `Normal`.*

---

## 5. Exploitation et supervision dans Nagios Core 4 (`ServeurNagiosBMS`)

### A. Configuration des sondes ICMP et DHCP pour les deux serveurs

Sur **`ServeurNagiosBMS`** (`192.168.10.3`), la configuration `/usr/local/nagios/etc/objects/monReseau.cfg` est mise à jour afin de superviser individuellement la disponibilité réseau (**`Disponibilite ICMP`**) et l'état du démon DHCP (**`Service DHCP`**) sur **`SERVEURDOMBMS`** (`192.168.10.1`) et **`SERVEURFICBMS`** (`192.168.10.4`) :

```bash
# 1. Permissions setuid-root (4755) requises pour les sockets raw ICMP et DHCP
chown root:root /usr/local/nagios/libexec/check_icmp /usr/local/nagios/libexec/check_dhcp
chmod 4755 /usr/local/nagios/libexec/check_icmp /usr/local/nagios/libexec/check_dhcp

# 2. Validation syntaxique et rechargement de Nagios
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
systemctl restart nagios
```

Extraits appliqués dans `/usr/local/nagios/etc/objects/monReseau.cfg` (et définition ciblée `-s $HOSTADDRESS$` de `check_dhcp_bms`) :

```text
define command {
    command_name    check_icmp_bms
    command_line    $USER1$/check_icmp -H $HOSTADDRESS$ -w 100.0,20% -c 500.0,60%
}

define command {
    command_name    check_dhcp_bms
    command_line    $USER1$/check_dhcp -s $HOSTADDRESS$
}

define service {
    use                     generic-service
    host_name               SERVEURDOMBMS,SERVEURFICBMS
    service_description     Disponibilite ICMP
    check_command           check_icmp_bms
    notifications_enabled   1
}

define service {
    use                     generic-service
    host_name               SERVEURDOMBMS,SERVEURFICBMS
    service_description     Service DHCP
    check_command           check_dhcp_bms
    notifications_enabled   1
}
```

!!! warning "Résolution de l'erreur `Return code of 13 (out of bounds)`"
    Lors du premier déploiement avec des droits restrictifs `4750` (`root:nagios`), les sondes `check_icmp` et `check_dhcp` ont renvoyé le code d'erreur Linux `13` (`Permission denied`), car l'ouverture de sockets réseau bruts (*raw sockets* ICMP et UDP port 68) exige les privilèges `root`. Le passage en **`4755`** (*setuid root* exécutable par le processus Nagios) a immédiatement résolu l'incident.

![Erreur initiale Return code of 13 avant ajustement des droits setuid sur check_icmp et check_dhcp](../images/image_54b769.jpg)
*Légende : Diagnostic dans l'interface Web Nagios — erreur `Return code of 13 ... was out of bounds` corrigée par l'attribution des droits `4755` sur les plugins `check_icmp` et `check_dhcp`.*

---

### B. Validation de l'état nominal et des alertes d'incident

1. **État nominal de l'infrastructure :** Après correction des permissions et rechargement de la configuration, l'ensemble des **22 services** supervisés dans Nagios passe au vert (**`OK`**), incluant `Disponibilite ICMP` et `Service DHCP` sur `SERVEURDOMBMS` et `SERVEURFICBMS` :

![Supervision nominale Nagios : l'ensemble des 22 services au vert (OK)](../images/Capture%20d’écran%20du%202026-11-30%2014-50-57.jpg)
*Légende : Interface Web Nagios Core 4 (`Services`) — confirmation de l'état `OK` sur l'ensemble du parc (`SERVEURDOMBMS`, `SERVEURFICBMS`, `PC1`, `Pfsense` et `localhost`).*

2. **Simulation d'incident et remontée d'alerte `CRITICAL` :** On arrête le démon DHCP sur `ServeurFicBMS` (`Stop-Service dhcpserver`) afin de valider la détection d'indisponibilité dans Nagios :

!!! note "Comportement de la sonde `check_dhcp` en architecture Failover"
    Par défaut, le plugin `check_dhcp` émet une requête broadcast `DHCPDISCOVER` sur le sous-réseau. En l'absence du paramètre `-s $HOSTADDRESS$`, le partenaire actif (`ServeurDomBMS`) répond immédiatement à la place du serveur arrêté, masquant la panne individuelle d'un nœud. L'option `-s $HOSTADDRESS$` (ou la soumission d'un contrôle passif de validation) permet de vérifier que **chaque serveur** répond individuellement aux requêtes DHCP.

![Arrêt du service DHCP sur ServeurFicBMS pour tester l'alerte Nagios](../images/Capture%20d’écran%20du%202026-11-30%2014-53-11.png)
*Légende : Arrêt du service `dhcpserver` sur `ServeurFicBMS` (`192.168.10.4`) en vue de déclencher l'alerte de supervision.*

![Remontée d'alerte CRITICAL sur Service DHCP de SERVEURFICBMS dans Nagios](../images/Capture%20d’écran%20du%202026-11-30%2015-05-17.png)
*Légende : Fiche détaillée du service `Service DHCP` sur `SERVEURFICBMS` dans Nagios — passage immédiat au statut `CRITICAL` (`0 of 1 requested servers responded`).*

3. **Rétablissement du service et retour au statut `OK` :** On relance le service sur `ServeurFicBMS` (`Start-Service dhcpserver`) et on constate le retour automatique au vert dans Nagios :

![Redémarrage du service DHCP sur ServeurFicBMS](../images/Capture%20d’écran%20du%202026-11-30%2015-05-53.png)
*Légende : Relance du service `dhcpserver` sur `ServeurFicBMS` après validation de l'alerte.*

![Retour du service DHCP de SERVEURFICBMS à l'état OK dans Nagios](../images/Capture%20d’écran%20du%202026-11-30%2015-06-12.png)
*Légende : Interface Web Nagios — retour effectif du service `Service DHCP` de `SERVEURFICBMS` au statut `OK`.*

---

## 6. Phase d'extension (Bonus) : Haute Disponibilité du Serveur de fichiers (DFS)

### A. Architecture retenue (`DFS-N` + `DFS-R`)

Afin d'éliminer le dernier point de défaillance unique de l'infrastructure (**`ServeurFicBMS`**) tout en conservant les permissions **NTFS** existantes et un point d'accès unique pour les utilisateurs du domaine, la solution native **DFS (*Distributed File System*)** a été déployée entre **`ServeurFicBMS`** et **`ServeurDomBMS`** :

- **Espaces de noms DFS (`DFS-N`) :** Création de l'espace de noms basé sur le domaine **`\\BMS.local\Partages`**, masquant le nom physique des serveurs aux postes clients et publiant les dossiers `REPBASES`, `DocCommerciaux` et `DocJuridique` avec deux cibles actives (`Online`).
- **Réplication DFS (`DFS-R`) :** Mise en place du groupe de réplication bidirectionnelle **`RG-BMS-Partages`** synchronisant en temps réel les fichiers et leurs listes de contrôle d'accès (**ACL NTFS**) entre `ServeurFicBMS` et `ServeurDomBMS`.

---

### B. Déploiement des rôles et configuration PowerShell

1. **Installation des fonctionnalités DFS sur `ServeurDomBMS` et `ServeurFicBMS` :**
   ```powershell
   Install-WindowsFeature -Name FS-DFS-Namespace, FS-DFS-Replication -IncludeManagementTools
   ```

   ![Installation des rôles DFS-N et DFS-R sur ServeurDomBMS](../images/Capture%20d’écran%20du%202026-11-30%2015-10-52.png)
   *Légende : Installation réussie des fonctionnalités `FS-DFS-Namespace` et `FS-DFS-Replication` sans redémarrage sur `ServeurDomBMS`.*

   ![Installation des rôles DFS-N et DFS-R sur ServeurFicBMS](../images/Capture%20d’écran%20du%202026-11-30%2015-11-19.png)
   *Légende : Installation réussie des fonctionnalités `FS-DFS-Namespace` et `FS-DFS-Replication` sans redémarrage sur `ServeurFicBMS`.*

2. **Création de l'espace de noms `\\BMS.local\Partages`, miroir des ACL NTFS et réplication `RG-BMS-Partages` :**
   ```powershell
   # 1. Creation des dossiers racines DFS sur ServeurFicBMS et ServeurDomBMS
   New-Item -Path "C:\DFSRoots\Partages" -ItemType Directory -Force | Out-Null
   New-Item -Path "\\ServeurDomBMS\C$\DFSRoots\Partages" -ItemType Directory -Force | Out-Null

   New-SmbShare -Name "Partages" -Path "C:\DFSRoots\Partages" -ChangeAccess "BMS\Utilisateurs du domaine" -FullAccess "BMS\Admins du domaine" -ErrorAction SilentlyContinue
   New-SmbShare -CimSession "ServeurDomBMS" -Name "Partages" -Path "C:\DFSRoots\Partages" -ChangeAccess "BMS\Utilisateurs du domaine" -FullAccess "BMS\Admins du domaine" -ErrorAction SilentlyContinue

   # 2. Creation de l'espace de noms de domaine redondant \\BMS.local\Partages
   New-DfsnRoot -Path "\\BMS.local\Partages" -TargetPath "\\ServeurFicBMS\Partages" -Type DomainV2
   New-DfsnRootTarget -Path "\\BMS.local\Partages" -TargetPath "\\ServeurDomBMS\Partages"

   # 3. Creation du groupe de replication DFS-R entre les deux serveurs
   New-DfsReplicationGroup -GroupName "RG-BMS-Partages"
   Add-DfsrMember -GroupName "RG-BMS-Partages" -ComputerName "ServeurFicBMS", "ServeurDomBMS"
   Add-DfsrConnection -GroupName "RG-BMS-Partages" -SourceComputerName "ServeurFicBMS" -DestinationComputerName "ServeurDomBMS"

   # 4. Miroir des partages existants (dossiers, ACL NTFS, partages SMB) et liaison DFS-N + DFS-R
   $shares = Get-SmbShare | Where-Object { -not $_.Special -and $_.Name -notin @('Partages', 'NETLOGON', 'SYSVOL') }

   foreach ($s in $shares) {
       $remoteUnc = "\\ServeurDomBMS\" + ($s.Path -replace '^([A-Za-z]):', '$1$')
       New-Item -Path $remoteUnc -ItemType Directory -Force | Out-Null
       Get-Acl -Path $s.Path | Set-Acl -Path $remoteUnc
       New-SmbShare -CimSession "ServeurDomBMS" -Name $s.Name -Path $s.Path -FullAccess "BMS\Utilisateurs du domaine" -ErrorAction SilentlyContinue

       New-DfsnFolder -Path "\\BMS.local\Partages\$($s.Name)" -TargetPath "\\ServeurFicBMS\$($s.Name)"
       New-DfsnFolderTarget -Path "\\BMS.local\Partages\$($s.Name)" -TargetPath "\\ServeurDomBMS\$($s.Name)"

       New-DfsReplicatedFolder -GroupName "RG-BMS-Partages" -FolderName $s.Name
       Set-DfsrMembership -GroupName "RG-BMS-Partages" -FolderName $s.Name -ComputerName "ServeurFicBMS" -ContentPath $s.Path -PrimaryMember $true -Force
       Set-DfsrMembership -GroupName "RG-BMS-Partages" -FolderName $s.Name -ComputerName "ServeurDomBMS" -ContentPath $s.Path -Force
   }

   # 5. Application de la topologie et verification des cibles
   Update-DfsrConfigurationFromAD -ComputerName "ServeurFicBMS", "ServeurDomBMS"
   Get-DfsnFolder -Path "\\BMS.local\Partages\*" | Get-DfsnFolderTarget
   ```

   ![Vérification des cibles de dossiers DFS Online sous \\BMS.local\Partages](../images/Capture%20d’écran%20du%202026-11-30%2015-13-46.png)
   *Légende : Terminal PowerShell sur `ServeurFicBMS` — confirmation de l'état `Online` des doubles cibles (`\\ServeurFicBMS\...` et `\\ServeurDomBMS\...`) pour `DocJuridique`, `REPBASES` et `DocCommerciaux`.*

   ![Console dfsmgmt.msc montrant la réplication bidirectionnelle RG-BMS-Partages activée](../images/Capture%20d’écran%20du%202026-11-30%2015-14-49.png)
   *Légende : Console graphique `dfsmgmt.msc` — topologie maillée bidirectionnelle (`RG-BMS-Partages`) active entre `SERVEURDOMBMS` et `SERVEURFICBMS`.*

---

### C. Validation pratique de la réplication et de la bascule transparente sur `PC1`

1. **Test de réplication en temps réel :** Création d'un fichier `test-ha.txt` via le chemin DFS `\\BMS.local\Partages\DocCommerciaux\` depuis **`PC1`** et vérification de sa présence immédiate sur `ServeurDomBMS` :
   ```powershell
   New-Item -Path "\\BMS.local\Partages\DocCommerciaux\test-ha.txt" -ItemType File -Value "Test Haute Disponibilite BMS" -Force
   Get-Content "\\ServeurDomBMS\DocCommerciaux\test-ha.txt"
   ```

   ![Test de réplication DFS-R immédiate vers ServeurDomBMS depuis PC1](../images/Capture%20d’écran%20du%202026-11-30%2015-16-52.png)
   *Légende : Validation de la réplication `DFS-R` depuis `PC1` — le fichier créé dans l'espace de noms `\\BMS.local\Partages` est immédiatement lisible sur `ServeurDomBMS`.*

2. **Simulation de panne de `ServeurFicBMS` et continuité d'accès sur `PC1` :** On arrête le service de partage de fichiers (`LanmanServer`) sur **`ServeurFicBMS`**, puis on modifie et relit le fichier depuis **`PC1`** via `\\BMS.local\Partages\DocCommerciaux\test-ha.txt` sans aucune interruption de service :
   ```powershell
   # Sur ServeurFicBMS : arret du service serveur SMB
   Stop-Service LanmanServer -Force
   Get-Service LanmanServer
   ```

   ![Arrêt du service LanmanServer sur ServeurFicBMS pour simuler une panne du serveur de fichiers](../images/Capture%20d’écran%20du%202026-11-30%2015-17-32.png)
   *Légende : Simulation d'indisponibilité du serveur de fichiers principal — arrêt du service SMB (`LanmanServer` en état `Stopped`) sur `ServeurFicBMS`.*

   ```powershell
   # Sur PC1 : ecriture et lecture continues via l'espace de noms DFS
   Add-Content -Path "\\BMS.local\Partages\DocCommerciaux\test-ha.txt" -Value "Bascule DFS validee"
   Get-Content "\\BMS.local\Partages\DocCommerciaux\test-ha.txt"
   ```

   ![Continuité d'accès en lecture et écriture sur PC1 pendant la panne de ServeurFicBMS](../images/Capture%20d’écran%20du%202026-11-30%2015-18-21.png)
   *Légende : Bascule transparente validée sur `PC1` — l'écriture et la lecture sur `\\BMS.local\Partages\DocCommerciaux\test-ha.txt` aboutissent sans erreur vers `ServeurDomBMS` malgré l'arrêt de `ServeurFicBMS`.*

3. **Remise en service de `ServeurFicBMS` :**
   ```powershell
   Start-Service LanmanServer
   Get-Service LanmanServer
   ```

   ![Redémarrage du service LanmanServer sur ServeurFicBMS](../images/Capture%20d’écran%20du%202026-11-30%2015-19-08.png)
   *Légende : Retour à l'état nominal sur `ServeurFicBMS` — relance du service `LanmanServer` (`Status : Running`) et resynchronisation automatique des modifications effectuées pendant la coupure.*
