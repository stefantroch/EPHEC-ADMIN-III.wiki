
<img width="1332" height="1098" alt="image" src="https://github.com/user-attachments/assets/15144707-1a9d-4951-9aaa-cd602ee2afcd" />


kit du parfait hackeur

boss absent

<img width="933" height="142" alt="image" src="https://github.com/user-attachments/assets/8d2bb37b-a913-453d-836b-2bfa7b9d3286" />

format email:

initial prenom + nom @acme-be.example

# TP1 — Fiche de renseignement ACME-BE — Stéfan Troch

Audit de l’exposition de la PME fictive ACME-BE à partir de la cible originale du dépôt du TP. **9 flags sont confirmés.**

## Trouvailles

Ces trouvailles portent sur les informations sensibles et les mauvaises pratiques qui augmentent concrètement le risque de compromission. Dans le scénario, leur exposition n’est pas souhaitable ; les indices ont été placés volontairement pour le TP.

| # | Information et risque | Source (page / fichier) | Méthode (outil, commande) | Fuite volontaire ? |
|---|---|---|---|---|
| 1 | **Même couple identifiant / mot de passe pour Windows, le VPN et le webmail.** La note décrit une réutilisation qui, combinée à l’absence de MFA annoncée, augmente la portée d’un vol de mot de passe. | `/interne-old/index.html`, mémo IT | Lecture de la sauvegarde indiquée par `robots.txt`. | Non : pratique interne révélée dans une ancienne sauvegarde. |
| 2 | **Mot de passe administrateur partagé.** M. Vandenberghe indique l’avoir fixé et demande d’être consulté avant de le changer. Un secret commun complique la révocation des accès et l’attribution des actions à une personne. | `/interne-old/index.html`, signature de l’administrateur système | Lecture de la note de migration. | Non : information d’administration exposée publiquement. |
| 3 | **HTTPS et MFA reportés après la migration VPN.** Le commentaire du portail précise que les identifiants sont transmis en clair ; le formulaire est servi en HTTP dans la cible. Cela expose les identifiants pendant leur transmission et réduit les obstacles à leur réutilisation après un phishing. | `/webmail.html`, commentaire avant le formulaire ; `nginx.conf`, écoute HTTP | `Ctrl+U` sur le portail et lecture de la configuration fournie. | Mauvaise configuration du scénario, pas une information destinée au public. |
| 4 | **Ancienne sauvegarde interne accessible sans contrôle d’accès dans la configuration fournie.** Son chemin est révélé dans le code de l’accueil et dans `robots.txt`. Elle expose des pratiques d’authentification sensibles. `Disallow` ne protège pas l’accès au dossier. | `/index.html`, commentaire HTML ; `/robots.txt` ; `/interne-old/index.html` | Lecture du code source, puis du chemin indiqué. | Non : sauvegarde et commentaire oubliés. |
| 5 | **Liste du dossier de fichiers activée et documents internes dans l’espace public.** L’autoindex facilite la découverte des fichiers, dont `notes.txt` (« ne pas publier ») et la procédure VPN. | `nginx.conf`, bloc `location /files/` avec `autoindex on;` ; `/files/notes.txt` ; `/files/procedure-vpn.docx` | Lecture de la configuration et des fichiers publiés. | Non : note et procédure internes diffusées avec les fichiers publics. |
| 6 | **Mots de passe Wi-Fi exposés dans une photo et un QR code publié.** Ils peuvent être récupérés sans demander l’accès à l’accueil. S’ils étaient encore valides, une personne à portée du réseau pourrait tenter de les utiliser. | `/files/equipe-2024.jpg`, post-it jaune ; `/files/qr.png` | Zoom sur le post-it ; `zbarimg --raw qr.png`. | Non pour la photo ; le QR est prévu pour les visiteurs sur place, mais sa publication élargit sa diffusion. |
| 7 | **Jeton de démonstration publié dans une note interne sous forme Base64.** Le décodage restitue immédiatement sa valeur : cet encodage n’assure aucune confidentialité. | `/files/notes.txt`, ligne « jeton de demo (base64) » | Lecture de la note, puis décodage avec `base64 -d`. | Non : fichier explicitement marqué « ne pas publier ». |

Les deux mots de passe Wi-Fi découverts sont différents et constituent deux indices du TP. Leur validité sur un véritable réseau n’a pas été testée. Les pratiques d’authentification des lignes 1 et 2 sont documentées par la note interne, sans test de connexion aux services.

## Flags

