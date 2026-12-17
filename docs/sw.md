# TP LAB 1 : Montage d'un réseau avec Switch L3, Routeur Cisco (NAT) et Borne Wi-Fi autonome

!!! abstract "Notes"
    * **Auteurs :** Loris R / Chloe F — Option SISR (Infrastructure et Réseaux)
    * **Date de réalisation :** 19 et 26 novembre 2026 (Salle R211 — Poste `sio@R211B01`)
    * **Groupe :** Groupe 5 (IP WAN attribuée sur `Routeur0 Gi0/1` : `192.168.211.175/24`)
    * **Équipements matériels :**
        * **Switch L3 PoE+ :** Cisco Catalyst `WS-C3850-24P` (IOS XE 15.2) — `switch-L3`
        * **Routeur d'accès :** Cisco `2901/K9` (IOS 15.1) — `Routeur0`
        * **Borne Wi-Fi autonome :** Cisco Aironet `AIR-LAP1142N-E-K9` (IOS 15.3 autonome, alimentée en PoE) — `ap`
    * **Prérequis logiciels & pilote console (Ubuntu) :** PuTTY, mémento Cisco et pilote USB-Série Prolific `pl2303`

---

## I. Présentation du réseau à monter et de ses fonctionnalités

### 1.1 Fonctionnalités attendues de l'infrastructure

Ce TP consiste à déployer et interconnecter sur matériel réel un réseau d'entreprise segmenté offrant les fonctionnalités suivantes :

* **Segmentation réseau en 4 VLANs distincts :**
    * **VLAN 10 (`A`)** : clients filaires (`PCA`) et sans fil (`wifiA`) sur `192.168.10.0/24`.
    * **VLAN 20 (`B`)** : clients filaires (`PCB`) et sans fil (`wifiB`) sur `192.168.20.0/24`.
    * **VLAN 30 (`C`)** : réseau de transit / interconnexion entre `switch-L3` et `Routeur0` sur `192.168.30.0/24`.
    * **VLAN 40 (`D`)** : réseau dédié à l'administration (*management*) de la borne Wi-Fi sur `192.168.40.0/24`.
* **Routage inter-VLAN sur le switch de niveau 3 (`switch-L3`) :** activation de `ip routing` et création d'interfaces virtuelles SVI (`Vlan10` à `Vlan40`) portant chacune la **plus haute adresse IP utilisable** (`.254`) de son sous-réseau.
* **Attribution IP automatique (serveur DHCP) :** distribution dynamique des adresses IP, passerelles par défaut et du serveur DNS **`8.8.8.8`** (Google) depuis `switch-L3`, sans modifier la configuration IP des postes `PCA` et `PCB` (laissés en DHCP).
* **Accès Internet et traduction d'adresses (NAT/PAT Overload) :** `Routeur0` assure le routage vers le routeur du lycée (`Router1` en `192.168.211.254`) et masque l'ensemble des réseaux internes derrière l'unique IP WAN du **Groupe 5** (`192.168.211.175/24`).
* **Accès sans fil multi-SSID sécurisé sur une borne unique :** la borne Cisco `AIR-LAP1142N-E-K9`, alimentée en **PoE** par le port `Gi1/0/4` (configuré en *Trunk 802.1Q* avec **VLAN 40 natif**), diffuse deux SSID distincts en **WPA2-PSK / AES-CCM** (`wifiA` → VLAN 10, `wifiB` → VLAN 20) grâce au mode `mbssid` et au pontage IRB (`bridge-group 10` et `bridge-group 20`). Un client Wi-Fi bénéficie ainsi du même VLAN et du même pool DHCP que les clients filaires équivalents.

### 1.2 Schéma logique complet de la topologie

Le schéma ci-dessous reflète fidèlement les configurations réelles sauvegardées dans les annexes (`SwitchL3.log`, `Routeur.log` et `Wifi.log`) :

```mermaid
graph TD
    Internet((Internet)) --- R1[Router1 - Lycée<br/>192.168.211.254/24]
    R1 -.-|Réseau Lycée 192.168.211.0/24<br/>Prise murale brassée| R0[Routeur0 - Cisco 2901/K9<br/>Gi0/1: 192.168.211.175/24 - NAT Outside<br/>Gi0/0: 192.168.30.253/24 - NAT Inside<br/>GW défaut: 192.168.211.254]
    R0 ---|Gi0/0 ↔ Gi1/0/3<br/>Access VLAN 30 - 192.168.30.0/24| SW[switch-L3 - Cisco WS-C3850-24P PoE+<br/>ip routing + DHCP DNS: 8.8.8.8<br/>Vlan10: 192.168.10.254/24<br/>Vlan20: 192.168.20.254/24<br/>Vlan30: 192.168.30.254/24<br/>Vlan40: 192.168.40.254/24<br/>GW défaut: 192.168.30.253]
    SW ---|Gi1/0/1 - Access VLAN 10<br/>poolClientA| PCA[PCA - Filaire DHCP<br/>192.168.10.1/24<br/>GW: 192.168.10.254]
    SW ---|Gi1/0/2 - Access VLAN 20<br/>poolClientB| PCB[PCB - Filaire DHCP<br/>192.168.20.1/24 - sio@R211B01<br/>GW: 192.168.20.254]
    SW ===|Gi1/0/4 - Trunk 802.1Q + PoE<br/>Allowed: 10,20,30 - Native: VLAN 40<br/>↔ ap Gi0| AP[ap - Cisco AIR-LAP1142N-E-K9<br/>BVI1: 192.168.40.100/24 - bridge-group 1<br/>GW défaut: 192.168.40.254<br/>Gi0.10 ↔ Dot11Radio0.10 - bridge-group 10<br/>Gi0.20 ↔ Dot11Radio0.20 - bridge-group 20]
    AP -.-|Dot11Radio0.10 - Tag 10<br/>SSID: wifiA - WPA2 AES-CCM| STA1[Client Wi-Fi A<br/>VLAN 10 - DHCP poolClientA]
    AP -.-|Dot11Radio0.20 - Tag 20<br/>SSID: wifiB - WPA2 AES-CCM| STA2[Client Wi-Fi B<br/>VLAN 20 - DHCP poolClientB]
```

### 1.3 Plan d'adressage IP et affectation des interfaces

