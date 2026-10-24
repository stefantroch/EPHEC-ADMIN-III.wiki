# TP2 — Fiche de surface d'attaque d'ACME

Nom / identifiant :
Date : 24-10-2026 / Stéfan Troch
Position d'observation : Kali, hôte des deux réseaux Docker du labo.

## Carte observée

| IP | Ports et protocoles testés | Services / versions identifiées | Limites / vérifications restantes |
|---|---|---|---|
| 171.21.0.10 | 80/TCP | HTTP/ | |
| 171.21.0.11 | 22/TCP | SSH | |
| 171.21.0.13 | 6379/TCP | redis | |
| 171.21.0.14 | ? | ? | Alive |
| 171.22.0.12 | 3306/TCP | MySQL | |
| 171.22.0.13 | 139/445/TCP | SMB | |
| 171.22.0.14 | 161/UDP | SNMP | |



Les passerelles `.1` sont des interfaces de Kali : les distinguer des sept cibles.
Une version non identifiée ou une vulnérabilité non démontrée n'est pas à inventer.


# Mission 1 — Cartographier et justifier ses observations (~55 min)


Base : Borck, week4 — Nmap Scanning & Scan Reporting, parties 1, 2, 3, 5 et 7. Nous utilisons les
mêmes types de cibles ; l'attaquant est votre Kali, pas le conteneur du guide. Les adresses de
notre énoncé priment.

* 1a — Qui répond ?


´sudo nmap -sn 172.21.0.0/24´ & ´sudo nmap -sn 172.22.0.0/24´
 Selon l'analyse en dessous on peut observer qu'il détecte un certain nombre de hosts up ( le .1 est simplement le Gateway).

`nmap` est un outil qui va envoyer des sondes réseau et analyser les réponses.
`-sn` découvertes d'hotes et ensuite des ports.
`sudo` lorsque lancé avec, il se base sur ARP. sans lui il enverrait au systemes des requetes TCP.


<img width="753" height="668" alt="image" src="https://github.com/user-attachments/assets/c88b393a-b4c4-40d8-bacc-89f8601c6979" />

* 1b — Quels ports, quels services ?

`nmap -sV -oN ~/tp2-traces/scan-dmz.txt 172.21.0.10,11,13,14`
`nmap -sV -oN ~/tp2-traces/scan-lan.txt 172.22.0.12,13,14`

<img width="837" height="842" alt="image" src="https://github.com/user-attachments/assets/8a7e79c3-0f6d-4018-9bfb-b2450097ea40" />

<img width="942" height="413" alt="image" src="https://github.com/user-attachments/assets/a3800d57-bd71-4586-be03-3b7cf4f76a13" />








<img width="860" height="268" alt="image" src="https://github.com/user-attachments/assets/dde74edd-a2b8-4a04-aa5e-18248b819b6c" />


<img width="830" height="386" alt="image" src="https://github.com/user-attachments/assets/d2335a61-ec13-4348-8315-4fe5ef76a2a2" />


* 1c — Comparer deux façons de scanner


<img width="665" height="636" alt="image" src="https://github.com/user-attachments/assets/8a1ca5f6-dc2a-4095-8f72-17f9db508faf" />

| Question | SYN : `-sS` | TCP connect : `-sT` |
|---|---|---|
| Ports trouvés dans ton test | 22 ouvert, 80 fermé | 22 ouvert, 80 fermé |
| Privilèges nécessaires sur Kali | Oui, généralement avec `sudo`, pour fabriquer les paquets | Pas besoin de `sudo` : Nmap demande au système d’établir la connexion |
| Établissement sur un port ouvert | Connexion commencée, puis interrompue avant sa finalisation | Connexion TCP complètement établie, puis fermée |


* 1d — Un script pour une question précise



<img width="930" height="887" alt="image" src="https://github.com/user-attachments/assets/36eee288-4510-46bc-9461-639c14d77d00" />


# Mission 2 — Faire parler les services (~55 min)

* 2a- SMB: Questce qui change avec un compte?

<img width="1176" height="642" alt="image" src="https://github.com/user-attachments/assets/313fbf33-59b6-4c31-971e-d0c476224aa5" />

<img width="828" height="511" alt="image" src="https://github.com/user-attachments/assets/c6631acc-66ad-4a6b-a2e6-de3d25412109" />




## Constat 1

- Observation et preuve (commande, fichier de sortie ou paquet) :
- Condition d'accès (invité, compte fourni, secret partagé, test de vulnérabilité) :
- Risque / information réellement accessible :
- Ce que la preuve ne démontre pas :
- Protection proposée et vérification attendue (y compris l'usage légitime) :

## Constat 2

- Observation et preuve :
- Condition d'accès :
- Risque / information réellement accessible :
- Ce que la preuve ne démontre pas :
- Protection proposée et vérification attendue :

## Synthèse

Que corriger en premier, et pourquoi ? (3 lignes maximum)

## Traces conservées

- Sorties Nmap :
- PCAP et paquet commenté :
- Preuve pour Moodle : capture + commande + une phrase.