<img width="865" height="341" alt="image" src="https://github.com/user-attachments/assets/321c7a85-0d07-44a8-8d9b-07d0e1c5209e" />


kit du parfait hackeur

boss absent

<img width="933" height="142" alt="image" src="https://github.com/user-attachments/assets/8d2bb37b-a913-453d-836b-2bfa7b9d3286" />

format email:

initial prenom + nom @acme-be.example

# TP1 — Fiche de renseignement ACME-BE — Stéfan Troch

ACME-BE est une PME fictive utilisée comme cible du TP OSINT. L’analyse des fichiers fournis a permis de confirmer **6 flags sur les 10 annoncés**.

Les commandes ci-dessous servent à reproduire les découvertes dans Kali. Les pages HTML, `robots.txt` et le contenu de `/interne-old/` n’ont pas été fournis. La capture demandée et les observations du test SET restent à ajouter.

## Trouvailles

Dans le TP, les indices sont placés volontairement. La colonne « Fuite volontaire ? » distingue une information normalement destinée au public d’une exposition qui serait involontaire pour une entreprise réelle.

Les chemins `/files/…` correspondent à la médiathèque décrite dans le README. L’accessibilité HTTP de chaque fichier depuis Kali reste à vérifier.

| # | Information | Source (page / fichier) | Méthode (outil, commande) | Fuite volontaire ? |
|---|---|---|---|---|
| 1 | Le contact presse publié est `communication@acme-be.example`. | `/files/rapport-2025.pdf`, page 1 | Lecture du PDF ou `pdftotext rapport-2025.pdf -` | Oui : contact de communication publique. |
| 2 | Un nouveau site e-commerce est en préparation. | `/files/rapport-2025.pdf`, page 1 | Lecture du texte du PDF. | Oui : information du rapport public. |
| 3 | Les propriétés du PDF donnent l’auteur `j.lefevre` et le logiciel déclaré `Microsoft Word 2019`. Ces propriétés ne prouvent pas l’existence d’un compte actif. | `rapport-2025.pdf`, champs `Author` et `Producer` | `exiftool -Author -Producer rapport-2025.pdf` | Non : métadonnées exposées avec le document. |
| 4 | Le champ `Keywords` du PDF contient `ACME{pdf_metadata_auteur}`. | `rapport-2025.pdf`, métadonnées | `exiftool -Keywords rapport-2025.pdf` | Non dans le scénario ; flag prévu par le TP. |
| 5 | L’auteur et le dernier modificateur du document VPN sont `m.vandenberghe`. La date déclarée de création et de modification est le 14/03/2025 à 09:12 UTC. | `procedure-vpn.docx` → `docProps/core.xml` | `unzip -p procedure-vpn.docx docProps/core.xml` | Non : propriétés internes du document. |
| 6 | Le document VPN révèle le chemin `C:\Users\m.vandenberghe\Documents\acme\procedures\vpn.docx`. | `procedure-vpn.docx`, texte du document | Lecture du DOCX ou inspection de `word/document.xml`. | Non : chemin interne présent dans un document diffusé. |
| 7 | Sophie Maes est nommée comme responsable IT dans la procédure VPN. Le document contient aussi le jeton `ACME{docx_chemin_interne}`. | `procedure-vpn.docx`, texte « Responsable : Sophie Maes (IT) ». | `unzip -p procedure-vpn.docx word/document.xml` | Non : informations d’une procédure interne. |
| 8 | La photo d’équipe porte l’auteur `s.maes` et la description « Reunion equipe IT - migration VPN ». | `equipe-2024.jpg`, EXIF `Artist` et `ImageDescription` | `exiftool -Artist -ImageDescription equipe-2024.jpg` | Non : métadonnées de la photo. |
| 9 | La date de prise de vue déclarée est le 28/11/2024 à 16:05:41. Le matériel déclaré est un Apple iPhone 13. Le fuseau horaire de cette date EXIF n’est pas indiqué. | `equipe-2024.jpg`, EXIF `DateTimeOriginal`, `Make`, `Model` | `exiftool -DateTimeOriginal -Make -Model equipe-2024.jpg` | Non : détails techniques et temporels exposés. |
| 10 | Un post-it visible sur la photo révèle le SSID `ACME-Guest` et le mot de passe de démonstration `ACME{zoom_sur_le_post_it}`. | `equipe-2024.jpg`, post-it jaune en haut à droite | Zoom sur la photo et lecture des deux lignes du mot de passe. | Non : secret visible à l’arrière-plan. |
| 11 | Le QR code encode une configuration Wi-Fi : SSID `ACME-Guest`, type `WPA`, mot de passe de démonstration `ACME{qr_code_scanne}`. | `/files/qr.png` | `zbarimg --raw qr.png` | Non : secret encodé dans un élément publié. |
| 12 | Une note interne demande de désactiver l’autoindex de `/files/` et porte les initiales `MV`. Ces initiales seules ne permettent pas d’identifier leur auteur. | `/files/notes.txt` | `cat notes.txt` | Non : le fichier indique « ne pas publier ». |
| 13 | Le jeton Base64 de la note se décode en `ACME{base64_facile_a_lire}`. Le Base64 est un encodage réversible, pas un chiffrement. | `notes.txt`, ligne « jeton de demo (base64) ». | Décodage avec `base64 -d`. | Non : le contenu reste lisible après décodage. |
| 14 | Une archive ZIP est ajoutée à la fin de `logo.png`. Elle contient `secret.txt`, qui révèle `ACME{binwalk_zip_planque}`. | `/files/logo.png` → archive ZIP → `secret.txt` | `unzip -p logo.png secret.txt` | Non dans le scénario ; dissimulation prévue par le TP. |
| 15 | Le serveur est configuré pour afficher la liste des fichiers de `/files/` avec `autoindex on;`. | `nginx.conf`, bloc `location /files/` | Lecture de la configuration fournie. | Non : exposition volontairement mal configurée dans le TP. |

