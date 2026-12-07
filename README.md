# 🌐 Architecture Réseau Multi-Sites : Backbone BGP, HSRP & Sécurité ASA

Ce dépôt contient les scripts de configuration Cisco IOS et ASA pour une topologie réseau complète interconnectant plusieurs sites via un backbone BGP, une redondance HSRP, un réseau cellulaire (Central Office) et une zone démilitarisée (DMZ).

---

## 1. Backbone BGP & Réseaux Locaux

### 🔹 ROUTER 0 (AS 65000) — Passerelle LAN & Serveur DHCP
* **Rôle :** Interconnexion vers R1 et R3, distribution automatique des adresses IP pour le réseau local (`192.168.100.0/24`).
* **Interfaces :** `Se0/3/0` (`200.0.0.1/30`), `Se0/3/1` (`205.0.0.1/30`), `Gig0/0` (`192.168.100.1/24`).

```cisco
en
conf t
int se0/3/0
 ip address 200.0.0.1 255.255.255.252
 no shutdown
int se0/3/1
 ip address 205.0.0.1 255.255.255.252
 no shutdown
int gig0/0
 ip address 192.168.100.1 255.255.255.0
 no shutdown
ip dhcp excluded-address 192.168.100.1
ip dhcp pool LAN
 network 192.168.100.0 255.255.255.0
 default-router 192.168.100.1
 dns-server 8.8.8.8
```

### 🔹 ROUTER 1 (AS 65010) — Interconnexion Backbone & Central Office
* **Rôle :** Routage entre le backbone BGP et le réseau cellulaire via le Central Office.
* **Note technique :** Le réseau cellulaire a été migré vers `172.20.0.0/16` (passerelle `192.168.2.10`) afin d'éviter toute collision d'adressage avec le réseau `172.16.0.0/16` du Routeur 2 lors de l'annonce BGP.

```cisco
en
conf t
int se0/3/1
 ip address 201.0.0.1 255.255.255.252
 no shutdown
int se0/3/0
 ip address 200.0.0.2 255.255.255.252
 no shutdown
int gig0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown

! Route statique vers le Central Office (réseau cellulaire 172.20.0.0/16)
ip route 172.20.0.0 255.255.0.0 192.168.2.10
```
---

## 2. Haute Disponibilité (HSRP) & Routage OSPF/BGP (Site R2)

### 🔹 ROUTER 2 (AS 65020) — Cœur de redistribution BGP ↔ OSPF
* **Rôle :** Passerelle entre le backbone BGP et la zone interne OSPF, assurant la redistribution mutuelle des routes.

```cisco
en
conf t
int se0/3/1
 ip address 201.0.0.2 255.255.255.252
 no shutdown
int se0/3/0
 ip address 202.0.0.1 255.255.255.252
 no shutdown
int gig0/0
 ip address 220.0.0.1 255.255.255.252
 no shutdown
int gig0/1
 ip address 221.0.0.1 255.255.255.252
 no shutdown
exit

ip route 0.0.0.0 0.0.0.0 Null0

router ospf 1
 network 220.0.0.0 0.0.0.3 area 0
 network 221.0.0.0 0.0.0.3 area 0
 default-information originate
 passive-interface se0/3/1
 passive-interface se0/3/0
 redistribute bgp 65020 subnets
exit

router bgp 65020
 redistribute ospf 1
end
```

### 🔹 ROUTER 6 & ROUTER 7 — Redondance de Passerelle HSRP (VLAN 10)
* **Rôle :** Passerelles redondantes pour le réseau `172.16.0.0/16` via l'adresse IP virtuelle HSRP **`172.16.10.3`** (R6 actif avec priorité `120`, R7 secours avec priorité `100`).

#### ROUTER 6 (HSRP Active)
```cisco
en
conf t
int gig0/0
 ip address 220.0.0.2 255.255.255.252
 no shutdown
int gig0/1
 no shutdown
int gig0/1.10
 encapsulation dot1q 10
 ip address 172.16.10.1 255.255.0.0
 standby 1 ip 172.16.10.3
 standby 1 preempt
 standby 1 priority 120
exit

router ospf 1
 network 220.0.0.0 0.0.0.3 area 0
 network 172.16.0.0 0.0.255.255 area 0
end
```

#### ROUTER 7 (HSRP Standby)
```cisco
en
conf t
int gig0/1
 ip address 221.0.0.2 255.255.255.252
 no shutdown
int gig0/0
 no shutdown
int gig0/0.10
 encapsulation dot1q 10
 ip address 172.16.10.2 255.255.0.0
 standby 1 ip 172.16.10.3
 standby 1 preempt
 standby 1 priority 100
exit

router ospf 1
 network 221.0.0.0 0.0.0.3 area 0
 network 172.16.0.0 0.0.255.255 area 0
end
```

