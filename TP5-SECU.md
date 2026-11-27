# TP5 · Sécurité web — Contrôle d'accès sur OWASP Juice Shop

> **Cible :** instance locale d'OWASP Juice Shop (`http://127.0.0.1:3001`) en mode CTF, dans une VM Kali.
> **Thème :** une fois connecté, qu'est-ce qui m'empêche de voir et de faire ce qui ne m'appartient pas ?
> **Fil rouge :** chaque faille vient de la même racine — *l'application fait confiance à une valeur fournie par le client* (un identifiant, un champ, une quantité) au lieu de la vérifier côté serveur.

| # | Exercice | Catégorie OWASP 2025 | Faille technique |
|---|----------|----------------------|------------------|
| 1 | Voir le panier d'un autre | **A01** Broken Access Control | IDOR |
| 2 | Connexion administrateur | **A07** Authentication Failures | Mot de passe faible + pas de rate limiting |
| 2B | Fabriquer son compte admin | **A01** Broken Access Control | Mass Assignment |
| 3 | Commande à total négatif | **A06** Insecure Design | Règle métier non validée |
| ★ | Déposer un produit chez un autre | **A01** Broken Access Control | HTTP Parameter Pollution |

---

## Exercice 1 — Regarder le panier d'un autre client (A01 · IDOR)

Chaque panier porte un identifiant numérique `bid`. L'application m'affiche le mien, mais rien ne garantit qu'elle revérifie, à chaque requête, que ce panier est bien le mien.