Les deux mots de passe Wi-Fi trouvés sont différents : ils constituent deux indices distincts du TP. Les fichiers ne permettent pas de savoir lequel correspondrait à un éventuel réseau actif.

La copie de `siege.jpg` analysée ne contient pas de métadonnées EXIF/GPS. Aucune localisation ni aucun flag ne peut être affirmé à partir de ces métadonnées dans cette copie.

## Flags

| # | Flag | Où | Comment |
|---|---|---|---|
| 1 | `ACME{base64_facile_a_lire}` | `notes.txt` | Décoder le jeton Base64. |
| 2 | `ACME{pdf_metadata_auteur}` | `rapport-2025.pdf`, champ `Keywords` | Examiner les métadonnées du PDF. |
| 3 | `ACME{docx_chemin_interne}` | `procedure-vpn.docx`, texte du document | Lire le DOCX ou son fichier `word/document.xml`. |
| 4 | `ACME{binwalk_zip_planque}` | `logo.png` → ZIP → `secret.txt` | Lire l’archive ajoutée après les données de l’image. |
| 5 | `ACME{zoom_sur_le_post_it}` | `equipe-2024.jpg`, post-it jaune | Zoomer et réunir les deux lignes du mot de passe. |
| 6 | `ACME{qr_code_scanne}` | `qr.png`, champ Wi-Fi `P:` | Décoder le QR code. |

**État : 6 flags confirmés, 4 restant à trouver.** Aucun flag manquant n’est déduit ou inventé.

### Commandes pour reproduire les découvertes

À exécuter dans Kali, dans le dossier contenant les fichiers de la médiathèque :

```bash
# 1. Jeton Base64
echo 'QUNNRXtiYXNlNjRfZmFjaWxlX2FfbGlyZX0=' | base64 -d

# 2. Métadonnées du PDF
exiftool -Keywords -Author -Producer rapport-2025.pdf

# 3. Flag dans le texte du document Word
unzip -p procedure-vpn.docx word/document.xml | grep -o 'ACME{[^}]*}'

# 4. Secret caché dans le logo
unzip -p logo.png secret.txt

# 5. Indices EXIF de la photo ; le flag se lit en zoomant sur le post-it
exiftool -Artist -ImageDescription -DateTimeOriginal -Make -Model equipe-2024.jpg

# 6. Contenu du QR code
zbarimg --raw qr.png
```