### 🔹 Commutation & Wi-Fi Site R2 (VTP Domaine `lo` & Access Point)
* **Multilayer Switch 0 (VTP Server) :** Création du `VLAN 10` et configuration des ports Trunk (`Gig1/1-10`).
* **Switch 1 & Switch 2 (VTP Clients) :** Ports d'accès (`Fa0/1-24`, `Gig0/2`) assignés au `VLAN 10`.
* **Point d'accès (`AP_PT`) :** SSID **`SECTION-INFO`** | Mot de passe : **`sectioninfo`**.

---

## 3. Segmentation VLAN, VTP & Routage Inter-VLAN (Site R5)

### 🔹 ROUTER 5 (AS 65050) — Router-on-a-Stick & Serveur DHCP Multi-VLAN
* **Rôle :** Routage inter-VLAN (`VLAN 30` : `192.168.30.0/24` et `VLAN 40` : `192.168.40.0/24`) et attribution dynamique DHCP pour chaque sous-réseau.

```cisco
en
conf t
int se0/3/0
 ip address 202.0.0.2 255.255.255.252
 no shutdown
int se0/3/1
 ip address 203.0.0.1 255.255.255.252
 no shutdown

int gig0/0
 no shutdown
int gig0/0.30
 encapsulation dot1q 30
 ip address 192.168.30.1 255.255.255.0
int gig0/0.40
 encapsulation dot1q 40
 ip address 192.168.40.1 255.255.255.0
exit

ip dhcp excluded-address 192.168.30.1
ip dhcp pool VLAN30
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8

ip dhcp excluded-address 192.168.40.1
ip dhcp pool VLAN40
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
 dns-server 8.8.8.8
end
```

### 🔹 Infrastructure Switchs Site R5 (VTP Domaine `LAN2`)
* **Multilayer Switch 1 (VTP Server) :** Domaine `LAN2` (mot de passe `raws`), création des `VLAN 30` et `VLAN 40`, liens Trunk sur `Gig1/3-5`.
* **Switch 6 (VTP Client) :** Ports `Fa0/1-24` en mode accès sur le `VLAN 30`.
* **Switch 7 (VTP Client) :** Ports `Fa0/1-24` en mode accès sur le `VLAN 40`.

---

## 4. Sécurité Périmétrique & DMZ (Site R4 & Pare-feu ASA)

### 🔹 ROUTER 4 (AS 65040) — Passerelle WAN vers le Pare-feu
* **Rôle :** Interconnexion entre le backbone BGP (`203.0.0.2` / `204.0.0.1`) et l'interface externe du pare-feu ASA (`215.0.0.1/30`).

### 🔹 Pare-feu Cisco ASA 5506-X — Filtrage, NAT/PAT & DMZ
* **Zones de sécurité :**
  * `outside` (`Gig1/1` — `215.0.0.2/30` — Security Level `0`)
  * `dmz` (`Gig1/2` — `192.168.20.1/24` — Security Level `50`)
  * `inside` (`Gig1/3` — `192.168.10.1/24` — Security Level `100`)
* **Politiques appliquées :**
  * **PAT dynamique :** Sortie des réseaux `INSIDE` et `DMZ` derrière l'IP publique `215.0.0.2`.
  * **NAT statique / Redirection Web :** Exposition du serveur Web DMZ (`192.168.20.10`) sur les ports TCP `80` (HTTP) et `443` (HTTPS).
  * **Inspection Stateful & ACLs :** Filtrage strict via `OUTSIDE-IN` et `DMZ-IN` avec inspection ICMP activée (`inspect icmp`).

---

## 5. Infrastructure Wireless Controller / WLC (Site R3)

### 🔹 ROUTER 3 (AS 65030) — Passerelle Réseau Sans-Fil
* **Rôle :** Interconnexion backbone (`204.0.0.2` / `205.0.0.2`) et passerelle du réseau d'administration/Wi-Fi (`10.0.0.1/8`).
* **Contrôleur Wi-Fi (`WLC WIRELESS`) :**
  * **Identifiants Admin :** `admin` / `Admin12`
  * **Réseau Wi-Fi (`WIRELESS 1`) :** SSID **`PUBLIC-MATH`** | Clé WPA2 : **`public12`**

---

## 6. Routage Dynamique Backbone : eBGP (AS 65000 – AS 65050)

Le cœur de réseau repose sur une topologie en anneau interconnectant **6 Systèmes Autonomes (AS)** privés via **eBGP** (*External Border Gateway Protocol*). Chaque routeur établit une session BGP avec ses deux voisins directs et annonce ses réseaux locaux afin d'assurer la propagation des routes sur l'ensemble de l'infrastructure.

### 📊 Tableau Récapitulatif des Systèmes Autonomes (AS)

