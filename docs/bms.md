# Documentation : Déploiement et Sécurisation de l'Infrastructure Réseau BMS

**Auteur :** Loris.R  
**Module :** BTS SIO 2 - SISR  
**Sujet :** Conception, déploiement et sécurisation d'une infrastructure réseau d'entreprise multi-VLAN sous Proxmox (pfSense, Active Directory Windows Server 2025, Partages NTFS, Supervision Nagios 4, Base de données MySQL et Serveur Web IIS/PHP en DMZ)

---

!!! abstract "Notes"
    Ce guide documente la mise en œuvre complète de l'infrastructure informatique de la société **BMS** sur hyperviseur **Proxmox VE**. L'architecture repose sur une segmentation réseau par **VLAN** (`VLAN 10` pour le réseau interne LAN et `VLAN 20` pour la zone démilitarisée DMZ) orchestrée par un pare-feu **pfSense**. Elle intègre un annuaire **Active Directory (`BMS.local`)**, un serveur de fichiers sécurisé par des droits **NTFS** granulaires, une plateforme de supervision **Nagios 4 / SNMP**, ainsi qu'une architecture applicative Web 3-tiers (**IIS/PHP** en DMZ interrogeant une base **MySQL** hébergée sur le LAN).

---

## Topologie réseau et architecture

L'ensemble des machines virtuelles est déployé sur le bridge interne **`vmbrSISR10`** (avec étiquetage VLAN 802.1Q) et raccordé au réseau de la salle (`wan211`) via le pare-feu **pfSense-BMS** :

### Plan d'adressage IP et inventaire des machines

| Machine virtuelle | Rôle / Services | Modèle Proxmox | Interface / VLAN | Adresse IPv4 | Passerelle / DNS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`pfSense-BMS`** | Routeur, Pare-feu, NAT | `Pfsense-2.8-MODEL` | `em0` (`wan211` - WAN)<br>`em1` (`vmbrSISR10` - VLAN 10)<br>`em2` (`vmbrSISR10` - VLAN 20) | `192.168.211.210/24`<br>`192.168.10.254/24`<br>`192.168.20.254/24` | GW : `192.168.211.254`<br>—<br>— |
| **`ServeurDomBMS`** | Contrôleur de domaine (`BMS.local`), DNS, DHCP, Impression | `Windows-Server-2025-MODEL` | `vmbrSISR10` (VLAN 10) | `192.168.10.1/24` | GW : `192.168.10.254`<br>DNS : `127.0.0.1` |
| **`ServeurBDBMS`** | Serveur de base de données MySQL (`BMS_frais`) | `Windows-Server-2025-MODEL` | `vmbrSISR10` (VLAN 10) | `192.168.10.2/24` | GW : `192.168.10.254`<br>DNS : `192.168.10.1` |
| **`ServeurNagiosBMS`** | Serveur de supervision Nagios 4 & SNMP | `Debian-13-LXDE-MODEL` | `vmbrSISR10` (VLAN 10) | `192.168.10.3/24` | GW : `192.168.10.254`<br>DNS : `192.168.10.1` |
| **`ServeurFicBMS`** | Serveur de fichiers SMB / NTFS | `Windows-Server-2025-MODEL` | `vmbrSISR10` (VLAN 10) | `192.168.10.4/24` | GW : `192.168.10.254`<br>DNS : `192.168.10.1` |
| **`HPLaserJet5N`** | Imprimante réseau (Réservation DHCP) | — | VLAN 10 | `192.168.10.50/24` | MAC : `00-11-22-33-44-50` |
| **`PC1`** | Poste client du domaine | `Windows-11-MODEL` | `vmbrSISR10` (VLAN 10) | `192.168.10.10/24` *(DHCP)* | GW : `192.168.10.254`<br>DNS : `192.168.10.1` |
| **`ServeurWebDMZ`** | Serveur Web IIS + PHP 7.2 (`bmsMVC`) — *Hors domaine* | `Windows-Server-2025-MODEL` | `vmbrSISR10` (VLAN 20) | `192.168.20.1/24` | GW : `192.168.20.254`<br>DNS : `8.8.8.8` |

