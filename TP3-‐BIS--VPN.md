# Récap – Chemin d'un paquet OpenVPN (groupe stu08)

> TP T3014 – Firewalls & tunnels · PC maison → serveur dans le VMNet, aller et retour.

## Les acteurs

| Équipement | Rôle | Adresses utiles |
|---|---|---|
| Mon PC | client OpenVPN | 192.168.0.10 (LAN maison) |
| Ma box | routeur maison, fait du **SNAT** | IP publique maison |
| fwnu0001 | firewall enseignant, fait du **DNAT/PAT** | 193.190.65.82 (public) · 172.31.90.254 (stuWan) |
| fwns0801 | mon pfSense, **serveur OpenVPN**, fin du tunnel | WAN 172.31.90.8 · MGM 172.31.80.208 · VMNet 10.8.0.254 |
| Serveur | VM Debian à contrôler à distance | 10.8.0.x (VLAN 80, DHCP) |

Règle PAT de fwnu0001 : `193.190.65.82:11908 → 172.31.90.8:1194`

## L'idée clé : deux paquets l'un dans l'autre

```
┌──────────────── Paquet EXTÉRIEUR (l'enveloppe) ────────────────┐
│ UDP  src: IP publique maison   dst: 193.190.65.82:11908        │
│ ┌──────────── Paquet INTÉRIEUR (la lettre, chiffré) ──────────┐│
│ │ src: IP de tunnel du PC      dst: serveur 10.8.0.x          ││
│ └─────────────────────────────────────────────────────────────┘│
└────────────────────────────────────────────────────────────────┘
```