| Routeur | Numéro d'AS | Voisin 1 (IP / AS) | Voisin 2 (IP / AS) | Réseaux Annoncés (`network`) |
| :--- | :---: | :--- | :--- | :--- |
| **ROUTER 0** | `AS 65000` | `200.0.0.2` (`AS 65010`) | `205.0.0.2` (`AS 65030`) | `192.168.100.0/24` |
| **ROUTER 1** | `AS 65010` | `200.0.0.1` (`AS 65000`) | `201.0.0.2` (`AS 65020`) | `192.168.2.0/24`, `172.20.0.0/16` |
| **ROUTER 2** | `AS 65020` | `201.0.0.1` (`AS 65010`) | `202.0.0.2` (`AS 65050`) | `220.0.0.0/30`, `221.0.0.0/30`, `172.16.0.0/16` + *Redistribution OSPF* |
| **ROUTER 3** | `AS 65030` | `205.0.0.1` (`AS 65000`) | `204.0.0.1` (`AS 65040`) | `10.0.0.0/8` |
| **ROUTER 4** | `AS 65040` | `204.0.0.2` (`AS 65030`) | `203.0.0.1` (`AS 65050`) | `215.0.0.0/30` |
| **ROUTER 5** | `AS 65050` | `202.0.0.1` (`AS 65020`) | `203.0.0.2` (`AS 65040`) | `192.168.30.0/24`, `192.168.40.0/24` |

---

### 🔹 Configurations BGP par Routeur

#### ROUTER 0 (`AS 65000`)
```cisco
router bgp 65000
 neighbor 200.0.0.2 remote-as 65010
 neighbor 205.0.0.2 remote-as 65030
 network 192.168.100.0 mask 255.255.255.0
```

#### ROUTER 1 (`AS 65010`)
```cisco
router bgp 65010
 neighbor 201.0.0.2 remote-as 65020
 neighbor 200.0.0.1 remote-as 65000
 network 192.168.2.0 mask 255.255.255.0
 network 172.20.0.0 mask 255.255.0.0
```

#### ROUTER 2 (`AS 65020`)
```cisco
router bgp 65020
 neighbor 201.0.0.1 remote-as 65010
 neighbor 202.0.0.2 remote-as 65050
 network 220.0.0.0 mask 255.255.255.252
 network 221.0.0.0 mask 255.255.255.252
 network 172.16.0.0 mask 255.255.0.0
 redistribute ospf 1
```

#### ROUTER 3 (`AS 65030`)
```cisco
router bgp 65030
 neighbor 204.0.0.1 remote-as 65040
 neighbor 205.0.0.1 remote-as 65000
 network 10.0.0.0 mask 255.0.0.0
```

#### ROUTER 4 (`AS 65040`)
```cisco
router bgp 65040
 neighbor 203.0.0.1 remote-as 65050
 neighbor 204.0.0.2 remote-as 65030
 network 215.0.0.0 mask 255.255.255.252
```

#### ROUTER 5 (`AS 65050`)
```cisco
router bgp 65050
 neighbor 202.0.0.1 remote-as 65020
 neighbor 203.0.0.2 remote-as 65040
 network 192.168.30.0 mask 255.255.255.0
 network 192.168.40.0 mask 255.255.255.0
```
---

## 7. Commandes de Dépannage Rapide (`show`)

En cas de panne ou de perte de connectivité, voici les commandes essentielles à exécuter par technologie pour isoler rapidement le problème :

### 🔹 Routage BGP & Table de Routage (R0 à R5)
* `show ip bgp summary` : Vérifie que tous les voisins BGP sont établis .
* `show ip route` : Vérifie que toutes les routes distantes apparaissent bien (préfixes **`B`** pour BGP, **`O`** pour OSPF, **`S`** pour Statique).

### 🔹 OSPF & Haute Disponibilité HSRP (R2, R6, R7)
* `show ip ospf neighbor` : Vérifie que R2, R6 et R7 sont bien synchronisés entre eux (état **`FULL`**).
* `show standby brief` : Vérifie quel routeur est **`Active`** (R6) et lequel est **`Standby`** (R7), ainsi que l'IP virtuelle `172.16.10.3`.

### 🔹 Commutation VLAN & Trunk (Switchs)
* `show vlan brief` : Vérifie que les VLANs (`10`, `30`, `40`) existent et sont assignés aux bons ports d'accès.
* `show interfaces trunk` : Vérifie que les liens entre switchs et routeurs laissent bien passer les VLANs autorisés.

### 🔹 Pare-feu Cisco ASA 5506-X
* `show nat` : Vérifie les traductions d'adresses actives et les compteurs de paquets traduits .
* `show access-list` : Vérifie l'ordre des règles et le nombre de paquets autorisés ou bloqués .
* `show xlate` : Affiche les sessions NAT/PAT actuellement ouvertes en temps réel.
