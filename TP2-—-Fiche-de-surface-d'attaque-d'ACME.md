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