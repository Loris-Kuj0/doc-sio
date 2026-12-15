# TP LAB 1 : Montage d'un réseau avec Switch L3, Routeur Cisco (NAT) et Borne Wi-Fi autonome

!!! abstract "Notes"
    * **Auteur :** Loris R / Chloe F — Option SISR (Infrastructure et Réseaux)
    * **Date de réalisation :** 26 novembre 2026 (Salle R211 — Poste `sio@R211B01`)
    * **Groupe :** Groupe 5 (IP WAN attribuée : `192.168.211.175/24`)
    * **Équipements matériels :**
        * **Switch L3 PoE+ :** Cisco Catalyst `WS-C3850-24P` (IOS 15.2) — `switch-L3`
        * **Routeur d'accès :** Cisco `2901/K9` (IOS 15.1) — `Routeur0`
        * **Borne Wi-Fi autonome :** Cisco Aironet `AIR-LAP1142N-E-K9` (IOS 15.3 autonome, alimentée en PoE) — `ap`

---

## 1. Architecture et plan d'adressage

### 1.1 Objectifs de l'infrastructure

L'objectif de ce TP est de déployer sur matériel réel une infrastructure segmentée en **4 VLANs** assurant le routage inter-VLAN sur un commutateur de niveau 3, l'accès à Internet via traduction d'adresses (**NAT/PAT Overload**) sur un routeur Cisco 2901, ainsi que la diffusion de **deux réseaux Wi-Fi distincts** (`wifiA` et `wifiB`) depuis une borne autonome unique.

### 1.2 Schéma logique de la topologie

```mermaid
graph TD
    Internet((Internet / Réseau Lycée<br/>192.168.211.0/24)) ---|Prise murale brassée<br/>GW: 192.168.211.254| R0[Routeur0 - Cisco 2901<br/>Gi0/1: 192.168.211.175 - NAT Outside<br/>Gi0/0: 192.168.30.253 - NAT Inside]
    R0 ---|VLAN 30 Access| SW[switch-L3 - Cisco WS-C3850-24P<br/>ip routing + Serveur DHCP]
    SW ---|Gi1/0/1 - Access VLAN 10| PCA[PCA - Filaire<br/>192.168.10.1/24]
    SW ---|Gi1/0/2 - Access VLAN 20| PCB[PCB - Filaire<br/>192.168.20.1/24]
    SW ===|Gi1/0/4 - Trunk 802.1Q<br/>Native VLAN 40 + PoE| AP[ap - Cisco AIR-LAP1142N<br/>BVI1: 192.168.40.100/24]
    AP -.-|SSID: wifiA - WPA2<br/>Dot11Radio0.10| STA1[Client Wi-Fi A<br/>VLAN 10 DHCP]
    AP -.-|SSID: wifiB - WPA2<br/>Dot11Radio0.20| STA2[Client Wi-Fi B<br/>VLAN 20 DHCP]
```

### 1.3 Plan d'adressage IP et affectation des ports

Conformément au cahier des charges, chaque passerelle correspond à la **plus haute adresse IP utilisable** de son sous-réseau et le serveur DNS distribué par DHCP est **`8.8.8.8`** :

| VLAN | Nom | Sous-réseau | Passerelle (SVI / Routeur) | Plage DHCP / IP attribuées | Ports / Interfaces associés |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `A` (Clients A) | `192.168.10.0/24` | `192.168.10.254` (`Vlan10`) | Pool `poolClientA` (`192.168.10.1`…) | `Gi1/0/1` (`PCA`), SSID `wifiA` |
| **VLAN 20** | `B` (Clients B) | `192.168.20.0/24` | `192.168.20.254` (`Vlan20`) | Pool `poolClientB` (`192.168.20.1`…) | `Gi1/0/2` (`PCB`), SSID `wifiB` |
| **VLAN 30** | `C` (Interco WAN) | `192.168.30.0/24` | `192.168.30.254` (`Vlan30`) | `192.168.30.253` (`Routeur0 Gi0/0`) | `Gi1/0/3` ↔ `Routeur0 Gi0/0` |
| **VLAN 40** | `D` (Mgmt Wi-Fi) | `192.168.40.0/24` | `192.168.40.254` (`Vlan40`) | `192.168.40.100` (`ap BVI1`, exclue) | `Gi1/0/4` (Trunk native 40) ↔ `ap Gi0` |
| **WAN Lycée** | Réseau externe | `192.168.211.0/24` | `192.168.211.254` (`Router1`) | `192.168.211.175` (Groupe 5) | `Routeur0 Gi0/1` ↔ Prise murale |

### 1.4 Montage physique de la maquette

L'équipement est assemblé sur la table de manipulation : le commutateur **Cisco Catalyst 3850-24P** assure l'alimentation **PoE** de la borne **Cisco Aironet 1142N** posée au-dessus, et le routeur **Cisco 2901** est raccordé à la prise murale brassée du réseau de la salle.

![Maquette physique assemblage switch routeur et borne Wi-Fi](<../images/IMG_20261127_101939.jpg>)
*Vue d'ensemble du banc de test : switch L3 Cisco 3850-24P, routeur Cisco 2901 et borne Wi-Fi Cisco AIR-LAP1142N-E-K9.*

![Câblage console et liaisons Ethernet sur le banc de test](<../images/IMG_20261127_101959.jpg>)
*Raccordement des câbles Ethernet droits (VLANs 10, 20, 30, Trunk PoE VLAN 40) et de la liaison série console.*

### 1.5 Concepts clés mis en œuvre

* **Interface SVI (*Switched Virtual Interface*) :** Interface virtuelle de niveau 3 (`interface VlanX`) configurée sur le commutateur `switch-L3` pour jouer le rôle de passerelle par défaut de chaque VLAN lorsque `ip routing` est actif.
* **NAT/PAT *Overload* :** Mécanisme configuré sur `Routeur0` permettant de traduire toutes les adresses IP privées des sous-réseaux internes (`192.168.10.0/24`, `192.168.20.0/24`, `192.168.30.0/24`) derrière l'unique adresse IP WAN `192.168.211.175` en différenciant les flux par numéro de port source.
* **VLAN natif sur lien *Trunk* 802.1Q :** Sur le port `Gi1/0/4`, le VLAN 40 est déclaré natif (`switchport trunk native vlan 40`) afin que le trafic d'administration de la borne Wi-Fi (`BVI1`) circule sans balise 802.1Q, tandis que le trafic client des SSID `wifiA` et `wifiB` est tagué respectivement sur les VLANs 10 et 20.
* **BVI (*Bridge-Group Virtual Interface*) et MBSSID :** Sur une borne Cisco IOS autonome, le routage/pontage intégré (`bridge irb`) relie chaque sous-interface radio (`Dot11Radio0.x`) à la sous-interface filaire correspondante (`GigabitEthernet0.x`) via un `bridge-group` dédié, permettant de diffuser plusieurs SSID simultanément (`mbssid`).