```mermaid
graph TD
    WAN["<b>Réseau Externe Salle R211 (wan211)</b><br/>Passerelle : 192.168.211.254<br/><i>Clients Externes HTTP</i>"]

    subgraph PFSENSE ["Pare-feu / Routeur pfSense-BMS"]
        FW_WAN["<b>WAN (em0)</b><br/>192.168.211.210/24"]
        FW_LAN["<b>LAN (em1 - VLAN 10)</b><br/>192.168.10.254/24"]
        FW_DMZ["<b>DMZ (em2 - VLAN 20)</b><br/>192.168.20.254/24"]
        FW_WAN <---> FW_LAN
        FW_WAN <---> FW_DMZ
        FW_DMZ <--->|"Flux autorisé : TCP 3306"| FW_LAN
    end

    WAN <==>|"NAT Port 80 -> 192.168.20.1:80"| FW_WAN

    subgraph DMZ ["Zone Démilitarisée - VLAN 20 (192.168.20.0/24)"]
        WEB["<b>ServeurWebDMZ (Hors domaine)</b><br/>192.168.20.1<br/><i>Windows Server 2025 / IIS + PHP 7.2 (bmsMVC)</i>"]
    end

    subgraph LAN ["Réseau Interne Entreprise - VLAN 10 (192.168.10.0/24)"]
        DC["<b>ServeurDomBMS</b><br/>192.168.10.1<br/><i>AD DS (BMS.local) / DNS / DHCP / Print</i>"]
        DB["<b>ServeurBDBMS</b><br/>192.168.10.2<br/><i>MySQL Server (BMS_frais)</i>"]
        NAG["<b>ServeurNagiosBMS</b><br/>192.168.10.3<br/><i>Debian 13 / Nagios 4 + SNMP</i>"]
        FIC["<b>ServeurFicBMS</b><br/>192.168.10.4<br/><i>Partages SMB & Droits NTFS</i>"]
        PC["<b>PC1 (Windows 11)</b><br/>192.168.10.10 (DHCP)<br/><i>Poste Client</i>"]
    end

    FW_DMZ --- WEB
    FW_LAN --- DC
    FW_LAN --- DB
    FW_LAN --- NAG
    FW_LAN --- FIC
    FW_LAN --- PC
```

---

## 1. Lexique et concepts fondamentaux de l'infrastructure

Afin de maîtriser les mécanismes mis en place dans ce projet, voici les concepts techniques clés utilisés :

- **VLAN (*Virtual Local Area Network*) :** Segmentation logique de niveau 2 (norme IEEE 802.1Q) permettant d'isoler plusieurs réseaux virtuels sur un même commutateur ou pont virtuel Proxmox (`vmbrSISR10`). Ici, le **VLAN 10** isole le réseau interne et le **VLAN 20** isole la DMZ.
- **DMZ (*Demilitarized Zone*) :** Sous-réseau tampon hébergeant les services exposés publiquement (le serveur Web `ServeurWebDMZ`). En cas de compromission du serveur Web depuis Internet, le pare-feu empêche l'attaquant de rebondir librement vers le réseau interne (`LAN`) et le contrôleur de domaine.
- **NAT / Port Forwarding (*Transfert de port*) :** Mécanisme de traduction d'adresses permettant de rediriger le trafic entrant sur l'adresse IP publique/WAN du pare-feu (`192.168.211.210:80`) vers un serveur privé hébergé derrière lui (`192.168.20.1:80`).
- **Active Directory (AD DS) :** Service d'annuaire centralisé de Microsoft gérant l'authentification (Kerberos/NTLM), les comptes utilisateurs, les groupes de sécurité, les ordinateurs membres et les stratégies de groupe (**GPO**).
- **Partage SMB vs Permissions NTFS :** Sous Windows Server, l'accès réseau à un dossier partagé résulte de la combinaison la plus restrictive entre les **droits de partage SMB** (accès à travers le réseau) et les **listes de contrôle d'accès NTFS (ACL)** appliquées directement sur le système de fichiers.
- **CREATOR OWNER (NTFS) :** Identifiant de sécurité spécial Windows permettant d'attribuer dynamiquement des droits (ici *Modification*) uniquement à l'utilisateur qui a créé un fichier ou un sous-dossier, tout en lui interdisant l'accès aux fichiers créés par ses collègues dans le même répertoire.
- **SNMP (*Simple Network Management Protocol*) :** Protocole de supervision réseau permettant à un collecteur (**Nagios**) d'interroger des équipements distants (*agents*) via des identifiants d'objets (**OID**) et une chaîne de communauté (`public`) pour relever l'état du système, l'espace disque ou le débit des cartes réseau.
- **FastCGI & PDO (*PHP Data Objects*) :** **FastCGI** est le protocole d'interface permettant au serveur Web **IIS** d'exécuter l'interpréteur `php-cgi.exe` de manière performante. **PDO** (`php_pdo_mysql.dll`) est l'interface d'abstraction orientée objet utilisée par PHP pour dialoguer de manière sécurisée avec le moteur **MySQL**.