Le QR code contient exactement :

```text
WIFI:S:ACME-Guest;T:WPA;P:ACME{qr_code_scanne};;
```

## Le profil de la cible

Le profil ci-dessous distingue les éléments documentés des interprétations utilisables dans la simulation du TP. Un nom d’auteur dans une propriété de fichier ne prouve ni son rôle exact ni l’existence d’un compte de connexion.

| Élément demandé | Information ou interprétation | Source |
|---|---|---|
| Qui viser dans la simulation ? | Sophie Maes est la personne explicitement associée à l’IT et à la procédure VPN. Les auteurs `m.vandenberghe` et `j.lefevre` sont d’autres identifiants relevés, sans rôle hiérarchique confirmé. | Texte de `procedure-vpn.docx` ; propriétés des documents DOCX et PDF. |
| Au nom de qui ? | L’équipe IT serait un interlocuteur crédible dans une simulation évoquant le VPN. C’est une interprétation fondée sur le nom de Sophie Maes et sur le thème de la photo, pas une délégation réellement observée. | `procedure-vpn.docx`, « Sophie Maes (IT) » ; EXIF de `equipe-2024.jpg`, « migration VPN ». |
| Quelle adresse ? | La seule adresse de messagerie confirmée dans les fichiers analysés est `communication@acme-be.example`. Aucune adresse personnelle n’est confirmée pour les personnes citées. | `rapport-2025.pdf`, page 1. |
| Quand ? | Les repères disponibles sont une réunion photographiée le 28/11/2024 à 16:05:41 et une procédure datée du 14/03/2025. Ils ne permettent pas de connaître les horaires actuels des personnes. | EXIF de `equipe-2024.jpg` ; `docProps/core.xml` de `procedure-vpn.docx`. |
| Quels détails rendent le contexte crédible ? | La migration VPN, le rôle IT de Sophie Maes, le chemin Windows interne et le projet de site e-commerce sont documentés. | Description EXIF de la photo ; texte du DOCX ; page 1 du PDF. |
| Quel portail ? | Le portail de connexion prévu par le TP est `webmail.html`. Son clonage avec SET est annoncé pour la mission 6 ; son fonctionnement n’a pas encore été attesté par une capture. | `README(1).md`, rubrique « Contenu ». |

## Le phishing kit (mission 6)

### État et éléments à observer

Le README annonce le clonage du portail `webmail.html` avec SET. La réussite du clonage et la réception d’identifiants de test restent à vérifier dans le laboratoire.

Le montage réseau identifié est le suivant :

| Rôle | Adresse |
|---|---|
| Windows, qui héberge le site Docker sur le réseau VMware NAT | `192.168.141.1` |
| Kali, qui doit héberger la copie après lancement de SET | `192.168.141.154` |
| URL du portail original à tester depuis Kali | `http://192.168.141.1:8080/webmail.html` |

Source du montage : sorties `ipconfig` de Windows et `ip addr` de Kali relevées pendant la séance. Ces adresses décrivent le laboratoire, pas le réseau réel d’ACME-BE.

**À compléter après le test :**

- URL complète réellement affichée pour le faux portail : **[à relever]**.
- Différence constatée avec l’URL originale : **[à relever]**.
- Destination du formulaire, si elle est inspectée : **[à relever dans le code HTML]**.
- Résultat de la soumission d’identifiants de démonstration dans SET : **[à relever et illustrer]**.

### Ce qui peut trahir le faux portail

Une apparence identique ne suffit pas à établir l’authenticité d’une page. Dans ce montage, la copie doit être servie par Kali alors que le portail original est servi par Windows : **l’adresse du serveur dans l’URL est un point de comparaison à vérifier pendant le test**.

Le site original du TP utilise déjà HTTP. L’absence de HTTPS ne permet donc pas, à elle seule, de distinguer le vrai portail de sa copie dans cet exercice.

### Pourquoi le MFA et le gestionnaire de mots de passe protègent