- Le **NAT** (box, fwnu0001) ne touche **que l'enveloppe**. Il ne voit jamais la lettre : elle est chiffrée.
- L'enveloppe s'arrête **sur pfSense** (c'est lui la destination, port 1194).
- pfSense **ouvre** l'enveloppe et **route** la lettre vers le VLAN 80. Pas de NAT à cette étape.

## Aller : PC → serveur

| # | Tronçon | Source | Destination | Ce qui se passe |
|---|---|---|---|---|
| 1 | PC → box | 192.168.0.10:P1 | 193.190.65.82:11908 | le client envoie l'enveloppe |
| 2 | box → Internet | **IP publique maison**:P2 | 193.190.65.82:11908 | **SNAT** : la box remplace la *source* |
| 3 | fwnu0001 → fwns0801 | IP publique maison:P2 ¹ | **172.31.90.8:1194** | **DNAT/PAT** : fwnu remplace la *destination* (IP + port) |
| 4 | dans fwns0801 | — | — | règle WAN autorise UDP 1194 → OpenVPN déchiffre l'enveloppe |
| 5 | fwns0801 → serveur | IP de tunnel du PC | 10.8.0.x | **routage** (pas de NAT), règle de l'onglet OpenVPN |

¹ À vérifier dans *Diagnostics > States* : fwnu0001 garde-t-il la source d'origine ou la remplace-t-il aussi ?

## Retour : serveur → PC

| # | Tronçon | Source | Destination | Ce qui se passe |
|---|---|---|---|---|
| 6 | serveur → fwns0801 | 10.8.0.x | IP de tunnel du PC | la destination n'est pas dans son réseau → envoi à sa **passerelle** 10.8.0.254 |
| 7 | fwns0801 → fwnu0001 | 172.31.90.8:1194 | IP publique maison:P2 | pfSense remet la lettre dans une enveloppe, l'envoie à **sa passerelle** 172.31.90.254 |
| 8 | fwnu0001 → Internet | **193.190.65.82:11908** | IP publique maison:P2 | **dé-DNAT** : la table d'états remet l'adresse publique en *source* |
| 9 | box → PC | 193.190.65.82:11908 | **192.168.0.10:P1** | **dé-SNAT** : la table d'états remet l'IP privée en *destination* |
| 10 | dans le PC | — | — | la réponse vient bien de l'adresse contactée → le client accepte et déchiffre |

**À retenir sur le retour :**
- Personne n'a besoin d'une règle « retour » : les NAT et les firewalls sont **stateful**. Ils se souviennent de la session (table d'états) et appliquent la traduction inverse automatiquement.
- La traduction s'inverse de côté : un **DNAT** à l'aller réécrit la **source** au retour ; un **SNAT** à l'aller réécrit la **destination** au retour.
- Le retour ne marche que si chaque équipement envoie la réponse **au bon endroit** : passerelle par défaut correcte, et réseau de tunnel **unique** (s'il chevauche le VLAN 80, l'étape 6 casse : le serveur cherche le PC sur son propre réseau).

## Et le jump server ?

Chemin différent : `193.190.65.82:33892` → DNAT de fwnu0001 vers jmps0001 (RDP). Le jump est sur **stuMgm**, il atteint pfSense par l'interface **MGM** (172.31.80.208), pas par le WAN. Les règles WAN du VPN ne le concernent pas.

## Lexique

| Terme | En une phrase |
|---|---|
| **NAT** | Réécriture d'adresses IP (et souvent de ports) dans un paquet qui traverse un équipement. |
| **SNAT** | NAT sur la **source** : cacher des IP privées derrière une IP publique (ta box). |
| **DNAT** | NAT sur la **destination** : rediriger une IP publique vers une machine interne (fwnu0001). |
| **PAT / port forward** | DNAT qui change aussi le **port** (11908 → 1194). Permet à plusieurs groupes de partager une IP publique. |
| **Masquerade / NAPT** | SNAT où plusieurs machines partagent une IP en se distinguant par le port source. |
| **Table d'états (states, conntrack)** | Mémoire des sessions en cours ; sert à laisser passer et « dé-nater » les réponses. |
| **Stateful** | Le firewall suit les sessions : une réponse à une session autorisée passe sans règle dédiée. |
| **Tunnel** | Transport d'un paquet complet à l'intérieur d'un autre paquet. |
| **Encapsulation** | Mettre la lettre dans l'enveloppe (et l'inverse : désencapsulation). |
| **OpenVPN** | VPN basé sur TLS, surtout utilisé en accès distant (un PC vers un réseau). |
| **IPsec** | VPN historique, surtout site à site, négocié en 2 phases par IKE. |
| **Interface tun** | Interface virtuelle de niveau 3 créée par OpenVPN pour le tunnel. |
| **Tunnel network** | Réseau d'où viennent les IP données aux clients VPN. Doit être unique dans toute l'infra. |
| **Local network(s)** | Réseaux joignables via le VPN ; envoyés au client sous forme de routes. |
| **Split tunnel / full tunnel** | Seuls certains réseaux passent par le VPN / tout le trafic du client y passe. |
| **Passerelle par défaut** | Routeur à qui une machine envoie tout ce qui n'est pas dans ses réseaux. |
| **Routage** | Choix de l'interface de sortie d'après l'IP de destination, sans modifier les adresses. |
| **PKI** | L'ensemble CA + certificats qui permet de prouver des identités. |
| **CA** | Autorité qui signe les certificats ; les deux côtés lui font confiance. |
| **Certificat serveur / client** | Preuve d'identité du serveur / du client, signée par la CA. |
| **TLS** | Protocole qui authentifie et chiffre la connexion OpenVPN. |
| **tls-auth / tls-crypt** | Clé partagée en plus qui rejette les paquets non authentifiés (protège du DoS et du scan). |
| **UDP vs TCP** | Même sécurité ; UDP est plus performant pour un VPN, TCP utile seulement pour passer des réseaux restrictifs. |
| **VLAN** | Découpage d'un même réseau physique en réseaux logiques séparés (VLAN 80 = VMNet du groupe 08). |
| **Anti-lockout** | Règle automatique de pfSense qui garde l'accès à l'interface web côté LAN/MGM. |


<img width="1392" height="735" alt="image" src="https://github.com/user-attachments/assets/bff8e4d6-2288-4e0b-8cdc-9f139606802f" />


##partie 1: OpenVPN

### 1.1 Création des certificats.
Il faut créer un certificat sur le serveur et sur l'utilisateur, les deux via le même organisme (ici on a fait du CAST)

le mode  utilisateur demande certificat SSL/TLS + User Auth (privilégier un PWD long, c'est tjs le plus safe).


<img width="648" height="203" alt="image" src="https://github.com/user-attachments/assets/555c38b3-d2d9-4b33-96d4-35b2d944b93a" />

<img width="937" height="180" alt="image" src="https://github.com/user-attachments/assets/2fd5e4ff-c6e0-4c56-bd24-ef92be264616" />


> PS : J'ai rencontré une erreur au début car il existe un certificat auto-signé utilisé par le GUI. 


### 1.2 Configurer OpenVPN sur le serveur.

> Cette partie parait simple mais il est important d'avoir en tête le récap au dessus.

Ici nous configurons l'interface qui permet de communiquer avec notre firewall

| Champ | Valeur | Raison |
| --- | --- | ---- |
| Interface | Wan/UDP/1194 | Interface via laquelle le fws0001 PAT |
| Server Cert| CAST | chaine de confiance |
| Tunnel Netw | 10.9.0.0/30 | Reseau seul |
|Local Netw | 10.8.0.0/24 172.31.80.0/24  | VMNet + Interface Web |

### 1.4 Rulesets Firewall
| Champ | Valeur | Raison |
| --- | --- | ---- |
| WAN | Allow UDP 1194 | Autoriser les connections UDP sur le port |
| OpenVPN | Allow 10.9.0.0/30 | autoriser la source de mon tunnel   (pass)|


> Dans les interfaces j'ai rencontré un pb :
<img width="1215" height="295" alt="image" src="https://github.com/user-attachments/assets/01852e59-34ed-4b2d-81a3-17e8ca0420cd" />


### 1.5 Exporter le fichier conf pour le client

> J'ai essayé de le faire manuellement sur l'interface client mais laisse tomber.

le mieux VPN > OpenVPN > Client Export

<img width="325" height="226" alt="image" src="https://github.com/user-attachments/assets/bc211fb0-8166-49d0-a227-efa6ef212d03" />

Ce fichier contient tout la config ainsi que les clés. Vigilance absolule.

### 1.6 Test

importer le fichier dans l'interface utilisateur

Bonus : ouvrir Pfsense > Status et gueter une connection.
<img width="467" height="771" alt="image" src="https://github.com/user-attachments/assets/7c01b28a-43c2-44d4-986b-6d3c03f8e3a1" />

<img width="1147" height="130" alt="image" src="https://github.com/user-attachments/assets/a8df086c-f033-42b7-9679-bb8f44972cc7" />


Interesant : verifier avec ```route print ``` si le pc local sait ou aller


j'ai rencontrés pas mal de pb car je n'acceptais pas les bons protocoles dans mon FW

j'ai mis un bon vieux ANY et on est good

<img width="1321" height="262" alt="image" src="https://github.com/user-attachments/assets/0d88ba20-f165-4985-b998-ceda2f747788" />


## partie 2: IPSEC avec un groupe

### Partie 3: NAT(bonus)