| # | Flag | Où | Comment |
|---|---|---|---|
| 1 | `ACME{html_source_oublie}` | `/index.html`, commentaire HTML | Afficher le code source avec `Ctrl+U`. |
| 2 | `ACME{robots_cache_le_backup}` | `/interne-old/index.html` | Lire `robots.txt`, puis ouvrir le répertoire indiqué. |
| 3 | `ACME{exif_garde_tout}` | `/files/siege.jpg`, champ EXIF `UserComment` | `exiftool -UserComment siege.jpg` sur le fichier original. |
| 4 | `ACME{pdf_metadata_auteur}` | `/files/rapport-2025.pdf`, champ `Keywords` | `exiftool -Keywords rapport-2025.pdf`. |
| 5 | `ACME{docx_chemin_interne}` | `/files/procedure-vpn.docx`, texte du document | Lire le document ou utiliser `unzip -p procedure-vpn.docx word/document.xml`. |
| 6 | `ACME{binwalk_zip_planque}` | `/files/logo.png` → ZIP ajouté → `secret.txt` | `unzip -p logo.png secret.txt`. |
| 7 | `ACME{base64_facile_a_lire}` | `/files/notes.txt` | Décoder le jeton Base64. |
| 8 | `ACME{qr_code_scanne}` | `/files/qr.png`, champ Wi-Fi `P:` | `zbarimg --raw qr.png`. |
| 9 | `ACME{zoom_sur_le_post_it}` | `/files/equipe-2024.jpg`, post-it jaune en haut à droite | Zoomer et réunir les deux lignes du mot de passe. |

Quelques screenshots d'exemple

format des mails :

<img width="865" height="341" alt="image" src="https://github.com/user-attachments/assets/321c7a85-0d07-44a8-8d9b-07d0e1c5209e" />

flag 1

<img width="930" height="132" alt="image" src="https://github.com/user-attachments/assets/9b8c07f4-a271-4e22-a892-c0147e3c57c1" />


flag 2

flag 3

<img width="1307" height="152" alt="image" src="https://github.com/user-attachments/assets/cdbcac19-c848-4c99-898e-1c82ef5c2a95" />

flag 4



flag 5

<img width="678" height="265" alt="image" src="https://github.com/user-attachments/assets/987dd97c-4d8f-4c5a-87e1-707f03b1b9e9" />




**Le dixième flag est annoncé pour la mission SET dans l’énoncé, mais aucune valeur correspondante n’a été retrouvée dans la version vérifiée des ressources.**

Pour le flag 3, utiliser la photo originale du dépôt : la copie jointe initialement à la conversation ne conservait pas ces métadonnées EXIF.

### Commande de décodage du jeton

```bash
echo 'QUNNRXtiYXNlNjRfZmFjaWxlX2FfbGlyZX0=' | base64 -d
```

Résultat :

```text
ACME{base64_facile_a_lire}
```

## Le profil de la cible

Ce profil répond au scénario fictif de fraude au CEO demandé dans l’énoncé. Les déductions sont indiquées explicitement.

| Question du scénario | Réponse | Source |
|---|---|---|
| Qui convaincre de faire un virement ? | **Nadia Peeters**, service comptabilité. L’adresse publiée pour les factures est `factures@acme-be.example`. | `/contact.html`, « Factures fournisseurs ». |
| Au nom de qui écrire ? | **Jean Lefevre**, CEO d’ACME-BE. | `/equipe.html` ; billet EuroElec de `/blog.html`. |
| Quelle adresse e-mail imiter ? | **Déduction :** `j.lefevre@acme-be.example`, à partir du nom du CEO et du format publié « première lettre du prénom, point, nom ». Cette adresse précise n’est pas publiée sur la page équipe. | `/equipe.html`, nom du CEO et format des adresses ; auteur `j.lefevre` dans les propriétés de `rapport-2025.pdf`. |
| Quand ? | Le CEO est annoncé au salon EuroElec de Munich du **17 au 20 novembre 2026**, joignable uniquement par e-mail. Les paiements sont traités le vendredi. **Déduction : le vendredi 20 novembre 2026 cumule ces deux conditions.** | `/blog.html`, billet « EuroElec 2026 » ; `/contact.html` ; calendrier pour le jour de la semaine. |
| Quels détails internes rendent le contexte crédible ? | La **migration VPN** menée par l’IT ; **Sophie Maes, responsable IT** ; le compte Windows `m.vandenberghe` dans le chemin de la procédure ; la note signée par **M. Vandenberghe, administrateur système**. | `/blog.html` ; `/equipe.html` ; texte de `procedure-vpn.docx` ; `/interne-old/index.html`. |
| Par quel portail l’employé se connecte-t-il ? | Le portail **ACME Webmail**, `/webmail.html`, dont le formulaire envoie les champs `email` et `password` à `login.php`. | `/webmail.html`, formulaire HTML. |

## Le phishing kit (mission 6)

### Cadre et constat à relever

L’énoncé prévoit le clonage de `http://localhost:8080/webmail.html`, une écoute SET sur `127.0.0.1` et un test avec des identifiants bidons dans la VM uniquement.

La copie peut reprendre l’apparence du portail original. Le détail à comparer est **l’URL dans la barre d’adresse**, notamment l’hôte et le port : l’apparence du formulaire ne prouve pas son origine.