**Démarche**
1. Connecté, j'ajoute un produit à mon panier.
2. Dans les DevTools → *Session Storage*, je repère la valeur `bid` (l'identifiant de mon panier).
3. Je la modifie (±1), puis je recharge la page panier.

<p align="center">
  <img width="760" alt="Panier d'un autre client affiché après modification du bid" src="https://github.com/user-attachments/assets/111d852e-5230-48d2-a8bf-4885a01debf3" />
</p>

**Mécanisme.** Le `bid` vient du client (il est stocké dans le navigateur et renvoyé tel quel). Le serveur l'utilise pour aller chercher le panier **sans vérifier que ce panier appartient à l'utilisateur du JWT**. En changeant simplement le numéro, j'accède au contenu d'un autre client. C'est une **IDOR** (*Insecure Direct Object Reference*).

**Défense.** Le serveur doit contrôler, à **chaque** requête, que l'objet demandé appartient à l'utilisateur connecté — *deny by default*. Un identifiant venu du client ne prouve rien : c'est au serveur de décider, jamais au navigateur.

---

## Exercice 2 — Se connecter en administrateur (A07)

Le compte admin existe et est mal protégé. Deux fautes se cumulent : un mot de passe faible **et** l'absence totale de limitation des tentatives.

**Démarche**
1. Je trouve l'e-mail admin via les avis sur les produits : `admin@juice-sh.op`.
2. Je constate qu'aucun *rate limiting* ne bride les tentatives de connexion.
3. J'automatise avec `ffuf` contre le point de login JSON ; la tentative qui renvoie **200** (et non « Invalid email or password ») donne le mot de passe.

```bash
ffuf -w /usr/share/wordlists/rockyou.txt -X POST \
  -u http://127.0.0.1:3001/rest/user/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@juice-sh.op","password":"FUZZ"}' \
  -mc 200 -fr 'Invalid email or password'
```

<p align="center">
  <img width="760" alt="ffuf trouve le mot de passe admin faible" src="https://github.com/user-attachments/assets/0b4fbc22-ec59-45f2-b9e3-f1e96a40b8d5" />
</p>

**Mécanisme.** `FUZZ` prend tour à tour chaque mot de la liste. Le mot de passe de l'admin (`admin123`) est si courant qu'il tombe en quelques requêtes — et comme rien ne ralentit ni ne bloque les tentatives, l'attaque par force brute passe sans résistance.

**Défense (A07).** Politique de mot de passe robuste, *rate limiting* (limiter et ralentir les tentatives), MFA, et jamais de compte par défaut. Côté stockage, le mot de passe se range **haché, lent et salé** (bcrypt, argon2).

---

## Exercice 2B — Rester admin avec son propre compte (A01 · Mass Assignment)

Avoir le mot de passe admin, c'est fragile : s'il le change, je perds l'accès. Je me fabrique donc **mon propre** compte administrateur, qui ne dépend de personne.

**Démarche**
1. Déconnexion, puis création d'un compte en interceptant l'inscription (`POST /api/Users`) dans Burp.
2. Dans le corps JSON, j'ajoute le champ `"role":"admin"` avant de laisser passer la requête.
3. Je me connecte avec ce compte : il est administrateur, et il est à moi.

```json
{"email":"test@test.com","password":"test1234","role":"admin"}
```

<p align="center">
  <img width="760" alt="Inscription avec role admin injecté dans le JSON" src="https://github.com/user-attachments/assets/6217d8e0-5207-4be2-80dc-05874946aa27" />
</p>

**Mécanisme.** L'endpoint recopie en bloc le JSON reçu dans le modèle `User` en base, sans filtrer les champs autorisés (**mass assignment**). Mon champ `role` écrase donc la valeur par défaut `customer`. La réponse confirme la création du compte avec un JWT valide.

**Défense.** Le serveur ne doit jamais recopier en bloc les champs du client. Un champ sensible comme `role` se fixe **côté serveur** ; on applique une **liste blanche** des seuls champs acceptés à l'inscription (`email`, `password`).
*Mapping ATT&CK :* **T1136 – Create Account** (tactique *Persistence*) — se créer un compte légitime pour garder la main.

---

## Exercice 3 — Passer une commande qui m'enrichit (A06 · Insecure Design)

Ici, pas un contrôle d'accès mais une **faille de logique métier** : l'application fait confiance aux valeurs envoyées (quantité, prix) sans vérifier qu'elles ont un sens.

**Démarche**
1. J'ajoute un produit au panier.
2. Dans Burp, j'intercepte `/api/BasketItems` et je remplace la quantité par une valeur **négative** (ex. `-100`). L'écran l'interdit, mais l'API l'accepte.
3. Je passe la commande : le total devient négatif.

<p align="center">
  <img width="760" alt="Quantité négative envoyée à l'API" src="https://github.com/user-attachments/assets/eef993c3-b85c-4b1c-8c0f-30654a1c7f8f" />
</p>

<p align="center">
  <img width="760" alt="Commande avec total négatif" src="https://github.com/user-attachments/assets/ff1605f8-600c-475d-b3c4-87b5e64236de" />
</p>

**Mécanisme.** Le validateur de **type** est satisfait (`-100` est bien un nombre), mais aucune **règle métier** n'est vérifiée. Un total négatif reviendrait à être payé pour commander.

**Défense (A06).** Valider la règle métier côté serveur : `quantité > 0` et `total >= 0`. Ne jamais faire confiance à une quantité ou un montant venus du client. C'est un défaut de **conception**, pas un oubli d'échappement.

---

## Bonus compétition — Déposer un produit dans le panier d'un autre (A01 · HPP)

Cette fois le serveur vérifie bien que le panier est le mien. Je contourne la vérification en **brouillant** la requête.

**Démarche**
1. J'observe `POST /api/BasketItems` et je note mon `BasketId` (6) et mon jeton.
2. Rejouée vers un autre `BasketId` : refusée, ce n'est pas le mien.
3. Je mets le paramètre `BasketId` **deux fois** : le mien d'abord, la cible ensuite.

```json
{"ProductId":1,"BasketId":"6","BasketId":"1","quantity":1}
```

<p align="center">
  <img width="620" alt="Double paramètre BasketId dans le corps de la requête" src="https://github.com/user-attachments/assets/97c48c43-7cd3-4967-a58f-6e0f7c001e99" />
</p>

<p align="center">
  <img width="760" alt="Le produit apparaît dans le panier de la cible" src="https://github.com/user-attachments/assets/5be18f19-a4ed-4223-8898-8d90415ee9a5" />
</p>

**Mécanisme.** C'est une **HTTP Parameter Pollution** : deux paramètres de même nom, interprétés différemment selon le composant. La **validation** lit la première occurrence (mon panier → « OK, c'est bien le tien ») mais l'**enregistrement** utilise la dernière (le panier cible). Le produit atterrit chez quelqu'un d'autre.

**Défense.** Rejeter les paramètres dupliqués au parsing, et surtout **contrôler l'accès au niveau de l'objet** (ce panier appartient-il à cet utilisateur ?) après résolution — jamais sur un identifiant recopié depuis la requête.

---

## Synthèse — la défense en un tableau

| Attaque | Ce qui l'a permise | La défense (côté dev) |
|---------|--------------------|------------------------|
| Voir le panier d'un autre (IDOR) | un identifiant client suffit à accéder à l'objet | vérifier côté serveur la propriété de l'objet, à chaque requête |
| Connexion admin | mot de passe faible + aucune limite de tentatives | politique de mot de passe, rate limiting, MFA, pas de compte par défaut |
| Compte admin fabriqué (mass assignment) | le serveur recopie un champ `role` envoyé par le client | liste blanche des champs, `role` fixé côté serveur |
| Commande truquée (logique métier) | quantité négative acceptée, total négatif | valider la règle métier (quantité > 0, total >= 0) |
| Produit chez un autre (HPP) | paramètre dupliqué + contrôle sur un id recopié | rejeter les doublons, autoriser au niveau de l'objet |

> **À retenir.** Le contrôle d'accès se décide **côté serveur**, en refusant par défaut et en revérifiant à **chaque** requête. *Authentification* = prouver qui on est ; *autorisation* = ce qu'on a le droit de faire. Toutes ces failles confondent « le client l'a dit » avec « c'est vrai ».