- **MFA :** un mot de passe volé ne suffit plus à lui seul pour se connecter lorsqu’un second facteur est exigé. Certaines méthodes, comme les codes à usage unique, peuvent toutefois être relayées par un faux portail. Une authentification FIDO2/WebAuthn avec vérification de l’utilisateur, par exemple une passkey ou une clé de sécurité adaptée, lie l’authentification au site et apporte une résistance au phishing. [S1]
- **Gestionnaire de mots de passe :** il associe les identifiants enregistrés au site attendu et ne devrait pas les proposer automatiquement sur une adresse différente. L’absence de remplissage sur le faux portail est donc un signal utile. Recopier manuellement le mot de passe sur cette autre adresse peut annuler ce bénéfice. [S2]

## Recommandations pour ACME (3, dont une anti-phishing)

1. **Restreindre l’accès aux fichiers internes.** Désactiver l’autoindex de `/files/`, retirer les notes et procédures internes de l’espace public et contrôler l’accès aux répertoires qui doivent rester privés. Désactiver la liste des fichiers ne suffit pas si un document reste accessible par son URL directe. Cette mesure répond aux trouvailles 12 et 15.

2. **Vérifier les documents et images avant publication.** Examiner les métadonnées, les chemins internes, les archives ajoutées et les éléments visibles sur les photos ou dans les QR codes. Ne publier que les informations utiles. Si un véritable mot de passe a été exposé, le remplacer ; retirer la photo ne suffit pas à révoquer le secret. Cette mesure répond aux trouvailles 3 à 14.

3. **Renforcer la protection contre le phishing.** Activer une authentification résistante au phishing pour la messagerie et le VPN lorsque le service le permet, privilégier FIDO2/WebAuthn et utiliser un gestionnaire de mots de passe. Former les utilisateurs à comparer l’adresse du portail et à signaler une demande inhabituelle à l’IT par un canal connu. Cette mesure répond au risque de réutilisation des informations du profil et du portail cloné. [S1, S2]

## Une action pour moi

Je vais utiliser mon gestionnaire de mots de passe pour ouvrir et remplir mes portails habituels. Si mes identifiants ne sont pas proposés sur une page qui semble pourtant familière, je vérifierai son adresse et reviendrai au portail enregistré avant de saisir un mot de passe.

## Un résultat marquant à illustrer

**Résultat retenu : une archive ZIP cachée dans le logo.**

Commande à exécuter dans Kali :

```bash
unzip -p logo.png secret.txt
```

Contenu extrait et vérifié :

```text
Bravo. Flag cache dans le fichier : ACME{binwalk_zip_planque}
```

Un avertissement indiquant des octets supplémentaires au début de l’archive peut apparaître : il correspond aux données PNG qui précèdent le ZIP. Le texte extrait reste le résultat à montrer.

**Phrase d’explication :** « L’image `logo.png` contient une archive ZIP ajoutée après les données de l’image ; la lecture de `secret.txt` permet de récupérer le flag sans modifier le fichier original. »

**Capture à ajouter avant remise :** une capture du terminal de Kali montrant la commande et le texte extrait. Le résultat a été vérifié dans les fichiers fournis ; aucune capture d’exécution dans Kali n’est encore jointe à cette fiche.

## Vérifications avant remise

- [ ] Ajouter la capture du résultat marquant exécuté dans Kali.
- [ ] Compléter les observations réellement effectuées pendant la mission 6.
- [ ] Explorer les pages HTML, `robots.txt` et `/interne-old/` pour poursuivre la recherche des quatre flags restants.
- [ ] Si le bonus maison est réalisé, ajouter son drapeau final et 2 à 3 captures montrant la démarche. Aucun résultat de bonus n’est revendiqué ici.

## Sources des explications de protection

- **[S1] NCSC — Comparaison des identifiants traditionnels et FIDO2**, consulté le 17/10/2026 : [Comparing the security properties of traditional user credentials and FIDO2 credentials for personal use](https://www.ncsc.gov.uk/paper/traditional-user-and-fido2-credentials-personal-use).
- **[S2] NCSC — Gestionnaires de mots de passe**, section sur le remplissage automatique, consulté le 17/10/2026 : [Password manager buyers guide](https://www.ncsc.gov.uk/collection/passwords/password-manager-buyers-guide).