---

## 2. Mise en place du socle réseau et Active Directory (Missions 1 & 2)

!!! tip "Stratégie de déploiement par clonage complet"
    Toutes les machines virtuelles sont générées par **Full Clone** depuis les modèles Proxmox fournis (`3032`, `3027`, `3029`, `3024`). Sur `pfSense-BMS`, les adresses MAC des 3 cartes réseau (`net0` sur `wan211`, `net1` sur `vmbrSISR10` VLAN 10, `net2` sur `vmbrSISR10` VLAN 20) sont relevées avant le démarrage pour éviter toute inversion d'interface.

### A. Configuration initiale du pare-feu `pfSense-BMS`

1. **Assignation et adressage en console :**
   - Option **`1` (*Assign Interfaces*)** : association de `em0` au **WAN**, `em1` au **LAN** et `em2` à **OPT1**.
   - Option **`2` (*Set interface(s) IP address*)** :
     - **WAN (`em0`)** : IP statique `192.168.211.210/24`, passerelle `192.168.211.254`.
     - **LAN (`em1`)** : IP statique `192.168.10.254/24`, **serveur DHCP désactivé** (délégué à `ServeurDomBMS`).
     - **OPT1 (`em2`)** : activée avec l'IP statique `192.168.20.254/24`, **serveur DHCP désactivé**.

2. **Configuration via l'interface Web (`http://192.168.10.254`) :**
   - **Interfaces → WAN** : décochage de *Block private networks and loopback addresses* et *Block bogon networks* afin d'autoriser les communications avec le réseau privé de la salle (`192.168.211.0/24`).
   - **Interfaces → OPT1** : renommage de la description en **`DMZ`**.
   - **System → Routing → Gateways** : validation de `GW_WAN` (`192.168.211.254`) comme passerelle IPv4 par défaut.

![Configuration des interfaces WAN, LAN et DMZ sur pfSense-BMS](../images/capture_pfsense_interfaces.png)

---

### B. Déploiement du contrôleur de domaine `ServeurDomBMS`

Après la configuration de l'adresse IP fixe (`192.168.10.1/24`) et le renommage du serveur, les rôles **AD DS**, **DNS**, **DHCP** et **Serveur d'impression** sont installés via PowerShell pour créer la forêt **`BMS.local`** :

```powershell
# 1. Configuration réseau et renommage
$NetAdapter = Get-NetAdapter | Where-Object {$_.Status -eq "Up"} | Select-Object -First 1
Remove-NetIPAddress -InterfaceIndex $NetAdapter.ifIndex -Confirm:$false -ErrorAction SilentlyContinue
Remove-NetRoute -InterfaceIndex $NetAdapter.ifIndex -Confirm:$false -ErrorAction SilentlyContinue

New-NetIPAddress -InterfaceIndex $NetAdapter.ifIndex -IPAddress "192.168.10.1" -PrefixLength 24 -DefaultGateway "192.168.10.254"
Set-DnsClientServerAddress -InterfaceIndex $NetAdapter.ifIndex -ServerAddresses ("127.0.0.1")
Rename-Computer -NewName "ServeurDomBMS" -Force -Restart

# 2. Installation des rôles et promotion en Contrôleur de Domaine BMS.local
Install-WindowsFeature -Name AD-Domain-Services, DNS, DHCP, Print-Server -IncludeManagementTools

$SecPass = ConvertTo-SecureString "Windows2025" -AsPlainText -Force
Install-ADDSForest `
    -DomainName "BMS.local" `
    -DomainNetbiosName "BMS" `
    -SafeModeAdministratorPassword $SecPass `
    -InstallDns:$true `
    -NoRebootOnCompletion:$false `
    -Force:$true
```

#### Configuration du DHCP, du DNS et déploiement de l'imprimante par GPO
Une fois le serveur redémarré sur le domaine `BMS.local`, le script suivant configure l'étendue DHCP (`192.168.10.10` à `.100`), la réservation de l'imprimante (`192.168.10.50`), le redirecteur DNS (`8.8.8.8`), la zone de recherche inverse et la GPO de déploiement de l'imprimante **`HPLaserJet5N`** :