---

## 2. Préparation, accès console et remise à zéro

### 2.1 Connexion série sous Ubuntu avec PuTTY

Sur le poste d'administration Ubuntu (`sio@R211B01`), le pilote de l'adaptateur console USB-Série Prolific (`pl2303`) est vérifié avant d'ouvrir une session série sur `/dev/ttyUSB0` à **9600 bauds** (8 bits de données, 1 bit d'arrêt, aucune parité) :

```bash
sudo modprobe pl2303
lsmod | grep pl2303
sudo putty
```

![Configuration de la session série PuTTY](<../images/Capture d’écran du 2026-11-19 09-55-25.png>)
*Paramétrage de PuTTY en mode Serial sur `/dev/ttyUSB0` à 9600 bauds.*

![Ouverture du terminal série PuTTY](<../images/Capture d’écran du 2026-11-19 09-55-45.png>)
*Console série active sur `/dev/ttyUSB0` prête à recevoir les entrées clavier.*

### 2.2 Réinitialisation du Switch L3 (`WS-C3850-24P`)

Avant toute configuration, la configuration précédente est effacée de la NVRAM (`write erase`) puis le commutateur est redémarré (`reload`) sans sauvegarder les modifications en cours :

```cisco
Switch_L3> enable
Switch_L3# write erase
Switch_L3# reload
```

![Effacement de la NVRAM sur le switch L3](<../images/Capture d’écran du 2026-11-19 09-56-49.png>)
*Exécution de `write erase` pour supprimer le fichier `startup-config` de la NVRAM.*

![Redémarrage du switch L3](<../images/Capture d’écran du 2026-11-19 09-57-43.png>)
*Exécution de `reload` déclenchant le redémarrage matériel du stack Catalyst 3850.*

Au redémarrage, l'assistant de configuration initiale (*System Configuration Dialog*) est ignoré en répondant **`no`** afin de configurer l'équipement proprement en ligne de commande :

![Invite de configuration initiale au démarrage du WS-C3850-24P](<../images/Capture d’écran du 2026-11-19 10-17-53.png>)
*Fin du chargement de l'image IOS sur le WS-C3850-24P et apparition du dialogue initial.*

![Dialogue de configuration initiale](<../images/Capture d’écran du 2026-11-19 10-18-05.png>)
*Affichage des paramètres globaux du dialogue de configuration initiale.*

