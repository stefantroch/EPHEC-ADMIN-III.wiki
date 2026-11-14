# Révisions examen — Sécurité (mode quiz)

> Lis la **question**, essaie de répondre dans ta tête, puis clique sur **▸ Réponse** pour vérifier.
> L'examen demande d'**expliquer sur un cas donné**, pas de réciter des commandes.

---

## TP1 · Reconnaissance, OSINT & ingénierie sociale

**1. Différence entre reconnaissance passive et active ?**
<details><summary>▸ Réponse</summary>

*Passive* = récolter de l'info **sans toucher** la cible, via des sources publiques (Google, réseaux sociaux, DNS public, crt.sh, Wayback) → indétectable, on se comporte en simple visiteur. *Active* = interroger **directement** les systèmes de la cible (scan, requêtes) → laisse des traces, détectable (c'est le TP2).
</details>

**2. Que révèlent les métadonnées d'un fichier, et comment les enlever ?**
<details><summary>▸ Réponse</summary>

Infos cachées : auteur, logiciel, dates, et **position GPS** pour les photos. Ça fuit sans qu'on le voie. On nettoie avec **exiftool** ou **mat2**.
</details>

**3. Pourquoi « encoder n'est pas chiffrer » ? Et l'extension d'un fichier ?**
<details><summary>▸ Réponse</summary>

Encoder (base64, hex) = changer la **représentation**, réversible **sans clé** → aucune protection. Chiffrer = il faut une **clé secrète**. L'extension ne prouve rien : `file` lit les *magic bytes* pour trouver le vrai type.
</details>

**4. Que révèlent les sources publiques sur une orga, sans la toucher ?**
<details><summary>▸ Réponse</summary>

**DNS** (`dig` : serveurs mail, sous-domaines), **whois** (qui a enregistré le domaine), **crt.sh** (sous-domaines via les certificats TLS), **Wayback Machine** (anciennes versions du site).
</details>

**5. Comment on passe d'infos anodines à une fraude au CEO ? Pourquoi « faire attention » ne suffit pas ?**
<details><summary>▸ Réponse</summary>

Les infos anodines (noms, rôles, emails) s'assemblent en **profil de la cible**. On fabrique une fausse page (**phishing kit**), on se fait passer pour le patron → virement urgent (**fraude au CEO**). Défenses techniques : **MFA**, vérifier l'URL, **double validation des virements** (2 personnes).
</details>

**6. La limite éthique/légale de ces techniques ?**
<details><summary>▸ Réponse</summary>

Chaque fuite a une parade. Limite : on ne cible **pas une personne réelle** (respect du **RGPD**).
</details>

**Outils** : exiftool, mat2, file, base64, whois, dig, crt.sh, Wayback, sherlock, SET.

---

## TP2 · Scan & énumération

**1. Passif/actif, périmètre autorisé, point d'observation ?**
<details><summary>▸ Réponse</summary>

Passif = observer sans toucher ; actif = envoyer des paquets. **Périmètre autorisé** = ne scanner que ce qu'on a le droit (sinon infraction). **Point d'observation** : ce qu'on voit dépend d'où on est (dans le LAN on voit tout ; derrière un firewall, beaucoup moins).
</details>

**2. Host discovery, ports TCP/UDP, service/version, rôle de NSE ?**
<details><summary>▸ Réponse</summary>

*Host discovery* = quelles machines sont up (ping sweep). Ports **TCP** (fiable) / **UDP** (lent, peu fiable). `-sV` = **service et version** derrière un port. **NSE** = scripts Nmap pour aller plus loin (vulns, énumération). Limite : un port **filtré** fausse la lecture.
</details>

**3. Accès invité / compte fourni / autorisation / secret exposé ?**
<details><summary>▸ Réponse</summary>

*Invité* = anonyme (null session SMB, FTP anonymous). *Compte fourni* = identifiants donnés légitimement. *Autorisation* = ce que ce compte a le **droit** de faire. *Secret exposé* = identifiants qui traînent, qu'on n'aurait pas dû voir.
</details>

**4. Ce qu'une capture révèle en clair, et ce que le chiffrement laisse observable ?**
<details><summary>▸ Réponse</summary>