```powershell
# Autorisation DHCP et création de l'étendue LAN-BMS
Add-DhcpServerInDC -DnsName "ServeurDomBMS.BMS.local" -IPAddress "192.168.10.1" -ErrorAction SilentlyContinue
Add-DhcpServerv4Scope -Name "LAN-BMS" -StartRange "192.168.10.10" -EndRange "192.168.10.100" -SubnetMask "255.255.255.0" -LeaseDuration (New-TimeSpan -Days 8) -State Active
Set-DhcpServerv4OptionValue -ScopeId "192.168.10.0" -Router "192.168.10.254" -DnsServer "192.168.10.1" -DnsDomain "BMS.local"
Add-DhcpServerv4Reservation -ScopeId "192.168.10.0" -IPAddress "192.168.10.50" -ClientId "00-11-22-33-44-50" -Name "HPLaserJet5N"

# Configuration DNS (redirecteur externe + zone inverse)
Get-DnsServerForwarder | Remove-DnsServerForwarder -Force -ErrorAction SilentlyContinue
Add-DnsServerForwarder -IPAddress "8.8.8.8"
Add-DnsServerPrimaryZone -NetworkID "192.168.10.0/24" -ReplicationScope "Forest" -ErrorAction SilentlyContinue

# Installation de l'imprimante réseau HPLaserJet5N et liaison GPO
Add-PrinterPort -Name "IP_192.168.10.50" -PrinterHostAddress "192.168.10.50"
Add-PrinterDriver -Name "Microsoft PCL6 Class Driver"
Add-Printer -Name "HPLaserJet5N" -DriverName "Microsoft PCL6 Class Driver" -PortName "IP_192.168.10.50" -Shared -ShareName "HPLaserJet5N" -Published
New-GPO -Name "GPO-Imprimante-HPLaserJet5N" | New-GPLink -Target "DC=BMS,DC=local"
```