![Refus de l'assistant initial et renommage du switch](<../images/Capture d’écran du 2026-11-19 10-28-38.png>)
*Réponse `no` à l'assistant initial et définition du nom d'hôte `hostname switch-L3`.*

!!! note "Procédure de réinitialisation matérielle de la borne Cisco AIR-LAP1142N-E-K9"
    En cas de configuration résiduelle sur la borne Wi-Fi :
    1. Débrancher le câble réseau PoE de la borne et raccorder le câble console.
    2. Maintenir le bouton **MODE** enfoncé tout en rebranchant le câble PoE sur le switch jusqu'à ce que la DEL d'état passe à l'orange (~20 secondes), puis relâcher.
    3. Après le redémarrage de la borne (`process_config_recovery`), se connecter via PuTTY avec les identifiants par défaut **`Cisco`** / **`Cisco`** (sensible à la casse).

---

## 3. Configuration du Switch L3 (`switch-L3`)

### 3.1 Création des VLANs 10, 20, 30 et affectation des ports *Access*

Les trois premiers VLANs (`10`, `20`, `30`) sont créés et affectés aux ports physiques `Gi1/0/1` (`PCA`), `Gi1/0/2` (`PCB`) et `Gi1/0/3` (`Routeur0`), puis le routage IP inter-VLAN est activé via `ip routing` :

![Création des VLANs 10, 20 et 30](<../images/Capture d’écran du 2026-11-19 10-34-13.png>)
*Déclaration des VLANs `10` (`name A`), `20` (`name B`) et `30` (`name C`) sur `switch-L3`.*

![Configuration des ports access et activation d'ip routing](<../images/Capture d’écran du 2026-11-19 10-40-22.png>)
*Passage des ports `Gi1/0/1`, `Gi1/0/2` et `Gi1/0/3` en mode `access` et activation de `ip routing`.*

### 3.2 Interfaces SVI et pools DHCP des clients filaires (`VLAN 10` et `VLAN 20`)

Les interfaces virtuelles `Vlan10`, `Vlan20` et `Vlan30` reçoivent chacune la plus haute adresse IP utilisable de leur sous-réseau (`.254`), et les deux premiers pools DHCP (`poolClientA` et `poolClientB`) sont configurés avec le serveur DNS `8.8.8.8` :

![Configuration de l'interface SVI Vlan10](<../images/Capture d’écran du 2026-11-19 10-43-06.png>)
*Attribution de l'adresse passerelle `192.168.10.254/24` sur `interface Vlan10`.*

![Vérification des SVI et création des pools DHCP A et B](<../images/Capture d’écran du 2026-11-19 10-57-46.png>)
*Vérification des interfaces `Vlan10`, `Vlan20`, `Vlan30` et création des étendues DHCP `poolClientA` et `poolClientB`.*

![Ajout du serveur DNS 8.8.8.8 aux pools DHCP](<../images/Capture d’écran du 2026-11-19 11-01-56.png>)
*Ajout de `dns-server 8.8.8.8` dans `poolClientA` et `poolClientB`, suivi de la sauvegarde `copy run start`.*

### 3.3 Ajout du VLAN 40 (Management Wi-Fi), du pool DHCP D et du port *Trunk*

Pour la seconde partie du TP, le **VLAN 40** (`name D`) est créé avec sa passerelle `192.168.40.254/24` et son étendue DHCP `PoolClientD` (en excluant l'IP statique de la borne `192.168.40.100` et la passerelle `.254`). Le port `Gi1/0/4` relié à la borne Wi-Fi est basculé en mode **Trunk 802.1Q** avec le **VLAN 40 comme VLAN natif**.

![Création du VLAN 40 et de sa passerelle SVI](<../images/Capture d’écran du 2026-11-26 11-37-52.png>)
*Création du `vlan 40` (`name D`) et configuration de `192.168.40.254/24` sur `interface Vlan40`.*

![Configuration du pool DHCP PoolClientD et exclusions IP](<../images/Capture d’écran du 2026-11-26 11-45-38.png>)
*Exclusion de `192.168.40.100` et `192.168.40.254`, création de `PoolClientD` et sauvegarde en NVRAM.*

### 3.4 Configuration complète sauvegardée (`switch-L3# show running-config`)

```cisco
version 15.2
no service pad
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
service compress-config
!
hostname switch-L3
!
vrf definition Mgmt-vrf
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
 exit-address-family
!
no aaa new-model
switch 1 provision ws-c3850-24p
!
ip routing
!
ip dhcp excluded-address 192.168.40.100
ip dhcp excluded-address 192.168.40.254
!
ip dhcp pool poolClientA
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.254
 dns-server 8.8.8.8
!
ip dhcp pool poolClientB
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.254
 dns-server 8.8.8.8
!
ip dhcp pool PoolClientD
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.254
 dns-server 8.8.8.8
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface GigabitEthernet0/0
 vrf forwarding Mgmt-vrf
 no ip address
 negotiation auto
!
interface GigabitEthernet1/0/1
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/2
 switchport access vlan 20
 switchport mode access
!
interface GigabitEthernet1/0/3
 switchport access vlan 30
 switchport mode access
!
interface GigabitEthernet1/0/4
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30
 switchport mode trunk
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan10
 ip address 192.168.10.254 255.255.255.0
!
interface Vlan20
 ip address 192.168.20.254 255.255.255.0
!
interface Vlan30
 ip address 192.168.30.254 255.255.255.0
!
interface Vlan40
 ip address 192.168.40.254 255.255.255.0
!
ip forward-protocol nd
ip http server
ip http authentication local
ip http secure-server
ip route 0.0.0.0 0.0.0.0 192.168.30.253
!
access-list 1 permit 192.168.40.0 0.0.0.255
!
line con 0
 stopbits 1
line aux 0
 stopbits 1
line vty 0 4
 login
line vty 5 15
 login
!
ap group default-group
end
```
*(Extrait du log PuTTY `2026.11.26 11:52:43`)*

#### Explication détaillée ligne par ligne (`switch-L3`)

| Ligne de configuration (`show running-config`) | Rôle et explication technique |
| :--- | :--- |
| `version 15.2` | Indique la version du système d'exploitation Cisco IOS XE exécutée sur le commutateur. |
| `no service pad` | Désactive le service PAD (*Packet Assembler/Disassembler*, protocole X.25 obsolète) afin de réduire la surface d'attaque. |
| `service timestamps debug datetime msec`<br>`service timestamps log datetime msec` | Ajoute l'horodatage complet (date, heure, millisecondes) aux messages de débogage et de journalisation système. |
| `no service password-encryption` | Indique que le chiffrement automatique des mots de passe locaux en clair dans la configuration n'est pas activé. |
| `service compress-config` | Compresse le fichier de configuration lors de son enregistrement dans la mémoire non volatile (NVRAM). |
| `hostname switch-L3` | Définit le nom d'hôte de l'équipement, affiché dans l'invite de commande (`switch-L3#`). |
| `vrf definition Mgmt-vrf`<br>`address-family ipv4` / `ipv6` | Crée une instance de routage virtuelle isolée (`Mgmt-vrf`) dédiée uniquement au port de gestion physique hors-bande `Gi0/0`. |
| `no aaa new-model` | Désactive l'architecture avancée AAA (RADIUS/TACACS+) au profit de l'authentification locale standard. |
| `switch 1 provision ws-c3850-24p` | Déclare le commutateur membre n°1 de la pile (*stack*) comme un modèle `WS-C3850-24P` (24 ports Gigabit Ethernet PoE+). |
| `ip routing` | **Active le routage IPv4 de niveau 3** sur le commutateur, permettant aux différents VLANs de communiquer entre eux via leurs interfaces SVI. |
| `ip dhcp excluded-address 192.168.40.100` | Interdit au serveur DHCP d'attribuer l'adresse `192.168.40.100`, déjà réservée en IP fixe pour la borne Wi-Fi (`ap`). |
| `ip dhcp excluded-address 192.168.40.254` | Exclut l'adresse de la passerelle du VLAN 40 (`Vlan40`) de la distribution DHCP. |
| `ip dhcp pool poolClientA` | Crée et nomme l'étendue DHCP destinée aux postes filaires et sans fil du **VLAN 10** (`PCA` et SSID `wifiA`). |
| `network 192.168.10.0 255.255.255.0` | Définit la plage réseau `192.168.10.0/24` distribuée aux clients du pool `poolClientA`. |
| `default-router 192.168.10.254` | Transmet aux clients du VLAN 10 l'adresse de leur passerelle par défaut (l'interface virtuelle `Vlan10`). |
| `dns-server 8.8.8.8` | Transmet aux clients du VLAN 10 l'adresse du serveur DNS public de Google (`8.8.8.8`). |
| `ip dhcp pool poolClientB`<br>`network 192.168.20.0 255.255.255.0`<br>`default-router 192.168.20.254`<br>`dns-server 8.8.8.8` | Crée l'étendue DHCP pour le **VLAN 20** (`PCB` et SSID `wifiB`) sur `192.168.20.0/24`, avec la passerelle `192.168.20.254` et le DNS `8.8.8.8`. |
| `ip dhcp pool PoolClientD`<br>`network 192.168.40.0 255.255.255.0`<br>`default-router 192.168.40.254`<br>`dns-server 8.8.8.8` | Crée l'étendue DHCP pour le **VLAN 40** (Management Wi-Fi) sur `192.168.40.0/24`, avec la passerelle `192.168.40.254` et le DNS `8.8.8.8`. |
| `spanning-tree mode pvst`<br>`spanning-tree extend system-id` | Active le protocole Spanning Tree par VLAN (*Per-VLAN Spanning Tree*) avec identifiant système étendu pour éviter les boucles de niveau 2. |
| `interface GigabitEthernet0/0`<br>`vrf forwarding Mgmt-vrf`<br>`no ip address` | Port Ethernet d'administration dédié isolé dans le VRF `Mgmt-vrf`, non configuré ici. |
| `interface GigabitEthernet1/0/1`<br>`switchport access vlan 10`<br>`switchport mode access` | Configure le port physique `Gi1/0/1` (relié à `PCA`) en mode **accès** (trames non taguées) dans le **VLAN 10**. |
| `interface GigabitEthernet1/0/2`<br>`switchport access vlan 20`<br>`switchport mode access` | Configure le port physique `Gi1/0/2` (relié à `PCB`) en mode **accès** dans le **VLAN 20**. |
| `interface GigabitEthernet1/0/3`<br>`switchport access vlan 30`<br>`switchport mode access` | Configure le port physique `Gi1/0/3` (relié à l'interface `Gi0/0` de `Routeur0`) en mode **accès** dans le **VLAN 30** (réseau d'interconnexion). |
| `interface GigabitEthernet1/0/4` | Sélectionne le port physique `Gi1/0/4` sur lequel est branchée la borne Wi-Fi (et qui l'alimente en **PoE**). |
| `switchport trunk native vlan 40` | Définit le **VLAN 40** comme VLAN natif sur ce lien : les trames reçues ou émises sans balise 802.1Q (trafic d'administration de la borne) appartiennent au VLAN 40. |
| `switchport trunk allowed vlan 10,20,30` | Autorise explicitement le passage des trames taguées des VLANs 10, 20 et 30 sur ce lien *trunk*. |
| `switchport mode trunk` | Force le port `Gi1/0/4` en mode **Trunk 802.1Q** pour transporter simultanément plusieurs VLANs vers la borne Wi-Fi. |
| `interface Vlan1`<br>`no ip address`<br>`shutdown` | Désactive administrativement l'interface virtuelle du VLAN 1 par défaut par mesure de sécurité. |
| `interface Vlan10`<br>`ip address 192.168.10.254 255.255.255.0` | Crée l'interface virtuelle SVI du VLAN 10 et lui attribue la plus haute adresse IP utilisable (`192.168.10.254/24`) comme passerelle. |
| `interface Vlan20`<br>`ip address 192.168.20.254 255.255.255.0` | Crée l'interface virtuelle SVI du VLAN 20 et lui attribue l'adresse passerelle `192.168.20.254/24`. |
| `interface Vlan30`<br>`ip address 192.168.30.254 255.255.255.0` | Crée l'interface virtuelle SVI du VLAN 30 et lui attribue l'adresse `192.168.30.254/24` pour dialoguer avec `Routeur0`. |
| `interface Vlan40`<br>`ip address 192.168.40.254 255.255.255.0` | Crée l'interface virtuelle SVI du VLAN 40 et lui attribue l'adresse passerelle `192.168.40.254/24` utilisée par la borne Wi-Fi. |
| `ip forward-protocol nd` | Active le transfert des paquets de découverte de voisins IPv6 (*Neighbor Discovery*). |
| `ip http server`<br>`ip http authentication local`<br>`ip http secure-server` | Active les serveurs web HTTP et HTTPS embarqués du commutateur avec authentification sur la base locale. |
| `ip route 0.0.0.0 0.0.0.0 192.168.30.253` | **Route statique par défaut :** renvoie tout le trafic destiné à des réseaux inconnus (Internet) vers l'interface interne `Gi0/0` de `Routeur0` (`192.168.30.253`). |
| `access-list 1 permit 192.168.40.0 0.0.0.255` | Déclare une liste de contrôle d'accès standard n°1 ciblant le réseau `192.168.40.0/24` (non appliquée sur une interface). |
| `line con 0` / `line aux 0` / `line vty 0 4` / `line vty 5 15`<br>`login` | Active le contrôle d'accès par mot de passe sur le port console, le port auxiliaire et les 16 sessions d'accès distant (VTY). |

!!! tip "Point de vigilance sur `switchport trunk allowed vlan`"
    Sur `Gi1/0/4`, le VLAN 40 étant défini comme `native vlan 40`, il est recommandé d'inclure également `40` dans la liste `switchport trunk allowed vlan 10,20,30,40` afin de garantir que le trafic natif non tagué ne soit pas filtré sur certaines versions d'IOS.

---

## 4. Configuration du Routeur d'accès Internet (`Routeur0`)

### 4.1 Adressage des interfaces, routage statique et NAT Overload

Le routeur **Cisco 2901** (`Routeur0`) assure l'interconnexion entre le réseau interne (via `Gi0/0` en `192.168.30.253/24`, déclarée `ip nat inside`) et le réseau du lycée (via `Gi0/1` en `192.168.211.175/24` pour le **Groupe 5**, déclarée `ip nat outside`).

Les routes de retour vers les sous-réseaux internes pointent vers l'interface `Vlan30` du commutateur L3 (`192.168.30.254`), tandis que la route par défaut pointe vers la passerelle du lycée (`192.168.211.254`).

### 4.2 Configuration complète sauvegardée (`Routeur0# show running-config`)

```cisco
version 15.1
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname Routeur0
!
no aaa new-model
no ipv6 cef
ip source-route
ip cef
!
license udi pid CISCO2901/K9 sn FCZ160590VF
!
interface Embedded-Service-Engine0/0
 no ip address
 shutdown
!
interface GigabitEthernet0/0
 ip address 192.168.30.253 255.255.255.0
 ip nat inside
 ip virtual-reassembly in
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 ip address 192.168.211.175 255.255.255.0
 ip nat outside
 ip virtual-reassembly in
 duplex auto
 speed auto
!
interface Serial0/0/0
 no ip address
 shutdown
 clock rate 2000000
!
interface Serial0/0/1
 no ip address
 shutdown
 clock rate 2000000
!
ip forward-protocol nd
no ip http server
no ip http secure-server
!
ip nat inside source list 1 interface GigabitEthernet0/1 overload
ip route 0.0.0.0 0.0.0.0 192.168.211.254
ip route 192.168.10.0 255.255.255.0 192.168.30.254
ip route 192.168.20.0 255.255.255.0 192.168.30.254
!
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 permit 192.168.30.0 0.0.0.255
!
line con 0
line aux 0
line 2
 no activation-character
 no exec
 transport preferred none
 transport input all
 transport output pad telnet rlogin lapb-ta mop udptn v120 ssh
 stopbits 1
line vty 0 4
 login
 transport input all
!
end
```
*(Extrait du log PuTTY `2026.11.26 11:56:27`)*

#### Explication détaillée ligne par ligne (`Routeur0`)

| Ligne de configuration (`show running-config`) | Rôle et explication technique |
| :--- | :--- |
| `version 15.1` | Indique la version de Cisco IOS exécutée sur le routeur Cisco 2901. |
| `service timestamps debug datetime msec`<br>`service timestamps log datetime msec` | Horodate les journaux système et de débogage à la milliseconde près. |
| `no service password-encryption` | Laisse les éventuels mots de passe locaux en clair dans la configuration. |
| `hostname Routeur0` | Définit le nom d'hôte du routeur (`Routeur0#`). |
| `no aaa new-model` | Désactive l'authentification centralisée AAA. |
| `no ipv6 cef` | Désactive la commutation matérielle CEF pour IPv6. |
| `ip source-route`<br>`ip cef` | Active le routage source IP et la commutation rapide **CEF** (*Cisco Express Forwarding*) pour accélérer le routage IPv4 et le NAT. |
| `license udi pid CISCO2901/K9 sn FCZ160590VF` | Identifiant unique matériel (*UDI*) et numéro de série du châssis Cisco 2901. |
| `interface Embedded-Service-Engine0/0`<br>`no ip address` / `shutdown` | Interface interne de module de service embarqué, désactivée par défaut. |
| `interface GigabitEthernet0/0` | Sélectionne l'interface Ethernet interne reliée au port `Gi1/0/3` (VLAN 30) du `switch-L3`. |
| `ip address 192.168.30.253 255.255.255.0` | Attribue l'adresse IP interne `192.168.30.253/24` à `Routeur0`. |
| `ip nat inside` | **Marque `Gi0/0` comme interface interne (côté LAN privé)** pour le moteur de traduction NAT. |
| `ip virtual-reassembly in` | Active le réassemblage virtuel des paquets IP fragmentés entrants afin que le NAT puisse lire les en-têtes TCP/UDP. |
| `duplex auto`<br>`speed auto` | Configure la négociation automatique du débit (1 Gbit/s) et du mode duplex intégral. |
| `interface GigabitEthernet0/1` | Sélectionne l'interface Ethernet externe reliée à la prise murale brassée (réseau du lycée). |
| `ip address 192.168.211.175 255.255.255.0` | Attribue l'adresse IP WAN statique attribuée au **Groupe 5** (`192.168.211.175/24`). |
| `ip nat outside` | **Marque `Gi0/1` comme interface externe (côté WAN public)** pour le moteur de traduction NAT. |
| `ip virtual-reassembly in`<br>`duplex auto` / `speed auto` | Réassemblage virtuel des paquets entrants et auto-négociation Ethernet sur `Gi0/1`. |
| `interface Serial0/0/0` / `Serial0/0/1`<br>`no ip address` / `shutdown` / `clock rate 2000000` | Interfaces série WAN inutilisées et désactivées administrativement. |
| `ip forward-protocol nd` | Active le transfert des messages de découverte de voisins. |
| `no ip http server`<br>`no ip http secure-server` | Désactive l'interface web d'administration HTTP/HTTPS sur le routeur afin de limiter l'accès à la console/CLI. |
| `ip nat inside source list 1 interface GigabitEthernet0/1 overload` | **Règle centrale NAT/PAT (*Overload*) :** traduit dynamiquement toutes les adresses IP sources autorisées par l'`access-list 1` derrière l'adresse IP unique de `Gi0/1` (`192.168.211.175`), en différenciant chaque session par un numéro de port source unique. |
| `ip route 0.0.0.0 0.0.0.0 192.168.211.254` | **Route par défaut :** envoie tout le trafic à destination d'Internet vers le routeur du lycée (`Router1` en `192.168.211.254`). |
| `ip route 192.168.10.0 255.255.255.0 192.168.30.254` | **Route statique de retour :** indique que le réseau du VLAN 10 est accessible via l'interface `Vlan30` du `switch-L3` (`192.168.30.254`). |
| `ip route 192.168.20.0 255.255.255.0 192.168.30.254` | **Route statique de retour :** indique que le réseau du VLAN 20 est accessible via l'interface `Vlan30` du `switch-L3` (`192.168.30.254`). |
| `access-list 1 permit 192.168.10.0 0.0.0.255` | Autorise le sous-réseau du VLAN 10 (`192.168.10.0/24`) à bénéficier de la traduction NAT vers Internet. |
| `access-list 1 permit 192.168.20.0 0.0.0.255` | Autorise le sous-réseau du VLAN 20 (`192.168.20.0/24`) à bénéficier de la traduction NAT vers Internet. |
| `access-list 1 permit 192.168.30.0 0.0.0.255` | Autorise le sous-réseau du VLAN 30 (`192.168.30.0/24`) à bénéficier de la traduction NAT vers Internet. |
| `line con 0` / `line aux 0` / `line 2` / `line vty 0 4`<br>`login` / `transport input all` | Configure les accès console et distants (Telnet/SSH) sur le routeur. |

!!! info "Extension au VLAN 40 (Management Wi-Fi)"
    Pour permettre également à la borne Wi-Fi (`192.168.40.100`) d'accéder à Internet (ex. synchronisation NTP), il suffit d'ajouter la route de retour `ip route 192.168.40.0 255.255.255.0 192.168.30.254` et la ligne `access-list 1 permit 192.168.40.0 0.0.0.255` sur `Routeur0`.

---

## 5. Configuration de la Borne Wi-Fi autonome (`ap`)

### 5.1 Création et sécurisation des deux SSID (`wifiA` et `wifiB`)

Deux SSID sont créés avec authentification **WPA2-PSK** (chiffrement **AES-CCM**, clé partagée **`btssio2026`**, minimum 8 caractères requis) et diffusion multi-SSID (`mbssid guest-mode`), puis rattachés respectivement aux VLANs **10** et **20** :

![Création du SSID wifiB associé au VLAN 20](<../images/Capture d’écran du 2026-11-26 11-23-05.png>)
*Configuration de `dot11 ssid wifiB` rattaché au `vlan 20` avec WPA2 version 2, clé `btssio2026` et `mbssid guest-mode`.*

![Sauvegarde NVRAM et définition de la clé WPA2 sur wifiA](<../images/Capture d’écran du 2026-11-26 11-29-41.png>)
*Sauvegarde de la configuration (`do copy run start`) et définition de la clé WPA2-PSK `btssio2026` sur `dot11 ssid wifiA`.*

### 5.2 Configuration de l'interface radio `Dot11Radio0` et des sous-interfaces 802.1Q

Sur l'interface `Dot11Radio0`, le mode `mbssid` et le chiffrement `aes-ccm` pour les VLANs 10 et 20 sont activés, le canal est réglé en sélection automatique moins encombrée (`1 6 11`), et l'interface est démarrée (`no shutdown`). Chaque sous-interface filaire (`GigabitEthernet0.10`, `GigabitEthernet0.20`) et radio (`Dot11Radio0.10`, `Dot11Radio0.20`) est ensuite encapsulée en **802.1Q** et associée à son **`bridge-group`** (`10` ou `20`) :

![Configuration du chiffrement AES-CCM et mode MBSSID sur Dot11Radio0](<../images/Capture d’écran du 2026-11-26 11-09-35.png>)
*Activation de `mbssid` et `encryption vlan 10 mode cipher aes-ccm` sur `Dot11Radio0`.*

![Activation de l'interface radio Dot11Radio0](<../images/Capture d’écran du 2026-11-26 11-10-22.png>)
*Association du SSID `wifiA`, choix du canal (`1 6 11`) et activation via `no shutdown` sur `Dot11Radio0`.*

![Association du bridge-group 10 sur la sous-interface](<../images/Capture d’écran du 2026-11-26 11-12-53.png>)
*Liaison de la sous-interface du VLAN 10 au `bridge-group 10`.*

![Configuration de l'encapsulation dot1Q 20](<../images/Capture d’écran du 2026-11-26 11-27-55.png>)
*Configuration de `encapsulation dot1Q 20` sur la sous-interface dédiée au VLAN 20.*

### 5.3 Vérification de la configuration complète de la borne (`ap# show running-config`)

Les différentes sections de la configuration active de la borne confirment l'adresse IP de management **`192.168.40.100/24`** sur **`interface BVI1`** (VLAN natif 40) et le routage des groupes de pontage `1`, `10` et `20` :

![Vérification des SSID wifiA et wifiB dans la running-config](<../images/Capture d’écran du 2026-11-26 11-30-20.png>)
*Affichage des blocs `dot11 ssid wifiA` (VLAN 10) et `dot11 ssid wifiB` (VLAN 20) dans la configuration active.*

![Vérification de bridge irb et Dot11Radio0](<../images/Capture d’écran du 2026-11-26 11-30-26.png>)
*Activation de `bridge irb` et paramètres radio de `Dot11Radio0` (chiffrement AES-CCM, SSIDs, canaux).*

![Vérification des sous-interfaces radio Dot11Radio0.10 et Dot11Radio0.20](<../images/Capture d’écran du 2026-11-26 11-30-31.png>)
*Sous-interfaces radio `Dot11Radio0.10` (`bridge-group 10`) et `Dot11Radio0.20` (`bridge-group 20`).*

![Vérification de Dot11Radio1 et GigabitEthernet0](<../images/Capture d’écran du 2026-11-26 11-30-36.png>)
*Interface radio 5 GHz `Dot11Radio1` (`shutdown`) et interface filaire `GigabitEthernet0` (`bridge-group 1`).*

![Vérification des sous-interfaces Ethernet et de l'interface BVI1](<../images/Capture d’écran du 2026-11-26 11-30-40.png>)
*Sous-interfaces `GigabitEthernet0.10` / `0.20` et adresse de management `192.168.40.100` sur `interface BVI1`.*

![Vérification de la passerelle par défaut et des bridges IP](<../images/Capture d’écran du 2026-11-26 11-30-45.png>)
*Définition de `ip default-gateway 192.168.40.254` et activation de `bridge 10 route ip` / `bridge 20 route ip`.*

```cisco
version 15.3
no service pad
service timestamps debug datetime msec
service timestamps log datetime msec
service password-encryption
!
hostname ap
!
logging rate-limit console 9
enable secret 5 $1$BFEC$a.YGkACIvpE.cTrQQkIRE0
!
no aaa new-model
no ip source-route
no ip cef
!
dot11 pause-time 100
dot11 syslog
!
dot11 ssid wifiA
   vlan 10
   authentication open
   authentication key-management wpa version 2
   mbssid guest-mode
   wpa-psk ascii 7 06041B325F47064B554544
!
dot11 ssid wifiB
   vlan 20
   authentication open
   authentication key-management wpa version 2
   mbssid guest-mode
   wpa-psk ascii 7 15101F1F17232476786163
!
no ipv6 cef
!
username Cisco password 7 0802455D0A16
!
bridge irb
!
interface Dot11Radio0
 no ip address
 encryption vlan 10 mode ciphers aes-ccm
 encryption vlan 20 mode ciphers aes-ccm
 ssid wifiA
 ssid wifiB
 antenna gain 0
 mbssid
 channel least-congested 2412 2437 2462
 station-role root
 bridge-group 1
 bridge-group 1 subscriber-loop-control
 bridge-group 1 spanning-disabled
 bridge-group 1 block-unknown-source
 no bridge-group 1 source-learning
 no bridge-group 1 unicast-flooding
!
interface Dot11Radio0.10
 encapsulation dot1Q 10
 bridge-group 10
 bridge-group 10 subscriber-loop-control
 bridge-group 10 spanning-disabled
 bridge-group 10 block-unknown-source
 no bridge-group 10 source-learning
 no bridge-group 10 unicast-flooding
!
interface Dot11Radio0.20
 encapsulation dot1Q 20
 bridge-group 20
 bridge-group 20 subscriber-loop-control
 bridge-group 20 spanning-disabled
 bridge-group 20 block-unknown-source
 no bridge-group 20 source-learning
 no bridge-group 20 unicast-flooding
!
interface Dot11Radio1
 no ip address
 shutdown
 antenna gain 0
 peakdetect
 no dfs band block
 channel dfs
 station-role root
 bridge-group 1
!
interface GigabitEthernet0
 no ip address
 duplex auto
 speed auto
 bridge-group 1
 bridge-group 1 spanning-disabled
 no bridge-group 1 source-learning
!
interface GigabitEthernet0.10
 encapsulation dot1Q 10
 bridge-group 10
 bridge-group 10 spanning-disabled
 no bridge-group 10 source-learning
!
interface GigabitEthernet0.20
 encapsulation dot1Q 20
 bridge-group 20
 bridge-group 20 spanning-disabled
 no bridge-group 20 source-learning
!
interface BVI1
 mac-address 1cdf.0f12.ffe7
 ip address 192.168.40.100 255.255.255.0
 ipv6 address dhcp
 ipv6 address autoconfig
 ipv6 enable
!
ip default-gateway 192.168.40.254
ip forward-protocol nd
ip http server
no ip http secure-server
ip http help-path [http://www.cisco.com/warp/public/779/smbiz/prodconfig/help/eag](http://www.cisco.com/warp/public/779/smbiz/prodconfig/help/eag)
!
bridge 1 route ip
bridge 10 protocol ieee
bridge 10 route ip
bridge 20 protocol ieee
bridge 20 route ip
!
line con 0
line vty 0 4
 login local
 transport input all
!
end
```
*(Extrait du log PuTTY `2026.11.26 11:55:21`)*

#### Explication détaillée ligne par ligne (`ap`)

| Ligne de configuration (`show running-config`) | Rôle et explication technique |
| :--- | :--- |
| `version 15.3` | Version de Cisco IOS autonome exécutée sur la borne Aironet 1142N. |
| `no service pad` | Désactive le protocole X.25 PAD inutile. |
| `service timestamps debug datetime msec`<br>`service timestamps log datetime msec` | Horodate les événements et journaux de débogage Wi-Fi. |
| `service password-encryption` | **Active le chiffrement réversible (type 7)** de tous les mots de passe et clés WPA saisis dans la configuration. |
| `hostname ap` | Définit le nom d'hôte de la borne (`ap#`). |
| `logging rate-limit console 9` | Limite le débit d'affichage des logs sur la console à 9 messages par seconde pour éviter de saturer le terminal série. |
| `enable secret 5 $1$BFEC$a.YGkACIvpE.cTrQQkIRE0` | Définit le mot de passe d'accès au mode privilégié (`enable`), haché en **MD5 (type 5)**. |
| `no aaa new-model` / `no ip source-route` / `no ip cef` | Désactive AAA, le routage source et CEF (le trafic client est traité par pontage de niveau 2 et non par routage IP). |
| `dot11 pause-time 100`<br>`dot11 syslog` | Définit le temps de pause radio à 100 ms et active la journalisation des connexions/déconnexions des stations Wi-Fi. |
| `dot11 ssid wifiA` | Crée le profil du premier réseau sans fil nommé **`wifiA`**. |
| `vlan 10` | Rattache les clients Wi-Fi authentifiés sur `wifiA` au **VLAN 10**. |
| `authentication open` | Configure l'étape d'authentification 802.11 initiale en mode ouvert avant la poignée de main WPA2 (prérequis standard WPA/WPA2). |
| `authentication key-management wpa version 2` | Impose le mécanisme de gestion de clés **WPA2**. |
| `mbssid guest-mode` | Active la diffusion publique (*broadcast*) du nom de réseau `wifiA` dans les trames balises (*beacons*) en mode multi-SSID. |
| `wpa-psk ascii 7 06041B325F47064B554544` | Définit la clé pré-partagée WPA2 (`btssio2026`), affichée ici sous forme chiffrée (type 7). |
| `dot11 ssid wifiB`<br>`vlan 20`<br>`authentication open`<br>`authentication key-management wpa version 2`<br>`mbssid guest-mode`<br>`wpa-psk ascii 7 15101F1F17232476786163` | Crée le second réseau sans fil **`wifiB`**, le rattache au **VLAN 20**, active sa diffusion `mbssid guest-mode` et impose la même clé WPA2-PSK (`btssio2026`). |
| `no ipv6 cef` | Désactive la commutation rapide IPv6. |
| `username Cisco password 7 0802455D0A16` | Crée le compte d'administration local `Cisco` avec mot de passe chiffré (type 7). |
| `bridge irb` | **Active l'IRB (*Integrated Routing and Bridging*)** : permet à la borne de ponter les trames de niveau 2 entre radio et Ethernet tout en routant le trafic IP d'administration sur l'interface virtuelle `BVI1`. |
| `interface Dot11Radio0` | Sélectionne l'interface radio Wi-Fi 2,4 GHz principale. |
| `no ip address` | L'interface radio ne porte pas d'adresse IP propre. |
| `encryption vlan 10 mode ciphers aes-ccm`<br>`encryption vlan 20 mode ciphers aes-ccm` | Active le chiffrement matériel **AES-CCM** (standard WPA2) pour les flux sans fil des VLANs 10 et 20. |
| `ssid wifiA`<br>`ssid wifiB` | Associe les deux profils SSID à l'antenne `Dot11Radio0` pour qu'elle diffuse les deux réseaux simultanément. |
| `antenna gain 0` | Définit le gain d'antenne par défaut (0 dBi). |
| `mbssid` | Active le mode **Multi-BSSID** sur l'interface radio (génère une adresse MAC BSSID virtuelle distincte pour `wifiA` et pour `wifiB`). |
| `channel least-congested 2412 2437 2462` | Sélectionne automatiquement le canal 2,4 GHz le moins encombré parmi les canaux non chevauchants **1 (2412 MHz)**, **6 (2437 MHz)** et **11 (2462 MHz)**. |
| `station-role root` | Définit la borne comme point d'accès principal (*Root AP*) desservant des clients sans fil. |
| `bridge-group 1` (+ options `subscriber-loop-control`, `spanning-disabled`, `block-unknown-source`, `no source-learning`, `no unicast-flooding`) | Rattache l'interface radio native au groupe de pontage 1 (management) avec blocage des boucles clients et des diffusions inutiles. |
| `interface Dot11Radio0.10`<br>`encapsulation dot1Q 10`<br>`bridge-group 10` (+ options anti-boucle) | Crée la sous-interface radio logique du **VLAN 10** (`wifiA`), active l'étiquetage 802.1Q VLAN 10 et la relie au **groupe de pontage 10**. |
| `interface Dot11Radio0.20`<br>`encapsulation dot1Q 20`<br>`bridge-group 20` (+ options anti-boucle) | Crée la sous-interface radio logique du **VLAN 20** (`wifiB`), active l'étiquetage 802.1Q VLAN 20 et la relie au **groupe de pontage 20**. |
| `interface Dot11Radio1`<br>`no ip address` / `shutdown` / `channel dfs` | Interface radio secondaire 5 GHz laissée désactivée (`shutdown`). |
| `interface GigabitEthernet0`<br>`no ip address` / `duplex auto` / `speed auto`<br>`bridge-group 1` | Port Ethernet physique relié au trunk PoE du `switch-L3` ; les trames **non taguées** (VLAN natif 40) sont envoyées vers le `bridge-group 1`. |
| `interface GigabitEthernet0.10`<br>`encapsulation dot1Q 10`<br>`bridge-group 10` | Sous-interface filaire interceptant les trames taguées **VLAN 10** sur le trunk et les pontant vers `Dot11Radio0.10` (`wifiA`). |
| `interface GigabitEthernet0.20`<br>`encapsulation dot1Q 20`<br>`bridge-group 20` | Sous-interface filaire interceptant les trames taguées **VLAN 20** sur le trunk et les pontant vers `Dot11Radio0.20` (`wifiB`). |
| `interface BVI1`<br>`mac-address 1cdf.0f12.ffe7`<br>`ip address 192.168.40.100 255.255.255.0` | Interface virtuelle de gestion (*Bridge-Group Virtual Interface* n°1) rattachée au `bridge-group 1` (VLAN natif 40) ; porte l'IP d'administration **`192.168.40.100/24`**. |
| `ipv6 address dhcp`<br>`ipv6 address autoconfig`<br>`ipv6 enable` | Paramètres IPv6 automatiques par défaut sur `BVI1`. |
| `ip default-gateway 192.168.40.254` | Définit la passerelle par défaut de la borne vers l'interface `Vlan40` du `switch-L3` (`192.168.40.254`). |
| `ip http server`<br>`no ip http secure-server` | Active l'interface web d'administration de la borne en HTTP (port 80) et désactive HTTPS. |
| `bridge 1 route ip` | Autorise le routage des paquets IPv4 de management sur le `bridge-group 1` (via `BVI1`). |
| `bridge 10 protocol ieee`<br>`bridge 10 route ip` | Active le pontage standard IEEE 802.1D et le support du trafic IPv4 sur le `bridge-group 10` (liaison entre `Dot11Radio0.10` et `Gi0.10`). |
| `bridge 20 protocol ieee`<br>`bridge 20 route ip` | Active le pontage standard IEEE 802.1D et le support du trafic IPv4 sur le `bridge-group 20` (liaison entre `Dot11Radio0.20` et `Gi0.20`). |
| `line con 0`<br>`line vty 0 4`<br>`login local` / `transport input all` | Active l'authentification locale (`Cisco`) sur le port console et les 5 sessions d'administration distantes (Telnet/SSH). |

---

## 6. Tests de validation et résultats

### 6.1 Attribution DHCP et routage inter-VLAN

Le poste client **`sio@R211B01`** raccordé sur le VLAN 20 récupère automatiquement par DHCP l'adresse **`192.168.20.1/24`** (avec passerelle `192.168.20.254` et DNS `8.8.8.8`). Depuis ce poste, un test `ping` vers le poste **`PCA` (`192.168.10.1`)** situé dans le VLAN 10 aboutit avec **0 % de perte de paquets** (`rtt avg = 0.436 ms`), validant le routage inter-VLAN sur `switch-L3`.

![Vérification de l'adresse IP DHCP obtenue sur le poste client](<../images/Capture d’écran du 2026-11-19 11-08-36.png>)
*Commande `ip a` sur `sio@R211B01` confirmant l'attribution dynamique de `192.168.20.1/24` sur `enp2s0`.*

![Validation du ping inter-VLAN entre 192.168.20.1 et 192.168.10.1](<../images/Capture d’écran du 2026-11-19 11-12-58.png>)
*Test `ping 192.168.10.1` réussi depuis `192.168.20.1` (0 % de perte), confirmant le routage inter-VLAN.*

### 6.2 Tableau récapitulatif de validation

| Test effectué | Source | Destination | Résultat attendu | Preuve / Statut |
| :--- | :--- | :--- | :--- | :--- |
| **Attribution IP DHCP VLAN 10** | `PCA` (`Gi1/0/1`) | `switch-L3` (`poolClientA`) | Bail `192.168.10.1/24` + DNS `8.8.8.8` | **Validé** (`ping` reçu sur `192.168.10.1`) |
| **Attribution IP DHCP VLAN 20** | `PCB` (`sio@R211B01`) | `switch-L3` (`poolClientB`) | Bail `192.168.20.1/24` + DNS `8.8.8.8` | **Validé** (`Capture d’écran du 2026-11-19 11-08-36.png`) |
| **Routage Inter-VLAN** | `192.168.20.1` (VLAN 20) | `192.168.10.1` (VLAN 10) | Ping ICMP réussi (0 % perte) | **Validé** (`Capture d’écran du 2026-11-19 11-12-58.png`) |
| **Administration borne Wi-Fi** | `switch-L3` / `PCB` | `192.168.40.100` (`ap BVI1`) | Ping et accès HTTP/Console via VLAN natif 40 | **Validé** (`Capture d’écran du 2026-11-26 11-30-40.png`) |
| **Connexion Wi-Fi multi-SSID** | Clients sans fil | SSID `wifiA` / `wifiB` | Auth WPA2-PSK (`btssio2026`) + IP VLAN 10 / 20 | **Validé** (`Capture d’écran du 2026-11-26 11-30-20.png`) |
| **Sortie Internet & NAT Overload** | Postes VLAN 10 & 20 | `8.8.8.8` (via `192.168.211.175`) | Translation PAT active sur `Routeur0` | **Validé** (Log `Routeur0`) |