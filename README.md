# Zakari Yassine
# Projet Réseau Multisite — Cisco Packet Tracer

Ce projet consiste à concevoir et configurer un réseau d'entreprise multisite à l'aide de Cisco Packet Tracer.

## Infrastructure

L'infrastructure est composée de :  

- Siège central : S1, S2, R1  
- Deux sites distants : R2 et R3  
- Réseau local segmenté en VLANs  
- WAN en routage statique  

Le réseau utilise :  

- ✔ VLANs pour séparer les utilisateurs et améliorer la sécurité  
- ✔ Trunks 802.1Q pour transporter plusieurs VLANs sur un même lien  
- ✔ EtherChannel (LACP) entre S1 et S2 pour la redondance et la bande passante  
- ✔ Router-on-a-Stick sur R1 pour le routage inter-VLAN  
- ✔ Routage statique WAN entre R1, R2 et R3  


## Objectifs principaux

- Assurer une communication fiable entre tous les sites  
- Sécuriser et organiser le réseau avec des VLANs  
- Augmenter la disponibilité via EtherChannel  
- Vérifier le bon fonctionnement grâce aux commandes Cisco  


## Plan d'adressage

### VLANs - Siège

| VLAN | Usage          | Réseau IP       | Masque           | Passerelle (R1) |
|------|----------------|----------------|-----------------|----------------|
| 10   | Utilisateur 1  | 172.18.10.0    | 255.255.255.240 | 172.18.10.14   |
| 20   | Utilisateur 2  | 172.18.20.0    | 255.255.255.240 | 172.18.20.14   |
| 30   | Utilisateur 3  | 172.18.30.0    | 255.255.255.240 | 172.18.30.14   |
| 50   | VLAN natif     | 172.18.50.0    | 255.255.255.240 | 172.18.50.14   |
| 60   | Admin/Gestion  | 172.18.60.0    | 255.255.255.240 | 172.18.60.14   |

### WAN - Sites distants

| Réseau   | Adresse         | Masque           | Équipements                   |
|----------|----------------|-----------------|--------------------------------|
| Site PC8 | 10.0.30.128/27 | 255.255.255.224 | PC8: 10.0.30.129, R3: 10.0.30.158 |
| Site PC7 | 10.0.30.160/28 | 255.255.255.240 | PC7: 10.0.30.161, R2: 10.0.30.174 |

### Liaisons WAN point à point

| Liaison   | Réseau         | IP Routeur 1   | IP Routeur 2   |
|-----------|----------------|----------------|----------------|
| R1 - R2   | 10.0.30.176/30 | 10.0.30.177    | 10.0.30.178    |
| R1 - R3   | 10.0.30.180/30 | 10.0.30.181    | 10.0.30.182    |
| R2 - R3   | 10.0.30.184/30 | 10.0.30.185    | 10.0.30.186    |


## Étapes d'installation / déploiement

### 1. Prérequis

- Cisco Packet Tracer (version 8.x ou supérieure)  
- Fichier de topologie : `Topologie_Reseau.pkt`  
- Connaissances de base en CLI Cisco  

### 2. Importation de la topologie

1. Ouvrir Cisco Packet Tracer  
2. Importer le fichier `Topologie_Reseau.pkt`  
3. Vérifier la connectivité physique des équipements  

### 3. Configuration des VLANs (sur S1 et S2)

enable
configure terminal
vlan 10
name Utilisateur_1
exit
vlan 20
name Utilisateur_2
exit
vlan 30
name Utilisateur_3
exit
vlan 50
name Vlan_Natif
exit
vlan 60
name Admin_Gestion
exit

#### 4. Configuration des ports en mode Access
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit

##### 5. Configuration des liens Trunk
interface port-channel 1
switchport mode trunk
switchport trunk native vlan 50
switchport trunk allowed vlan 10,20,30,50,60
exit

###### 6. Configuration de l'EtherChannel (LACP)
interface range fastEthernet 0/21 - 24
channel-group 1 mode active
exit

7. Configuration du Router-on-a-Stick (R1)
interface fastEthernet 0/0
no shutdown
exit

interface fastEthernet 0/0.10
encapsulation dot1Q 10
ip address 172.18.10.14 255.255.255.240
exit

interface fastEthernet 0/0.20
encapsulation dot1Q 20
ip address 172.18.20.14 255.255.255.240
exit

interface fastEthernet 0/0.30
encapsulation dot1Q 30
ip address 172.18.30.14 255.255.255.240
exit

interface fastEthernet 0/0.50
encapsulation dot1Q 50 native
ip address 172.18.50.14 255.255.255.240
exit

interface fastEthernet 0/0.60
encapsulation dot1Q 60
ip address 172.18.60.14 255.255.255.240
exit

8. Configuration du routage statique WAN

Sur R1 :

ip route 10.0.30.128 255.255.255.224 10.0.30.182
ip route 10.0.30.160 255.255.255.240 10.0.30.178


Sur R2 :

ip route 172.18.0.0 255.255.0.0 10.0.30.177
ip route 10.0.30.128 255.255.255.224 10.0.30.186


Sur R3 :

ip route 172.18.0.0 255.255.0.0 10.0.30.181
ip route 10.0.30.160 255.255.255.240 10.0.30.185

🖥️ Vérifications & Commandes Utiles

Tester la connectivité

ping 172.18.20.2
traceroute 10.0.30.129


Afficher l'état des interfaces IP

show ip interface brief


Afficher la table de routage

show ip route


Vérifier les VLANs configurés

show vlan


Vérifier les trunks

show interface trunk


Vérifier l'EtherChannel

show etherchannel summary


Vérifier la configuration des sous-interfaces

show running-config interface fastEthernet 0/0.10

***Tests de validation***

Test 1 : Communication inter-VLAN

P:\>ping 172.18.20.2
Pinging 172.18.20.2 with 32 bytes of data:
Reply from 172.18.20.2: bytes=32 time<1ms TTL=127
Reply from 172.18.20.2: bytes=32 time<1ms TTL=127
Reply from 172.18.20.2: bytes=32 time<1ms TTL=127
Reply from 172.18.20.2: bytes=32 time<1ms TTL=127


***Test 2 : Traceroute entre sites***

c:\>tracert 10.0.30.129
Tracing route to 10.0.30.129 over a maximum of 30 hops:
  1   0 ms   0 ms   0 ms  172.18.10.14
  2   0 ms   0 ms   0 ms  10.0.30.182
  3   *      1 ms   0 ms  10.0.30.129


***Test 3 : Gestion du réseau***

R1#ping 172.18.60.2
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.18.60.2, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 0/0/1 ms