Le portail original du TP utilise déjà HTTP : l’absence de HTTPS ne permet donc pas, à elle seule, de distinguer les deux pages dans ce laboratoire.

**À compléter après le test :** URL réellement affichée pour la copie et capture de la console SET montrant la réception des seuls identifiants de démonstration. Aucune réussite du clonage ou de la capture n’est revendiquée ici.

### Pourquoi le MFA et le gestionnaire de mots de passe protègent

- **MFA :** un mot de passe volé ne suffit plus à lui seul lorsqu’un second facteur est exigé. Des codes à usage unique peuvent néanmoins être relayés par un faux portail. Une authentification FIDO2/WebAuthn avec vérification de l’utilisateur, comme une passkey adaptée, lie l’authentification au site et résiste au phishing. [S1]
- **Gestionnaire de mots de passe :** il associe les identifiants au site enregistré et ne devrait pas les proposer automatiquement sur un autre domaine ou une autre IP. L’absence de remplissage doit inciter à vérifier l’adresse plutôt qu’à recopier le mot de passe manuellement. [S2]

## Recommandations pour ACME (3, dont une anti-phishing)

1. **Retirer les fichiers internes de l’espace public.** Supprimer l’ancienne sauvegarde et les notes du répertoire servi par le site ; placer les procédures derrière un contrôle d’accès. Désactiver l’autoindex en complément. Ni `robots.txt` ni la désactivation du listing n’empêchent l’accès direct à une URL connue. Cette mesure répond aux trouvailles 4 et 5.

2. **Révoquer les secrets exposés et responsabiliser les accès.** Dans un cas réel, changer les mots de passe et jetons divulgués, retirer les secrets des photos et des QR publiés et remplacer le mot de passe administrateur partagé par des accès nominatifs. Vérifier les fichiers avant publication ; un encodage Base64 ne protège pas un secret. Cette mesure répond aux trouvailles 2, 6 et 7.

3. **Sécuriser l’authentification et prévenir le phishing.** Mettre le portail en HTTPS, imposer le MFA sur la messagerie et le VPN et privilégier FIDO2/WebAuthn lorsque disponible. Utiliser un gestionnaire de mots de passe et confirmer les demandes inhabituelles de virement par un canal indépendant déjà connu. Cette mesure réduit les risques associés aux trouvailles 1 et 3 et au scénario de fraude. [S1, S2]

## Une action pour moi

Je vais utiliser mon gestionnaire de mots de passe pour accéder à mes portails habituels. Si mes identifiants ne sont pas proposés sur une page familière, je vérifierai l’adresse avant de saisir un mot de passe.

## Un résultat marquant à illustrer

**Archive ZIP cachée dans le logo.**

Commande à exécuter dans Kali, dans le dossier contenant le fichier :

```bash
unzip -p logo.png secret.txt
```

Contenu extrait et vérifié :

```text
Bravo. Flag cache dans le fichier : ACME{binwalk_zip_planque}
```

Un avertissement concernant des octets supplémentaires au début du ZIP peut apparaître : il correspond aux données PNG placées avant l’archive.

**Phrase d’explication :** « Le fichier `logo.png` contient une archive ZIP ajoutée après les données de l’image ; la lecture de `secret.txt` permet de récupérer le flag. »

**Capture à ajouter avant remise :** terminal de Kali montrant la commande et son résultat.


## Mission 6 — Le phishing kit : SET en labo isolé (25 min) ·flag 10

Apres avoir suivi les étapes voici le résultat

<img width="1846" height="720" alt="image" src="https://github.com/user-attachments/assets/5db38acd-0a3b-4eae-8210-2962d4d927b4" />

<img width="712" height="156" alt="image" src="https://github.com/user-attachments/assets/a22f81a2-e6b0-4f04-9aaa-e03ba3743651" />


<img width="675" height="480" alt="image" src="https://github.com/user-attachments/assets/b726ae6b-1c24-4e4e-a0b4-69539c0f8540" />


## Sources

Les chemins des tableaux correspondent aux fichiers de `TP1-osint/cible/site/`, ou à `TP1-osint/cible/nginx.conf` pour la configuration.

- **Cible originale :** [dépôt secu_tp, version du 16/10/2026](https://github.com/xavierdubruille/secu_tp/tree/00794633afdf3d4bdf11cceaa1bfbf429bfef14a/TP1-osint/cible).
- **Énoncé :** `TP1-osint_enonce.pdf`, pages 7 à 9 pour la mission SET et le rendu.
- **[S1] NCSC — FIDO2 et identifiants traditionnels**, consulté le 17/10/2026 : [Comparing the security properties of traditional user credentials and FIDO2 credentials for personal use](https://www.ncsc.gov.uk/paper/traditional-user-and-fido2-credentials-personal-use).
- **[S2] NCSC — Gestionnaires de mots de passe**, section sur le remplissage automatique, consulté le 17/10/2026 : [Password manager buyers guide](https://www.ncsc.gov.uk/collection/passwords/password-manager-buyers-guide).


