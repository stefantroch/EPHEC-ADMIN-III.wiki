# TP4 · Sécurité web — Rapport

**Cible :** instance locale OWASP Juice Shop (`http://127.0.0.1:3001`) · VM Kali · Burp Suite
**Catégorie OWASP :** A05 Injection
**Périmètre de ce rapport :** Mission 1 (SQLi — contournement d'authentification) et Mission 2 (SQLi UNION — lecture de données)

---

## Mission 1 · Se connecter en admin sans mot de passe

**Démarche**

1. Interception d'une tentative de connexion dans Burp, envoi dans **Repeater**.
2. Indice de départ : injecter une apostrophe `'` dans l'email pour **provoquer une erreur** et confirmer que le champ est injectable.
3. On modifie ensuite l'email pour que la **condition SQL soit toujours vraie sur le compte admin**, ce qui rend la vérification du mot de passe inutile.

<img width="1841" height="1125" alt="Connexion interceptée dans Burp" src="https://github.com/user-attachments/assets/e1580c48-b307-4ef7-b9fe-4b025d75093d" />

<img width="1666" height="811" alt="Requête modifiée dans Repeater" src="https://github.com/user-attachments/assets/49c5a724-e13b-40a6-87e1-c046c9a23739" />

<img width="551" height="521" alt="Accès au compte admin" src="https://github.com/user-attachments/assets/59e688a2-d292-46de-bb25-a3125787c1c4" />

**Mécanisme.** La saisie est concaténée directement dans la requête (`WHERE email = '<saisie>' AND password = '…'`). En injectant une condition toujours vraie et en commentant la suite, on neutralise la clause sur le mot de passe : l'application valide une identité **sans mot de passe valide**, car la donnée est interprétée comme du **code**.

**Défense.** Requête **paramétrée** : la saisie n'est jamais collée au code, elle ne peut plus en changer le sens. En appui, un compte de base de données aux **droits minimaux**. (Échapper à la main ne suffit pas.)

---

## Mission 2 · Lire plus que ce que la boutique affiche (UNION)

**Démarche**

1. Dans Burp, on repère la requête qui porte la recherche (`GET /rest/products/search?q=`).
2. Une apostrophe casse la requête : le message d'erreur **révèle la requête SQL réelle** — c'est le `'` qui fait tout le travail.

<img width="1661" height="810" alt="Erreur SQL révélant la requête" src="https://github.com/user-attachments/assets/d4ac130b-6101-430d-9ac9-a1453a408b9c" />

3. On referme proprement le contexte (`'))-- -`) puis on **cherche le nombre de colonnes** : on construit une requête UNION qui *fonctionne* (on fait varier le nombre de colonnes jusqu'à ce que l'erreur « same number of columns » disparaisse → **8 colonnes**).

<img width="926" height="668" alt="Recherche du nombre de colonnes" src="https://github.com/user-attachments/assets/c799a4ae-eb1c-4909-a9b0-5094c90c4826" />

4. Avec 8 colonnes, on injecte les données voulues (`id, email, password` + padding) depuis la table `Users`. **Bingo** : emails et hashs remontent à la place des produits.

<img width="1647" height="871" alt="Extraction des comptes Users via UNION" src="https://github.com/user-attachments/assets/f788d44e-ab23-4a13-929a-d953229f8663" />

5. **sqlmap** permet d'automatiser le même raisonnement sur le seul paramètre `q`, et confirme la conclusion manuelle (même SGBD, même nombre de colonnes).

<img width="1895" height="1087" alt="Lancement de sqlmap" src="https://github.com/user-attachments/assets/b1673617-5abe-47ee-b045-097968ff983b" />

<img width="1515" height="826" alt="Résultat sqlmap" src="https://github.com/user-attachments/assets/c88aef88-24cf-41c1-85dc-7063271fd728" />

**Mécanisme.** Le texte de recherche est concaténé dans un `LIKE '%…%'`. En refermant le contexte et en greffant un `UNION SELECT`, on fait renvoyer à la requête des données d'une **autre table** (`Users`) dans le même jeu de résultats. Prérequis : **le même nombre de colonnes** des deux côtés du UNION.

**Défense.** La même qu'en mission 1 : **requête paramétrée**. En plus, des **messages d'erreur avares** : une appli qui affiche ses erreurs SQL en clair livre à l'attaquant la structure de la requête et le bon nombre de colonnes. *sqlmap va plus vite que nous, mais il n'invente pas l'hypothèse : il l'amplifie.*

---

## Ce que ces deux missions montrent

Dans les deux cas, une **donnée envoyée devient une instruction exécutée par le serveur**, faute de séparation entre le code de la requête et la saisie. La parade est unique et côté dev : **ne jamais coller la saisie au code** (requête paramétrée), **donner le moins de droits possible**, et **ne pas divulguer ses erreurs**.