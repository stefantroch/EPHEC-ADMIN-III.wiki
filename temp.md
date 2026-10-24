


# TP2 — Fiche de surface d'attaque d'ACME

Nom / identifiant  Stéfan Troch

Date : 24-10-2026 

Position d'observation : Kali, hôte des deux réseaux Docker du labo.

## Carte observée

| IP | Ports et protocoles testés | Etat | Services / versions identifiées | Limites / vérifications restantes |
|---|---|---|---|---|
| 171.21.0.10 | 80/TCP | Open | HTTP/Apache httpd 2.4.69 ((Unix)) | |
| 171.21.0.11 | 22/TCP | Open | SSH/OpenSSH 8.9p1 Ubuntu 3ubuntu0.18 (Ubuntu Linux; protocol 2.0 | |
| 171.21.0.13 | 6379/TCP | Open | redis/Redis key-value store 7.4.11 | |
| 171.21.0.14 | ? | Open | ? | Alive mais aucuns ports ouverts |
| 171.22.0.12 | 3306/TCP | Open | MySQL/ MySQL 8.0.43 | |
| 171.22.0.13 | 139/445/TCP | Open | SMB/ netbios-ssn Samba smbd 4 | |
| 171.22.0.14 | 161/UDP | Open | SNMP/ SNMPv1 server; SNMP Laboratories (formerly 'pysnmp') SNMPv3 server (public) | |



Les passerelles `.1` sont des interfaces de Kali : les distinguer des sept cibles.
Une version non identifiée ou une vulnérabilité non démontrée n'est pas à inventer.


# Mission 1 — Cartographier et justifier ses observations (~55 min)


Base : Borck, week4 — Nmap Scanning & Scan Reporting, parties 1, 2, 3, 5 et 7. Nous utilisons les
mêmes types de cibles ; l'attaquant est votre Kali, pas le conteneur du guide. Les adresses de
notre énoncé priment.

* **1a — Qui répond ?**


`sudo nmap -sn 172.21.0.0/24`

<img width="576" height="303" alt="image" src="https://github.com/user-attachments/assets/f0760c43-b816-4740-b686-2694ac579be8" />


 `sudo nmap -sn 172.22.0.0/24`

 Selon l'analyse en dessous on peut observer qu'il détecte un certain nombre de hosts up ( le .1 est simplement le Gateway).

| Commande | Explication | Utilisation |
|---|---|---|
| `nmap` | Envoie des sondes réseau et analyse les réponses pour découvrir des hôtes, ports et services. | `nmap 172.21.0.11` |
| `sudo` | Exécute la commande avec les privilèges administrateur sur Kali. Ce n'est pas une option de Nmap. | `sudo nmap -sn 172.22.0.0/24` |
| `-sn` | Effectue la découverte des hôtes, sans lancer ensuite de scan des ports. | `sudo nmap -sn 172.21.0.0/24` |



<img width="753" height="668" alt="image" src="https://github.com/user-attachments/assets/c88b393a-b4c4-40d8-bacc-89f8601c6979" />

* **1b — Quels ports, quels services ?**

`nmap -sV -oN ~/tp2-traces/scan-dmz.txt 172.21.0.10,11,13,14`

<img width="837" height="842" alt="image" src="https://github.com/user-attachments/assets/8a7e79c3-0f6d-4018-9bfb-b2450097ea40" />

`nmap -sV -oN ~/tp2-traces/scan-lan.txt 172.22.0.12,13,14`

<img width="942" height="413" alt="image" src="https://github.com/user-attachments/assets/a3800d57-bd71-4586-be03-3b7cf4f76a13" />

| Commande | Explication | Utilisation |
|---|---|---|
| `-sV` | Interroge les services pour tenter d'identifier leur protocole, leur logiciel et leur version. | `nmap -sV 172.22.0.12` |
| `-oN FICHIER` | Enregistre les résultats dans un fichier texte lisible. Ils restent aussi affichés dans le terminal. | `nmap -sV -oN ~/tp2-traces/scan-lan.txt 172.22.0.12,13,14` |
| `-p-` | Sélectionne tous les ports de 1 à 65535 pour le protocole scanné ; TCP par défaut. | `nmap -p- 172.21.0.11` |
| `-sU` | Effectue un scan des ports UDP. | `sudo nmap -sU -sV -p161 172.22.0.14` |


ici on a scanné que les 1000ers ports



`nmap -sV -p- -oN ~/tp2-traces/scan-complet.txt 172.21.0.13`

par exemple `Redis` utilise le port `6379`

`nmap -sV -p6379 -oN ~/tp2-traces/scan-redis.txt 172.21.0.13`

<img width="860" height="268" alt="image" src="https://github.com/user-attachments/assets/dde74edd-a2b8-4a04-aa5e-18248b819b6c" />

`sudo nmap -sU -sV -p161 172.22.0.14`

<img width="830" height="386" alt="image" src="https://github.com/user-attachments/assets/d2335a61-ec13-4348-8315-4fe5ef76a2a2" />















* **1c — Comparer deux façons de scanner**

ici on utilise la commande : 

`sudo nmap -sS -p22,80 172.21.0.11`

`nmap -sT -p22,80 172.21.0.11`

| Commande | Explication | Utilisation |
|---|---|---|
| `-sS` | Scan TCP SYN : sur un port ouvert, interrompt l'établissement avant le dernier ACK. Nécessite des privilèges adaptés. | `sudo nmap -sS -p22,80 172.21.0.11` |
| `-sT` | Scan TCP connect : établit complètement la connexion TCP, puis la ferme. Fonctionne sans privilèges particuliers. | `nmap -sT -p22,80 172.21.0.11` |



<img width="665" height="636" alt="image" src="https://github.com/user-attachments/assets/8a1ca5f6-dc2a-4095-8f72-17f9db508faf" />

| Étape | Scan SYN `-sS` | Scan TCP connect `-sT` |
|---|---|---|
| 1. Kali sollicite la cible | Envoi d’un **SYN** | Envoi d’un **SYN** |
| 2. La cible répond | Réception d’un **SYN/ACK** | Réception d’un **SYN/ACK** |
| 3. Kali réagit | Envoi d’un **RST** pour interrompre la tentative | Envoi d’un **ACK** : la connexion est établie |
| Ensuite | L’établissement reste incomplet | Nmap ferme rapidement la connexion |

- **Ports trouvés :** les deux scans donnent les mêmes résultats dans ce test : le port 22/tcp est ouvert et le port 80/tcp est fermé.
- **Privilèges :** le scan SYN (`-sS`) nécessite des privilèges permettant de fabriquer les paquets, obtenus ici avec `sudo`. Le scan TCP connect (`-sT`) utilise les fonctions normales du système et fonctionne sans privilèges particuliers.
- **Établissement de la connexion :** le scan SYN reçoit un SYN/ACK puis interrompt la tentative avec un RST. Le scan TCP connect termine l’établissement avec un ACK, puis ferme la connexion.
- **Traces :** l’absence de logs applicatifs ne prouve pas l’absence de trafic réseau. Les paquets peuvent être observés par une capture, un pare-feu ou un IDS. Cela ne démontre toutefois pas qu’une alerte a effectivement été déclenchée.

* **1d — Un script pour une question précise**

`nmap -sC 172.21.0.10,11`
`nmap -p6379 --script redis-info 172.21.0.13`

| Commande | Explication | Utilisation |
|---|---|---|
| `-sC` | Exécute les scripts NSE de la sélection par défaut pour obtenir des informations complémentaires. | `nmap -sC 172.21.0.10,11` |
| `--script redis-info` | Exécute un script NSE ciblé qui demande des informations au service Redis. | `nmap -p6379 --script redis-info 172.21.0.13` |



<img width="930" height="887" alt="image" src="https://github.com/user-attachments/assets/36eee288-4510-46bc-9461-639c14d77d00" />


## Constat 1 — Port TCP 22 accessible depuis Kali

- **Observation et preuve :** les commandes `sudo nmap -sS -p22,80 172.21.0.11` et `nmap -sT -p22,80 172.21.0.11` indiquent toutes les deux `22/tcp open` et `80/tcp closed`. Le port 22 est étiqueté `ssh` par Nmap ; le logiciel et sa version restent à confirmer.
- **Condition d’accès :** accès réseau depuis Kali au segment `172.21.0.0/24`, sans fournir d’identifiants applicatifs. Les privilèges obtenus avec `sudo` concernent uniquement Kali.
- **Risque / information réellement accessible :** un service, probablement SSH, accepte des connexions TCP depuis ce point d’observation. Cela révèle une interface potentielle d’administration à examiner.
- **Ce que la preuve ne démontre pas :** aucune authentification réussie, aucun accès invité, aucun shell et aucune vulnérabilité ne sont démontrés. L’accessibilité depuis Internet n’a pas été testée.
- **Protection proposée et vérification attendue :** si ce service sert à l’administration, réserver son accès aux postes d’administration autorisés par filtrage réseau. Vérifier qu’un poste non autorisé ne peut plus ouvrir la connexion, tout en conservant une connexion SSH fonctionnelle pour un administrateur légitime.

## Constat 2 — Service SNMP accessible sur UDP 161

- **Observation et preuve :** la commande `sudo nmap -sU -sV -p161 172.22.0.14` indique `161/udp open snmp`. Nmap affiche également le nom annoncé `enum-edge-router-01`.
- **Condition d’accès :** sondes de détection envoyées depuis Kali sur le segment interne. Aucun compte utilisateur n’est fourni à la commande ; la sortie Nmap mentionne `public`. Les droits associés à cet accès restent à examiner.
- **Risque / information réellement accessible :** le service SNMP et un nom évoquant un équipement réseau sont identifiables. Ces renseignements facilitent la cartographie et orientent les vérifications suivantes.
- **Ce que la preuve ne démontre pas :** aucune modification de configuration, aucun accès administrateur et aucune vulnérabilité exploitable ne sont démontrés. Le nom annoncé ne suffit pas à déterminer le matériel réel.
- **Protection proposée et vérification attendue :** limiter l’accès à UDP 161 aux serveurs de supervision autorisés. Vérifier que les requêtes d’un poste non autorisé sont bloquées, tandis que la supervision légitime continue de fonctionner.

# Mission 2 — Faire parler les services (~55 min)

* 2a- SMB: Quest ce qui change avec un compte?

`smbclient -L //172.22.0.13 -U '%' -N`

Quels partages existent ?

  * `Public` :sensiblement des données pas critiques
  * `Staff` : partage de fichiers en interne
  * `IPC$` : Partage pour de la communication en interne

Lequel se lit en invité ?
  
  * Partage `public` n'a pas besoin d'etre authentifier

Le fichier policy.txt révèle plusieurs informations internes :

Les sauvegardes sont effectuées chaque nuit.
Elles utilisent un compte de service nommé adminservice.
Le service NOC peut être contacté à l'adresse noc@enum.lab.
Le réseau interne est réservé aux usages professionnels autorisés.

Ces informations peuvent être utiles à un attaquant, notamment le nom du compte adminservice, qui pourrait servir de point de départ pour rechercher d'autres accès.

Cependant, aucun mot de passe ni accès non autorisé n'a été découvert à ce stade.


  * Partage `Staff` nécéssite des credentials `NT_STATUS_ACCESS_DENIED`

Qu'obtenez-vous de plus ?



  * Un accès au partage `Staff` et aux documents `staff_roster.txt`
  * Avec le compte `jdoe`, nous pouvons accéder au partage `staff`, qui était inaccessible en invité.

Le fichier `staff_roster.txt` révèle :

Un annuaire interne contenant les noms, identifiants, départements et adresses e-mail des employés.
Des informations sur le fonctionnement des sauvegardes.
Un avertissement concernant le stockage du mot de passe de sauvegarde dans la base MySQL.

Quel compte de service apparaît dans les documents ?
L'accès au partage public est-il forcément un défaut, ou cela dépend-il des documents qu'on décide d'y publier ?





<img width="1176" height="642" alt="image" src="https://github.com/user-attachments/assets/313fbf33-59b6-4c31-971e-d0c476224aa5" />

<img width="828" height="511" alt="image" src="https://github.com/user-attachments/assets/c6631acc-66ad-4a6b-a2e6-de3d25412109" />




`smbclient //172.22.0.13/public -U '%' -N -c 'ls; get policy.txt -'`


`smbclient //172.22.0.13/staff -U '%' -N -c 'ls'`


* 2b — MySQL :inspection avec l'accès administrateur fourni