| VLAN | Nom | Sous-réseau | Passerelle (`.254`) | IP statiques / DHCP (DNS : `8.8.8.8`) | Interfaces / Liaisons |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `A` | `192.168.10.0/24` | `192.168.10.254` (`Vlan10`) | Pool `poolClientA` (`192.168.10.1`…) | `Gi1/0/1` (`PCA`), `ap Gi0.10` ↔ `Dot11Radio0.10` (`wifiA`) |
| **VLAN 20** | `B` | `192.168.20.0/24` | `192.168.20.254` (`Vlan20`) | Pool `poolClientB` (`192.168.20.1`…) | `Gi1/0/2` (`PCB`), `ap Gi0.20` ↔ `Dot11Radio0.20` (`wifiB`) |
| **VLAN 30** | `C` | `192.168.30.0/24` | `192.168.30.254` (`Vlan30`) | Statique : `192.168.30.253` (`Routeur0 Gi0/0`) | `Gi1/0/3` (`access`) ↔ `Routeur0 Gi0/0` |
| **VLAN 40** | `D` | `192.168.40.0/24` | `192.168.40.254` (`Vlan40`) | Statique : `192.168.40.100` (`ap BVI1`, exclue) ; Pool `PoolClientD` | `Gi1/0/4` (`trunk`, `native vlan 40`) ↔ `ap Gi0` |
| **WAN Lycée** | Externe | `192.168.211.0/24` | `192.168.211.254` (`Router1`) | Statique : `192.168.211.175` (Groupe 5) | `Routeur0 Gi0/1` ↔ Prise murale brassée |

### 1.4 Photos du montage physique

Le commutateur noir **Cisco Catalyst 3850-24P** est posé sur le routeur gris **Cisco 2901** ; la borne blanche **Cisco AIR-LAP1142N-E-K9** repose au-dessus et est alimentée directement en **PoE** par son câble Ethernet blanc relié au commutateur. Les liaisons Ethernet de la maquette partent à l'arrière vers les postes et la prise murale de la salle.

![Vue d'ensemble du banc de test : switch Cisco 3850, routeur 2901 et borne AIR-LAP1142N](<../images/IMG_20261127_101939.jpg>)
*Assemblage physique de la maquette : borne Wi-Fi blanche `AIR-LAP1142N-E-K9` posée sur le switch L3 noir `WS-C3850-24P`, lui-même empilé sur le routeur gris `Cisco 2901`. À droite, le poste d'administration affiche l'interface web Proxmox de la salle.*

![Vue élargie de la maquette et du poste de contrôle](<../images/IMG_20261127_101959.jpg>)
*Seconde vue d'ensemble du banc de test montrant le câblage arrière, le câble Ethernet blanc (liaison Trunk PoE vers la borne) et le câble réseau vert débranché au premier plan.*

### 1.5 Accès console série sous Ubuntu (prérequis commun)

Avant de configurer les équipements, le pilote de l'adaptateur USB-Série Prolific (`pl2303`) est chargé puis vérifié sous Ubuntu, et une session série PuTTY est ouverte sur **`/dev/ttyUSB0` à 9600 bauds** (8 bits de données, 1 bit d'arrêt, aucune parité) :

```bash
# Charger le pilote du câble console USB-Série PL2303
sudo modprobe pl2303
# Vérifier que le module est bien chargé dans le noyau
lsmod | grep pl2303
# Lancer PuTTY avec les droits d'accès au port série /dev/ttyUSB0
sudo putty
```

![Paramétrage série de PuTTY sur /dev/ttyUSB0 à 9600 bauds](<../images/Capture d’écran du 2026-11-19 09-55-25.png>)
*Sélection du mode Serial sur `/dev/ttyUSB0` avec une vitesse de `9600` bauds.*

![Ouverture du terminal série PuTTY](<../images/Capture d’écran du 2026-11-19 09-55-45.png>)
*Fenêtre console PuTTY ouverte et prête à communiquer avec l'équipement Cisco.*

---

## II. Configuration du Switch L3 (`switch-L3`)

### II-A. Remise à zéro du switch

Pour repartir d'une configuration vierge avant le TP, la procédure complète de remise à zéro d'un commutateur Cisco Catalyst consiste à effacer le fichier de démarrage en NVRAM (`write erase` ou `erase nvram:`), à supprimer la base de données des VLANs stockée en mémoire flash (`delete vlan.dat`), puis à redémarrer sans sauvegarder :

```cisco
Switch_L3> enable
Switch_L3# write erase               ! Efface startup-config de la NVRAM (équivalent de erase nvram:)
Switch_L3# delete vlan.dat           ! Supprime la base de données VLAN (flash:vlan.dat), non effacée par write erase
Switch_L3# reload                    ! Redémarre le commutateur
! → À la question "System configuration has been modified. Save? [yes/no]:" → répondre "no"
! → Au redémarrage, à "Would you like to enter the initial configuration dialog? [yes/no]:" → répondre "no"
! → À "Would you like to terminate autoinstall? [yes]:" → valider avec Entrée ("yes")
```

![Effacement de la NVRAM avec write erase](<../images/Capture d’écran du 2026-11-19 09-56-49.png>)
*Exécution de `write erase` sur `Switch_L3` pour supprimer le fichier `startup-config` de la NVRAM.*

![Redémarrage du switch L3 avec reload](<../images/Capture d’écran du 2026-11-19 09-57-43.png>)
*Exécution de `reload` déclenchant le redémarrage matériel du stack Catalyst 3850.*

![Invite du System Configuration Dialog au démarrage](<../images/Capture d’écran du 2026-11-19 10-17-53.png>)
*Démarrage terminé sur `WS-C3850-24P` avec apparition du dialogue de configuration initiale.*

![Affichage des paramètres du dialogue initial](<../images/Capture d’écran du 2026-11-19 10-18-05.png>)
*Affichage du dialogue de configuration initiale avant son interruption.*