En clair (HTTP, **Telnet**, FTP) → mots de passe lisibles dans Wireshark. Le chiffrement (HTTPS, SSH) cache le **contenu** mais laisse les **métadonnées** : qui parle à qui, quand, combien, quel port.
</details>

**5. La démarche version → avis → conditions → test ? Et « impact réellement prouvé » ?**
<details><summary>▸ Réponse</summary>

Repérer la **version** → chercher un **avis de vuln** (CVE) → vérifier les **conditions** (ça s'applique vraiment ?) → **tester** pour prouver. *Path traversal* = sortir du dossier prévu (`../../etc/passwd`). **Impact prouvé** = on obtient vraiment quelque chose, pas juste « potentiellement vulnérable ».
</details>

**6. Protection adaptée + différence tactique / technique (ATT&CK) ?**
<details><summary>▸ Réponse</summary>

Défenses : **moindre privilège**, **segmentation/filtrage**, **chiffrement ou patch**. **Tactique** = le *pourquoi* (l'objectif) ; **technique** = le *comment* (le moyen). Une technique n'est pas une étape obligatoire.
</details>

**Outils** : Nmap/NSE, smbclient, client SQL, snmpwalk, tshark/Wireshark, searchsploit, curl.

---

## TP3 · Attaques réseau (ARP, DNS, TCP)

**1. Les trois positions d'un attaquant réseau et ce que chacune permet ?**
<details><summary>▸ Réponse</summary>

*Il ne voit rien* → attaque à l'aveugle. *Il voit passer* (sniff) → il peut **écouter** (confidentialité). *Il est au milieu* (MITM) → il peut écouter **et modifier/injecter**.
</details>

**2. Pourquoi une request ARP forgée et une reply non sollicitée n'ont pas le même effet ?**
<details><summary>▸ Réponse</summary>

La **request** pousse A à mémoriser l'expéditeur → elle **crée** l'entrée, même sur cache vide. La **reply** non attendue (`arp_accept=0`) **met à jour** une entrée existante mais **n'en crée pas**. Donc request = fiable partout ; reply/gratuitous = seulement si A connaissait déjà B.
</details>

**3. Comment un faux NS détourne toute une zone DNS ? Rôle du TTL ?**
<details><summary>▸ Réponse</summary>

Un faux enregistrement **NS** (`example.com NS ns.attacker32.com`) fait croire au résolveur que **tout le domaine** est géré par l'attaquant → tous les noms basculent. Le **TTL** = durée en cache : tant qu'il n'expire pas, la victime reste trompée (ici ≈ 3 jours).
</details>

**4. Pourquoi le serveur est vulnérable dès le SYN, et comment les SYN cookies protègent ?**
<details><summary>▸ Réponse</summary>

Dès le **SYN**, le serveur **réserve une place** en file en attendant le ACK → on floode pour la saturer. **SYN cookies** : le serveur ne réserve plus de place dès le SYN, il encode l'état dans le numéro de séquence et ne crée la connexion qu'au **ACK valide** → la file ne se remplit jamais.
</details>

**5. Une défense par attaque + son code ATT&CK ?**
<details><summary>▸ Réponse</summary>

- **ARP** → chiffrer (SSH/TLS), ARP statique, DAI · `T1557.002`
- **DNS** → DNSSEC, port source aléatoire · `T1557`
- **SYN flood** → SYN cookies, rate limiting · `T1499.001`
</details>

**6. Quel pilier CIA menace chaque attaque ?**
<details><summary>▸ Réponse</summary>

ARP sniffing → **Confidentialité**. DNS poisoning → **Intégrité**. SYN flood → **Disponibilité**.
</details>

**Récap :**

| Attaque | On trompe quoi | Résultat | CIA | ATT&CK |
|---|---|---|---|---|
| ARP poisoning | la MAC sur le LAN | être au milieu, espionner | Confidentialité | T1557.002 + T1040 |
| DNS poisoning | le nom → IP | rediriger la victime | Intégrité | T1557 |
| SYN flood | la file de connexions | service indisponible | Disponibilité | T1499.001 |

---

## TP4 · (à compléter)

_À remplir après la séance._