*(L'association de l'objet imprimante à la GPO est finalisée dans la console **Gestion de l'impression → Déployer avec la stratégie de groupe** par ordinateur).*

---

### C. Intégration de `ServeurFicBMS` et de `PC1` au domaine

- **`ServeurFicBMS` (`192.168.10.4/24`) :** Configuration de l'IP statique, du DNS `192.168.10.1`, renommage et jonction au domaine `BMS.local`.
- **`PC1` (Windows 11) :** Activation du client DHCP (obtention automatique de `192.168.10.10/24`), jonction au domaine `BMS.local` et vérification de la remontée automatique de l'imprimante `HPLaserJet5N` à l'ouverture de session.

![Validation de l'étendue DHCP et de la GPO imprimante sur PC1](../images/capture_ad_dhcp_imprimante.png)

---

## 3. Gestion des utilisateurs, droits NTFS et GPO (Mission 3)

### A. Création des groupes de sécurité et des utilisateurs initiaux

Sur **`ServeurDomBMS`**, deux groupes locaux de domaine (`Commerciaux` et `Juridique`) et cinq collaborateurs sont créés avec montage automatique de leur dossier personnel sur le lecteur **`U:`** (`\\ServeurFicBMS\REPBASES\<login>`). Une unité d'organisation **`PostesClients`** est également créée pour isoler `PC1` des serveurs lors du déploiement de logiciels métiers :

```powershell
Import-Module ActiveDirectory

# Création des groupes de sécurité
New-ADGroup -Name "Commerciaux" -GroupCategory Security -GroupScope DomainLocal -Path "CN=Users,DC=BMS,DC=local"
New-ADGroup -Name "Juridique" -GroupCategory Security -GroupScope DomainLocal -Path "CN=Users,DC=BMS,DC=local"

# Création des 5 utilisateurs avec lecteur personnel U:
$Mdp = ConvertTo-SecureString "Windows2025" -AsPlainText -Force
$Utilisateurs = @(
    @{ Prenom = "Charles";  Nom = "Dupont";    Login = "cdupont";   Groupe = "Commerciaux" },
    @{ Prenom = "Albert";   Nom = "Dubois";    Login = "adubois";   Groupe = "Juridique"   },
    @{ Prenom = "Clémence"; Nom = "Rousseau";  Login = "crousseau"; Groupe = "Commerciaux" },
    @{ Prenom = "Vincent";  Nom = "Ogier";     Login = "vogier";    Groupe = "Juridique"   },
    @{ Prenom = "Louis";    Nom = "Ravignac";  Login = "lravignac"; Groupe = $null         }
)

foreach ($u in $Utilisateurs) {
    New-ADUser -Name "$($u.Prenom) $($u.Nom)" -GivenName $u.Prenom -Surname $u.Nom `
        -SamAccountName $u.Login -UserPrincipalName "$($u.Login)@BMS.local" `
        -AccountPassword $Mdp -PasswordNeverExpires $true -Enabled $true `
        -HomeDrive "U:" -HomeDirectory "\\ServeurFicBMS\REPBASES\$($u.Login)"
    if ($u.Groupe) { Add-ADGroupMember -Identity $u.Groupe -Members $u.Login }
}

# Création de l'OU PostesClients et du partage réseau Logiciels
New-ADOrganizationalUnit -Name "PostesClients" -Path "DC=BMS,DC=local" -ProtectedFromAccidentalDeletion $false
Get-ADComputer -Identity "PC1" | Move-ADObject -TargetPath "OU=PostesClients,DC=BMS,DC=local"
New-Item -Path "C:\Logiciels" -ItemType Directory -Force | Out-Null
New-SmbShare -Name "Logiciels" -Path "C:\Logiciels" -ReadAccess "Tout le monde" -FullAccess "BMS\Administrateurs"
```

---

### B. Sécurisation des partages SMB et permissions NTFS (`ServeurFicBMS`)

!!! warning "Principe du moindre privilège et désactivation de l'héritage"
    Pour chaque répertoire racine (`C:\REPBASES`, `C:\DocJuridique`, `C:\DocCommerciaux`), l'héritage NTFS est supprimé (`icacls /inheritance:r`) afin d'éviter que le groupe générique *Utilisateurs* ne dispose d'un droit de lecture par défaut.

| Partage SMB | Chemin local | Règles d'accès NTFS appliquées |
| :--- | :--- | :--- |
| **`REPBASES`** | `C:\REPBASES\<login>` | Traversée autorisée sur la racine ; chaque sous-dossier `<login>` est accessible en **Modification (`M`)** uniquement par son propriétaire, `Administrateurs` et `SYSTEM`. |
| **`DocJuridique`** | `C:\DocJuridique` | Groupe **`Juridique`** : **Modification (`M`)**<br>Groupe **`Commerciaux`** : **Lecture et exécution (`RX`)** |
| **`DocCommerciaux`** | `C:\DocCommerciaux` | Groupe **`Juridique`** : **Modification (`M`)** sur tout le dossier<br>Groupe **`Commerciaux`** : Création de fichiers/dossiers sur la racine + **Modification uniquement sur ses propres fichiers** via **`CREATOR OWNER:(OI)(CI)(IO)M`** |

```powershell
# Extrait de configuration NTFS sur C:\DocCommerciaux (ServeurFicBMS)
icacls "C:\DocCommerciaux" /inheritance:r
icacls "C:\DocCommerciaux" /grant "BUILTIN\Administrateurs:(OI)(CI)F" `
                          /grant "NT AUTHORITY\SYSTEM:(OI)(CI)F" `
                          /grant "BMS\Juridique:(OI)(CI)M" `
                          /grant "BMS\Commerciaux:(RD,WD,AD,X,RA,REA,RC)" `
                          /grant "CREATOR OWNER:(OI)(CI)(IO)M"
```

---

### C. Déploiement logiciel et mappage automatique des lecteurs par GPO

Trois stratégies de groupe sont configurées sur **`ServeurDomBMS`** :
1. **`GPO-Deploiement-7Zip`** *(liée à `DC=BMS,DC=local`)* : déploiement du package `.msi` de **7-Zip** sur l'ensemble des serveurs et postes clients du domaine.
2. **`GPO-Deploiement-GanttProject`** *(liée à `OU=PostesClients,DC=BMS,DC=local`)* : déploiement du package `.msi` de **GanttProject** uniquement sur les postes utilisateurs (`PC1`).
3. **`GPO-Mappage-Lecteurs`** *(liée à `DC=BMS,DC=local`)* : exécution à l'ouverture de session du lanceur `\\ServeurDomBMS\NETLOGON\MapLecteursBMS.bat` appelant `MapLecteursBMS.ps1` avec `-ExecutionPolicy Bypass` afin de monter automatiquement **`R:`** (`DocCommerciaux`) pour les commerciaux, et **`R:` + `S:`** (`DocJuridique`) pour le service juridique.

![Vérification de l'isolation des fichiers et des lecteurs réseaux sous la session cdupont](../images/capture_ntfs_lecteurs_reseau.png)

---

## 4. Supervision réseau et applicative avec Nagios 4 (Mission 4)

### A. Installation de Nagios 4 sur `ServeurNagiosBMS` (Debian 13)

Le serveur Debian 13 est configuré avec l'adresse IP statique **`192.168.10.3/24`**, les bibliothèques Perl SNMP (`libnet-snmp-perl`) et le script d'installation **`InstallNagios4v2.sh`** (interface Web accessible sur `http://192.168.10.3/nagios/` avec le compte `nagiosadmin`).

```bash
# Attribution des permissions sur les plugins manubulon et le binaire check_dhcp (socket raw UDP 68)
cp -r /root/nagios_setup/manubulon /usr/local/nagios/libexec/
chmod -R 755 /usr/local/nagios/libexec/manubulon
chown -R nagios:nagios /usr/local/nagios/libexec/manubulon
chown root:nagios /usr/local/nagios/libexec/check_dhcp
chmod 4750 /usr/local/nagios/libexec/check_dhcp
```

---

### B. Déploiement de l'agent SNMP sur le parc

Pour permettre les requêtes SNMPv2c en lecture (`communauté public`) sur le port **UDP 161** :
- **Windows Server (`ServeurDomBMS`, `ServeurFicBMS`) :** Installation de la fonctionnalité `SNMP-Service`, configuration des communautés `public`/`private` dans le registre (`HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters`) et ouverture du port UDP 161 dans le pare-feu Windows.
- **Windows 11 (`PC1`) :** Ajout des fonctionnalités à la demande `SNMP.Client~~~~0.0.1.0` et `WMI-SNMP-Provider.Client~~~~0.0.1.0` via `Add-WindowsCapability`.
- **`pfSense-BMS` :** Activation du démon SNMP dans **Services → SNMP** avec la communauté `public`.

---

### C. Configuration de la supervision dans `monReseau.cfg`

Le fichier `/usr/local/nagios/etc/objects/monReseau.cfg` déclare les hôtes (`SERVEURDOMBMS`, `SERVEURFICBMS`, `Pfsense`, `PC1`), le groupe `ServeursWindows` ainsi que les contrôles suivants :
- **Description système :** interrogation SNMP de l'OID `.1.3.6.1.2.1.1.1.0` (`sysDescr`) sur l'ensemble des équipements.
- **Services d'infrastructure :** vérification active des serveurs **DHCP** (`check_dhcp`) et **DNS** (`check_dns`) sur `ServeurDomBMS`.
- **Occupation des disques :** contrôle via `check_snmp_storage.pl` de la partition `C:` sur les machines Windows et de `/` sur pfSense (alerte à 85 %, critique à 95 %).
- **Bande passante temps réel pfSense :** mesure du trafic entrant/sortant sur les interfaces `em0|em1|em2` via `check_snmp_netint.pl -r -k -B -Y`.

![Tableau de bord des services supervisés dans Nagios 4](../images/capture_nagios_services.png)

---

## 5. Déploiement de la base de données et du serveur Web en DMZ (Mission 6)

### A. Installation de MySQL sur `ServeurBDBMS` (`192.168.10.2`)

1. **Réseau et jonction au domaine :** Attribution de l'IP fixe `192.168.10.2/24`, ouverture du port entrant **TCP 3306** dans le pare-feu Windows et jonction de `ServeurBDBMS` au domaine `BMS.local`.
2. **Base de données `BMS_frais` :** Installation de MySQL Server, import des scripts SQL et création du compte applicatif `utilisateurweb` :

```sql
CREATE DATABASE BMS_frais;
USE BMS_frais;
SOURCE c:/bms_frais_structure.sql
SOURCE c:/bms_frais_insert_tables_statiques.sql
SHOW TABLES;

CREATE USER 'utilisateurweb'@'%' IDENTIFIED BY 'secret';
GRANT ALL PRIVILEGES ON BMS_frais.* TO 'utilisateurweb'@'%';
FLUSH PRIVILEGES;
```

---

### B. Configuration d'IIS, PHP 7.2 et de l'application `bmsMVC` sur `ServeurWebDMZ`

La machine **`ServeurWebDMZ`** est placée dans le **VLAN 20 (`192.168.20.1/24`)** et volontairement **maintenue hors du domaine `BMS.local`** pour respecter l'isolation de la DMZ.

1. **Installation d'IIS et PHP :** Installation des rôles `Web-Server` et `Web-CGI`, copie de **`php-7.2.1-nts-Win32-VC15-x64`** dans `C:\Program Files\` et déploiement du code source **`bmsMVC`** dans `C:\inetpub\wwwroot\`.
2. **Ouverture du flux inter-VLAN sur pfSense :** Ajout d'une règle *Pass* sur l'interface `DMZ` autorisant uniquement **`192.168.20.1`** à joindre **`192.168.10.2`** sur le port **TCP `3306`**.

---

### C. Résolution des incidents rencontrés lors de la mise en service Web (Troubleshooting)

Lors des premiers tests d'accès à `http://localhost/phpinfo.php` et `http://localhost/bmsMVC/`, trois anomalies techniques ont été diagnostiquées et corrigées :

1. **Erreur HTTP `500.0` (`Code d'erreur 0xc0000135`) — Fermeture inattendue de `php-cgi.exe` :**
   - *Cause :* PHP 7.2 compilé avec `VC15` requiert la bibliothèque système `VCRUNTIME140.dll`, absente par défaut sur Windows Server 2025.
   - *Résolution :* Installation silencieuse de **Microsoft Visual C++ Redistributable x64** (`vc_redist.x64.exe`).
2. **Erreur HTTP `403.14 - Forbidden` sur `http://localhost/bmsMVC/` :**
   - *Cause :* IIS bloquait le listage de répertoire et ne possédait pas `index.php` dans sa liste de documents par défaut.
   - *Résolution :* Ajout de `index.php` via `appcmd.exe set config /section:defaultDocument /+"files.[value='index.php']"`.
3. **Erreur fatale PHP `PDOException: could not find driver` et échec de connexion MySQL :**
   - *Cause :* Dans `php.ini`, la directive `; extension_dir = "ext"` comportait un espace après le point-virgule, empêchant le chargement de `php_pdo_mysql.dll`. De plus, `class.pdobms.inc.php` utilisait encore les paramètres locaux par défaut (`root` sans mot de passe).
   - *Résolution :* Activation explicite du chemin d'extensions et des pilotes MySQL dans `php.ini`, puis mise à jour des paramètres PDO dans `C:\inetpub\wwwroot\bmsMVC\include\class.pdobms.inc.php` :

```powershell
# 1. Activation du dossier ext/ et des extensions MySQL dans php.ini
$PhpDir = "C:\Program Files\php-7.2.1-nts-Win32-VC15-x64"
$IniPath = "$PhpDir\php.ini"
$PhpIni = Get-Content $IniPath -Raw
$PhpIni = $PhpIni -replace '(?m)^;\s*extension_dir\s*=\s*"ext"', "extension_dir = `"$PhpDir\ext`"" $PhpIni = $PhpIni -replace '(?m)^;\s*extension\s*=\s*mysqli', 'extension=mysqli' $PhpIni = $PhpIni -replace '(?m)^;\s*extension\s*=\s*pdo_mysql', 'extension=pdo_mysql' Set-Content -Path $IniPath -Value $PhpIni -Encoding ASCII  # 2. Mise à jour de la chaîne de connexion MySQL dans bmsMVC $PdoFile = "C:\inetpub\wwwroot\bmsMVC\include\class.pdobms.inc.php" $Code = Get-Content $PdoFile -Raw $Code = $Code -replace '\$serveur\s*=\s*[^;]+;', "`$serveur='mysql:host=192.168.10.2';"
$Code = $Code -replace '\$bdd\s*=\s*[^;]+;', "`$bdd='dbname=BMS_frais';" $Code = $Code -replace '\$user\s*=\s*[^;]+;', "`$user='utilisateurweb';"
$Code =$Code -replace '\$mdp\s*=\s*[^;]+;', "`$mdp='secret';"
Set-Content -Path $PdoFile -Value $Code -Encoding Default
iisreset
```

![Validation de l'application bmsMVC et connexion avec le compte visiteur dandre](../images/capture_bmsmvc_connexion.png)

---

## 6. Finalisation : Cloisonnement pare-feu/NAT et Agences AD (Missions 7 & 5)

!!! info "Procédures finales à exécuter"
    Une fois la connexion applicative avec le compte `dandre` (`oppg5`) validée sur `ServeurWebDMZ`, les deux dernières étapes ci-dessous clôturent le déploiement de l'infrastructure.

### A. Politique complète de filtrage et NAT sur `pfSense-BMS` (Mission 7)

Les règles sont évaluées **de haut en bas** par pfSense :

1. **Interface `DMZ` (`Pare-feu → Règles → DMZ`) :**
   - **Règle 1 (`Pass`) :** Protocole `TCP` | Source : `192.168.20.1` | Destination : `192.168.10.2` | Port : `3306` *(Accès Web DMZ → MySQL LAN)*.
   - **Règle 2 (`Block`) :** Protocole `Any` | Source : `DMZ subnets` | Destination : `192.168.0.0/16` *(Interdiction totale de rebondir vers les réseaux privés internes)*.
   - **Règle 3 (`Pass`) :** Protocole `Any` | Source : `DMZ subnets` | Destination : `Any` *(Accès sortant vers Internet)*.

2. **Interface `LAN` (`Pare-feu → Règles → LAN`) :**
   - **Règle 1 (`Anti-lockout`) :** Conservation de l'accès d'administration Web vers `LAN Address` (port 80).
   - **Règle 2 (`Pass`) :** Protocole `TCP` | Source : `LAN subnets` | Destination : `192.168.20.1` | Port : `80 (HTTP)` *(Consultation du site Web depuis le LAN)*.
   - **Règle 3 (`Block`) :** Protocole `Any` | Source : `LAN subnets` | Destination : `DMZ subnets` *(Blocage de tout autre flux LAN → DMZ, y compris ICMP/Ping)*.
   - **Règle 4 (`Pass`) :** Protocole `Any` | Source : `LAN subnets` | Destination : `Any` *(Accès Internet pour le LAN)*.

3. **Redirection de port WAN (`Pare-feu → NAT → Transfert de port`) :**
   - **Interface :** `WAN` | **Protocole :** `TCP` | **Destination :** `WAN address` | **Port :** `HTTP (80)` → **Redirection vers IP :** `192.168.20.1` (Port `80`) avec création automatique de la règle de filtrage associée *(rend le site accessible depuis l'extérieur via `http://192.168.211.210/bmsMVC/`)*.

---

### B. Structuration des agences et automatisation des nouveaux comptes (Mission 5)

Exécution sur **`ServeurDomBMS`** pour créer l'unité d'organisation **`Agences`** (`Annecy`, `Lyon`, `Paris`), y rattacher les collaborateurs existants et provisionner automatiquement les 4 nouveaux utilisateurs :

```powershell
Import-Module ActiveDirectory

# 1. Création de l'arborescence OU Agences -> Annecy, Lyon, Paris
New-ADOrganizationalUnit -Name "Agences" -Path "DC=BMS,DC=local" -ProtectedFromAccidentalDeletion $false
foreach ($agence in @("Annecy", "Lyon", "Paris")) {
    New-ADOrganizationalUnit -Name $agence -Path "OU=Agences,DC=BMS,DC=local" -ProtectedFromAccidentalDeletion $false
}

# 2. Déplacement des 5 collaborateurs historiques vers l'agence d'Annecy
foreach ($login in @("cdupont", "adubois", "crousseau", "vogier", "lravignac")) {
    Get-ADUser -Identity $login | Move-ADObject -TargetPath "OU=Annecy,OU=Agences,DC=BMS,DC=local"
}

# 3. Création automatisée des 4 nouveaux collaborateurs (Lyon et Paris)
$Mdp = ConvertTo-SecureString "Windows2025" -AsPlainText -Force
$NouveauxUsers = @(
    @{ Prenom = "Marie";   Nom = "ANTOINE"; Login = "mantoine"; Agence = "Lyon";  Groupe = "Commerciaux" },
    @{ Prenom = "Charlie"; Nom = "Charier"; Login = "ccharier"; Agence = "Paris"; Groupe = "Juridique"   },
    @{ Prenom = "Thomas";  Nom = "Carré";   Login = "tcarre";   Agence = "Paris"; Groupe = "Commerciaux" },
    @{ Prenom = "Malika";  Nom = "Sousa";   Login = "msousa";   Agence = "Lyon";  Groupe = "Juridique"   }
)

foreach ($u in $NouveauxUsers) {
    New-ADUser -Name "$($u.Prenom) $($u.Nom)" -GivenName $u.Prenom -Surname $u.Nom `
        -SamAccountName $u.Login -UserPrincipalName "$($u.Login)@BMS.local" `
        -Path "OU=$($u.Agence),OU=Agences,DC=BMS,DC=local" `
        -AccountPassword $Mdp -PasswordNeverExpires $true -Enabled$true `
        -HomeDrive "U:" -HomeDirectory "\\ServeurFicBMS\REPBASES\$($u.Login)"
    Add-ADGroupMember -Identity $u.Groupe -Members $u.Login
}
```

Sur **`ServeurFicBMS`**, leurs répertoires personnels sont créés dans `C:\REPBASES` avec les mêmes droits NTFS isolés (`icacls /inheritance:r` + droits en modification exclusifs pour chaque utilisateur).