![Refus du dialogue initial et définition du nom d'hôte](<../images/Capture d’écran du 2026-11-19 10-28-38.png>)
*Réponse `no` à l'assistant initial et passage en CLI pour renommer l'équipement (`hostname switch-L3`).*

!!! note "Note de traçabilité & procédure de secours (sans mot de passe)"
    Les captures ci-dessus documentent `write erase` et `reload`. En complément, `delete vlan.dat` est indispensable sur un commutateur Cisco si des VLANs existaient déjà (car ils sont stockés dans `flash:vlan.dat`). En cas de verrouillage par mot de passe au démarrage, il faut maintenir le bouton **MODE** ~12 s après mise sous tension jusqu'au passage de la DEL *Status* à l'orange, puis saisir dans le *Boot Loader* (`Switch:`) : `SWITCH_IGNORE_STARTUP_CFG=1`, `SWITCH_DISABLE_PASSWORD_RECOVERY=0`, `BOOT=flash:packages.conf` puis `boot`.

### II-B. Configuration de la partie Switching (2 phases)

#### Phase 1 : Création des VLANs

Les 4 VLANs du plan d'adressage sont créés et nommés (`A`, `B`, `C`, `D`) :

```cisco
switch-L3> enable
switch-L3# configure terminal
switch-L3(config)# hostname switch-L3   ! Renomme le commutateur pour l'identifier facilement

vlan 10                                 ! Crée le VLAN 10 (clients filaires A et SSID wifiA)
 name A
vlan 20                                 ! Crée le VLAN 20 (clients filaires B et SSID wifiB)
 name B
vlan 30                                 ! Crée le VLAN 30 (interconnexion L3 vers Routeur0)
 name C
vlan 40                                 ! Crée le VLAN 40 (management de la borne Wi-Fi)
 name D
exit
```

![Création des VLANs 10, 20 et 30](<../images/Capture d’écran du 2026-11-19 10-34-13.png>)
*Création des VLANs `10` (`A`), `20` (`B`) et `30` (`C`) lors de la première séance.*

![Création du VLAN 40 et de sa passerelle SVI](<../images/Capture d’écran du 2026-11-26 11-37-52.png>)
*Ajout du `vlan 40` (`name D`) lors de la seconde séance (avec la configuration de `interface Vlan40`).*

#### Phase 2 : Configuration VLAN des ports physiques (`access` et `trunk`)

Les ports reliés à un seul équipement terminal (`PCA`, `PCB`, `Routeur0`) sont configurés en mode **`access`** (trames non taguées), tandis que le port `Gi1/0/4` relié à la borne Wi-Fi multi-SSID est configuré en mode **`trunk` 802.1Q** avec le **VLAN 40 natif** :

```cisco
! --- Ports en mode Access ---
interface GigabitEthernet1/0/1
 switchport mode access                 ! Port d'extrémité (un seul VLAN, sans balise 802.1Q)
 switchport access vlan 10              ! Affecte le poste PCA au VLAN 10

interface GigabitEthernet1/0/2
 switchport mode access                 ! Port d'extrémité
 switchport access vlan 20              ! Affecte le poste PCB au VLAN 20

interface GigabitEthernet1/0/3
 switchport mode access                 ! Liaison dédiée au routeur d'accès Routeur0 (Gi0/0)
 switchport access vlan 30              ! Place l'interconnexion switch ↔ routeur dans le VLAN 30

! --- Port en mode Trunk 802.1Q (vers borne Wi-Fi PoE) ---
interface GigabitEthernet1/0/4
 switchport mode trunk                  ! Active le multiplexage 802.1Q (transport multi-VLAN)
 switchport trunk native vlan 40        ! Le trafic non tagué (management borne BVI1) appartient au VLAN 40
 switchport trunk allowed vlan 10,20,30 ! Autorise les trames taguées des VLANs 10, 20 et 30
exit
```

![Configuration des ports access Gi1/0/1 à Gi1/0/3 et ip routing](<../images/Capture d’écran du 2026-11-19 10-40-22.png>)
*Passage de `Gi1/0/1` (VLAN 10), `Gi1/0/2` (VLAN 20) et `Gi1/0/3` (VLAN 30) en mode `access` et activation de `ip routing`.*

!!! tip "Point de vigilance sur le trunk `Gi1/0/4`"
    La configuration réelle relevée sur le commutateur (`SwitchL3.log`) contient `switchport trunk allowed vlan 10,20,30`. Par bonne pratique, il est recommandé d'ajouter explicitement le VLAN natif dans la liste (`switchport trunk allowed vlan 10,20,30,40`) afin d'éviter tout filtrage du trafic natif selon la version d'IOS.

### II-C. Configuration de la partie Routing (2 phases)

#### Phase 1 : Configuration IP des interfaces virtuelles (SVI)

Chaque VLAN reçoit une interface virtuelle **SVI** (*Switched Virtual Interface*) portant la **plus haute adresse IP utilisable** de son sous-réseau (`.254/24`). L'interface `Vlan1` par défaut reste désactivée (`shutdown`) par sécurité :

```cisco
interface Vlan1
 no ip address                          ! Retire toute IP sur le VLAN par défaut
 shutdown                               ! Désactive administrativement Vlan1

interface Vlan10
 ip address 192.168.10.254 255.255.255.0 ! Passerelle des clients du VLAN 10 (PCA + wifiA)

interface Vlan20
 ip address 192.168.20.254 255.255.255.0 ! Passerelle des clients du VLAN 20 (PCB + wifiB)

interface Vlan30
 ip address 192.168.30.254 255.255.255.0 ! Interface L3 du switch côté interconnexion avec Routeur0

interface Vlan40
 ip address 192.168.40.254 255.255.255.0 ! Passerelle de management de la borne Wi-Fi (BVI1)
exit
```

![Attribution de 192.168.10.254/24 sur interface Vlan10](<../images/Capture d’écran du 2026-11-19 10-43-06.png>)
*Configuration de l'adresse passerelle `192.168.10.254/24` sur `interface Vlan10`.*

*(Remarque sur la capture `2026-11-26 11-37-52.png`[cite: 87] : l'erreur `Bad mask /24 for address 192.168.40.0` est normale lorsqu'on saisit l'adresse de réseau `.0` au lieu d'une adresse d'hôte utilisable ; la saisie de `.254` a ensuite été acceptée.)*

#### Phase 2 : Activation du routage inter-VLAN et route par défaut

Deux commandes assurent le routage complet sur `switch-L3` : l'activation du moteur de routage L3 interne (qui ajoute automatiquement les 4 sous-réseaux directement connectés à la table de routage) et la route statique par défaut vers `Routeur0` pour atteindre Internet :

```cisco
ip routing                                    ! Active le routage IPv4 inter-VLAN entre Vlan10, 20, 30 et 40
ip route 0.0.0.0 0.0.0.0 192.168.30.253       ! Route par défaut : envoie tout trafic externe vers Routeur0 (Gi0/0)
```

Sans la commande `ip route 0.0.0.0 0.0.0.0 192.168.30.253`, les VLANs 10, 20 et 40 communiquent entre eux localement mais ne peuvent pas sortir vers Internet via `Routeur0`.

### II-D. Configuration du serveur DHCP

Le commutateur `switch-L3` joue le rôle de serveur DHCP pour les **3 pools** clients (`VLAN 10`, `VLAN 20` et `VLAN 40`), en distribuant la passerelle `.254` et le serveur DNS **`8.8.8.8`**. Aucun pool n'est créé pour le **VLAN 30**, car il s'agit d'un lien d'interconnexion adressé en statique (`192.168.30.253` / `.254`).

```cisco
! --- Exclusions d'adresses (non distribuables par DHCP) ---
ip dhcp excluded-address 192.168.40.100  ! Protège l'IP statique de la borne Wi-Fi (ap BVI1)
ip dhcp excluded-address 192.168.40.254  ! Protège l'IP de la passerelle Vlan40

! --- Pool DHCP du VLAN 10 (PCA et clients wifiA) ---
ip dhcp pool poolClientA
 network 192.168.10.0 255.255.255.0      ! Plage IP distribuée aux clients du VLAN 10
 default-router 192.168.10.254           ! Passerelle par défaut (SVI Vlan10)
 dns-server 8.8.8.8                      ! Serveur DNS public Google

! --- Pool DHCP du VLAN 20 (PCB et clients wifiB) ---
ip dhcp pool poolClientB
 network 192.168.20.0 255.255.255.0      ! Plage IP distribuée aux clients du VLAN 20
 default-router 192.168.20.254           ! Passerelle par défaut (SVI Vlan20)
 dns-server 8.8.8.8                      ! Serveur DNS public Google

! --- Pool DHCP du VLAN 40 (management Wi-Fi) ---
ip dhcp pool PoolClientD
 network 192.168.40.0 255.255.255.0      ! Plage IP distribuée sur le VLAN 40
 default-router 192.168.40.254           ! Passerelle par défaut (SVI Vlan40)
 dns-server 8.8.8.8                      ! Serveur DNS public Google
exit

! --- Sauvegarde en NVRAM ---
copy running-config startup-config       ! Persiste la configuration après redémarrage
```

| Nom du pool | VLAN cible | Réseau / Masque | Passerelle (`default-router`) | DNS | Adresses exclues |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `poolClientA` | VLAN 10 (`A`) | `192.168.10.0/24` | `192.168.10.254` | `8.8.8.8` | Aucune configurée *(recommandé : `.254`)* |
| `poolClientB` | VLAN 20 (`B`) | `192.168.20.0/24` | `192.168.20.254` | `8.8.8.8` | Aucune configurée *(recommandé : `.254`)* |
| `PoolClientD` | VLAN 40 (`D`) | `192.168.40.0/24` | `192.168.40.254` | `8.8.8.8` | `192.168.40.100`, `192.168.40.254` |

![Vérification des SVI et création des pools poolClientA et poolClientB](<../images/Capture d’écran du 2026-11-19 10-57-46.png>)
*Vérification des interfaces `Vlan10`, `Vlan20`, `Vlan30` et création des étendues DHCP `poolClientA` et `poolClientB`.*

![Ajout de dns-server 8.8.8.8 et sauvegarde copy run start](<../images/Capture d’écran du 2026-11-19 11-01-56.png>)
*Ajout du serveur DNS `8.8.8.8` sur `poolClientB` et `poolClientA`, puis sauvegarde en NVRAM.*

![Exclusions IP, création de PoolClientD et sauvegarde](<../images/Capture d’écran du 2026-11-26 11-45-38.png>)
*Exclusion de `192.168.40.100` et `.254`, création de `PoolClientD`, ajout d'une ACL 1 inutilisée sur le switch (trace résiduelle de la saisie NAT) et sauvegarde `copy run start`.*

---

## III. Configuration du Routeur Cisco (`Routeur0`)

### III-A. Remise à zéro du routeur

Avant de configurer le routeur Cisco `2901/K9`, la configuration enregistrée est effacée en NVRAM puis le routeur est redémarré à blanc. Contrairement au commutateur L3, un routeur ne stocke pas de base VLAN L2 (`vlan.dat`) : la commande `write erase` suffit donc.

```cisco
Router> enable
Router# write erase                  ! Efface le fichier startup-config de la NVRAM (pas de vlan.dat sur un routeur)
Router# reload                       ! Redémarre le routeur
! → À "System configuration has been modified. Save? [yes/no]:" → répondre "no"
! → Au redémarrage, à "Would you like to enter the initial configuration dialog? [yes/no]:" → répondre "no"
! → Puis renommer l'équipement : configure terminal → hostname Routeur0
```

!!! warning "Traçabilité des captures"
    Aucune capture d'écran de la séquence `write erase` / `reload` du routeur `Routeur0` n'a été archivée dans le lot de captures du TP ; l'état final actif du routeur est vérifié dans le log brut **`Routeur.log`** (voir **Annexe 2**).

### III-B. Phase 1 : Configuration IP des interfaces

Sur un routeur Cisco, les interfaces Ethernet sont **administrativement éteintes (`shutdown`) par défaut** : la commande `no shutdown` est indispensable lors de leur mise en service.

```cisco
Routeur0> enable
Routeur0# configure terminal
Routeur0(config)# hostname Routeur0

! --- Interface interne LAN (reliée à switch-L3 Gi1/0/3, VLAN 30) ---
interface GigabitEthernet0/0
 ip address 192.168.30.253 255.255.255.0  ! IP statique dans le VLAN 30 d'interconnexion
 duplex auto                              ! Négociation automatique du mode duplex
 speed auto                               ! Négociation automatique du débit (1 Gbit/s)
 no shutdown                              ! Active physiquement l'interface

! --- Interface externe WAN (reliée à la prise murale brassée du lycée) ---
interface GigabitEthernet0/1
 ip address 192.168.211.175 255.255.255.0 ! IP WAN statique attribuée au Groupe 5
 duplex auto
 speed auto
 no shutdown                              ! Active physiquement l'interface
exit
```

### III-C. Phase 2 : Routage statique

Le routeur doit connaître deux directions : comment **sortir vers Internet** (route par défaut vers le routeur du lycée `Router1`) et comment **retourner vers les VLANs internes** situés derrière `switch-L3`. Le réseau `192.168.30.0/24` n'a pas besoin de route statique car il est **directement connecté** à `Gi0/0`.

```cisco
! --- Route par défaut vers Internet (passerelle du lycée : Router1) ---
ip route 0.0.0.0 0.0.0.0 192.168.211.254

! --- Routes statiques de retour vers les sous-réseaux internes derrière switch-L3 ---
ip route 192.168.10.0 255.255.255.0 192.168.30.254  ! VLAN 10 accessible via switch-L3 Vlan30
ip route 192.168.20.0 255.255.255.0 192.168.30.254  ! VLAN 20 accessible via switch-L3 Vlan30
```

!!! info "Extension optionnelle au VLAN 40 (management Wi-Fi)"
    Dans le log actuel (`Routeur.log`), le VLAN 40 (`192.168.40.0/24`) ne possède pas de route de retour ni d'entrée dans l'ACL NAT : la borne `192.168.40.100` est joignable depuis le LAN interne mais n'accède pas à Internet. Pour lui donner accès (ex. NTP), ajouter `ip route 192.168.40.0 255.255.255.0 192.168.30.254` et `access-list 1 permit 192.168.40.0 0.0.0.255`.

### III-D. Phase 3 : Configuration du NAT dynamique (PAT / *Overload*)

La mise en place du NAT dynamique *Overload* (appelé **PAT**, *Port Address Translation*) repose sur **3 étapes obligatoires** :

```cisco
! --- Étape 1 : Déclarer le sens des interfaces (côté privé / côté public) ---
interface GigabitEthernet0/0
 ip nat inside                                      ! Trafic entrant venant du LAN privé (VLANs 10, 20, 30)
interface GigabitEthernet0/1
 ip nat outside                                     ! Trafic sortant vers le réseau externe / Internet

! --- Étape 2 : Définir les réseaux privés autorisés à être traduits (masque générique / wildcard) ---
access-list 1 permit 192.168.10.0 0.0.0.255         ! Autorise 192.168.10.0/24 (wildcard inverse de /24)
access-list 1 permit 192.168.20.0 0.0.0.255         ! Autorise 192.168.20.0/24
access-list 1 permit 192.168.30.0 0.0.0.255         ! Autorise 192.168.30.0/24

! --- Étape 3 : Lier l'ACL à l'adresse publique/WAN de sortie en mode Overload (PAT) ---
ip nat inside source list 1 interface GigabitEthernet0/1 overload
! • inside source list 1       : traduit l'IP source des paquets correspondant à l'ACL 1
! • interface GigabitEthernet0/1 : remplace l'IP source par l'IP de Gi0/1 (192.168.211.175)
! • overload                   : active le PAT (multiplexage par numéro de port TCP/UDP)

! --- Sauvegarde en NVRAM ---
end
Routeur0# copy running-config startup-config
```

*(À noter : `ip virtual-reassembly in` est ajouté automatiquement par IOS sur les interfaces `nat inside/outside` pour réassembler les paquets IP fragmentés entrants avant inspection des ports TCP/UDP.)*

---

## IV. Configuration de la Borne Wi-Fi autonome (`ap`)

### IV-A. Remise à zéro de la borne (`AIR-LAP1142N-E-K9`)

La borne étant alimentée exclusivement en **PoE** (sans bloc secteur dédié), la réinitialisation matérielle s'effectue via le bouton **MODE** en suivant la procédure Cisco :

1. **Débrancher** le câble réseau PoE de la borne (si elle est déjà branchée sur le switch).
2. **Raccorder** le câble console entre la borne et le PC d'administration, puis ouvrir la session série PuTTY (`/dev/ttyUSB0`, 9600 bauds).
3. **Maintenir le bouton `MODE` enfoncé** tout en rebranchant le câble PoE sur un port PoE du commutateur `switch-L3`.
4. **Maintenir `MODE` enfoncé** jusqu'à ce que la DEL d'état devienne **orange** (~20 secondes), puis relâcher le bouton.
5. **Effectuer un cycle d'alimentation** (débrancher puis rebrancher le câble PoE) pour terminer le redémarrage de la borne en configuration d'usine.
6. **Se connecter via PuTTY** avec les identifiants par défaut **`Cisco`** / **`Cisco`** (sensibles à la casse, `C` majuscule). L'adresse IP d'usine est **`10.0.0.1`** (ou une IP obtenue automatiquement si un serveur DHCP répond sur le port).

### IV-B. Phase 1 : Configuration IP de l'interface virtuelle `BVI1`

Sur une borne Cisco IOS autonome fonctionnant en mode pontage (*Integrated Routing and Bridging*, **`bridge irb`**), l'interface physique `GigabitEthernet0` ne porte **pas d'adresse IP** : elle transfère les trames non taguées (VLAN natif 40) vers le **`bridge-group 1`**. C'est l'interface virtuelle **`BVI1`** (*Bridge-Group Virtual Interface n°1*) qui porte l'adresse IP d'administration **`192.168.40.100/24`** :

```cisco
ap> enable
ap# configure terminal
ap(config)# hostname ap
ap(config)# bridge irb                              ! Active le pontage et le routage intégrés (indispensable pour BVI1)

interface BVI1                                      ! Interface virtuelle de management rattachée au bridge-group 1
 ip address 192.168.40.100 255.255.255.0            ! IP d'administration imposée dans le VLAN 40 (exclue du DHCP)
 no shutdown

ip default-gateway 192.168.40.254                   ! Passerelle par défaut vers switch-L3 (interface Vlan40)
bridge 1 route ip                                   ! Autorise le trafic IPv4 de management sur le bridge-group 1
```

![Vérification de l'interface BVI1 et de la passerelle par défaut](<../images/Capture d’écran du 2026-11-26 11-30-40.png>)
*Vérification dans `show running-config` de `interface BVI1` (`192.168.40.100/24`) et `ip default-gateway 192.168.40.254`.*

### IV-C. Phase 2 : Configuration des SSID et de l'interface radio (2,4 GHz / 5 GHz)

#### 1. Création et sécurisation des profils SSID (`wifiA` et `wifiB`)

Chaque SSID est associé à son VLAN dédié, sécurisé en **WPA2-PSK** (clé partagée **`btssio2026`**, 8 caractères minimum exigés par IOS), et diffusé publiquement en mode multi-SSID (`mbssid guest-mode`) :

```cisco
dot11 ssid wifiA
 vlan 10                                            ! Associe le SSID wifiA au VLAN 10
 authentication open                                ! Authentification 802.11 initiale (prérequis WPA/WPA2)
 authentication key-management wpa version 2        ! Impose WPA2
 mbssid guest-mode                                  ! Diffuse le nom du réseau (beacon) en mode multi-SSID
 wpa-psk ascii btssio2026                           ! Clé WPA2-PSK (chiffrée en type 7 par service password-encryption)

dot11 ssid wifiB
 vlan 20                                            ! Associe le SSID wifiB au VLAN 20
 authentication open
 authentication key-management wpa version 2
 mbssid guest-mode
 wpa-psk ascii btssio2026
exit
```

![Création du SSID wifiB avec erreurs de longueur de clé WPA2 puis validation](<../images/Capture d’écran du 2026-11-26 11-23-05.png>)
*Configuration de `dot11 ssid wifiB` (VLAN 20, WPA2, `mbssid guest-mode`). Les premiers essais `sping` / `spring` ont été rejetés (`Invalid key length, expecting 8 to 63 characters`) avant la saisie de `btssio2026`.*

![Ajout de la clé WPA2-PSK btssio2026 sur wifiA](<../images/Capture d’écran du 2026-11-26 11-29-41.png>)
*Définition de la clé `btssio2026` sur `dot11 ssid wifiA` après la configuration du `bridge-group 20` et sauvegarde `do copy run start`.*

#### 2. Configuration de l'interface radio 2,4 GHz (`Dot11Radio0`) et état du 5 GHz (`Dot11Radio1`)

Le chiffrement matériel **AES-CCM** est activé **par VLAN** sur l'antenne 2,4 GHz, les deux SSID y sont rattachés, le mode **`mbssid`** génère une adresse MAC BSSID virtuelle par réseau, et le canal est sélectionné automatiquement parmi les **3 canaux 2,4 GHz non chevauchants** (`1`, `6` et `11`, automatiquement traduits en fréquences `2412`, `2437` et `2462` MHz dans la *running-config*). L'interface 5 GHz **`Dot11Radio1`** est volontairement laissée **`shutdown`** car le TP ne déploie les SSID que sur la bande 2,4 GHz.

```cisco
interface Dot11Radio0                               ! Interface radio 2,4 GHz
 no ip address
 mbssid                                             ! Active le mode Multi-BSSID (plusieurs SSID simultanés)
 encryption vlan 10 mode ciphers aes-ccm            ! Chiffrement AES-CCM (WPA2) pour le trafic du VLAN 10
 encryption vlan 20 mode ciphers aes-ccm            ! Chiffrement AES-CCM (WPA2) pour le trafic du VLAN 20
 ssid wifiA                                         ! Attache le profil wifiA à la radio 2,4 GHz
 ssid wifiB                                         ! Attache le profil wifiB à la radio 2,4 GHz
 channel least-congested 1 6 11                     ! Auto-sélection du canal le moins encombré (2412/2437/2462 MHz)
 station-role root                                  ! Rôle point d'accès principal (Root AP)
 no shutdown                                        ! Active l'émission radio

interface Dot11Radio1                               ! Interface radio 5 GHz (non utilisée dans ce TP)
 shutdown
```

![Activation de mbssid et chiffrement AES-CCM VLAN 10 sur Dot11Radio0](<../images/Capture d’écran du 2026-11-26 11-09-35.png>)
*Réglage de `mbssid` et `encryption vlan 10 mode cipher aes-ccm` sur `Dot11Radio0` (après une erreur de longueur de clé `sping` et une faute de frappe `dot11tradio0`).*

![Association de wifiA, sélection du canal et démarrage radio](<../images/Capture d’écran du 2026-11-26 11-10-22.png>)
*Association de `ssid wifiA`, canal `least-congested 1 6 11` et `no shutdown`. Le message `%DOT11-4-NO_MBSSID_VLAN` indique simplement que la radio attend la création des sous-interfaces dot1Q associées aux VLANs avant de démarrer.*

![Affichage des SSID wifiA et wifiB dans la running-config](<../images/Capture d’écran du 2026-11-26 11-30-20.png>)
*Vérification des blocs `dot11 ssid wifiA` et `dot11 ssid wifiB` (clés chiffrées en type 7) et du compte `Cisco`.*

![Affichage de bridge irb et Dot11Radio0 dans la running-config](<../images/Capture d’écran du 2026-11-26 11-30-26.png>)
*Vérification de `bridge irb` et des paramètres finaux de `Dot11Radio0` (`2412 2437 2462` MHz).*

![Affichage de Dot11Radio1 shutdown et GigabitEthernet0](<../images/Capture d’écran du 2026-11-26 11-30-36.png>)
*Vérification de l'interface 5 GHz `Dot11Radio1` (`shutdown`) et de l'interface Ethernet parente `GigabitEthernet0`.*

### IV-D. Phase 3 : Configuration des groupes d'interfaces pontées (`bridge-group`)

C'est cette étape qui assure l'étanchéité de niveau 2 entre les deux réseaux Wi-Fi : chaque **sous-interface radio (`Dot11Radio0.X`)** est reliée à la **sous-interface Ethernet (`GigabitEthernet0.X`)** correspondante via un **`bridge-group` unique** portant la même **encapsulation 802.1Q**. Le trafic de management (non tagué) passe par les interfaces mères dans le **`bridge-group 1`**.

```mermaid
graph LR
    subgraph Radio["Côté Sans Fil (Dot11Radio0)"]
        R10[Dot11Radio0.10<br/>SSID wifiA - Tag 10]
        R20[Dot11Radio0.20<br/>SSID wifiB - Tag 20]
    end
    subgraph Ponts["Pontage interne IOS (bridge irb)"]
        BG10((bridge-group 10))
        BG20((bridge-group 20))
        BG1((bridge-group 1<br/>↔ BVI1: 192.168.40.100))
    end
    subgraph Eth["Côté Trunk Ethernet (GigabitEthernet0)"]
        E10[Gi0.10<br/>encapsulation dot1Q 10]
        E20[Gi0.20<br/>encapsulation dot1Q 20]
        E0[Gi0 natif<br/>non tagué → VLAN 40]
    end
    R10 --- BG10 --- E10
    R20 --- BG20 --- E20
    BG1 --- E0
```

```cisco
! --- Activation globale des protocoles de pontage et support IP par groupe ---
bridge 1 route ip                                   ! Routage IP management (BVI1 sur VLAN natif 40)
bridge 10 protocol ieee                             ! Protocole de pontage IEEE 802.1D sur bridge-group 10
bridge 10 route ip                                  ! Active le transport IPv4 sur bridge-group 10
bridge 20 protocol ieee                             ! Protocole de pontage IEEE 802.1D sur bridge-group 20
bridge 20 route ip                                  ! Active le transport IPv4 sur bridge-group 20

! --- Groupe de pontage 10 : VLAN 10 (wifiA) ---
interface Dot11Radio0.10
 encapsulation dot1Q 10                             ! Associe la sous-interface radio au tag VLAN 10
 bridge-group 10                                    ! Relie au groupe de pontage 10

interface GigabitEthernet0.10
 encapsulation dot1Q 10                             ! Associe la sous-interface Ethernet au tag VLAN 10
 bridge-group 10                                    ! Relie au groupe de pontage 10 (pont direct vers wifiA)

! --- Groupe de pontage 20 : VLAN 20 (wifiB) ---
interface Dot11Radio0.20
 encapsulation dot1Q 20                             ! Associe la sous-interface radio au tag VLAN 20
 bridge-group 20                                    ! Relie au groupe de pontage 20

interface GigabitEthernet0.20
 encapsulation dot1Q 20                             ! Associe la sous-interface Ethernet au tag VLAN 20
 bridge-group 20                                    ! Relie au groupe de pontage 20 (pont direct vers wifiB)

! --- Sauvegarde en NVRAM ---
end
ap# copy running-config startup-config
```

| Groupe de pontage | Interface radio | Interface Ethernet | Balise 802.1Q | VLAN côté `switch-L3` | Rôle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`bridge-group 1`** | `Dot11Radio0` / `Dot11Radio1` | `GigabitEthernet0` | Non tagué (*native*) | **VLAN 40** (`D`) | Administration via `BVI1` (`192.168.40.100`) |
| **`bridge-group 10`** | `Dot11Radio0.10` (`wifiA`) | `GigabitEthernet0.10` | **Tag `10`** | **VLAN 10** (`A`) | Clients Wi-Fi A ↔ `poolClientA` |
| **`bridge-group 20`** | `Dot11Radio0.20` (`wifiB`) | `GigabitEthernet0.20` | **Tag `20`** | **VLAN 20** (`B`) | Clients Wi-Fi B ↔ `poolClientB` |

*(Remarque : les options `subscriber-loop-control`, `spanning-disabled`, `block-unknown-source`, `no source-learning` et `no unicast-flooding` visibles dans `Wifi.log` sont générées automatiquement par Cisco IOS pour empêcher les boucles L2 et limiter les inondations radio sur un point d'accès.)*

![Association du bridge-group 10 sur la sous-interface VLAN 10](<../images/Capture d’écran du 2026-11-26 11-12-53.png>)
*Liaison de la sous-interface VLAN 10 au `bridge-group 10` (remise en service de `Dot11Radio0` : `state to up`).*

![Configuration de encapsulation dot1Q 20](<../images/Capture d’écran du 2026-11-26 11-27-55.png>)
*Configuration de `encapsulation dot1Q 20` (un essai précédent sur `dot1Q 10` a illustré la contrainte d'unicité d'un VID par interface mère : déjà affecté à `Dot11Radio0.10`).*

![Vérification de Dot11Radio0.10 et Dot11Radio0.20](<../images/Capture d’écran du 2026-11-26 11-30-31.png>)
*Vérification des sous-interfaces radio `Dot11Radio0.10` (`bridge-group 10`) et `Dot11Radio0.20` (`bridge-group 20`).*

![Vérification des commandes bridge dans la running-config](<../images/Capture d’écran du 2026-11-26 11-30-45.png>)
*Activation de `bridge 1 route ip`, `bridge 10 protocol ieee / route ip` et `bridge 20 protocol ieee / route ip`.*

---

### Tests de validation et bilan des preuves

Le poste client filaire **`sio@R211B01`** raccordé sur le VLAN 20 récupère dynamiquement l'adresse **`192.168.20.1/24`** via DHCP (`enp2s0`), puis joint **`PCA` (`192.168.10.1`)** dans le VLAN 10 avec **0 % de perte de paquets** (`rtt avg = 0,436 ms`), validant le fonctionnement du routage inter-VLAN sur `switch-L3`.

![Attribution DHCP 192.168.20.1/24 sur sio@R211B01](<../images/Capture d’écran du 2026-11-19 11-08-36.png>)
*Commande `ip a` sur `sio@R211B01` confirmant le bail DHCP `192.168.20.1/24` sur `enp2s0`.*

![Ping inter-VLAN réussi entre 192.168.20.1 et 192.168.10.1](<../images/Capture d’écran du 2026-11-19 11-12-58.png>)
*`ping 192.168.10.1` réussi (5/5 paquets reçus, 0 % de perte, latence moyenne `0,436 ms`). Le second test vers `192.168.10.0` (adresse réseau) retourne logiquement un avertissement `(DIFFERENT ADDRESS!)` depuis la passerelle `192.168.20.254`.*

| Test | Source → Destination | Résultat attendu | Statut réel / Preuve disponible |
| :--- | :--- | :--- | :--- |
| **DHCP VLAN 20** | `PCB` (`sio@R211B01`) ← `poolClientB` | Bail `192.168.20.1/24` | **Validé** (`Capture d’écran du 2026-11-19 11-08-36.png`) |
| **DHCP VLAN 10** | `PCA` (`Gi1/0/1`) ← `poolClientA` | Bail `192.168.10.1/24` | **Validé indirectement** (réponse ICMP de `192.168.10.1`) |
| **Routage Inter-VLAN** | `192.168.20.1` → `192.168.10.1` | Ping 0 % perte | **Validé** (`Capture d’écran du 2026-11-19 11-12-58.png`) |
| **Administration `BVI1`** | LAN → `192.168.40.100` | Ping / HTTP OK | **Configuré** (`Wifi.log` ; capture de ping/web à ajouter) |
| **Wi-Fi multi-SSID** | Stations → `wifiA` / `wifiB` | Auth WPA2 + IP VLAN 10/20 | **Configuré** (`Wifi.log` ; capture client connecté à ajouter) |
| **Sortie Internet & NAT** | VLANs 10/20 → `8.8.8.8` | Translation via `192.168.211.175` | **Configuré** (`Routeur.log` ; `ping 8.8.8.8` / `show ip nat translations` à ajouter) |

---

## V. Annexes (`show running-config` complets)

Les configurations ci-dessous sont reproduites **intégralement** depuis les journaux PuTTY enregistrés en fin de TP (seules les séquences d'affichage `--More--` ont été retirées).

### Annexe 1 : Configuration complète du switch L3 (`switch-L3`)

*Source : `SwitchL3.log` (`2026.11.26 11:52:43`)*

```cisco
switch-L3#show running-config
Building configuration...

Current configuration : 3551 bytes
!
! Last configuration change at 08:41:18 UTC Thu Nov 26 2026
!
version 15.2
no service pad
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
service compress-config
!
hostname switch-L3
!
boot-start-marker
boot-end-marker
!
!
vrf definition Mgmt-vrf
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
 exit-address-family
!
!
no aaa new-model
switch 1 provision ws-c3850-24p
!
!
!
!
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
!
qos queue-softmax-multiplier 100
!
!
diagnostic bootup level minimal
spanning-tree mode pvst
spanning-tree extend system-id
hw-switch switch 1 logging onboard message level 3
!
redundancy
 mode sso
!
!
!
class-map match-any non-client-nrt-class
!
!
!
!
!
!
!
!
!
!
!
!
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
interface GigabitEthernet1/0/5
!
interface GigabitEthernet1/0/6
!
interface GigabitEthernet1/0/7
!
interface GigabitEthernet1/0/8
!
interface GigabitEthernet1/0/9
!
interface GigabitEthernet1/0/10
!
interface GigabitEthernet1/0/11
!
interface GigabitEthernet1/0/12
!
interface GigabitEthernet1/0/13
!
interface GigabitEthernet1/0/14
!
interface GigabitEthernet1/0/15
!
interface GigabitEthernet1/0/16
!
interface GigabitEthernet1/0/17
!
interface GigabitEthernet1/0/18
!
interface GigabitEthernet1/0/19
!
interface GigabitEthernet1/0/20
!
interface GigabitEthernet1/0/21
!
interface GigabitEthernet1/0/22
!
interface GigabitEthernet1/0/23
!
interface GigabitEthernet1/0/24
!
interface GigabitEthernet1/1/1
!
interface GigabitEthernet1/1/2
!
interface GigabitEthernet1/1/3
!
interface GigabitEthernet1/1/4
!
interface TenGigabitEthernet1/1/1
!
interface TenGigabitEthernet1/1/2
!
interface TenGigabitEthernet1/1/3
!
interface TenGigabitEthernet1/1/4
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
!
access-list 1 permit 192.168.40.0 0.0.0.255
!
!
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
wsma agent exec
 profile httplistener
 profile httpslistener
!
wsma agent config
 profile httplistener
 profile httpslistener
!
wsma agent filesys
 profile httplistener
 profile httpslistener
!
wsma agent notify
 profile httplistener
 profile httpslistener
!
!
wsma profile listener httplistener
 transport http
!
wsma profile listener httpslistener
 transport https
!
ap group default-group
end
```

### Annexe 2 : Configuration complète du routeur (`Routeur0`)

*Source : `Routeur.log` (`2026.11.26 11:56:27`)*

```cisco
Routeur0#show running-config
Building configuration...

Current configuration : 1757 bytes
!
! Last configuration change at 10:01:17 UTC Thu Nov 26 2026
! NVRAM config last updated at 10:16:01 UTC Thu Nov 26 2026
! NVRAM config last updated at 10:16:01 UTC Thu Nov 26 2026
version 15.1
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname Routeur0
!
boot-start-marker
boot-end-marker
!
!
!
no aaa new-model
!
no ipv6 cef
ip source-route
ip cef
!
!
!
!
!
multilink bundle-name authenticated
!
!
crypto pki token default removal timeout 0
!
!
license udi pid CISCO2901/K9 sn FCZ160590VF
!
!
!
!
!
!
!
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
!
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
!
!
control-plane
!
!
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
scheduler allocate 20000 1000
end
```

### Annexe 3 : Configuration complète de la borne Wi-Fi (`ap`)

*Source : `Wifi.log` (`2026.11.26 11:55:21`)*

```cisco
ap#show running-config
Building configuration...

Current configuration : 3008 bytes
!
! Last configuration change at 01:54:19 UTC Fri Mar 1 2002
version 15.3
no service pad
service timestamps debug datetime msec
service timestamps log datetime msec
service password-encryption
!
hostname ap
!
!
logging rate-limit console 9
enable secret 5 $1$BFEC$a.YGkACIvpE.cTrQQkIRE0
!
no aaa new-model
no ip source-route
no ip cef
!
!
!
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
!
!
no ipv6 cef
!
!
username Cisco password 7 0802455D0A16
!
!
bridge irb
!
!
!
interface Dot11Radio0
 no ip address
 !
 encryption vlan 10 mode ciphers aes-ccm
 !
 encryption vlan 20 mode ciphers aes-ccm
 !
 ssid wifiA
 !
 ssid wifiB
 !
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
 bridge-group 1 subscriber-loop-control
 bridge-group 1 spanning-disabled
 bridge-group 1 block-unknown-source
 no bridge-group 1 source-learning
 no bridge-group 1 unicast-flooding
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
!
bridge 1 route ip
bridge 10 protocol ieee
bridge 10 route ip
bridge 20 protocol ieee
bridge 20 route ip
!
!
!
line con 0
line vty 0 4
 login local
 transport input all
!
end
```